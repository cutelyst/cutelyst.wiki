# Cutelyst Performance #

With the 0.3.0 release performance got highly improved, thanks to [valgrind](http://valgrind.org/) we were able to find which functions were taking to much time and make sure the _"Cutelyst overhead"_ was kept to a minimum, due to it's pluglable API the dispatcher class which is where most of Cutelyst processing happens can be replaced by a custom implementation which might better suit your needs.

## Testing ##

So far we don't have a comprehensive testing, only a simple _Hello World_ with no DB access and IO operations, the tests where:

1. Receive request from uWSGI
2. Fill our Cutelyst::Request class
3. Dispatch - find an action in the application that matches the URI
4. Process - write "Hello World" to the body
4. Respond to the client

Also note that enabling compiler optimization (O3) increases the performance by 10-20%.

## Results with compiler optimizations enabled (Release) ##

### Results Hardware 1 ###

* CPU: Intel Core2Duo 2.4 Ghz
* RAM: 4 GB
* Number of pre-forked: 4
* Weighttp options: -n 100000 -c 32 -t 8 "http://127.0.0.1:3000/.admin/login"

<pre>finished in 7 sec, 893 millisec and 986 microsec, 12667 req/s, 1150 kbyte/s
requests: 100000 total, 100000 started, 100000 done, 100000 succeeded, 0 failed, 0 errored
status codes: 100000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 9300000 bytes total, 8000000 bytes http, 1300000 bytes data</pre>

### Results Hardware 2 ###

* CPU: AMD Phenom II x4 965 3.4 Ghz
* RAM: 8 GB
* Number of pre-forked: 4
* Weighttp options: -n 500000 -c 32 -t 4 "http://127.0.0.1:3000/.admin/login"
<pre>finished in 10 sec, 327 millisec and 795 microsec, 48413 req/s, 4396 kbyte/s
requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 46500000 bytes total, 46500000 bytes http, 0 bytes data</pre>

## Results with compiler optimizations disabled (Debug) ##

### Results Hardware 1 ###

* CPU: Intel Core2Duo 2.4 Ghz
* RAM: 4 GB
* Number of pre-forked: 4
* Weighttp options: -n 100000 -c 32 -t 8 "http://127.0.0.1:3000/.admin/login"
<pre>finished in 9 sec, 683 millisec and 979 microsec, 10326 req/s, 927 kbyte/s
requests: 100000 total, 100000 started, 100000 done, 100000 succeeded, 0 failed, 0 errored
status codes: 100000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 9200000 bytes total, 8000000 bytes http, 1200000 bytes data</pre>

### Results Hardware 2 ###

* CPU: AMD Phenom II x4 965 3.4 Ghz
* RAM: 8 GB
* Number of pre-forked: 8
* Weighttp options: -n 500000 -c 32 -t 4 "http://127.0.0.1:3000/.admin/login"
<pre>finished in 11 sec, 544 millisec and 349 microsec, 43311 req/s, 3891 kbyte/s
requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
traffic: 46000000 bytes total, 46000000 bytes http, 0 bytes data</pre>