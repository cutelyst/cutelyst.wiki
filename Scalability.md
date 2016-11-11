# Scalability

From the wikipedia: "Scalability is the capability of a system, network, or process to handle a growing amount of work, or its potential to be enlarged in order to accommodate that growth."

It took me quite some time to better understand the real meaning of the 'Scalability', or to be more precise the non-blocking/asyncronous hype. So I gather up some points and conclusions I made and how Cutelyst relates/handles this.

First performance, scalability is not performance alone, but it's undeniable that something that runs faster can handle more work, when you talk about a blocking architecture you can reach a limit where your process is fast enough but it has to wait a long period for the reply of an external service. This is where the Async dudes say their approach is much better, because while the process is waiting it can do other stuff.

Indeed async programming can allow that to happen but it's important to note some drawbacks with that:
* Code is generally more complex, with nice helpers it can almost look the same but not every framework/language has a nice way to deal with this.
* Code that is CPU bound will run slower, some will argue that it won't but now that you don't use the Operating System scheduler to switch between request and instead has the event loop to call the functions it will be a bit slower due increased switching complexity and increased function calls, but this is indeed a minor point. Cutelyst gets a ~5-10% req/s loss in async mode.

Still I wasn't much convinced of the benefits of async, but it was because I never accounted about a key thing, the reason async can eventually handle more traffic is just because to handle a second simultaneous request you would need a second process, and well that's expensive.

But how much expensive?
Thinking about this I could not come to a different conclusion than that you can blame your programming language for that!

And yet you will find many people that argue that you can't say a programming language scales better than others, but in my opinion they are wrong.

Consider Cutelyst in C++ and Catalyst in Perl, each Catalyst process used to take around ~45MB for each process, while Cutelyst-WSGI with same feature set and a source code quite the same uses ~700KB (or ~1.5MB with uWSGI), what's the difference? The language. Why Cutelyst or even C++ scales better? Because you can have around 50 (or 20 with uWSGI) more process where Catalyst with Perl you could have only one.

And this brought me to my ultimate conclusion that scalability for those that promote async programming is all about RAM. Since most other popular web programming languages are also used to eat a lot of RAM. Now with async you can have a single process which isn't small but can handle more requests because it doesn't goes to sleep waiting for an external response.

Now because we use less RAM it doesn't mean async programming is bad, launching 1000 of Cutelyst-WSGI process will likely eat 300MB (or 1.5GB with uWSGI) which is good amount if you have some cheap cloud provider, and yet you can end up having 1000 process in sleep state doing nothing but waiting for a service to reply. An alternative is using threads, as they don't suffer from the memory copy on fork, they will eat around ~70MB (or ~300MB with uWSGI) but there is also an extra work to make sure things are thread safe. Still this is why Cutelyst does support async, tho at the moment I'm experimenting on a flexible API to easy the work.

Now, scalabilty isn't RAM usage, as you can see, but it's closely related.

My final point is that nor the web framework nor the programming language can make something 'scale' better by itself if the programmer doesn't have scalabilty in mind. There is a point where your async process will be limited by CPU, your spawned process/threads limited by RAM, and you will need to go a second server. This is where the programmer decisions will have the final word on how well it scales. Can it use a slave db? Does it use local files that can't be accessed concurrently or even on some form of network file system?

A possible formula could be:
Scalabilty = Performance * RAM usage * programmer factor

Assuming Cutelyst is very fast, RAM usage is really low, the programmer factor is what will determinate if your application scales or not (a zero programmer factor).

PS. Feel free to correct me if you disagrees with any of the above :)