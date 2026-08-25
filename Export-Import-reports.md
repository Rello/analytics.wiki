# Export and import reports

Export a report with **Report → Settings → Export report**. Analytics downloads a `*.export.txt` file that can be uploaded to another Nextcloud instance and imported from **Analytics → Settings → Import report**.

An export contains the report definition, data loads, thresholds, and report options. For **Internal Database** reports, it also includes stored records. Real-time external reports keep their configuration but do not have stored report data to export.

Imported data loads are intentionally unscheduled. Review credentials, remote URLs, and the schedule before enabling them on the target instance. Imports create new report and dataset IDs, so existing external links and shares are not transferred.

For moving all user-owned Analytics content as part of a Nextcloud user migration, use Nextcloud’s user-migration facility instead of individual report exports.
