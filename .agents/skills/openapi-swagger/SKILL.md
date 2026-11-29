---
name: openapi-swagger
description: Documents NestJS APIs with OpenAPI via the first-party @nestjs/swagger package (v12) — DocumentBuilder setup, decorating controllers, DTOs and enums, auth schemes, parameter/response typing, multiple documents and the CLI plugin. Use when adding or reviewing API documentation, annotating endpoints/DTOs, or exposing a Swagger UI.
license: MIT
metadata:
  author: nestjs-agent-kit
  version: '2.0'
  framework: '@nestjs/swagger'
  frameworkVersion: '^12.1.3'
---

# OpenAPI / Swagger (`@nestjs/swagger` v12)

Every public endpoint and DTO is documented so the generated OpenAPI spec is accurate and usable.

> **Version note.** This skill is checked against `@nestjs/swagger` **12.1.3** (and the `@nestjs/common` v12 platform). API in this skill reflects that release. If you are on an older major (e.g. v7, v10, v11), the setup factory and the response helpers behave slightly differently — pin the skill to the matching `metadata.frameworkVersion`.

## Setup (`main.ts`)

Use the **factory pattern** so the document is generated lazily (this also avoids the "version prefix missing" pitfall when `app.enableVersioning()` is used):

```typescript
import { NestFactory } from '@nestjs/core';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import { AppModule } from './app.module.js';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const config = new DocumentBuilder()
    .setTitle('My API')
    .setDescription('REST API for the pipeline builder')
    .setVersion('1.0')
    .addBearerAuth() // match the auth guard you actually use
    .build();

  const documentFactory = () => SwaggerModule.createDocument(app, config);

  SwaggerModule.setup('docs', app, documentFactory, {
    jsonDocumentUrl: 'docs/json', // default is `<path>-json` (`docs-json`)
  });

  await app.listen(process.env.PORT ?? 3000);
}
await bootstrap();
```

- Mount point is passed to `setup()`. The raw JSON/OpenAPI spec is under `{path}-json` by default (`http://localhost:3000/docs-json`).
- `SwaggerModule.setup()` accepts a `SwaggerCustomOptions` object: `ui` / `raw` toggles, `jsonDocumentUrl`, `yamlDocumentUrl`, `explorer` (definition selector in the UI), `customSiteTitle`, `customCss`, `patchDocumentOnRequest` for an async hook to mutate the document before serving, and `swaggerOptions`.
- If you don't use a factory, call `app.enableVersioning()` **before** `createDocument()`, otherwise generated `paths` lose the version prefix.

### Setup options examples

```typescript
SwaggerModule.setup('api', app, documentFactory, {
  ui: true,              // serve the Swagger UI
  raw: ['json', 'yaml'], // serve both JSON and YAML definitions
  explorer: true,        // show the definitions selector in the UI
  customSiteTitle: 'My API Docs',
});
```

## CLI plugin (reduces boilerplate)

Enable the official Swagger CLI plugin in `nest-cli.json` to auto-infer `@ApiProperty` from DTO types and `class-validator` decorators:

```json
{
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "plugins": [
      {
        "name": "@nestjs/swagger",
        "options": {
          "classValidatorShim": true,
          "introspectComments": true,
          "dtoFileNameSuffix": [".dto.ts", ".entity.ts"]
        }
      }
    ]
  }
}
```

- The plugin also adds response decorators to endpoints, derives `required` from `?`, `isArray`/enum types, and (with `introspectComments`) descriptions and example values from JSDoc comments.
- Delete `/dist` and rebuild after changing plugin options.
- `classValidatorShim: true` copies `class-validator` rules (e.g. `@IsEmail()`) into the schema — but you still keep the validators for runtime validation.
- When you rely on the plugin you can write DTOs without `@ApiProperty` at all; override any edge case explicitly with `@ApiProperty({ ... })`.

## Controllers

```typescript
import {
  ApiTags, ApiBearerAuth, ApiOperation,
  ApiCreatedResponse, ApiOkResponse, ApiBadRequestResponse,
  ApiNotFoundResponse, ApiParam, ApiQuery,
} from '@nestjs/swagger';

@ApiTags('users')
@ApiBearerAuth() // matches the guard on the controller
@Controller('users')
export class UsersController {
  @Get()
  @ApiOperation({ summary: 'List users' })
  @ApiOkResponse({ type: UserResponseDto, isArray: true })
  findAll(@ApiQuery({ name: 'role', enum: UserRole, required: false }) role?: UserRole) { /* ... */ }

  @Get(':id')
  @ApiOperation({ summary: 'Get a user by id' })
  @ApiParam({ name: 'id', type: 'string', description: 'UUID of the user' })
  @ApiOkResponse({ type: UserResponseDto })
  @ApiNotFoundResponse({ description: 'User not found' })
  findOne(@Param('id') id: string) { /* ... */ }

  @Post()
  @ApiOperation({ summary: 'Create a user' })
  @ApiCreatedResponse({ type: UserResponseDto })
  @ApiBadRequestResponse({ description: 'Validation failed' })
  create(@Body() dto: CreateUserDto) { /* ... */ }
}
```

- `@ApiTags(...groups)` endpoints; one tag per resource. With `@nestjs/swagger` v12 + OpenAPI 3.2 hierarchy tags, define `parent`/`kind` via `DocumentBuilder.addTag(...)` and `setOpenAPIVersion('3.2.0')` (the `@ApiTags` decorator ignores hierarchy fields).
- `@ApiOperation({ summary, ... })` gives a short, human-readable summary.
- Use the **typed response decorators** (`@ApiOkResponse`, `@ApiCreatedResponse`, `@ApiNotFoundResponse`, `@ApiNoContentResponse`, `@ApiConflictResponse`, …) with a `type` so schemas are generated.
- Document inputs: `@ApiParam`, `@ApiQuery`, `@ApiHeader`, `@ApiBody({ type: [...] })` for arrays whose element type can't be inferred (metadata reflection drops generic/interface info).
- `@ApiExcludeEndpoint()` hides an endpoint from the public document.

## DTOs

```typescript
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'ann@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty()
  @MinLength(8)
  password: string;

  @ApiPropertyOptional({ enum: UserRole, default: UserRole.User })
  @IsOptional() @IsEnum(UserRole)
  role?: UserRole;

  @ApiPropertyOptional({ example: ['read', 'write'], isArray: true })
  @IsOptional()
  scopes?: string[];
}
```

- `@ApiProperty` / `@ApiPropertyOptional` on every field — or rely on the CLI plugin.
- Prefer **mapped types** from `@nestjs/swagger` so they carry both validation **and** Swagger metadata:
  - `PartialType(CreateUserDto)` — all fields optional (`UpdateUserDto`)
  - `PickType(CreateUserDto, ['email'] as const)`, `OmitType(...`, `IntersectionType(A, B)`
- **Document response DTOs too** — never point Swagger at raw persistence models.

## Enums

```typescript
export enum UserRole {
  Admin = 'Admin',
  Moderator = 'Moderator',
  User = 'User',
}

export class UserDto {
  @ApiProperty({ enum: UserRole, example: UserRole.User })
  role: UserRole;

  @ApiProperty({ enum: UserRole, isArray: true })
  roles: UserRole[];
}
```

- Pass the TS enum directly to `enum`; pass `isArray: true` for an array of enum values.
- For an inline union without a TS enum, pass an array literal: `@ApiProperty({ enum: ['Admin', 'Moderator', 'User'] })`.
- With `@ApiQuery({ enum: Enum })` the UI renders the enum as a dropdown.
