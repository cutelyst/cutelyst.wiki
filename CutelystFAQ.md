# Cutelyst FAQ #

## Why write yet another web framework? ##

Developing any kind of software must be fun and easy to maintain, most developers can get their job done faster when they are familiar with the tools they are using. Being able to easily use gdb to debug my applications instead of loosing hair trying to understand odd stack traces is a big plus.

## Why use C++/Qt? ##

Again being able to use something I use everyday (writing desktop apps) helps me to write code faster, for those that aren't familiar with Qt might think it's only for GUI applications but QtCore, QtNetwork and some other useful modules don't include any GUI code.

## There is Wt, treefrog, tufao... why not contribute? ##

Each framework has it's own advantages/disavantages, I think the main reason to start Cutelyst was due my current application being written in Perl Catalyst framework, and I really like it's design/concept.

## Did you write a yet another HTTP server? ##

Yes. At the beginning of the project it was the easiest thing to do, as with Catalyst, Cutelyst is very modular and can be plugged with any HTTP engine, so far if you want Cutelyst in production you want to use uWSGI engine which has full support to HTTP (plus other protocols such as FastCGI and binary uWSGI). But when writing benchmarks for the TechEmpower suite it felt like uWSGI was limiting us, so a Cutelyst WSGI exists now which is async, can be embedded into your executable, uses way less memory and supports HTTP Pipelining and Keep-Alive which uWSGI does not (as of 2.0.x version).

## Do I need to write HTML code in C/C++? ##

Yes and No. The flexibility of Cutelyst allows for any kind of View, currently we support ClearSilver and Grantlee (Django syntax) templating systems, but you can easily generate HTML from C/C++ code and append to the output buffer.

## How well it performs? ##

Check TechEmpower round #13 benchmarks, to see how well it compares to other framworks:

https://www.techempower.com/benchmarks/#section=data-r13

Measuring performance is very hard to do it right, my old Perl Catalyst Applications now use 1/8 of RAM and are taking 2ms vs 18ms to handle requests, a similar result was done when comparing to a Django application. Since the application footprint is generally much smaller you can put your templates inside your binary and/or cache them in RAM, static content could also go to RAM if you have more free.

This also means that you can spawn lots more workers (be it threads or process).

A simple hello world application with uWSGI engine with 4 pre-forked process on an Intel Core2Due 2.4 Ghz can deliver more than 12.000 requests per second without _keep-alive_ measured by weighttp (-c 32 and -t 8) on the same machine. More on [Cutelyst Performance](CutelystPerformance).

## Does Cutelyst includes a Database ORM ##

No. Cutelyst intention to be flexible and simple don't want to include anything big which might not be used, we also don't want to reinvent the wheel, there are at least 3 Qt ORM that you could use, but at the moment none was evaluated to get a possible better integration, but you can try by yourself.

* https://github.com/steckdenis/qtorm
* http://www.qxorm.com/qxorm_en/home.html
* http://www.codesynthesis.com/products/odb/
