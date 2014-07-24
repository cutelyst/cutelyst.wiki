# Cutelyst Performance #

With the 0.3.0 release performance got highly improved, thanks to [valgrind](http://valgrind.org/) we were able to find which functions were taking to much time and make sure the _"Cutelyst overhead"_ was kept to a minimum, due to it's pluglable API the dispatcher class which is where most of Cutelyst processing happens can be replaced by a custom implementation which might better suit your needs.

## Testing ##

So far we don't have a comprehensive testing, only a simple _Hello World_ with no DB access and IO operations, the tests where:

1. Receive request from uWSGI
2. Fill our Cutelyst::Request class
3. Dispatch - find an action in the application that matches the URI
4. Process - write "Hello World" to the body
4. Respond to the client

## Results Hardware 1 ##

* CPU: Intel Core2Duo 2.4 Ghz
* RAM: 4 GB
* Number of pre-forked: 4
* Weighttp options: -n 500000 -c 32 -t 8 "http://127.0.0.1:3000/.admin/login"
<pre>finished in 49 sec, 358 millisec and 15 microsec, 10130 req/s, 910 kbyte/s
requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 46000000 bytes total, 40000000 bytes http, 6000000 bytes data</pre>

## Results Hardware 2 ##

* CPU: AMD Phenom II x4 965 3.4 Ghz
* RAM: 8 GB
* Number of pre-forked: 8
* Weighttp options: -n 500000 -c 32 -t 4 "http://127.0.0.1:3000/.admin/login"
<pre>finished in 11 sec, 889 millisec and 489 microsec, 42053 req/s, 3778 kbyte/s
requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 46000000 bytes total, 46000000 bytes http, 0 bytes data></pre>