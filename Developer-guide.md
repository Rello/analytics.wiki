# Developer guide

Analytics exposes a REST API for Internal Database datasets and an event-based extension point for custom data sources.

- [API](API): write and read Internal Database data.
- [Register a custom data source](Register-own-datasource): integrate another Nextcloud app through `DatasourceEvent` and `IDatasource`.

Keep extension source IDs unique, validate all user-provided options, and avoid returning secrets in source results. Test source failures, unavailable files, authorization failures, and scheduled loads as well as the successful path.
