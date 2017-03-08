# uWSGI Engine #

The [uWSGI Engine](https://github.com/unbit/uwsgi-docs) is the most comprehensive engine regarding configuration, it supports a wide range of protocols (HTTP, FastCGI, uWSGI...), has support for all major [Web Servers](http://uwsgi-docs.readthedocs.org/en/latest/WebServers.html) and even provides commercial support.

To integrate with uWSGI Cutelyst provides a plugin for it which will load your application, this plugin integrates the Qt event loop to allow for better integration and async processing, and also provides it's own QThreads if choosen to be deployed this way.

The uWSGI switches that directly affect how the Cutelyst plugin will behave:

* _--threads < n >_ - When greater than 1 this switch enables QThreads for processing, it can be mixed with _--process_ but be your application needs to be written to support threads and that performance depending on CPU might be better or worse than spawning multiple process, not to mention the fault tolerance that will crash concurrent requests if a crash is found.

* _--async < n >_ - When greater than 1 this switch enables async processing, but this only has a real effect if your application creates an event loop on tasks that would block the main loop or when writing long replies, the number relates to how many requests can be processed by the thread (unless _--threads_ is in place as then only one request per thread can be created currently).

* _--processes < n >_ - When greater than 1 this switch tells how many process uWSGI should create, the application will be notified when **post-fork** has happened so it can setup resources that cannot be shared (DB Connections).

* _--plugin cutelyst_ - This switch instructs uWSGI to load the Cutelyst plugin.

* _--cutelyst-app < app-path >_ - This switch tells the Cutelyst plugin which application to load.

* _--cutelyst-config < config-path >_ - This switch tells the Cutelyst plugin which configuration to load.

* _--cutelyst-reload_ - This switch tells the Cutelyst plugin to monitor the loaded application file changes and reload the application, useful while developing your application.
