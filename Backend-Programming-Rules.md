# FinTrack Backend - Style Guide

Programming standards for the backend using NestJS, TypeORM, and feature-based modular architecture.

## Essential Rules

These rules are mandatory and apply across the entire backend codebase:

- **Typed methods**: all parameters and return types must be explicitly declared. No implicit `any`.
- **Thin controllers**: controllers only orchestrate request/response flow; business logic belongs in services.
- **Services own business logic**: business rules, validations, and repository coordination must live in services.
- **Feature modules**: organize by domain (`books`, `auth`, `users`) including `module`, `controller`, `service`, `dto`, and `entities`.
- **Validation first**: all API inputs must use DTOs with `class-validator`.
- **Global API prefix**: keep `api` as the global prefix.
- **CORS configuration**: declare allowed origins explicitly through environment variables.
- **Pre-commit quality**: run `npm run format` and `npm run lint` before committing.
- **Errors with exceptions**: use Nest exceptions (`NotFoundException`, `BadRequestException`, etc.), not manual error responses.
- **No orphan modules**: every domain module must be registered in `AppModule`.

## Architecture and Project Structure

### Feature-Based Structure

Group code by domain inside `src/` using plural folder names:

- `src/books/`
- `src/users/`
- `src/auth/`
- `src/manufacturers/`

Each feature must include:

- `*.module.ts`
- `*.controller.ts`
- `*.service.ts`
- `dto/`
- `entities/`

### Layer Responsibilities

- **Controller**: routes, Nest decorators, request parameter extraction, delegation to services.
- **Service**: business rules, validations, repository coordination, and relationship logic.
- **Repository (TypeORM)**: persistence and queries.
- **DTO**: validated request/response contracts.
- **Entity**: database mapping and relationships.

## Case, Naming, and Files

- **Folders**: plural and domain-based (`books`, `reviews`, `auth`).
- **DTO files**: kebab-case with Nest suffix (`create-book.dto.ts`, `update-book.dto.ts`).
- **Classes/interfaces/types**: PascalCase.
- **Variables/functions/methods**: camelCase.
- **Controller/service/module/entity file names**: kebab-case + standard suffix (`books.controller.ts`, `books.service.ts`).
- **Route naming**: use plural REST resources (`/books`, `/reviews`, `/users`).

## Imports

Mandatory block order:

1. **External imports**
2. **Internal imports**

Rules:

- Keep one blank line between import blocks.
- Keep alphabetical order within each block.
- Use `import type` when importing only types.
- Avoid unused imports.

Example:

```ts
// External imports
import { Body, Controller, Get, Param, Post } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import type { Repository } from 'typeorm';

// Internal imports
import { CreateBookDto } from './dto/create-book.dto';
import { Book } from './entities/book.entity';
import { BooksService } from './books.service';
```

## Bootstrap and Global Configuration

In `src/main.ts`:

- Keep `app.setGlobalPrefix('api')`.
- Configure CORS with explicit origins.
- Configure global `ValidationPipe` with:
  - `whitelist: true`
  - `forbidNonWhitelisted: true`
  - `transform: true`

Recommended example:

```ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

## Controllers

- Use Nest decorators consistently: `@Controller`, `@Get`, `@Post`, `@Patch`, `@Delete`, `@Param`, `@Body`.
- Declare explicit return types (`Promise<Book[]>`, `Promise<Review>`).
- Do not place business logic or direct repository access in controllers.
- Delegate all domain operations to the corresponding service.
- Apply guards at controller or route level for protected endpoints.
- Keep routes RESTful and descriptive:
  - Correct: `/books`, `/books/:id`, `/reviews/book/:bookId`
  - Avoid: `/getBooks`, `/createReviewNow`

## Services

- Use constructor injection for dependencies.
- Use `@InjectRepository` for TypeORM repositories.
- Centralize business validations in services.
- Validate entity existence before update or delete operations.
- Extract repeated logic into private helper methods.
- Keep typed signatures in all methods.
- For async methods, use `Promise<T>` return types.

Error rule mapping:

- `NotFoundException`: entity does not exist.
- `ConflictException`: uniqueness or state conflict.
- `BadRequestException`: invalid data or business rule violation.
- `UnauthorizedException` / `ForbiddenException`: unauthorized access.

## DTOs and Validation

- Every endpoint input must be represented by class-based DTOs.
- Validate fields with `class-validator` (`@IsString`, `@IsInt`, `@IsUUID`, `@IsOptional`, etc.).
- Convert runtime types with `class-transformer` and `@Type`.
- Build update DTOs with `PartialType(CreateXDto)`.
- Do not use entities as input DTOs.
- Keep DTOs in each feature’s `dto/` folder.

Example:

```ts
export class CreateReviewDto {
  @IsInt()
  @Type(() => Number)
  bookId: number;

  @Min(1)
  @Max(5)
  @Type(() => Number)
  rating: number;

  @IsString()
  @Length(1, 500)
  comment: string;
}
```

## Entities and Persistence (TypeORM)

- Define entities using TypeORM decorators.
- Declare explicit column constraints (`length`, `nullable`, `unique`, `type`).
- Include timestamps (`@CreateDateColumn`, `@UpdateDateColumn`) when applicable.
- Define relationships explicitly (`ManyToOne`, `OneToMany`, `JoinColumn`) with strict typing.
- Prefer UUID IDs in new domains with `@PrimaryGeneratedColumn('uuid')`.
- In existing number-based domains, keep consistency until a formal migration is planned.
- Avoid `synchronize: true` in production; use migrations.

## Authentication and Authorization

- Keep authentication/authorization encapsulated in the `auth` module.
- Use JWT through `JwtModule` and `JwtService`.
- Extract Bearer token from `Authorization` header in guard helpers.
- Attach validated JWT payload to `request.user` in guards.
- Protect sensitive routes with `AuthGuard`.
- Do not duplicate auth logic inside domain controllers.

## Error Handling

- Prefer framework exceptions over manual error responses.
- Use clear, domain-specific error messages.
- Fail fast on invalid related entity references.
- Do not hide business errors behind generic messages.

## Types and Interfaces

- Place reusable aliases and unions in `src/types`.
- Place shared interfaces in `src/interfaces`.
- Avoid duplicating contracts already represented in DTOs or domain types.
- Keep naming consistent with API responses (camelCase).

## Environment Variables

- All environment variables must be defined in `.env`.
- Keep `.env.example` updated as minimum documentation.
- Recommended variables:
  - `PORT`
  - `CORS_ORIGIN`
  - `SQLITE_PATH` (or DB provider-specific variables)
- Never hardcode secrets or credentials.

## Formatting and Quality Gates

Before opening a PR or making a commit:

```bash
npm run format
npm run lint
npm run test
```

Minimum checklist:

- [ ] DTOs include validation
- [ ] Controllers are business-logic free
- [ ] Services throw proper domain exceptions
- [ ] Explicit typing for parameters and returns
- [ ] Imports are ordered
- [ ] Module is registered in `AppModule`
- [ ] Environment variables are documented

## Quick Anti-Patterns

Avoid the following:

- Business logic inside controllers.
- Using entities as direct input contracts.
- Methods without explicit types.
- Catching errors and returning manual `{ message: 'error' }`.
- Verb-based routes (`/getUsers`, `/deleteBook/:id`).
- Coupling auth logic into non-`auth` features.

## Reference Example (Controller + Service)

Expected pattern:

```ts
// controller
@Post()
create(@Body() dto: CreateBookDto): Promise<Book> {
  return this.booksService.create(dto);
}

// service
async create(dto: CreateBookDto): Promise<Book> {
  const entity = this.booksRepository.create(dto);
  return this.booksRepository.save(entity);
}
```

---

This document defines the official backend standard. If an implementation decision conflicts with this guide, this guide takes precedence and should only be changed by team consensus.
