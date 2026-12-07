# Breaking changes: 5 -> main

Compared: `5` (c6286af) -> `main` (b4902e6), generated 2026-12-07.

## Summary

`main` targets Silverstripe 6 only (framework, reports, assets and asset-admin raised to new majors). The extensions now extend `SilverStripe\Core\Extension`, and some signatures changed.

## Breaking changes

### PHP

- `SEODataExtension` and `SiteConfigExtension` now extend `SilverStripe\Core\Extension` instead of `DataExtension`. Subclasses or code that relies on `DataExtension` behaviour or `$this->owner` must use `$this->getOwner()`. Check any `instanceof DataExtension` checks.
- `SEODataExtension::override_seo_from()` now takes `SilverStripe\Model\ModelData` instead of `ViewableData`. Pass a `ModelData` instance (a Silverstripe 6 adaptation).
- `SEODataExtension::getStructuredDataTypeObject($shemaType)` now has an optional parameter. A missing or empty type falls back to `Thing`.
- `SEODataExtension::getStructuredDataContext()` and `StructuredData()` behaviour changed: `schema_type` now defaults to `Article` via the new `getSchemeType()`. Pages with no `schema_type` configured will now output Article structured data, where they previously output none.
- `SEODataExtension::processInputs` via `SEORequestProcessor`: when the request has `structureddata_help=1`, a help block is now injected before `</body>`. This is new behaviour on requests that carry that parameter.
- `SEOReport::sourceRecords($params = null, $sort = null, $limit = null)` is now `sourceRecords($params = null)`. Subclasses overriding it with the old signature will fail. The class file moved from `src/reporting/` to `src/Reporting/`. The namespace is unchanged, but case-sensitive filesystems and classmaps need regenerating.
- `SEODataExtension::validateKeyword()`, `validateMetaTitle()` and `validateMetaDescription()` now pass non-null codes to `addFieldError`. The `MetaDescription` duplicate message reuses the `MetaDescriptionGoodLength` translation key, which makes translations differ (unconfirmed).
- The `JsonLd\...` imports were removed from `SEODataExtension`. Code relying on those transitive imports is unaffected unless it was using them from this class.

### Database

- New field `SiteConfig.LLMsDescription` (Text) is added by `SiteConfigExtension`. Run `dev/build`. This is additive, not breaking.

### Composer

- `silverstripe/framework`: `4.* | 5.*` -> `^6`.
- `silverstripe/reports`: `4.* | 5.*` -> `^6`.
- `silverstripe/assets`: `1.* | 2.*` -> `^3`.
- `silverstripe/asset-admin`: `1.* | 2.*` -> `^3`.
- Silverstripe 4 and 5 sites can no longer install this branch. Upgrade the project to Silverstripe 6 first.
- The new `GenerateLLMsTxtTask` uses `GuzzleHttp\Client`. It is not declared in `composer.json` (unconfirmed), so it must be available through the framework's dependencies.
