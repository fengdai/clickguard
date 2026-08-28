ClickGuard
===========

A tiny library used to avoid multiple rapid clicks on Views.
Just:
```java
ClickGuard.guard(button);
```

## How it works

ClickGuard works with a time-based watch timer. It wraps the view's existing `OnClickListener`, and every time a click is allowed it starts a watch period (1000ms by default; configurable with `ClickGuard.newGuard(long)`). While the watch period is active, further clicks on the guarded view(s) are ignored until it ends. Multiple views guarded by one `ClickGuard` are watched together, so a click on any of them blocks the rest.

Because this is a time-window approach rather than disabling the view or intercepting touch events, set the watch period to at least the time your click handler needs to finish; clicks arriving before the timer expires are dropped.

Alternative project: [mocha](https://github.com/fengdai/mocha).

License
=======

    Copyright 2015 Feng Dai

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
