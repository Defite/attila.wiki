## Manual Excerpt method

Or the WordPress-way with `<!--more-->` tag. It searches html for this tag and cuts content to show as 'excerpt'. To achieve this go to `core/helpers/content.js` and find string there:

```
if (truncateOptions.hasOwnProperty('words') || truncateOptions.hasOwnProperty('characters')) {
```

Replace it with:

```
if (_.contains(this.html, '<!--more-->')) {
        return new hbs.handlebars.SafeString(this.html.split('<!--more-->', 2)[0]);
    } else if (truncateOptions.hasOwnProperty('words') || truncateOptions.hasOwnProperty('characters')) {
```

Thanks [arianf](https://github.com/arianf) for [this](https://github.com/arianf/Ghost/blob/d743b859f493b5d0373ff7d9dafa5ac8d0dec61e/core/server/helpers/content.js) method.