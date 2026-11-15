This page is the entry point to the external API commands of those of my Lyrion Music Server plugins that offer at least one. Some plugins offer only a few commands. Each plugin documents its commands on its own wiki page.

## Recommended: check availability first

Before using a plugin command, you can check if it is available with the `can` query. This tells you if the plugin is installed and the command exists on this server.

General form (JSON-RPC, `POST http://<server>:9000/jsonrpc.js`):

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["can", "<command>", "<subcommand>", "?"]]}
~~~

Example, Ratings Light, checking for the command `ratingslight setratingpercent`:

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["can", "ratingslight", "setratingpercent", "?"]]}
~~~

If the command is available, the response contains `"_can": 1`, otherwise `"_can": 0`.

## Plugins with at least one external API command+

<br>

## Plugins with an external API

- [Alternative Play Count](https://github.com/AF-1/lms-alternativeplaycount/wiki/External-API) (soon)
- [Context Stats](https://github.com/AF-1/lms-contextstats/wiki/External-API) (soon)
- [Custom Skip](https://github.com/AF-1/lms-customskip/wiki#external-api)
- [Dynamic Playlists](https://github.com/AF-1/lms-dynamicplaylists/wiki/External-API)
- [PotPourri](https://github.com/AF-1/lms-potpourri/wiki/External-API) (soon)
- [Ratings Light](https://github.com/AF-1/lms-ratingslight/wiki/External-API) (soon)
