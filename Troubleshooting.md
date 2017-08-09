## Debug Mode

Debug mode can be enabled when initialising the `multipass.js` script by setting `debug` to `true`, like so :

```html
<script>
  var multipass = new Multipass.default({ locale: 'fr_FR', wsid: 1, debug: true});
</script>
```

## Auto-Debug Messages

### Website ID required

Your Website ID is required for Multipass to work. Make sure your `wsid` is set.

More info : [Required Settings](https://github.com/Multipass-net/Multipass.js/wiki/Configuration)

### Fully Qualified Domain Name required

Multipass authentication cookies are saved with browser cookies. If you are not developing on a test domain or `localhost`, your browser will be unable to save cookies, meaning that the authentication will not complete.

More info : [What is a Fully Qualified Domain Name ?](https://en.wikipedia.org/wiki/Fully_qualified_domain_name)

### Sitename is not defined, but required for large buttons

The large Multipass button includes your sitename, which you can freely define. If you don't use the large button, you can ignore this warning but we recommend you set it regardless.

More info : [Custom Settings](https://github.com/Multipass-net/Multipass.js/wiki/Configuration#custom-settings)

### Could not find any button placeholder

The Multipass script automatically injects Multipass buttons in designated placeholders. Make sure at least one placeholder (`<div class="sqweb-button-mp"></div>` is the most basic) is present on the page.

More info : [Multipass Buttons](https://github.com/Multipass-net/Multipass.js/wiki/Multipass-Buttons)

### Unsupported locale. Falling back to `en_US`

You must specify a valid locale so that the proper langage and currency is used on your site. Make sure you've picked a valid locale from our list, and spelled it correctly.

More info : [Locales](https://github.com/Multipass-net/Multipass.js/wiki/Locales)