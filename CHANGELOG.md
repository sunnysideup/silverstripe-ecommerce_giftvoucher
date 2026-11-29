# Changelog

## [Unreleased] — from a93b2b0 to 345523c (2026-11-29)

### Added
- Gift voucher amounts now have a hard upper limit (default 10,000), configurable via `absolute_maximum_amount`. It applies even if the product page has no maximum, or a higher one.

### Changed
- Amount entry is stricter: the amount is rounded to two decimals, and zero, negative or missing amounts are rejected with the "enter a higher amount" message.
- The gift voucher product page is no longer cached, so amounts and descriptions held in the session are never served from a stale cached page.

### Fixed
- The voucher description passed in the URL is now sanitised to letters, numbers and spaces only. Previously it was only SQL-escaped, which was the wrong tool for the job.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev`, aligning the module with Silverstripe 5.

### ⚠️ Review carefully
- Payments/user input: amount validation changed. Amounts above 10,000 (or the configured limit) or at/below zero are now rejected. Check this suits your use case.
- Descriptions now lose punctuation and non-ASCII characters (e.g. accented letters).
- The ecommerce dependency is pinned to the `5.x-dev` branch, so installs will follow a development branch and no longer work with earlier ecommerce versions.
- The product page is now never cached, which may affect performance.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
