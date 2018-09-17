Tranquil uses `java.util.logging.Logger` so it will either play nicely with your current logging solution or there will be a bridge to allow it to do so (e.g. [jul-to-slf4j](https://www.slf4j.org/legacy.html)).

The ANTLR listeners are _very_ verbose so they log at `FINEST` level. In the unlikely event that you want to see the log output from the listeners you could ...

* Use `java.util.logging` with a handler having `level = FINEST`. There's an example of this logging configuration committed to the [test tree](https://github.com/glytching/tranquil/blob/master/src/test/resources/logging.properties). 
* Configure a bridge to whatever logging subsystem you use and configure that subsystem to emit events from `io.github.glytching.tranquil.ql.TranquilLoggingListener` at whatever your logging subsystem's equivalent of `FINEST` is (e.g. `TRACE`). 