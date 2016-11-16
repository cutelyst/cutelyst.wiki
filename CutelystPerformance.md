# Cutelyst Performance

After Cutelyst got somehow functional performance became one of the top priorities of this project, thanks to tools such [valgrind](http://valgrind.org/) we were able to find which functions were taking too much time and make sure the _"Cutelyst overhead"_ was kept to a minimum, due to it's pluglable API the dispatcher class which is where most of Cutelyst processing happens can be replaced by a custom implementation which might better suit your needs.

## TechEmpower benchmarks (compares with other frameworks)

http://www.techempower.com/benchmarks/#section=data-r13
> The Cutelyst-thread tests were segfaulting but the fix couldn't get in time, so result will be better on round 14

## Local Testing

Here is not a comprehensive testing, only a simple _Hello World_ with no DB access and IO operations, it's also important to note that uWSGI http protocol (as of v2) **doesn't** support Keep-Alive which means we are also getting a limit by the TCP stack, and the benchmark tool was disputing CPU with the framework, the tests where:

1. Receive request from uWSGI
2. Fill our Cutelyst::Request class
3. Dispatch - find an action in the application that matches the URI
4. Process - write "Hello World" to the body
5. Respond to the client

> Using Cutelyst 0.10.0 on Qt 5.4.1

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

>finished in 8 sec, 916 millisec and 620 microsec, 56075 req/s, 3997 kbyte/s
>requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
>status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
>traffic: 36500000 bytes total, 29500000 bytes http, 7000000 bytes data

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

>finished in 12 sec, 784 millisec and 477 microsec, 39109 req/s, 2788 kbyte/s
>requests: 500000 total, 500000 started, 500000 done, 500000 succeeded, 0 failed, 0 errored
>status codes: 500000 2xx, 0 3xx, 0 4xx, 0 5xx
>traffic: 36500000 bytes total, 29500000 bytes http, 7000000 bytes data
