See some tips and tricks that are useful when hacking on Firebug.
 
## Start Hacking
The first thing you want to usually do is cloning Firebug source code repository onto your local machine and run it. For this first step see detailed [instructions](https://github.com/firebug/firebug.next#hacking-on-firebugnext).

## Tracing Console
It's hard to debug a debugger and one thing that might help you a lot is our [Tracing Console](https://github.com/firebug/tracing-console) (also  Firefox extension). It displays various runtime logs coming from Firebug and allows to see what's happening under the hood.

Here is an example of a log that print a message into the Tracing Console:

    const { Trace, TraceError } = require("../core/trace.js").get(module.id);
    Trace.sysout("Hello from Firebug source code!");

Depeding on what's your path