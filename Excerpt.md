In order to make excerpt look more sexy, I've made some changes to Ghost excerpt helper, so it picks up first `<p>` tag, and all other content is stripped. All you have to do is to go to Ghost installation folder, then open `core/server/helpers/excerpt.js` and replace it's contents with content below.

```
// # Excerpt Helper
// Usage: `{{excerpt}}`, `{{excerpt words="50"}}`, `{{excerpt characters="256"}}`
//
// Attempts to remove all HTML from the string, and then shortens the result according to the provided option.
//
// Defaults to words="50"

var hbs = require('express-hbs'),
    _ = require('lodash'),
    getMetaDataExcerpt = require('../data/meta/excerpt'),
    excerpt;

function excerpt(options) {
    var truncateOptions = (options || {}).hash || {};

    truncateOptions = _.pick(truncateOptions, ['words', 'characters']);
    _.keys(truncateOptions).map(function (key) {
        truncateOptions[key] = parseInt(truncateOptions[key], 10);
    });

    /*jslint regexp:true */
    excerpt = String(this.html.split('\n', 2).join(''));
    // Strip inline and bottom footnotes
    excerpt = excerpt.replace(/<a href="#fn.*?rel="footnote">.*?<\/a>/gi, '');
    excerpt = excerpt.replace(/<div class="footnotes"><ol>.*?<\/ol><\/div>/, '');
    // Strip other html
    excerpt = excerpt.replace(/<\/?[p|blockquote^>]+>/gi, '');
    excerpt = excerpt.replace(/(\r\n|\n|\r)+/gm, ' ');
    /*jslint regexp:false */

    if (!truncateOptions.words && !truncateOptions.characters) {
        truncateOptions.words = 50;
    }

    return new hbs.handlebars.SafeString(
        getMetaDataExcerpt(excerpt, truncateOptions)
    );
}

module.exports = excerpt;
```

Any refactoring appreciated.