## Included HTML Resources
This project includes all of the HTML, CSS and JS resources that form the firmware UI. Under normal circumstances these resources will be flashed to the SPIFFS and are served from the SPIFFS to a users' browser when the firmware is running by the built in web server. 

Uncompressed raw HTML, CSS and JS resources [are here](https://github.com/jjssoftware/iD8266/tree/master/src/data.unminified)

Minified inlined HTML, CSS and JS resources [are here](https://github.com/jjssoftware/iD8266/tree/master/src/data)

## Gulp and NodeJS
This project ships with a gulp file that was originally published and developed by Xose Pérez here: 

http://tinkerman.cat/optimizing-files-for-spiffs-with-gulp/

The gulp file included with this project is here:

https://github.com/jjssoftware/iD8266/blob/master/src/gulpfile.js

This gulp file performs the task of minification, gzipping and inlining of CSS and JS directly into the minified HTML files in preparation for flashing these HTML resources to the SPIFFS on a device. Prerequisites for the gulp process are:

1. Installation of nodeJS
2. Installation of npm

Once 1. and 2. have been performed, all gulpfile dependencies can be satisfied / installed with the following at the command line:

`npm install`

Following that, minification of all content in data.unminified -> data can be performed in a single step at the command line with:

`gulp`

If a reduced set of resulting minified .gz files are required in the data folder, src can be specified on the command line e.g. if all files are to be output **except** for the dns, mqtt and power pages, gulp would be called as follows with --src specified as:

`gulp --src 'data.unminified/*.htm,!data.unminified/dns*,!data.unminified/mqtt*,!data.unminified/power*'`