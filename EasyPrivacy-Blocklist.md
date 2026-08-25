# Browser content blockers

Some EasyPrivacy-compatible browser extensions block Analytics JavaScript because their rules broadly match `analytics`. A blank report or the in-app “Javascript issue” message can result.

Allow the Nextcloud origin in the blocker for the affected user, then reload the page. Restrict the exception to that origin; do not disable the blocker globally. If the issue remains, check the browser developer console and the [Data-load troubleshooting](Data-load-troubleshooting) guide.
