# Introduction

This wiki compiles all the results of running the test262 suite inside a browser (Firefox) as web-platform-tests.

Each test is run in 4 different agents:

* IFrame
* Window
* DedicatedWorker
* SharedWorker

Each test from test262 suite is generally run in strict and non-strict semantics, unless a test flag indicates otherwise. That means that in most cases each test is run under 8 different contexts.

In addition to wrapping the tests as web-platform-test it was necessary to implement test262 semantics, specified in https://github.com/tc39/test262/blob/master/INTERPRETING.md.

## Environment

* **Browser**: Firefox Nightly v60.0a1 (2018-01-26)
* **OS**: Ubuntu 17.04

## Results

The test262 suite is grouped in 5 big blocks:

* AnnexB
* Built-ins.
* Harness.
* Intl402.
* Language.

All the blocks are ported except for the 'harness' which is used to verify test262 harnessing code is correct.

### IFrame

These are the results of the tests when run as an IFrame:

* [annexB](http://github.com/dpino/web-platform-tests/wiki/annexb)
* [built-ins](http://github.com/dpino/web-platform-tests/wiki/built-ins)
* [intl402](http://github.com/dpino/web-platform-tests/wiki/intl402)
* [language](http://github.com/dpino/web-platform-tests/wiki/language)

Each page contains a list with all the failing tests grouped by error message. It's expected that test returning the same error message failed due to the same reason. For each of this error message, the first failing test in the group is tested in detail, to determine whether the error is due to some issue porting the test or it's the expected result considering the testing environment.

The 'language' and 'built-ins' blocks are the blocks with more failing tests. Most of the times the errors are due to the lack of support of certain features in the target browser (BigInt, Float64Array, , etc). A small number of tests fail to either an issue in the test or in the browser. For instance, there are tests that fail in the target browser but pass in Google Chrome.

At the of each page results, it's commented whether there are difference in strict mode.

The IFrame results are used as a baseline for all the other agents.

# Window

These are the results of the tests when run in a separated Window:

* [annexB-window](http://github.com/dpino/web-platform-tests/wiki/annexb-window)
* [built-ins-window](http://github.com/dpino/web-platform-tests/wiki/built-ins-window)
* [intl402-window](http://github.com/dpino/web-platform-tests/wiki/intl402-window)
* [language-window](http://github.com/dpino/web-platform-tests/wiki/language-window)

The test results only contain the differences regarding IFrame.

# Worker

These are the results of the tests when run as a DedicatedWorker:

* [annexB-worker](http://github.com/dpino/web-platform-tests/wiki/annexb-worker)
* [built-ins-worker](http://github.com/dpino/web-platform-tests/wiki/built-ins-worker)
* [intl402-worker](http://github.com/dpino/web-platform-tests/wiki/intl402-worker)
* [language-worker](http://github.com/dpino/web-platform-tests/wiki/language-worker)

The test results only contain the differences regarding IFrame.

In the case of a DedicatedWorker much more tests fail that in the IFrame and Window cases. Part of the reason is the difficulty of implementing some of the test262 semantics. Test262's tests require the following host defined functions:

* **createRealm**. Realms are not supported natively on browsers yet. However, they can be polyfill using an IFrame. That's how it's done for the IFrame and Window agent case. Since Workers cannot access the DOM it's not possible to provide a Realm shim using IFrames.
* **detachArrayBuffer**. This operation can be emulated via GlobalScope.postMessage but workers only have access to WorkerScope.postMessage.
* **evalScript**. The implementation of this operation requires creating a new `script` element and append it to the DOM. Since Workers don't have access to the DOM, it's not possible to implement this operation.
* **IsHTMLDDA**. The operation should return `document.all`, which requires access to the DOM.

So far, the importer is still running these tests for Workers although these functions cannot be implemented in this context. One more suitable solution could be to blacklist tests containing these operations for the Workers case.

Another issue with Workers results is that some of them are reported as failed showing up a message related with SharedWorkers. This is apparently an issue of running the test in a batch. When these tests reported as failed are run individually they run OK.

# SharedWorker

These are the results of the tests when run as a DedicatedWorker:

* [annexB-shared-worker](http://github.com/dpino/web-platform-tests/wiki/annexb-shared-worker)
* [built-ins-shared-worker](http://github.com/dpino/web-platform-tests/wiki/built-ins-shared-worker)
* [intl402-shared-worker](http://github.com/dpino/web-platform-tests/wiki/intl402-shared-worker)
* [language-shared-worker](http://github.com/dpino/web-platform-tests/wiki/language-shared-worker)

The test results only contain the differences regarding IFrame.

## Test data & scripts

The test results data was obtained by running a script that runs all the tests for the discussed blocks: annexB, built-ins, intl402 and language. 

* Dataset: [wpt-test262-results.tar.gz](https://people.igalia.com/dpino/wpt/wpt-test262-results.tar.gz).
* Script that runs all the tests: [run-all.sh](https://gist.github.com/dpino/421396231b43188661d8d47b554f0e75).
* Script that builds a report for an agent from a a test output: [make-report.pl](https://gist.github.com/dpino/dce311222234e6504546fda1d9ab938e)

## Comparison with Test262-Web-Runner

Test262-Web-Runner (https://github.com/bakkot/test262-web-runner) is another project that runs the test262 suite inside a web browser. Unlike web-platform-tests it lacks tooling for collecting results and reporting. In addition, it only runs the tests in an IFrame agent. On the other hand, it's an useful and informative tool and useful guideline to compare to.

Test262-Web-Runner:

| Block     | Success | Total | Failed |
|-----------|---------|-------|--------|
| AnnexB    | 977     | 1003  | 26     |
| Built-ins | 12743   | 13446 | 703    |
| Language  | 13917   | 14822 | 905    |
| Intl402   | 231     | 236   | 5      |

WPT's test262 (IFrame):

| Block     | Success | Total | Failed |
|-----------|---------|-------|--------|
| AnnexB    | 1000    | 1003  | 3      |
| Built-ins | 12824   | 13446 | 622    |
| Language  | 14223   | 14822 | 599    |
| Intl402   | 231     | 236   | 5      |

## Agent tests

As part of the test262 suite, there are a series of tests that use the JavaScript shell agent abstraction. These tests are a total of 14:

```
wait/did-timeout.js
wait/good-views.js
wait/nan-timeout.js
wait/negative-timeout.js
wait/no-spurious-wakeup.js
wait/was-woken.js
wake/wake-all.js
wake/wake-all-on-loc.js
wake/wake-in-order.js
wake/wake-nan.js
wake/wake-negative.js
wake/wake-one.js
wake/wake-two.js
wake/wake-zero.js
```

The agent abstraction differs significantly from the browser's Workers API. On discussions with Lars Hansen, he commented he was on the way of changing the current agent API for a new one that resembles much more to the browser's Workers API.

Since the current agent API will eventually get outdated, what I did instead was rewrite these tests using the new API proposed by Lars. That allowed me to learn what are the rough edges that still need to be polished to make these tests ready to be consumed by a browser without change.

One I rewrote the tests and test them by running them in Firefox, I import them as any of the other tests. Still I rewrote custom harnessing code for handling these tests are they need to handle some particularities and in certain aspects are less complex than the rest of the tests.

The tests cover the following scenarios:

* Frame -> DedicatedWorker.
* Window -> DedicatedWorker.
* DedicatedWorker -> DedicatedWorker.
* SharedWorker -> DedicatedWorker.

Initially, I aimed to replace the generic agent Worker for a SharedWorker and a ServiceWorker, but I found several cons. In one hand all these tests pass a SharedArrayBuffer between one agent and another. A SharedWorker cannot received a SharedArrayBuffer, so the test launch an Exception a soon as the host agent sends a postMessage to the SharedWorker. As for the ServiceWorker scenario, at this moment ServiceWorkers cannot instantiate Workers (in addition, Chrome do not allow the creation of a Worker from a Worker9). On the other hand, ServiceWorkers cannot be created on the fly so the original source code of the test would need to be reconsider.