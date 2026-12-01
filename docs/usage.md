---
outline: deep
lastUpdated: true
editLink: true
title: Usage
titleTemplate: How to basic
description: Create your first CRUD with Generator
head:
  - - meta
    - name: description
      content: Create your first CRUD with Generator
  - - meta
    - name: keywords
      content: Usage Generator
next: true
---

# Usage

## From the web interface

Open `/generators/create` for the [Full Version](features.md#full-version) or `/simple-generators/create` for the [Simple Version](features.md), fill the form and press **Generate**.

:::info
After creating a new module the browser may show `404`. Refresh the page; the routes are registered during generation.
:::

## From the command line

`make:crud` generates the same module without opening the browser. It runs in the `local` environment only, like the web generators.

```sh
php artisan make:crud {model} {--fields=}
```

| Option | Description |
|--------|-------------|
| `--fields=` | Comma separated field list, see the syntax below. Required. |
| `--variant=` | `default` (default), `api`, or `single-form`. |
| `--soft-deletes` | Add `SoftDeletes` to the model and migration. |
| `--tests` | Generate a Pest or PHPUnit test file for the module. |
| `--seeders` | Generate a seeder with one sample row and register it in `DatabaseSeeder`. |
| `--export` | Generate an Excel export action, its route, and the export class. Requires [Laravel Excel](https://laravel-excel.com/). |

### Field syntax

Every field is `name:type` and can carry flags:

```
name:column_type:options:required|unique
```

| Part | Meaning |
|------|---------|
| `name` | Column name. `id` and duplicates are rejected. |
| `column_type` | Any supported column type, e.g. `string`, `text`, `integer`, `enum`, `foreignId`, `file`. |
| `options` | `enum` options separated by `|`, the related model for `foreignId`, or the file type for `file`. |
| `required` | Adds `required` validation and keeps the input required in the form. |
| `unique` | Adds a unique rule. |

`file` fields take `image` or `mimes` as the third segment, followed by the max size in KB:

```sh
# image upload, max 1024 KB
php artisan make:crud Product --fields=title:string:required,photo:file:image:1024

# document upload, mimes list separated by |, max 2048 KB
php artisan make:crud Document --fields=title:string,file:file:mimes:pdf|docx:2048
```

### Examples

```sh
# a plain module with a validated title and a price
php artisan make:crud Product --fields=title:string:required,price:integer:required

# an enum and a related model
php artisan make:crud Post --fields=title:string:required,status:enum:draft|published,category_id:foreignId:Category

# a module inside a sub folder, with tests and a seeder
php artisan make:crud Admin/Article --fields=title:string:required --tests --seeders
```

A `foreignId` without a related model stops the command:

```
Failed: The field "category_id" is a foreignId, so it needs a related model, e.g. category_id:foreignId:Category.
```

Nothing is written when the command fails: the generator rolls back the files it created and the migration record.

### What the command does not do

The sidebar menu and the permission group still need the web form, and so does the export checkbox detail beyond `--export`. The generator refuses to overwrite an existing file, exactly like the web generators.
