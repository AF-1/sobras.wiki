# Plugin APIs for app developers

This page is the entry point to the external APIs of my LMS plugins. Each plugin documents its API on its own wiki page.

<br>

## Calling a command

Commands are called like any other LMS command, e.g. via JSON-RPC (`POST http://<server>:9000/jsonrpc.js`):

~~~json
{"id": 1, "method": "slim.request", "params": ["<player id or - >", ["<command>", "<param1>", "<param2>", "<key>:<value>"]]}
~~~

Example, Ratings Light: set a track's rating to 80 (= 4 stars on the 0-100 scale):

~~~json
{"id": 1, "method": "slim.request", "params": ["<player id>", ["ratingslight", "setratingpercent", "123", "80"]]}
~~~

<br>

## Plugins with an external API

- [Alternative Play Count](https://github.com/AF-1/lms-alternativeplaycount/wiki/External-API) (soon)
- [Context Stats](https://github.com/AF-1/lms-contextstats/wiki/External-API) (soon)
- [Custom Skip](https://github.com/AF-1/lms-customskip/wiki#external-api)
- [Dynamic Playlists](https://github.com/AF-1/lms-dynamicplaylists/wiki/External-API)
- [PotPourri](https://github.com/AF-1/lms-potpourri/wiki/External-API) (soon)
- [Ratings Light](https://github.com/AF-1/lms-ratingslight/wiki/External-API) (soon)
