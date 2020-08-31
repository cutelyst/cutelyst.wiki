Some hints on how to debug Cutelyst applications:

## Live debugging

> On Unix/Linux systems ALWAYS debug with `handle SIGPIPE nostop noprint pass` GDB option, this is because Qt disables SIGPIPE while writing to avoid crashing when possibly writing to a closed socket, without that option you might see a crash unrelated to your production crash.

* With GDB you can attach to a running process while it is running
* If on Unix/Linux you use `--reuse-port` you can start a server that runs alongside you main application meaning no downtime, bad gateway.