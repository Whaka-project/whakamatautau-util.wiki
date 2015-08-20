### Source
* [Try.java]
* See package [whaka.util.function] for "dangerous functionals"

### About
`Try<R>` allows you to perform **try-catch-finally** operations in a functional manner. Type `<R>` of the class represents a type of the "result value" - an object provided by a dangerous operation, and used throughout the try.

## Usage
There're 3 factory methods allowing you to obtain an instance of the `Try`
* [`#run`](#run)
* [`#perform`](#perform)
* [`#withResource`](#withResource)

=====

### <a name="run"></a> `#run`
Static factory method `Try.run` allows you to perform a dangerous runnable operation in a safe manner. Consider an "oldschool" piece of code liek this:
```
try {
	writeFile();
	showSuccess();
} catch (IOException e) {
	e.printStackTrace();
} finally {
	closeFile();
}
```

Imagine method "writeFile" is declared like this: `void #writeFile() throws IOException`. Them the call to the method might be represented as an instance of the `DangerousRunnable<E>` from the [whaka.util.function] package:
```
DangerousRunnable<IOException> writeFile = () -> writeFile();
```

Then this runnable might be used with the `Try.run` method:
```
Try<Void> try = Try.run(writeFile);
```

Method `#run` safely performs the operation and creates an instance of the `Try<Void>` that either empty, or contains catched exception. (**Note:** result of `#run` is always has type `Void` and contains `null` as value, for runnable operation produces no result.) Instance of `Try` allows you to perform all sorts of operations to operate upon success or fail on an operation. The whole "oldschool" example can be rewritten like this:
```
Try.run(() -> writeFile())
	.onAnyResult((empty, e) -> closeFile())
	.onPerformSuccess(empty -> showSuccess())
	.onPerformFail(Exception::printStackTrace);
```

BiConsumer operation specified into the `#onAnyResult` method will be performed in any case, and will recieve both possible result and possible exception (**Note:** one of the arguments will **always** be `null`, for there's no way result and exception might coexist in a single try. But it is also possible that **both** arguments will be `null`, for example in case of successful runnable operation).

Consumer of the same type as try specified into the `#onPerformSuccess` will be performed only in case of a success, and will receive result of the performed operation (**Note:** result might be `null`, for example in case of successful runnable operation).

`Consumer<Exception>` specified into the `#onPerformFail` will be performed inly in case of a fail and will definitely receive an exception.

=====

### <a name="perform"></a> `#perform`

=====

### <a name="withResource"></a> `#withResource`

-----
### <span title="Fishing hook">Mātau</span>
[<img src="http://i.imgur.com/L67bKqr.jpg" alt="Mātau" width="500">](http://www.teara.govt.nz/en/te-hi-ika-maori-fishing)

[Try.java]: https://github.com/Whaka-project/whakamatautau-util/blob/master/src/main/java/org/whaka/util/Try.java "source: Try.java"
[whaka.util.function]: https://github.com/Whaka-project/whakamatautau-util/tree/master/src/main/java/org/whaka/util/function "package: org.whaka.util.function"