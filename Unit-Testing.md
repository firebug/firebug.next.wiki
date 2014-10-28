Learn how to write unit tests for Firebug code base.

## Running Firebug Test Suite
The first thing you want to do before implementing a new test is setup the test environment and run the existing test suite to make sure all up and running.

1. git clone https://github.com/firebug/firebug.next.git
2. Make sure you have an updated copy of [Firefox Nightly](https://nightly.mozilla.org/) installed.
3. Make sure you have npm & jpm installed. Read [instructions](https://github.com/firebug/firebug.next#hacking-on-firebugnext).
4. Install Firebug's dependencies by running `npm install` in the source directory (created in step 1).
5. Run tests using `jpm test-b nightly -v` in the source directory.
