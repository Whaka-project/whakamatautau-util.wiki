### [[Try]]#run
![](http://i.imgur.com/Oi1vYrG.jpg)  
Static factory method `Try.run` allows you to perform a dangerous runnable operation in a safe manner. Consider an "oldschool" piece of code liek this:
```
try {
	TryTest.writeFile();
	TryTest.showSuccess();
} catch (IOException e) {
	e.printStackTrace();
} finally {
	TryTest.closeFile();
}
```

Imagine method "writeFile" is declared like this: `void #writeFile() throws IOException`. Then the call to the method might be represented as an instance of the `DangerousRunnable<E>` from the [whaka.util.function] package:
```
DangerousRunnable<IOException> writeFile = TryTest::writeFile;
```

Then this runnable might be used with the `Try.run` method:
```
Try<Void> try = Try.run(writeFile);
```

Method `#run` safely performs the operation and creates an instance of the `Try<Void>` that either empty, or contains catched exception. (**Note:** result of `#run` is always has type `Void` and contains `null` as value, for runnable operation produces no result.) Instance of `Try` allows you to perform all sorts of operations to operate upon success or fail on an operation. The whole "oldschool" example can be rewritten like this:
```
Try.run(TryTest::writeFile)
	.onPerformSuccess(empty -> showSuccess())
	.onPerformFail(Exception::printStackTrace)
	.onAnyResult((empty, e) -> closeFile());
```

Consumer of the same type as try specified into the `#onPerformSuccess` will be performed only in case of a success, and will receive result of the performed operation (**Note:** result might be `null`, for example in case of successful runnable operation).

`Consumer<Exception>` specified into the `#onPerformFail` will be performed inly in case of a fail and will definitely receive an exception.

BiConsumer operation specified into the `#onAnyResult` method will be performed in any case, and will recieve both possible result and possible exception (**Note:** one of the arguments will **always** be `null`, for there's no way result and exception might coexist in a single try. But it is also possible that **both** arguments will be `null`, for example in case of successful runnable operation).