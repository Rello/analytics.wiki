# Automation: load and delete

Open **Dataset maintenance** from a report’s **…** menu to configure jobs for its dataset.

## Data loads

Data loads read from an eligible external, local, or registered data source and store the result in an Internal Database dataset.

1. Select a data source and press **+**.
2. Enter the source-specific settings.
3. Optionally enable **Timestamp of data load** to store a snapshot timestamp with each row. Local CSV and JSON loads can also read a timestamp from the filename.
4. Enable **Delete data before load** only for a full replacement; it removes the existing dataset rows before loading.
5. Use **Test run** to simulate the source read and inspect the result. It does not write data.
6. Choose manual, hourly, or daily execution.

Scheduled loads use Nextcloud background jobs. When a scheduled load fails completely, Analytics sends its owner a notification. Check [Data-load troubleshooting](Data-load-troubleshooting) if it does not run.

Run one data load from the command line with:

```sh
occ analytics:load <dataloadId>
```

## Data deletion

Create a deletion job to remove matching stored records regularly. Its column, operator, and value use the same filter syntax as [report filters](Filter,-chart-options-&-drilldown#filters), including date variables.

Use the job’s simulation before scheduling a deletion. A scheduled deletion changes stored data and cannot be undone by Analytics.
