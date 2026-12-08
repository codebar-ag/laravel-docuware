# Changelog

All notable changes to `laravel-docuware` will be documented in this file.

## Unreleased

- PHP 8.6 and later are supported (`require.php` `^8.5`).

## v14.6.0 - 2026-12-08

### Breaking
- PHP 8.5 and Laravel 13 are required; older versions are no longer supported. PHP 8.4 support is
  dropped (`"php": "8.5.*"`); applications on PHP 8.4 stay on v14.5.

### Dependencies
- `require.php` narrowed from `8.4.*|8.5.*` to `8.5.*`; `illuminate/contracts` and
  `illuminate/support` stay `^13.0`. No other constraint changed.
- CI tests PHP 8.5 only; the live DocuWare integration step runs in the PHP 8.5 prefer-stable cell.

## v14.x (up to v14.5.0)

The entries below were released during the v14 line, up to and including v14.5.0.

### Added
- `dwtoken` OAuth grant: `ConfigWithDocuWareToken` + `RequestTokenWithDocuWareToken` exchange a
  DocuWare login token for an access token (Postman "3.b Request Token w/ a DocuWare Token").
- `TargetFileType` enum (`AUTO`, `PDF`, `ORIGINAL`) and `DownloadDocument` now accepts
  `targetFileType` and `keepAnnotations` constructor arguments (previously hard-coded).
- Typed annotation builder: `AnnotationBuilder` with `StampPlacement`, `StampField`, `TextEntry`,
  `RectEntry`, `LineEntry`, `PolyLineEntry`, `DeleteEntry`, `Location`, `Point`, `Font`, plus
  `AddDocumentAnnotations::fromBuilder()`. Covers add/update/delete annotation recipes without
  hand-built JSON.
- `BatchDocumentsUpdateFields::byId()`, `::bySearch()` and `::appendKeywords()` named constructors
  that set the correct `vnd.docuware.platform.*` content type per variant.
- Typed `DialogField` DTO and `Dialog::fieldObjects()` accessor.
- Typed HTTP exceptions: `BadRequest` (400), `Forbidden` (403), `NotFound` (404), `Conflict` (409).

### Fixed
- `IndexKeywordDTO` now serializes keyword field writes with the plural `Keywords` array DocuWare's
  `ItemChoiceType` actually accepts, instead of a singular `Keyword`/`Item` shape that made every
  keyword-field update fail (#222). **Breaking:** `IndexKeywordDTO::__construct()` /
  `IndexKeywordDTO::make()` now take a `list<string> $values` instead of `?string $value`;
  `IndexFields::keyword()` keeps its existing `string` call sites working and now also accepts an
  `array` of values.
- `IndexDecimalDTO` no longer coerces a `null` decimal value to `0.0` on the wire; `null` now stays
  `null`, matching every other `Index*DTO` (#224).
- `UpdateIndexValues` now honors the `forceUpdate` flag (it was silently dropped, so `ForceUpdate`
  was always `false`).
- `EnsureValidResponse` now throws a typed exception for **every** non-2xx response (previously
  400/403/409 and message-less bodies passed silently) and no longer throws a `JsonException` when
  the error body is not JSON (e.g. an HTML error page).
- The `DocuWare` facade no longer advertises 18 `@method` helpers that were never implemented and
  would throw when called.

### Changed (breaking)
- Removed the unused `ConnectionEnum` (vestige of the pre-OAuth cookie auth).
- `DocuWare::url()` / `DocuWareUrl` now accept a nullable `passphrase` and fall back to the
  `DOCUWARE_PASSPHRASE` config value.
- Output value DTOs are now immutable: their public properties are declared `readonly`. This
  covers the response/value objects (e.g. `Document`, `DocumentField`, `Section`, `Dialog`,
  `Organization`, `RequestToken`, `IdentityServiceConfiguration`, the paginators, …) and the
  `ConfigWith*` configuration DTOs. Property names, types and constructor signatures are
  unchanged — only post-construction mutation is now disallowed. The read-modify-write DTOs
  (`UserManagement` `User`/`Group`/`Role`) and the input builders (`AnnotationBuilder` and the
  `Annotations` / `DocumentIndex` payload DTOs) remain mutable. If you previously mutated a
  response DTO in place, construct a new instance instead.

### Internal (no public API change)
- Extracted the duplicated cache configuration from 42 requests into a single
  `Concerns\HasDocuWareCaching` trait, and the duplicated response prelude (event + validation)
  from 37 responses into a `Concerns\HandlesDocuWareResponse` trait.
- Extracted the search builder's date-range logic into a tested, internal
  `Support\DateFilterValidator`; `DocuWareSearchRequestBuilder` shrank from ~387 to ~170 lines
  with no change to its fluent API or the emitted query condition.

### Dependencies
- Refreshed `composer.lock` to the latest in-range releases and raised stale constraint floors:
  `guzzlehttp/guzzle ^7.11.1`, `nesbot/carbon ^3.11.4`, `saloonphp/laravel-plugin ^4.3.0`,
  `spatie/laravel-package-tools ^1.93.1`, `laravel/pint ^1.29.1`, `larastan/larastan ^3.10.0`,
  `nunomaduro/collision ^8.9.4`, `orchestra/testbench ^11.1.0`, `pestphp/pest ^4.7.2`,
  `phpstan/phpstan-deprecation-rules ^2.0.4`, `phpstan/phpstan-phpunit ^2.0.16`,
  `spatie/laravel-ray ^1.43.9`.
- Bumped the dev-only `phpdocumentor/reflection-docblock` to `^6.0`.

## [v12.1.0]

### Laravel 12 Compatibility
- Updated cache configuration to use `CACHE_STORE` instead of deprecated `CACHE_DRIVER` for Laravel 12 compatibility
- This ensures DocuWare cache uses the same store as the application, preventing MAC validation errors when using encrypted cache values
- Maintains backward compatibility with Laravel 9-11 by falling back to `CACHE_DRIVER` if `CACHE_STORE` is not available

## 2.0.0 pre-release
### General
- Dropped support below PHP 8.1
- Dropped Support below Laravel 9.0

### DocuWare
- Added dynamic timeout via the configuration file
```
 'timeout' => env('DOCUWARE_TIMEOUT', 30),
```

- Dropped date methods dateFrom & dateUntil (**BREAKING**!)
```
    ->dateFrom(Carbon::create(2021, 3, 1))
    ->dateUntil(Carbon::create(2021, 4, 1))
```

- Added a more flexible way to filter date fields

```
    ->filterDate('DWSTOREDATETIME','>=',Carbon::create(2021, 3, 1))
    ->filterDate('DWSTOREDATETIME','<',Carbon::create(2021, 4, 1))
```


## 1.3.0 - 2022-12-21

- Added support for Table Fields that have been implemented in Docuware >= 7.1
- Added search parameters into the configurations

```
'search' => [
            'operation' => 'And',
            'force_refresh' => true,
            'include_suggestions' => false,
            'additional_result_fields' => [],
        ],
    ],
```

- Added dynamic test configuration values

```
   'tests' => [
        'file_cabinet_id' => env('DOCUWARE_TESTS_FILE_CABINET_ID'),
        'dialog_id' => env('DOCUWARE_TESTS_DIALOG_ID'),
        'basket_id' => env('DOCUWARE_TESTS_BASKET_ID'),
        'document_id' => 1,
        'document_file_size_preview' => (int) env('DOCUWARE_TESTS_DOCUMENT_FILE_SIZE_PREVIEW'),
        'document_file_size' => (int) env('DOCUWARE_TESTS_DOCUMENT_FILE_SIZE'),
        'document_ids' => [1, 2],
        'documents_file_size' => (int) env('DOCUWARE_TESTS_DOCUMENTS_FILE_SIZE'),
        'field_name' => env('DOCUWARE_TESTS_FIELD_NAME'),
    ],
```

## 1.2.2 - 2022-09-27

- Added `DOCUWARE_COOKIES` property to the config.php. This allows the user to manually set the DocuWare Request cookie
  instead of regenerating it after every cache reset. There is currently a DocuWare limitation with available seats per
  license, which can cause issues if you renew the request cookie too many times. The current lifespan of a DocuWare
  cookie is one year.
- Added `DOCUWARE_CACHE_DRIVER` property to the config.php. This allows the user to manually set the default Cache
  Driver, which is used to store the DocuWare Request Cookie.

- Removed Solutions for Errors (Facade/Ignition).

## 1.1.0 - 2021-07-22

- Added `error` property to the `DocumentPaginator`. This is used for failed
  requests otherwise it is null. When the request fails for any reason an
  ErrorBag is added with more information. Example:

```php 
CodebarAg\DocuWare\DTO\DocumentPaginator {
  ...
  +error: CodebarAg\DocuWare\DTO\ErrorBag {
    +code: 422
    +message: "'00000000-0000-0000-0000-0000000000000' is not valid cabinet id"
  }
}
```

## 1.0.0 - 2021-07-14

⚠️ This release introduces breaking changes. Update with caution ⚠️

- Stable release.
- **[Breaking Change]**: Searching in multiple file cabinets have been changed.
  The search no longer supports `additionalFileCabinets()`. Please use
  `fileCabinets()` instead. Example:

```php
$paginator = DocuWare::search()
    ->fileCabinet('id-first')
    ->additionalFileCabinets(['id-second'])
    ->get();
```

Changed to:

```php
$paginator = DocuWare::search()
    ->fileCabinets(['id-first', 'id-second'])
    ->get();
```

## 0.7.0 - 2021-06-30

- Added valid until date for the encrypted URL.

## 0.6.0 - 2021-06-23

- Added feature to create encrypted URL.
- Added new environment variable for the passphrase `DOCUWARE_PASSPHRASE`.

## 0.5.0 - 2021-06-21

- Added feature to upload document with index values.

## 0.4.0 - 2021-05-17

- The default cookie lifetime changed to 1 year.
- Added nullable fields for the search.

## 0.3.1 - 2021-04-21

- It is no longer required to set the dialog to search documents.

## 0.3.0 - 2021-04-20

⚠️ This release introduces breaking changes. Update with caution ⚠️

- **[Breaking Change]** Changed DOCUWARE_USER environment to DOCUWARE_USERNAME
  for a clear labelling
- **[Breaking Change]** Changed DocumentPaginator property *items* to *documents*
  for a clear labelling

## 0.2.0 - 2021-04-19

- Authentication is completely handled by the package now. No need to login
  (`DocuWare::login`) or logout (`DocuWare::logout`).
- Added new environment variable **cookie_lifetime** to overwrite the lifetime
  of the authentication cookie.

## 0.1.0 - 2021-04-06

- DTO fake methods added

## 0.0.0 - 2021-04-06

- initial release
