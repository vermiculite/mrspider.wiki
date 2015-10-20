## Polite
Mr spider will only contact the server once per second so as not to cause stress to the server.

## installation

npm i mrspider -S

## requiring 
`var Spider = require('mrspider')`

## creating a new spider
`var spider = new Spider()`


## Adding levels
Tell spider what to do when at certain pages. What is in action and where is decided by pattern.
```js
spider.addLevel({
    pattern: /a regex/,
    action: function(webpage) {
        // what to do.
        webpage.url; // the url of the page being scraped.
        var $ = webpage.dom; // Jquery like object giving access to dom of page being scraped.
    }
})
```
The pattern is used to decide which pages this action will be run on.
The action is a function that will be called with a webpage object.
`webpage.dom` gives you access to a jquery like object (currently [cheerio](https://github.com/cheeriojs/cheerio)).
`webpage.url` gives the url loaded.

## Adding error handlers
If there is an error loading loading a page you can hook in custom logic by adding error handlers. It will be passed the webpage object that failed to load.

```js
spider.addErrorHandler(function (webpage) {
    console.log('error loading %s', webpage.url);
})
```

##Start the spider
Once the spider is configured call start to start the crawl.
```js
spider.start();
```

## Chaining
This spider is returned so that the calls are chainable.