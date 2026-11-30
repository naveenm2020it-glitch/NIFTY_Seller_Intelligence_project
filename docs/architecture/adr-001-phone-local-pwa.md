# ADR-001: Phone-local PWA architecture

**Status:** Accepted for the initial product direction  
**Decision date:** 30 November 2026  
**Scope:** First deployable, free-tier version of NIFTY Seller Intelligence

## Context

The project owner will use a mobile phone and does not have programming knowledge. The initial product must avoid paid services and must keep NSE source reports and derived market data on the user's own device. The user must be able to remove imported source reports after processing and clear all local historical data when desired.

The current repository contains a React/Vite frontend and a FastAPI/PostgreSQL backend. The existing Phase 3 pipeline persists normalized EOD market rows in PostgreSQL. That persistence model is not compatible with the newly accepted phone-only data-storage requirement.

## Decision

Build the initial user-facing product as an installable Progressive Web App (PWA), using the existing React/Vite frontend as the starting point.

The deployed first version is a static application. It will not require a running API server, hosted database, object-storage bucket, paid data vendor, or account login.

### Runtime data boundary

All imported reports, normalized market records, analysis outputs, backtest datasets, and user-selected model configurations remain in browser-managed storage on the user's phone.

- Use IndexedDB for structured data and imported report Blobs.
- Request persistent browser storage where supported; show the user storage status and warnings.
- Parse ZIP/CSV files locally in the browser, using a Web Worker and chunked processing to avoid blocking the interface.
- Do not upload raw NSE files, normalized contract rows, backtest datasets, or analysis records to GitHub, the static host, or any cloud service.
- Do not add analytics, telemetry, or runtime third-party data transmission.
- The service worker may cache only application assets, not user market data.
- The app must explain that browser storage can still be removed by device/browser cleanup or storage pressure; offer an export/backup of locally processed data before destructive actions.

### Local data lifecycle

Keep three distinct local data classes:

1. **Imported source files:** original ZIP/CSV reports, with source filename, report date, report type, size, checksum and validation outcome.
2. **Normalized local history:** compact, validated NIFTY index and option-contract records required for the 10-session analysis and historical backtesting.
3. **Local results/configuration:** analysis runs, model parameters, validation summaries and backtest metrics.

Provide separate controls to:
- delete selected imported source files while retaining normalized history and results;
- delete selected normalized historical sessions and dependent results;
- clear all application data after an explicit confirmation.

Deleting imported files must not silently delete normalized records. Clearing all data must remove all three data classes. Original files in the phone's Downloads folder are outside the PWA's control and must be deleted by the user through the phone's file manager.

### Date and expiry selection

- The user selects an EOD analysis/reference date.
- Validate that the date is a completed exchange session represented by verified imported source data and the exchange calendar.
- Reject future dates, weekends, exchange holidays and dates lacking required verified reports. Treat a special session as valid only when official source reports confirm it.
- Load the ten most recent completed trading sessions ending on the selected analysis date. Do not fill or fabricate missing dates.
- Resolve eligible NIFTY expiries from verified NSE contract-master/report data for the selected date.
- Automatically select the nearest eligible expiry strictly after the analysis date.
- Permit the user to override the expiry using only expiries actually available in the verified imported data.
- When date changes, recalculate the default expiry. When expiry changes, retain the date/window and recalculate all expiry-dependent analysis.

### Analysis and backtesting

- Keep Fresh Seller Footprint (FSF) and Persistent Positioning Footprint (PPF) as separate evidence tracks.
- Keep CE/PE and each expiry separate until the ranking stage.
- Treat the proposed 60:40 FSF/PPF weighting as an experimental candidate only; do not label it optimal or validated.
- Do not treat OI alone as proof of seller identity or aggressor direction.
- Run analysis and backtesting locally in Web Workers, in bounded date batches.
- Ten sessions are the operational analysis lookback, not a sufficient backtest sample. Backtesting must use a longer locally imported history and a time-ordered train/validation/untouched-test design.
- Never select a model solely on the highest in-sample hit rate. Report sample size, zone-touch/rejection definitions, false signals, zone width, volatility regime and out-of-sample results.
- Use only historical EOD information available as of each simulated analysis date. Avoid look-ahead and survivorship/data-availability bias.
- EOD OHLC alone cannot establish which of multiple zones was reached first or prove intraday rejection; those claims require suitable intraday observations. The initial model must clearly label what its EOD test can and cannot establish.

### Hosting and repository use

- Host only static PWA assets using a free static-hosting tier. The current repository is public, so GitHub Pages is a viable initial option; another free static host may be chosen if deployment constraints require it.
- GitHub stores source code, documentation, and synthetic test fixtures only.
- GitHub Actions may run build/tests using synthetic fixtures. It must not receive the user's NSE reports or backtest data.
- Do not deploy the existing FastAPI service, PostgreSQL database, or object storage for the initial phone-local version.
- The current repository is public. This means source code and model logic are publicly visible; no user market data or secrets may be committed. Repository visibility must not be changed without explicit owner approval.

## Consequences

### Benefits
- No paid runtime infrastructure is needed for the initial application.
- User market data remains on the user's phone.
- The app can be installed from the mobile browser and used without a server after its static assets are cached.
- The user has explicit control over imported files and derived history.

### Limitations and safeguards
- Mobile browser storage quotas and eviction behaviour vary by device/browser. The app must request persistence where available, show storage use, support exports, and test realistic data volumes.
- Large historical backtests may be slow or exceed available phone memory/storage. Processing must be chunked and benchmarked on the user's actual phone before accepting a backtest volume as supported.
- Browser storage is not a substitute for a user-controlled backup.
- The PWA cannot automatically delete original files from the phone's Downloads folder.
- NSE report formats, calendar dates and expiry dates must be validated from actual official source data; never hardcode an expiry weekday as the only resolver.

## Migration boundary

The existing FastAPI/PostgreSQL implementation and its tests remain in the repository during migration. They are not part of the first static deployment. Do not delete or rewrite the existing backend until the local PWA import, validation, expiry selection, analysis and deletion workflows have passed equivalent tests. The Phase 2/3 server-persistence implementation must not be described as satisfying the phone-local requirement.

## First implementation sequence

1. Add PWA manifest, icons, service worker and mobile-responsive shell.
2. Add IndexedDB storage service, storage-status display, import registry and deletion controls.
3. Add local ZIP/CSV importer with checksums, schema/date validation and transparent error reporting.
4. Add date/session/expiry resolver based only on verified local exchange data.
5. Add normalized local history and selected-expiry data views.
6. Add local FSF/PPF calculations only after the input contract is audited.
7. Add local, chunked backtesting and model comparison after the analytical event definitions are approved.
8. Test installation, offline reopening, storage persistence, deletion, recovery and large-data performance on the owner's phone.

No live data, intraday monitoring, broker integration, order execution, cloud market-data storage, or paid infrastructure is included in this initial scope.
