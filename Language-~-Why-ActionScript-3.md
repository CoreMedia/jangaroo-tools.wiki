h1. Why ActionScript 3 for JavaScript Programming in the Large?

[Old documentation](http://www.jangaroo.net/documentation/language/rationale.html)

ActionScript and JavaScript are quite similar and were about to be consolidated and standardized as [ECMAScript 4][1]. The designated successor of JavaScript 1.x, implementing ECMAScript 4, is called [JavaScript 2][2]. Our first, more straight-forward approach was to implement an JavaScript 2-to-JavaScript compiler. But several trends made us rethink this approach:

1.  Because of [Flex][3] becoming really popular, tool support for AS3 is far better than for ES4 / JS2. This helps Jangaroo a lot, as we cannot and do not want to build all needed development tools on our own.
2.  There was no mutual consent in the ECMAScript committee and thus the next ECMAScript standard will not be fully compatible with ActionScript 3 ("[ECMAScript Harmony][4]"). On the one hand, it will contain many new language constructs *not* part of AS3, on the other hand, important AS3 language features like packages will *not* be part of ECMAScript for the time being.
3.  There is another project, [Mascara][5], that concentrates on implementing ECMAScript 4, but without the focus on "programming in the large".

When having to decide, we thus chose to be compatible with [ActionScript 3][6] rather than ECMAScript 4 / JavaScript 2. We consider "programming in the large" the main missing feature of today's JavaScript, and ECMAScript has decided to drop packages. ActionScript 3, however, has proven to offer all necessary features.

 [1]: http://www.ecmascript.org/
 [2]: https://developer.mozilla.org/presentations/xtech2006/javascript/
 [3]: http://www.adobe.com/de/products/flex/
 [4]: http://ejohn.org/blog/ecmascript-harmony/
 [5]: http://ecmascript4.com/
 [6]: http://livedocs.adobe.com/flash/9.0/ActionScriptLangRefV3/  