# Development Standards

## Table of Contents
1. [Naming and Typing Conventions](#1-naming-and-typing-conventions)  
2. [Routes](#2-routes)  
3. [Controllers](#3-controllers)  
4. [Models](#4-models)  
5. [Views (Blade)](#5-views-blade)  
6. [Database and Migrations](#6-database-and-migrations)  
7. [Translations](#7-translations)  
8. [Services, and Interfaces](#8-services-and-interfaces)  
9. [General Programming Rules](#9-general-programming-rules)  
10. [Security and Error Handling](#10-security-and-error-handling)  
11. [Code Quality and Structure](#11-code-quality-and-structure)  

---

## 1. Naming and Typing Conventions

### Functions and Variables
All functions and variables must use camelCase.

### Models and Controllers
- Models: singular, PascalCase  
- Controllers: PascalCase  

### Strict Typing
All methods must define parameter and return types.

### Single Language
All code must be written in English only.

---

## 2. Routes

- All routes must be defined in `web.php`.
- Every route must be linked to a controller (no closures).
- Routes must not contain business logic.
- Routes must use the correct HTTP verb.
- All routes must have a name: `home.index`.

### Consistency Rule
The resource name must match across:
- Route URI  
- Route name  
- Controller  
- Views folder  

---

## 3. Controllers

- Controllers must only coordinate request flow.
- Business logic is not allowed.
- SQL queries are not allowed.
- Must return valid Laravel responses (View, Redirect, JSON).
- Must not use `echo`, `dd()`, `print`, etc.
- Data must be sent using `$viewData`.

---

## 4. Models

- Each model represents a table.
- Must define relationships clearly.
- Must use `$fillable`.
- Primary key must not have a setter.

### Attribute Documentation
Each model must include a comment block describing attributes.

---

## 5. Views (Blade)

- Must use Blade (`.blade.php`) only.
- Must extend the main layout.
- Must not include business logic.
- Must not use raw PHP.
- Must use Blade comments: `{{-- --}}`.

### Structure
- Each module has its own folder.
- Main view: `index.blade.php`
- Others: `create`, `edit`, `show`

### UI Rule
- Keep HTML simple and functional.
- Avoid styling, animations, or complex frontend during development.

---

## 6. Database and Migrations

- Tables must be plural and snake_case.
- Must include timestamps.
- Must be created via CLI.

### Integrity
- Foreign keys must be used.
- Cascading rules must be defined when needed.

---

## 7. Translations

- All texts must be stored in `resources/lang/`.
- No hardcoded text allowed.

### Structure
- `en/` for English  
- `es/` for Spanish  

### Rules
- Keys must be camelCase.

---

## 8. Services, and Interfaces

### Services
- Complex logic must be placed in services.
- Services must be reusable.

### Interfaces
- Must define contracts only.
- No implementation allowed.

### Providers
- Must define dependency injection bindings.

---

## 9. General Programming Rules

- Follow Single Responsibility Principle.
- Apply Dependency Inversion when possible.
- Avoid code duplication.
- Keep methods small and focused.
- Use constants instead of hardcoded values.
- Imports must be declared at the top.
- Format code using Laravel Pint.

---

## 10. Security and Error Handling

### Security
- Inputs must always be validated.

### Error Handling
- Use proper exception handling.
- Errors must not expose internal details.
- Messages must be user-friendly.

---

## 11. Code Quality and Structure

### Readability
- Code must be easy to read and understand.
- Avoid deep nesting.

### File Organization
- One class per file.
- Files must be placed in the correct directory.

### Configuration
- Use `.env` for environment values.
- Use `config()` to access them.

### Dependencies
- Only necessary libraries allowed.
- Remove unused dependencies.