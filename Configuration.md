## Required Settings

The following settings are required in your configuration object:

|Setting|Type|Default|Description|
|---|---|---|---|
|`wsid`|Integer|`0`|Website ID.|
|`locale`|String|`en_US`|Desired langage and currency. [More info](https://github.com/Multipass-net/Multipass.js/wiki/Locales).|

## Custom Settings

You may add extra options to your configuration object:

|Setting|Type|Default|Description|
|---|---|---|---|
|`sitename`|Boolean|`false`|Site name used in large button.|
|`debug`|Boolean|`false`|Output debug messages to the console.|
|`dwide`|Boolean|`true`|Use domain wide cookies for the auth token.|
|`autologin`|Boolean|`false`|Automatically log in Multipass users (EXPERIMENTAL).|
|`autoreport`|Boolean|`true`|Automatically report fatal errors to our team (EXPERIMENTAL).|

## Custom Endpoints

Do not change any of these unless asked by our support engineers.

Endpoints require a trailing slash.

|Setting|URL|Description|
|---|---|---|
|`cdn`|`https://cdn.multipass.net/`|Static assets (button + modal).|
|`api`|`https://api.multipass.net/`|Authentication.|
|`edge`|`https://edge.multipass.net/`|Analytics.|
