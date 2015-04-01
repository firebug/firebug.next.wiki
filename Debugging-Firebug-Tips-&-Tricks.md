See some tips and tricks that are useful when hacking on Firebug.
 
## Start Hacking
The first thing you want to usually do is cloning Firebug source code repository onto your local machine and run it. For this first step see detailed [instructions](https://github.com/firebug/firebug.next#hacking-on-firebugnext). Note that you need to run Firebug.next with [Firefox Nightly](https://nightly.mozilla.org/) at the moment.

## Tracing Console
It's hard to debug a debugger and one thing that might help you a lot is our [Tracing Console](https://github.com/firebug/tracing-console) (also Firefox extension, [download xpi](http://getfirebug.com/releases/fbtrace/3.0/)). It displays various runtime logs coming from Firebug and allows to see what's happening under the hood.

Here is an example of a log that print a message into the Tracing Console:

    const { Trace, TraceError } = require("../core/trace.js").get(module.id);
    Trace.sysout("Hello from Firebug source code!");

If you want to make logs in the tracing console more visible append `!!!` at the begging of the log message. The log will be automatically highlighted. 

## Automate Startup Sequence
Hacking on Firebug often include a lot of browser restarts and repeated manual actions like opening a page and the toolbox. These actions can be automated in `lib/debug/startup` module.

Set `extensions.firebug@software.joehewitt.com.debugStartup` preference to true if you want to have the toolbox opened (+ a test page) by default after Firefox starts. 

## DOM Inspector
[DOM Inspector](https://addons.mozilla.org/en-US/firefox/addon/dom-inspector-6622/) is Firefox extension that helps developers to inspect user interface markup. You might want to use it together with [Element Inspector](https://addons.mozilla.org/en-US/firefox/addon/element-inspector/) that allows to Shift-RightClick any element to open it in DOM Inspector quickly. 

## Browser Toolbox

The Browser Toolbox is a built-in debugger which allows to debug the Chrome code (i.e. the UI of Firefox, not Google Chrome). An option has to be toggled to be able to open it, as explained [here](https://developer.mozilla.org/en-US/docs/Tools/Browser_Toolbox).

To open it, press the Alt key and select`Tools -> Web Developer -> Browser Toolbox` (or use the `Alt-twe` shortcut). This built-in Firefox feature allows complex inspection of the UI. It's a little slower to launch, but provides more detailed info. 

Set the following pref to `false` to avoid the prompt for connection every time the browser toolbox is opened.

`devtools.debugger.prompt-connection`

## Browser Content Toolbox
If you want to debug JavaScript running within a child process use Browser Content Toolbox: `Tools -> Web Developer -> Browser Toolbox` (you need to have e10s enabled in the Preferences).
