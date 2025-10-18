# PulamizShop Data Faker
[![Total Downloads](https://img.shields.io/packagist/dt/pulamizshop/laravel-datafaker.svg?style=flat-square)](https://packagist.org/packages/pulamizshop/laravel-datafaker)

## 1. Introduction:

This module allows you to generate fake data that can be populated into the database during development for testing purposes.

Features:

* Users can create customers.

* Users can create categories.

* Users can create products, including Simple, Virtual, Downloadable, and Configurable types.

## 2. Requirements:

* **PulamizShop**: v1.0.x

## 3. Installation:

```sh
composer require pulamizshop/laravel-datafaker
```

* Run the following commands to complete the setup

```sh
php artisan config:cache
php artisan queue:batches-table
php artisan migrate
```

* You can start using the module by running the command below:

```sh
php artisan pulamizshop:fake
```
-> Select suitable option to create records.
