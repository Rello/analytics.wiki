# Register a custom data source

Another Nextcloud app can register an Analytics data source through `DatasourceEvent`. Implement `IDatasource`, choose a unique numeric `getId()`, and register the class during app bootstrap. Analytics exposes registered sources with the ID `99<getId()>`.

```php
use OCA\Analytics\Datasource\DatasourceEvent;
use OCP\AppFramework\Bootstrap\IRegistrationContext;

public function register(IRegistrationContext $context): void {
    $context->registerEventListener(DatasourceEvent::class, AnalyticsDatasourceListener::class);
}
```

```php
use OCA\Analytics\Datasource\DatasourceEvent;
use OCP\EventDispatcher\Event;
use OCP\EventDispatcher\IEventListener;

class AnalyticsDatasourceListener implements IEventListener {
    public function handle(Event $event): void {
        if ($event instanceof DatasourceEvent) {
            $event->registerDatasource(Datasource::class);
        }
    }
}
```

`IDatasource` requires `getName()`, `getId()`, `getTemplate()`, and `readData()`. `readData()` returns `header`, `dimensions`, and `data`; the final column is the numeric measure. It may also return cache metadata (`cacheable`, `key`, and `notModified`) to avoid unnecessary refreshes.

Use `getTemplate()` to describe UI fields. Supported field types include dropdown (`tf`), file picker, column picker, number, section, and long text. Keep source-specific credentials in the owner’s configuration, validate all options, and return readable source errors.

See the current [IDatasource interface](https://github.com/Rello/analytics/blob/master/lib/Datasource/IDatasource.php) and [GitHub source implementation](https://github.com/Rello/analytics/blob/master/lib/Datasource/Github.php).
