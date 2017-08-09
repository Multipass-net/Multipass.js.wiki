## Setup instructions

Paste the following tag before the closing `</body>` tag in your HTML:

```html
<script>
    var multipass = new Multipass.default({
        locale: 'en_US',
        wsid: 1,
        sitename: 'Change this',
        debug: true
    });
</script>
```

See the full list of [configuration options](https://github.com/Multipass-net/Multipass.js/wiki/Configuration).

## Breaking changes with `SQweb.js`

The following features are no longer available:

- **AdBlock modals and banners**. You are free to implement these yourself.
- **Reporting mode**. Multipass analytics only make sense if you offer Multipass to your users.