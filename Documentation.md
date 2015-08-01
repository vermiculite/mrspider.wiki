## Polite
Mr spider will only contact the server once per second do as not to cause stress to the server.

## io.js
Classes were used in developing mrspider therefore iojs >= 2.0.0 is required I would recommend installing with [nvm](https://github.com/creationix/nvm) alternatively you could download from the project page [io.js](https://iojs.org/dist/latest/)

## installation

npm i mrspider -S

## requiring 
`var Spider = require('mrspider')`

## creating a new spider
`var spider = new Spider()`


## Adding levels
Tell spider what to do when at certain pages. What is in action and where is decided by pattern.
`spider.addLevel({`
    `pattern: /a regex/,`
    `action: function(webpage) {`
        `// what to do.`
        `webpage.url; // the url of the page being scraped.`
        `var $ = webpage.dom; // Jquery like object giving access to dom of page being scraped.`
    `}`
`})`

The pattern is used to decide which pages this action will be run on.
The action is a function that will be called with a webpage object.
`webpage.dom` gives you access to a jquery like object (currently [cheerio](https://github.com/cheeriojs/cheerio)).
`webpage.url` gives the url loaded.

This spider is returned so that the calls are chainable.