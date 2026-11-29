# `openapi-swagger` — worked example

A complete, runnable-ish reference for the skill, checked against `@nestjs/swagger` **12.1.3**. Copy the pieces that apply; adapt names to your domain.

## `main.ts` — setup with the factory pattern + custom JSON URL

```typescript
import { NestFactory } from '@nestjs/core';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import { AppModule } from './app.module.js';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const config = new DocumentBuilder()
    .setTitle('Pipeline Builder API')
    .setDescription('REST API for designing and running data pipelines')
    .setVersion('1.0')
    .addTag('pipelines', 'Pipeline lifecycle')
    .addBearerAuth() // JWT guard on protected controllers
    .build();

  const documentFactory = () => SwaggerModule.createDocument(app, config);

  SwaggerModule.setup('docs', app, documentFactory, {
    jsonDocumentUrl: 'docs/json',
    customSiteTitle: 'Pipeline Builder API',
  });

  await app.listen(process.env.PORT ?? 3000);
}
await bootstrap();
```

## DTOs with enums + mapped types

```typescript
// src/pipeline/dto/pipeline-status.enum.ts
export enum PipelineStatus {
  Draft = 'draft',
  Running = 'running',
  Succeeded = 'succeeded',
  Failed = 'failed',
}

// src/pipeline/dto/create-pipeline.dto.ts
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsArray, IsEnum, IsNotEmpty, IsOptional, IsString } from 'class-validator';
import { PipelineStatus } from './pipeline-status.enum.js';

export class CreatePipelineDto {
  @ApiProperty({ example: 'Nightly ETL' })
  @IsString()
  @IsNotEmpty()
  name: string;

  @ApiProperty({ type: [String], example: ['export', 'transform', 'load'] })
  @IsArray()
  @IsString({ each: true })
  stages: string[];

  @ApiPropertyOptional({ enum: PipelineStatus, example: PipelineStatus.Draft })
  @IsOptional()
  @IsEnum(PipelineStatus)
  status?: PipelineStatus;
}

// src/pipeline/dto/update-pipeline.dto.ts
import { PartialType } from '@nestjs/swagger';
import { CreatePipelineDto } from './create-pipeline.dto.js';

export class UpdatePipelineDto extends PartialType(CreatePipelineDto) {}

// src/pipeline/dto/pipeline-response.dto.ts
import { ApiProperty } from '@nestjs/swagger';
import { PipelineStatus } from './pipeline-status.enum.js';

export class PipelineResponseDto {
  @ApiProperty({ example: 'b7f4f1e0-9b4e-4f1a-9c9a-112233445566' })
  id: string;

  @ApiProperty()
  name: string;

  @ApiProperty({ type: [String] })
  stages: string[];

  @ApiProperty({ enum: PipelineStatus })
  status: PipelineStatus;

  @ApiProperty({ example: '2026-11-29T08:00:00.000Z' })
  createdAt: Date;
}
```

## Controller: auth, params, paginated responses

```typescript
import {
  ApiBearerAuth, ApiCreatedResponse, ApiExtraModels,
  ApiNotFoundResponse, ApiOkResponse, ApiOperation,
  ApiParam, ApiQuery, ApiTags, getSchemaPath,
} from '@nestjs/swagger';
import { applyDecorators, Body, Controller, Get, Param, Post, Query } from '@nestjs/common';
import type { Type } from '@nestjs/common';
import { CreatePipelineDto } from './dto/create-pipeline.dto.js';
import { PipelineResponseDto } from './dto/pipeline-response.dto.js';
import { PipelineStatus } from './dto/pipeline-status.enum.js';

export class PaginatedDto<T> {
  total: number;
  limit: number;
  offset: number;
  results: T[];
}

// Reusable paginated-response decorator: the generic survives via getSchemaPath + allOf.
export const ApiPaginatedResponse = <TModel extends Type<any>>(model: TModel) =>
  applyDecorators(
    ApiExtraModels(PaginatedDto, model),
    ApiOkResponse({
      schema: {
        title: `PaginatedResponseOf${model.name}`,
        allOf: [
          { $ref: getSchemaPath(PaginatedDto) },
          {
            properties: {
              results: { type: 'array', items: { $ref: getSchemaPath(model) } },
            },
          },
        ],
      },
    }),
  );

@ApiTags('pipelines')
@ApiBearerAuth() // the document now advertises Bearer, matching the guard
@Controller('pipelines')
export class PipelinesController {
  @Get()
  @ApiOperation({ summary: 'List pipelines across the team' })
  @ApiQuery({ name: 'status', enum: PipelineStatus, required: false })
  @ApiQuery({ name: 'limit', type: 'number', required: false, example: 20 })
  @ApiPaginatedResponse(PipelineResponseDto)
  findAll(
    @Query('status') status?: PipelineStatus,
    @Query('limit') limit = 20,
  ) {
    // list + count from the service, wrapped in PaginatedDto<PipelineResponseDto>
  }

  @Get(':id')
  @ApiParam({ name: 'id', type: 'string', description: 'Pipeline UUID' })
  @ApiOperation({ summary: 'Get a pipeline by id' })
  @ApiOkResponse({ type: PipelineResponseDto })
  @ApiNotFoundResponse({ description: 'Pipeline not found' })
  findOne(@Param('id') id: string) {
    // service lookup; throw NotFoundException if missing
  }

  @Post()
  @ApiOperation({ summary: 'Create a pipeline' })
  @ApiCreatedResponse({ type: PipelineResponseDto })
  create(@Body() dto: CreatePipelineDto) {
    // validate with the global ValidationPipe, then create
  }
}
```

## Key points that trip people up

- **Factory pattern** (`documentFactory`) defers generation; if you call `createDocument` eagerly, call `app.enableVersioning()` first or paths lose the `/v1` prefix.
- **Generics don't survive** metadata reflection — that's why pagination uses `getSchemaPath` + `allOf` + `@ApiExtraModels`, not `type: PaginatedDto<UserDto>`.
- **Arrays** need an explicit element type: `@ApiProperty({ type: [String] })` or `isArray: true`.
- **Auth** must match the real guard. If a controller uses `@ApiBearerAuth()` without a guard, the spec lies — add the guard or drop the decorator.
- **The Swagger CLI plugin** (see `nest-cli.json` in the skill) can generate most `@ApiProperty` decorators and endpoint response decorators for you; keep `classValidatorShim` on only when you want `class-validator` rules reflected in the schema.
