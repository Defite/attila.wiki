## Auto Excerpt method

In order to make excerpt look more sexy, I've made some changes to Ghost excerpt helper, so it picks up first `<p>` tag, and all other content is stripped. All you have to do is to go to Ghost installation folder, then open `core/server/data/meta/excerpt.js` and replace it's contents with content below.

```
var downsize = require('downsize');

function getExcerpt(html, truncateOptions) {
    truncateOptions = truncateOptions || {};

    var excerpt = String(html.split('\n', 3).join(''));
    // Strip other html
    excerpt = excerpt.replace(/<\/?[p|blockquote|pre|code^>]+>/gi, '');
    excerpt = excerpt.replace(/(\r\n|\n|\r)+/gm, ' ');
    /*jslint regexp:false */

    if (!truncateOptions.words && !truncateOptions.characters) {
        truncateOptions.words = 100;
    }

    return downsize(excerpt, truncateOptions);
}

module.exports = getExcerpt;

```

This way you must go to `themes/attila/partials/loop.hbs`, and replace `{{content}}` with string:

```
<p>{{excerpt}} <a class="read-more" href="{{url}}" title="{{title}}">&raquo;</a></p>
```

Any refactoring appreciated.