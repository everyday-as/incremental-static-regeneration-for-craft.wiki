You can add your own events allowing you to add support for a whole bunch of plugins.

Create a config file in your config folder and call it `incremental-static-regeneration.php`. You can see the available settings [here](https://github.com/everyday-as/craft-incremental-static-regeneration/blob/main/src/config.php).

As an example, let's add support for [Retour](https://plugins.craftcms.com/retour):

```php
<?php

use nystudio107\retour\events\RedirectEvent;
use nystudio107\retour\services\Redirects;

return [

    'additionalEvents' => [
        [
            'class'   => Redirects::class,
            'event'   => Redirects::EVENT_AFTER_SAVE_REDIRECT,
            'handler' => static function (RedirectEvent $event) {
                return [$event->legacyUrl];
            },
        ],
        [
            'class'   => Redirects::class,
            'event'   => Redirects::EVENT_AFTER_DELETE_REDIRECT,
            'handler' => static function (RedirectEvent $event) {
                return [$event->legacyUrl];
            },
        ]
    ],

];
```

Yeah... it's that easy. Now every time you edit a redirect in Retour it will trigger an ISR update for the entry on the given legacy URL.