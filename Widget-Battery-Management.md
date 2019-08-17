To ensure that widgets cannot affect battery life significantly, all JavaScript execution and rendering is paused whilst each widget is offscreen. 

This needs to be taken into consideration in your widgets' code. For example, long running timers will only 'count down' when the widget is visible to the user. It is advisable that you make use of the provided [JavaScript events](https://github.com/Matchstic/Xen-HTML/wiki/Widget-JavaScript-Events) to do any necessary work when your widget becomes visible again.

