# Cutelyst Performance

After Cutelyst got somehow functional, performance became one of the top priorities of this project, thanks to tools such [valgrind](http://valgrind.org/) and perf we were able to find what was taking too much time and make sure the _"Cutelyst overhead"_ was kept to a minimum, due to it's pluglable API the dispatcher class which is where most of Cutelyst processing happens can be replaced by a custom implementation which might better suit your needs.

## TechEmpower benchmarks (compares with other frameworks)

http://www.techempower.com/benchmarks/#section=data-r13
> The Cutelyst-thread tests were segfaulting but the fix couldn't get in time, so result will be better on round 14

## Local Testing

Here is not a comprehensive testing (see TechEmpower for more tests), only a simple _Hello World_ with no DB access or file IO operations, and to minimize the benchmark tool disputing CPU with the framework only one thread/process were used, the tests where:

1. Receive request on Cutelyst-WSGI
2. Fill our Cutelyst::Request class
3. Dispatch - find an action in the application that matches the URI
4. Process - write "Hello World" to the body
5. Respond to the client

Also note that enabling compiler optimization (O3) increases the performance by 10-20%.

## Results with compiler optimizations enabled (Release)

### Results

* Lenovo ThinkPad T450s
* CPU: Intel Core i5 5300U 2.9 Ghz
* RAM: 8 GB
* Number of pre-forked process: 1
* Number of threads: 1
* Cutelyst 1.4.0 on Qt 5.6.1 (using jemalloc)
* Weighttp options: -n 450000 -c 32 -t 2 "http://127.0.0.1:3000/" -k

> finished in 4 sec, 426 millisec and 527 microsec, **101659** req/s, 13203 kbyte/s  
requests: 450000 total, 450000 started, 450000 done, 450000 succeeded, 0 failed, 0 errored  
status codes: 450000 2xx, 0 3xx, 0 4xx, 0 5xx  
traffic: 59850000 bytes total, 53550000 bytes http, 6300000 bytes data  
