# Cutelyst Performance

With the 0.3.0 release performance got highly improved, thanks to [valgrind](http://valgrind.org/) we were able to find which functions were taking too much time and make sure the _"Cutelyst overhead"_ was kept to a minimum, due to it's pluglable API the dispatcher class which is where most of Cutelyst processing happens can be replaced by a custom implementation which might better suit your needs.

## Testing

So far we don't have a comprehensive testing, only a simple _Hello World_ with no DB access and IO operations, the tests where:

1. Receive request from uWSGI
2. Fill our Cutelyst::Request class
3. Dispatch - find an action in the application that matches the URI
4. Process - write "Hello World" to the body
4. Respond to the client

* Using Cutelyst 0.10.0 on Qt 5.4.1

Also note that enabling compiler optimization (O3) increases the performance by 10-20%.

## Results with compiler optimizations enabled (Release)

### Results Hardware 1

* CPU: Intel Core2Duo 2.4 Ghz
* RAM: 4 GB
* Number of pre-forked: 4
* Weighttp options: -n 200000 -c 32 -t 8 "http://127.0.0.1:3000/"

>finished in 14 sec, 277 millisec and 33 microsec, 14008 req/s, 998 kbyte/s
>requests: 200000 total, 200000 started, 200000 done, 200000 succeeded, 0 failed, 0 errored
>status codes: 200000 2xx, 0 3xx, 0 4xx, 0 5xx
>traffic: 14600000 bytes total, 11800000 bytes http, 2800000 bytes data

### Results Hardware 2

* CPU: AMD Phenom II x4 965 3.4 Ghz
* RAM: 8 GB
* Number of pre-forked: 4
* Weighttp options: -n 500000 -c 32 -t 4 "http://127.0.0.1:3000/"

>finished in 9 sec, 852 millisec and 553 microsec, 50748 req/s, 4063 kbyte/s
>requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
>status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
>traffic: 41000000 bytes total, 29500000 bytes http, 11500000 bytes data

## Results with compiler optimizations disabled (Debug)

### Results Hardware 1 ###

* CPU: Intel Core2Duo 2.4 Ghz
* RAM: 4 GB
* Number of pre-forked: 4
* Weighttp options: -n 200000 -c 32 -t 8 "http://127.0.0.1:3000/"

>finished in 19 sec, 275 millisec and 653 microsec, 10375 req/s, 739 kbyte/s
>requests: 200000 total, 200000 started, 200000 done, 200000 succeeded, 0 failed, 0 errored
>status codes: 200000 2xx, 0 3xx, 0 4xx, 0 5xx
>traffic: 14600000 bytes total, 11800000 bytes http, 2800000 bytes data

### Results Hardware 2

* CPU: AMD Phenom II x4 965 3.4 Ghz
* RAM: 8 GB
* Number of pre-forked: 8
* Weighttp options: -n 500000 -c 32 -t 4 "http://127.0.0.1:3000/"

>finished in 13 sec, 991 millisec and 369 microsec, 35736 req/s, 2861 kbyte/s
>requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
>status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
>traffic: 41000000 bytes total, 29500000 bytes http, 11500000 bytes data
