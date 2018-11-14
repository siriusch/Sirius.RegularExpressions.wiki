## Invariant `RxNode<>`

- *Accept:* Assign a symbol ID to the state at the end of the subexpression match.
- *Alternation:* Match left or right subexpression.
- *Concatenation:* Match left followed by right subexpression.
- *Empty:* Match nothing.
- *Match:* Match a set of inputs.
- *Quantified:* Repetition min..max times of the subexpression match (Optional = 0..1, Kleene = 0..n, Any = 1..n, or arbitrary repetitions).

## Unicode text `RegexExpression`

- *Accept:* Assign a symbol ID to the state at the end of the subexpression match.
- *Alternation:* Match left or right subexpression.
- *Concatenation:* Match left followed by right subexpression.
- *Empty:* Match nothing.
- *MatchSet:* Match a set of input Codepoints (e.g. static set, by class, by Unicode name).
- *MatchGrapheme:* Match an input Grapheme (may consist of multiple Codepoints!).
- *Quantified:* Repetition min..max times of the subexpression match (Optional = 0..1, Kleene = 0..n, Any = 1..n, or arbitrary repetitions). 
- *CaseGroup:* Group with explicit case-sensitivity (true/false) for the subexpression. 

## Parser `RegexParser`

The syntax is kept as close to the .NET regex syntax as possible in order to reduce confusion.

- `(` `)` Group (since DFA groups never capture, there is not explicit non-capturing group).
- `(?i:` `)` Case-insensitive group.
- `(?-i:` `)` Case-sensitive group.
- Literal characters match directly (concatenated).
- `[` `]` Character set, supports ranges and escapes.
- `[^` `]` Negated character set, supports ranges and escapes.
- `{name}` Named character set (provided by by `IRangeSetProvider<>`; this is an extension to the common syntax).
- `.` Match any input (exact behavior defined by `IRangeSetProvider<>` passed into NFA construction).
- `\s` / `\S` Match whitespace / negated (exact behavior defined by `IRangeSetProvider<>`).
- `\w` / `\W` Match word characters / negated (exact behavior defined by `IRangeSetProvider<>`).
- `\d` / `\D` Match digit / negated (exact behavior defined by `IRangeSetProvider<>`).
- `\xHH` / `\uHHHH` / `\UHHHHHHHH` Match character denoted by hex code (2 / 4 / 8 hex characters).
- `\p{L}` / `\P{L}` Match Unicode category / negated (provided by `IRangeSetProvider<>`).
- `\.` Escaped character match.
- `|` Alternation.
- `?` Optional (0 or 1) occurences of preceding match.
- `*` Kleene (0 or more) occurences of preceding match.
- `+` Any (1 or more) occurences of preceding match.
- `{min}` Exactly min (integer) occurences of preceding match.
- `{min,}` At least min (integer) occurences of preceding match.
- `{min,max}` Between min (integer) and max (integer) occurences of preceding match.
- `    ` Whitespace, customizable behavior (to optionally ignore pattern literal whitespace).
- `/` Forward-slash, customizable behavior (for instance to detect `/` as end of an embedded expression).