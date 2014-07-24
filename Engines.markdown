# Cutelyst Engines #

Cutelyst engines are the part of the framework which handles the clients connections, prepare the Request and dispatch to be delivered to your application.

It's also possible for new engines to written, so if you can write a better performing engine (maybe for your special use-case), it's possible without writing another Web Framework.

Currently Cutelyst provides the following Engines:

* [UWSGI engine](EngineUWSGI) - This is the best performing engine, it supports all the protocols supported by UWSGI binary (HTTP, FastCGI, uWSGI...).
* Internal HTTP - This engine allows for a single binary to be created, it's written in Qt itself and it performs much worse than the UWSGI one, only recommended to use while developing.

