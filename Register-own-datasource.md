External applications can register their own datasource via an event listener.

The app must register `DatasourceEvent` and implement `IDatasource` to deliver the data.

### /lib/AppInfo/Application.php
```
use OCA\Analytics\Datasource\DatasourceEvent;
use OCA\xxx\Listener\AnalyticsDatasourceListener;
...

public function register(IRegistrationContext $context): void
{
    $context->registerEventListener(DatasourceEvent::class, AnalyticsDatasourceListener::class);
}
```

### /lib/Listener/Listener.php
```
<?php
declare(strict_types=1);

namespace OCA\xxx\Listener;

use OCA\xxx\Analytics\AnalyticsDatasource;
use OCA\Analytics\Datasource\DatasourceEvent;
use OCP\EventDispatcher\Event;
use OCP\EventDispatcher\IEventListener;

class AnalyticsDatasourceListener implements IEventListener {
    public function handle(Event $event): void {
        if (!($event instanceof DatasourceEvent)) {
            // Unrelated
            return;
        }
        $event->registerDatasource(Data::class);
    }
}
```

### /lib/Analytics/AnalyticsDatasource.php
must implement [IDatasource](https://github.com/Rello/analytics/blob/master/lib/Datasource/IDatasource.php);

[Example](https://github.com/Rello/analytics/blob/master/lib/Datasource/Github.php)

### implementation examples:
[Forms](https://github.com/nextcloud/forms/tree/main/lib);
[Tables](https://github.com/nextcloud/tables/tree/main/lib);