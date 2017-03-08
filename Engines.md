# Cutelyst Engines #

Cutelyst engines are the part of the framework which handles the clients connections, prepare the Request and dispatch to be delivered to your application.

It's also possible for new engines to written, so if you can write a better performing engine (maybe for your special use-case), it's possible without writing another Web Framework.

Currently Cutelyst provides the following Engines:

* [Cutelyst-WSGI](EngineCutelystWSGI) - It was written due several limitations found on uWSGI engine. Command line and options are named after uWSGI for compatibility, so it's an easy switch. Compared to uWSGI it performs better, is cross-platform and uses less memory.
* [uWSGI engine](EngineUWSGI) - uWSGI used to be the best engine until Cutelyst-WSGI was created, it supports all the protocols supported by uWSGI (HTTP, FastCGI, uWSGI...).

