# Changelog

All notable changes to `artisan-cloudflare` will be documented in this file.

## 2.10.0 - 2026-12-28

-   Add support for Guzzle 8
-   Fix a `TypeError` when the connection to the API fails

## 2.9.0 - 2026-06-03

-   Laravel 13.x Compatibility [#28](https://github.com/sebdesign/artisan-cloudflare/pull/28)
-   Drop support for PHP 7.x
-   Drop support for Laravel 5.x

## 2.8.0 - 2025-02-20

-   Laravel 12.x Compatibility [#27](https://github.com/sebdesign/artisan-cloudflare/pull/27)

## 2.7.0 - 2024-04-10

-   Fix Github Actions Tests and migrate config Phpunit by @oscar-ol in [#26](https://github.com/sebdesign/artisan-cloudflare/pull/26)
-   Laravel 11.x Compatibility [#24](https://github.com/sebdesign/artisan-cloudflare/pull/24)

## 2.6.0 - 2023-05-26

-   Add Block IP command by @oscar-ol in [#23](https://github.com/sebdesign/artisan-cloudflare/pull/23)

## 2.5.0 - 2023-05-25

-   Remove support for Guzzle 6.x
-   Remove support for PHP 7.1

## 2.4.7 - 2023-02-01

-   Add support for Laravel 10 [#22](https://github.com/sebdesign/artisan-cloudflare/pull/22)
-   Add support for PHP 8.2 [#22](https://github.com/sebdesign/artisan-cloudflare/pull/22)

## 2.4.6 - 2022-08-17

-   Add ReturnTypeWillChange attribute

## 2.4.5 - 2022-02-26

-   Add support for Laravel 9 [#20](https://github.com/sebdesign/artisan-cloudflare/pull/20)

## 2.4.4 - 2021-11-27

-   Add support for PHP 8.1

## 2.4.3 - 2020-12-09

-   Switch to GitHub Actions

## 2.4.2 - 2020-11-30

-   Add support for PHP 8

## 2.4.1 - 2020-09-30

-   Provide empty array if the configuration has no zones

## 2.4.0 - 2020-09-07

-   Add support for Laravel 8

## 2.3.0 - 2020-07-09

-   Add support for Guzzle 7

## 2.2.1 - 2020-07-09

-   Better instructions for config

## 2.2.0 - 2020-03-03

-   Add support for Laravel 7

## 2.1.0 - 2019-11-03

-   Add support for authentication with an API token

## 2.0.1 - 2019-09-05

-   Fix deference of the service provider for Laravel 6.0

## 2.0.0 - 2019-09-02

-   Add support for Laravel 6.0
-   Drop support for Laravel <5.5 and PHP <7.1

## 1.3.0 - 2019-02-15

-   Add support for Laravel 5.8

## 1.2.3 - 2018-09-04

-   Fix `register` method call in Laravel 5.7

## 1.2.2 - 2018-08-31

-   Add support for Laravel 5.7

## 1.2.1 - 2018-07-31

-   Check if the error code is set and not null

## 1.2.0 - 2018-02-17

-   Add support for Laravel 5.6
-   Purge files by host

## 1.1.3 - 2017-08-30

-   Update dev-dependencies for Laravel 5.5

## 1.1.2 - 2017-08-26

-   Support package auto-discovery for Laravel 5.5

## 1.1.1 - 2017-01-24

-   Added support for Laravel 5.4

## 1.1.0 - 2016-11-22

-   All the requests to the CloudFlare API are now asynchronous and sent concurrently.

## 1.0.0 - 2016-11-19

-   Initial release
