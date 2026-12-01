---
outline: deep
lastUpdated: true
editLink: true
title: Usage
titleTemplate: How to basic
description: Create your first CRUD's with Generator
head:
  - - meta
    - name: description
      content: Create your first CRUD's with Generator
  - - meta
    - name: keywords
      content: Usage Generator
next: true
---

::: info
Dokumentasi Bahasa Indonesia akan segera tersedia, kamu dapat membantu kami menyusun dokumentasi [disini](https://github.com/Zzzul/generator-docs-next/tree/main/docs/id).
:::

# Usage

### Create Your First CRUD

Go to ```/generators/create``` if yo're using [Full Version](features.md#full-version) 

And ```/simple-generators/create``` for [Simple Version](features.md)

Below is table about supported input type & validation when you are using some column type.

|Column Type|Input Type|Validation|
|-----------|----------|----------|
|`string`|`text` `textarea` `email` `telephone` `password` `url` `search` `file` `hidden`| `required` `string` `min` `max`|
|`boolean`|`radio` `select` `datalist`|`required` `boolean`|
|`char`|`text` `color` `week` `email` `telephone` `password` `url` `search` `file` `hidden`|`required` `string` `min` `max`|
|`date`|`date` `month`|`required` `date`|
|`time`|`time`|`required` `date`|
|`year` `foreignId`|`select` `datalist`|`required` `numeric`|
|`dateTime`|`datetime-local`|`required` `date`|
|`float` `decimal` `double`|`number` `range` `hidden`|`required` `numeric`|
|`enum`|`select` `radio` `datalist`|`required` `in`|
|`integer` `tinyInteger` `mediumInteger` `bigInteger`|`number` `range` `hidden`|`required` `numeric`|
|`text` `tinyText` `mediumText` `longText`|`text` `textarea` `email` `telephone` `password` `url` `search` `file` `hidden`|`required` `string` `min` `max`|

:::info
`required` validation will change to `nullable` if you uncheck required switch in the form, if any input type `password` will automatically added `confirmed` validation, `min:1|max:100` for supported length column and `email|unique` for `email` input type.
:::

:::info
<img src="/404.png" alt="404 Laravel" style="display: block; margin-left: auto; margin-right: auto; width: 50%;"/>

After creating the new module, the `404` error may show, if this occurs, simply refresh the browser.
:::


## Create a Relation

![Create Relation](https://user-images.githubusercontent.com/62506582/230761648-1ef36018-2486-424b-831f-ae5f74a66705.png)

Currently, only [One To Many (Inverse) / Belongs To](https://laravel.com/docs/10.x/eloquent-relationships#one-to-many-inverse) relationships are supported. There are specific rules you must follow to create a relation:

- Field name: 
    - Must be the table name but in singular + `_id`, eg: if we have a `users` table then it must be a `user_id`.
- Column Type:
    - Change to `foreignId`.
    - For constrain or related model name, you can fill with Model name (automatically change to plural).
    - Action on update & delete:
        - On update: `nothing`, `cascade`, `restrict`.
        - On delete: `nothing`, `cascade`, `restrict`, `null`.


:::warning
Ensure that the related table and model already exist. If they don't, attempting to display or use them in a `<select>` or `<datalist>` will result in an error. 
By default, the `id` field is chosen to appear in the dropdown or autocomplete list, while the selected field typically corresponds to the second column in the relevant table.
:::

## Create an Upload File

![Upload File](https://user-images.githubusercontent.com/62506582/231070943-cc1f13fd-0ee5-47f1-baaf-fb1e66e93ab5.png)

Set the column type to `string`, the input type to `file`, and select the file type (currently only supporting images). Fill in the max size, and the default value is optional (must be a valid link). 

We use [Intervention Image](https://image.intervention.io/v3/getting-started/frameworks#laravel) for manipulating uploaded images. All settings for images are available in `config/generator.php`.

Install `intervention/image` if you want to use manipulation image.

```sh
composer require intervention/image-laravel
```

Default image configuration:
```php
"image" => [ // [!code focus]
    /**
    * Path for store the image.
    *
    * Available options:
    * 1. public
    * 2. storage
    * 3. s3
    */
    "disk" => "storage",  // [!code focus]

    /**
    * Will used if image is nullable and default value is null.
    */
    "default" => "https://placehold.co/350?text=No+Image+available",  // [!code focus]

    /**
    * Crop the uploaded image using intervention image.
    */
    "crop" => true,  // [!code focus]

    /**
    * When set to true the uploaded image aspect ratio will still original.
    */
    "aspect_ratio" => true, // [!code focus]

    /**
    * Crop image size.
    */
    "width" => 500, // [!code focus]
    "height" => 500, // [!code focus]
],
```

:::info
If you are using `storage` for store the image, make sure you run.

```sh
php artisan storage:link
```

Or if you are using `s3` to store the image, make sure you read the [documentation](https://laravel.com/docs/12.x/filesystem#s3-driver-configuration).
:::


## Create a Sidebar Menu

![Create sidebar menu](https://user-images.githubusercontent.com/62506582/230722893-f11aae2c-4407-4eaf-803e-3b8491269e40.png)

:::info
This feature only available in [full version](installation#full-version).
:::

You can easily create a dynamic sidebar menu with just a few inputs. All sidebar menu configurations are placed in `config/generator.php`.

What if you don't need a dynamic sidebar menu and prefer to create your menu in `.blade`? No problem, we provide support for that too. [Click here to learn how to do it](features.md#configure-the-menu-on-the-sidebar).


## Role & Permissions

When using the [full version](installation#full-version), creating a new module will automatically generate specific permissions and assign them to the `admin` role. All permissions are managed in `config/permission.php`.

Here an example:
```php
[
    'group' => 'products',  // [!code focus]
    'access' => [  // [!code focus]
        'product view',  // [!code focus]
        'product create',  // [!code focus]
        'product edit',  // [!code focus]
        'product delete'  // [!code focus]
    ] // [!code focus]
],
```

## Create an API CRUD
1. Execute the following command (skip this step if you are already installed)

```sh
php artisan install:api
```

2. Check if the `routes/api.php` file is exists
3. Make sure there is `api: __DIR__ . '/../routes/api.php'` in `bootstrap/app.php`

```php
->withRouting(
    api: __DIR__ . '/../routes/api.php', // [!code focus]
    web: __DIR__ . '/../routes/web.php',
    commands: __DIR__ . '/../routes/console.php',
    health: '/up',
)
```

4. If you want an authentication module, such as login and register, please execute the following command

```sh
php artisan generator:publish-api
```

For the [full version](installation#full-version), navigate to `/generators-api/create`. 

For the [simple version](installation#simple-version), go to `/simple-generators/create`. 

Then, follow the same steps you used to create CRUD operations above.

:::info
If you are using the API Generator in the [full version](installation#full-version), sidebar menu creation is not available.
:::


## Create an Export Excel File

Make sure you have installed [Laravel Excel](https://laravel-excel.com/) to enable the export feature.

```sh
composer require maatwebsite/excel
```

<img src="/generate-export.png" alt="Generate Export" style="display: block; margin-left: auto; margin-right: auto; width: 30%;"/>


Refresh your page, and then you can check the `Generate Export` checkbox in the form.




## Membuat module dari command line

`make:crud` menghasilkan module yang sama tanpa membuka browser. Sama seperti generator web, perintah ini hanya jalan di environment `local`.

```sh
php artisan make:crud {model} {--fields=}
```

| Opsi | Keterangan |
|------|------------|
| `--fields=` | Daftar field dipisah koma, lihat sintaks di bawah. Wajib. |
| `--variant=` | `default` (default), `api`, atau `single-form`. |
| `--soft-deletes` | Menambahkan `SoftDeletes` pada model dan migrasi. |
| `--tests` | Membuat file test Pest atau PHPUnit untuk module tersebut. |
| `--seeders` | Membuat seeder berisi satu baris contoh dan mendaftarkannya ke `DatabaseSeeder`. |
| `--export` | Membuat aksi export Excel, route-nya, dan kelas export. Butuh [Laravel Excel](https://laravel-excel.com/). |

### Sintaks field

Setiap field berbentuk `name:type` dan boleh membawa flag:

```
name:column_type:options:required|unique
```

| Bagian | Arti |
|--------|------|
| `name` | Nama kolom. `id` dan nama ganda ditolak. |
| `column_type` | Tipe kolom yang didukung, mis. `string`, `text`, `integer`, `enum`, `foreignId`, `file`. |
| `options` | Opsi `enum` dipisah `|`, model terkait untuk `foreignId`, atau tipe file untuk `file`. |
| `required` | Menambahkan validasi `required` dan input tetap wajib di form. |
| `unique` | Menambahkan aturan unique. |

Field `file` menerima `image` atau `mimes` pada segmen ketiga, diikuti ukuran maksimum dalam KB:

```sh
# upload gambar, maksimal 1024 KB
php artisan make:crud Product --fields=title:string:required,photo:file:image:1024

# upload dokumen, daftar mime dipisah |, maksimal 2048 KB
php artisan make:crud Document --fields=title:string,file:file:mimes:pdf|docx:2048
```

### Contoh

```sh
php artisan make:crud Product --fields=title:string:required,price:integer:required

php artisan make:crud Post --fields=title:string:required,status:enum:draft|published,category_id:foreignId:Category

php artisan make:crud Admin/Article --fields=title:string:required --tests --seeders
```

`foreignId` tanpa model terkait menghentikan perintah:

```
Failed: The field "category_id" is a foreignId, so it needs a related model, e.g. category_id:foreignId:Category.
```

Tidak ada file yang tertinggal saat perintah gagal: generator mengembalikan file yang sudah dibuat dan menghapus catatan migrasinya.
