# Breaking changes: 5 -> main

Compared: `5` (c6286af) -> `main` (726a13e), generated 2026-12-07.

## Summary

`main` targets Silverstripe 6 only (framework, reports, assets, asset-admin) and changes the base class of the main extensions. Several public APIs in `SEODataExtension` and `SEOReport` changed as well.

## Breaking changes

### PHP

- `SEODataExtension` now extends `SilverStripe\Core\Extension` instead of `DataExtension`. Code or config relying on `DataExtension` behaviour (for example `$this->owner`) must use `getOwner()`. Subclasses that use `$this->owner` need updating.
- `SiteConfigExtension` now extends `SilverStripe\Core\Extension` instead of `DataExtension`. Update subclasses the same way.
- `SEODataExtension::override_seo_from()` now takes `SilverStripe\Model\ModelData` instead of `ViewableData`. Callers must pass a `ModelData` instance.
- `SEODataExtension::getStructuredDataTypeObject($shemaType)` now has an optional parameter. It defaults to `'Thing'` when empty. Previously an empty value threw an exception.
- `SEODataExtension::getStructuredDataProperties()` (private) now uses the schema context. Behaviour of `structureddata_help` is new, and `SEORequestProcessor` now outputs structured-data help tips when `?structureddata_help=1` is passed.
- `SEODataExtension::StructuredData()` and `getStructuredDataContext()`: the schema type now falls back to `'Article'` via the new `getSchemeType()` when no `schema_type` config is set. Previously no structured data was output for classes without `schema_type`. Every owner class now emits an Article JSON-LD block unless `schema_type` is configured otherwise.
- The `use` statements for `JsonLd\...` were removed from `SEODataExtension`. Nothing in this repo needs them now.
- `SEOReport::sourceRecords($params = null, $sort = null, $limit = null)` is now `sourceRecords($params = null)`. Subclasses overriding it with the old signature must be updated.
- `SEOReport` moved from `src/reporting/` to `src/Reporting/`. The namespace is unchanged. On case-sensitive file systems, the old path no longer exists.
- Validation messages in `SEODataExtension` now use different error codes: `MetaTitleDuplicated` and `MetaDescriptionGoodLength` instead of `null`. Code that inspects message codes may behave differently.

### Database

- New field `LLMsDescription` (Text) on SiteConfig. This is additive, and `dev/build` is required.

### Configuration

- New `GenerateLLMsTxtTask` (`generate-llms` command) with an `excluded_classes` config. It is new functionality and only matters if you want to use it. It requires `guzzlehttp/guzzle`, which is not declared in `composer.json` (unconfirmed).

### Composer

- `silverstripe/framework`: `4.* | 5.*` -> `^6`.
- `silverstripe/reports`: `4.* | 5.*` -> `^6`.
- `silverstripe/assets`: `1.* | 2.*` -> `^3`.
- `silverstripe/asset-admin`: `1.* | 2.*` -> `^3`.
- The module no longer installs on Silverstripe 4 or 5. Upgrade the site to Silverstripe 6 first.
