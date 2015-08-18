### Source
* [DoubleMath.java]
* [Floating-Point Arithmetic]

### About
Class provides static utility methods to perform simple numerical operations on double value. For example, direct double comparison is not safe, so double values need to be compared with a delta. This class provides methods for common check and compare operations.

### General idea
> Rounding error is inherent in floating-point computation

Doubles cannot be compared directly. Common solution is to use epsilon (delta) to compare two doubles with some acceptable difference. This class calculates this epsilon dynamically based on the number of digits _before_ decimal point.

Class contains a constant named `MAXIMUM_DEFAULT_DECIMALS`. This number represents maximum digits _after_ the decimal point, considered as significant - currently it's `14`. Any number less than `10.0` is significant up to the 14th digit after the point, so number `1.2` will be rounded to the 14th decimal, and number `0.00012` will also be rounded to the 14th decimal. But with each digit added before decimal point - one significant digit will be cut from the end. So number `10.2` will be rounded to the 13th digit after the point, and number `365.12` will be rounded to the 12th digit after the point. Any number with more than 14 digits _before_ decimal point will be rounded to the 0th decimal (to the integer value).

So the basic idea is that only first `15` digits of a number are significant for any `x` where `|x| < 1e15`. As a result lowest processable number is `1e-14`, for `#round(1e-15)` returns `0.0`.

=========================================
#### <span title="Counting">Ngā Tau</span>
[<img src="http://i.imgur.com/QtMQzJf.jpg" alt="Ngā Tau" width="300">](http://www.maori.cl/learn/numbers.htm)

[DoubleMath.java]: https://github.com/vantuz-subhuman/whakamatautau-util/blob/master/src/main/java/org/whaka/util/DoubleMath.java "source: DoubleMath.java"
[Floating-Point Arithmetic]: http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html "What Every Computer Scientist Should Know About Floating-Point Arithmetic"