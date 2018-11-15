## Some history and context

.NET Regex are one of the [feature-richest](https://docs.microsoft.com/en-us/dotnet/standard/base-types/details-of-regular-expression-behavior#net-framework-engine-capabilities) regex engines around, with support for fancy things like balancing groups or conditional evaluations.

Like most regex engines in modern programming languages, they are built as NFA backtracking engines. The backtracking is necessary in order to implement captures, look-around and many of the other advanced features. While they are called "regular expressions", due to the additional features they [aren't always regular anymore](https://en.wikipedia.org/wiki/Regular_expression#Patterns_for_non-regular_languages) based on the definition.

The original regular expressions (such as described in compiler creation textbooks and papers) typically use a DFA-based approach. The great thing about the DFA approach is that the regex matching is a (O(n)) operation in terms of time (when n is the input length). The .NET (and other feature-rich backtracking engines) have an exponential worst-case time complexity, which can even be leveraged to perform [denial-of-service](https://en.wikipedia.org/wiki/ReDoS) attacks.

## Limitations of .NET regex

While the ReDoS problem is nasty, it is not a reason not to use the built-in regex engine of .NET (or other languages). In fact the problem can be mitigated in several ways; for instance by avoiding to run arbitrary regular expressions, by carefully writing the regular expressions with constructs that avoid or reduce the potential backtracking when matching input etc.

There are other important limitations however:

- *They are limited to .NET strings.* They cannot even be applied to a `IEnumerable<char>`, let alone on a letter type different from a `char`. This is fine for relatively small text fragments which are made of test in the Unicode Basic Multilingual Plane (BMP), but things get hairy with UTF-16 surrogates when addressing other planes. Therefore, creating patterns that match non-BMP Unicode is difficult. And matching anything else, such as byte patterns in a binary protocol, it not possible at all. In fact, they seem to [not even](http://faithlife.codes/blog/2008/07/net_regular_expressions_and_unicode/) support Unicode Level 1 compatibility as specified in the [Unicode Technical Standard #18: Unicode Regular Expressions](http://www.unicode.org/reports/tr18/#Introduction). The Sirius.RegularExpressions however target Level 2 support.
- *They are synchronous by design.* This means that they do not work with streams of data. The full stream needs to be read into a string residing in memory in order to perform operations. Doing async work, where data is processed when available, is not possible.
- *They make it hard to distinguish between matched alternations.* When building a lexer for some custom language, its very inefficient to test each pattern against an input in order to find which one matches. Assume we want to match an identifier or an integer number, e.g. `[a-z]+` and `[0-9]+`. This can be combined into a single regex using an alternation `[a-z]+|[0-9]+` - but the information which of these alternations has matched cannot be retrieved without some post-processing, even when using capturing groups.

## What Sirius.RegularExpressions contains

- An object model to describe data-invariant regular expressions (`RxNode<>`), including visitor pattern support
- Code to build a NFA from data-invariant regular expressions (implementing [Thompson's construction](https://en.wikipedia.org/wiki/Thompson%27s_construction))
- Code to build a DFA from a NFA
- Code to build an alphabet and translation table for a DFA, which can greatly reduce the number of single transitions between DFA states
- Support for tagging DFA states with a symbol ID, which allows to recognize the matched data based on the DFA state without separate data analysis
- Code to implement and run a push-based lexer based on a DFA which captures matched data and provides symbol information
- Object model to describe Unicode text regular expressions (`RegexExpression`), including visitor pattern support
- Code to convert a Unicode text regular expression to a data-invariant regular expression, which includes support for different flavors (e.g. Unicode and ECMA character classes; extendable), Unicode normalization forms (e.g. accented codepoints are matched both as single codepoint as well as combined codepoints), different input encoding schemes (UTF-8, UTF-16 and UTF-32; extendable), and case sensitivity
- Code for creating a compilable LINQ Expression of the DFA state machine, which allows to generate a self-contained delegate with no dependency on the DFA table
- Code for creating a compilable LINQ Expression of the alphabet translation
- A lexer and parser for parsing plain-text regular expressions into the Unicode text object model (`RegexLexer` and `RegexParser`)