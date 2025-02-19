The **strings.txt** file in the plugin folder contains all localizable strings.<br>Once you're done **testing** the plugin with your translated strings, create a ***pull request*** for the **plugin GitHub repository**.<br>

* ⚠️ Make sure that there's a `tab` _before_ **and** _after_ the ISO language code (e.g. EN for English, FR for French)! Otherwise, (some) strings will produce a parsing error.

* Please do `not shorten the translation`, i.e. do not omit important information. Since some of these strings are supposed to be used with different UIs (LMS *default* skin, *Material* skin, 
*piCorePlayer*, *SqueezePlay*, or ip3k players like *Boom*), it's probably a good idea to _keep the translated strings roughly as long as the original ones_.

* If you find *(multiple) blank lines* in the **strings.txt** file, please leave them as they are. I use them to visually delineate different parts.

* Do a `test` run: replace the *strings.txt* of the plugin with your new version, restart the server and check the server log for (parsing) errors.

* Avoid potentially _problematic characters_:<br>
    - Try not to use the [**double**](https://www.fileformat.info/info/unicode/char/0022/index.htm) quote character (quotation mark) in your translated strings. You can use the [*double quotation mark*](https://www.fileformat.info/info/unicode/char/201d/index.htm) instead. If the [**single**](https://www.fileformat.info/info/unicode/char/27/index.htm) quote character (apostrophe) causes problems, use the [*right single quotation mark*](https://www.fileformat.info/info/unicode/char/2019/index.htm).<br>
    - Avoid (special) characters that are used as [**metacharacters**](https://en.wikipedia.org/wiki/Metacharacter) in Perl, regex, SQLite, Javascript or HTML.

* Even if there are already other localizations, always use the English (EN) localization as the source for your translation.

* Please take your time, esp. if there are many strings to translate. You can use regex or AI to find (spelling) errors before you submit.
