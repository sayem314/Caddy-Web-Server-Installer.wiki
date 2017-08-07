Installation is super easy. Run below command first.

`wget https://git.io/vra5C -O - -o /dev/null|bash`

This will download `caddy` file to /usr/local/bin/caddy for system-wide usage.

Now you can install Caddy web server by running command `caddy install`

_This script detect your system automatically either 32bit or 64bit._

##### Install with Plugins
To download Caddy with plugins run `caddy install pluginname`

Example: `caddy install http.cache,http.filemanager,http.ipfilter,http.ratelimit`