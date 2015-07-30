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
spider.add