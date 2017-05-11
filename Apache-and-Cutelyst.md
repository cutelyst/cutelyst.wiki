Beside running Cutelyst apps with cutelyst-wsgi as standalone web server you can run Cutelyst applications behind an [Apache](http://httpd.apache.org/) web server using Apache's [mod_proxy](http://httpd.apache.org/docs/current/mod/mod_proxy.html) and [mod_proxy_http](http://httpd.apache.org/docs/current/mod/mod_proxy_http.html) or [mod_proxy_fcgi](http://httpd.apache.org/docs/current/mod/mod_proxy_fcgi.html).

We will make the following assumptions for paths and users/groups. These might be different on your distribution/operating system:
* Apache user: wwwrun
* Apache group: www
* Cutelyst FastCGI socket path: /run/mycutelystapp.sock
* HTTP/1.1 TCP socket: 127.0.0.1:3000
* Cutelyst app file path: /usr/lib64/cutelyst-apps/mycutelystapp.so
* Cutelyst app user: myuser
* Cutelyst app group: mygroup
* Cutelyst app static files path: /usr/share/mycutelystapp/templates/default/static

## Cutelyst, FastCGI and mod_proxy_fcgi ##
_Up to Cutelyst 1.6.0 there are some issues in Cutelyst ([#37](https://github.com/cutelyst/cutelyst/issues/37)) and Qt ([#38](https://github.com/cutelyst/cutelyst/issues/38)) that prevent the usage of Cutelyst together with Apache via FastCGI. You can either use a version more recent than 1.6.0 or apply this two patches ([1](https://build.opensuse.org/package/view_file/home:buschmann23:Cutelyst/cutelyst/cutelyst-1.6.0-fix-fcgi-envvars.patch?expand=1), [2](https://build.opensuse.org/package/view_file/home:buschmann23:Cutelyst/cutelyst/cutelyst-1.6.0-fix-multiple-threads-on-socket-file.patch?expand=1))_

For this approach you need to have mod_proxy and mod_proxy_fcgi enabled in your Apache web server.
```
a2enmod proxy
a2enmod proxy_fcgi
```

### Apache virtual host configuration with unix domain socket ####
_This needs Apach 2.4.9 or newer._
```
<VirtualHost *:80>
    ServerName example.com

    ProxyPass / unix:/run/mycutelystapp.sock|fcgi://mycutelystapp/

    # optionally you can serve your static files directly with Apache instead of Cutelyst
    # for this you need to have mod_alias to be enabled
    Alias /static /usr/share/mycutelystapp/templates/default/static
    <Location /static>
        ProxyPass !
        Require all granted
    </Location>
</VirtualHost>
```
cutelyst-wsgi command line parameters for this:
```
cutelyst-wsgi -a /usr/lib64/cutelyst-apps/mycutelystapp.so -uid myuser --gid mygroup --fastcgi-socket /run/mycutelystapp.sock --chown-socket myuser:www --socket-access ug
```