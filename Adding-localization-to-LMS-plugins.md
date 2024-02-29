The **strings.txt** file in the plugin folder contains all localizable strings. Once you're done **testing** the plugin with your translated strings, just create a **pull request on GitHub**.<br>
* Please try not to use the [**single**](https://www.fileformat.info/info/unicode/char/27/index.htm) quote character (apostrophe) or the [**double**](https://www.fileformat.info/info/unicode/char/0022/index.htm) quote character (quotation mark) in your translated strings. They could cause problems. You can use the [*right single quotation mark*](https://www.fileformat.info/info/unicode/char/2019/index.htm) or the [*double quotation mark*](https://www.fileformat.info/info/unicode/char/201d/index.htm) instead. And if possible, avoid (special) characters that are used as [**metacharacters**](https://en.wikipedia.org/wiki/Metacharacter) in programming languages (Perl), regex or SQLite.

* It's probably not a bad idea to keep the translated strings roughly as long as the original ones.<br>

* Some of these strings are supposed to be used with different UIs: my tests usually cover the LMS *default* skin, *Material* skin, 
*piCorePlayer* (or any other jivelite player like *SqueezePlay*) and maybe some ip3k player like *Boom* if applicable.

* If you find *(multiple) blank lines* in the **strings.txt** file, please leave them as they are. I use them to visually delineate different parts.
