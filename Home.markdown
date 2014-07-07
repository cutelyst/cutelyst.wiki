#Welcome to Cutelyst Wiki!

Let me quote Perl Catalyst:
_"Catalyst is an open-source Perl MVC web framework that encourages rapid development and clean design without getting in your way by forcing rules."_

The same applies to Cutelyst too, actually their API are very similar.


**Q: Why write another web framework?**

*A: Developing any kind of software must fun and easy to maintain, most developers can get their job done faster when they are familiar with the tools they are using. Being able to easily use gdb to debug my application instead of loosing hair trying to understand odd stack traces is a big plus.*

**Q: Why use C++/Qt?**

*A: Again being able to use something I use everyday (writing desktop apps) helps me to write code faster, for those that aren't familiar with Qt might think it's only for GUI applications but QtCore and QtNetwork doesn't need any GUI code*

**Q: There is Wt, treefrog, tufao... why not contribute?**

*A: Each framework has it's own advantages/disavantages, I think the main reason to start Cutelyst was due my current application being written in Perl Catalyst framework, and I really like it's design/concept.*

**Q: Did you write a yet another HTTP server?**

*A: Yes and No. At the beginning of the project it was the easiest thing to do, as with Catalyst, Cutelyst is very modular and can be plugged with any HTTP engine, so far if you want Cutelyst in production you want to use UWSGI engine with has full support to HTTP. But you can try the incomplete internal server.*

**Q: Do I need to write HTML code in C/C++?**

*A: Yes and No. The flexibility of Cutelyst allows for any kind of View, currently we support ClearSilver and Grantlee (Django syntax) templating systems, but you can easily generate HTML from C/C++ code and append to the output buffer.*

**Q: How well it performs?**

*A: Measuring performance is very hard to do it right, my own Perl Catalyst Applications now use 1/8 of RAM and was taking 2ms vs 18ms to handle requests, a similar result was done when comparing to a Django application. Since the application footprint is generally much smaller you can put your templates inside your binary or cache them in RAM using ramfs, static content could also go to RAM if you have more free.*

*This also means that you can make UWSGI spawn lots more workers.*