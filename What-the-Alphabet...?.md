Sirius.RegularExpressions provides support for an "Alphabet" which reduces the number of state transitions between DFA states. Here's the how and why.

## DFA transitions for ASCII, UTF-16 and UTF-32

The origin of regular expressions dates far back, in a time when characters usually where 7-bit ASCII. Each DFA state could therefore have at most 128 (or 256 when dealing with 8-bit codepages) transitions. This was (and is) still plenty of space required to keep a full DFA table around for any reasonably complex regular expression DFA. Different approaches have been taken in order to implement more compact DFA tables, such as only keeping a dictionary of the states which are not going to the reject state, or using fancy bitmaps etc.

When going to UTF-16, the situation gets worse, we now have 65536 transitions per state. And with UTF-32 codepoints we have a potential of 1'114'112 transitions per state...

Only tracking the meaningful (non-reject) transitions works pretty well though as long as the characters to be matched are not too many. However, character classes such as `\p{L}` are heavy (126'989 accoring to the [Unicode Derived Core Properties](https://www.unicode.org/Public/11.0.0/ucd/DerivedCoreProperties.txt) list), and some constructs such as the catch-all `.` or negated classes like `\S` are even worse.

## Creating an alternative alphabet

Typically, the same groups of inputs are always present in transitions. Let's do some simple example: we want to match anything built from Unicode Alphabetic Codepoints, e.g. `\p{L}+`, and we assume that we have UTF-32 Codepoints as input (so we don't need to take care of surrogates). As noted above, there are some 126'989 distinct Codepoints which will all lead to the same next DFA state after the initial DFA state.

We could therefore greatly simplify the DFA transitions greatly by using an alternative alphabet with two letters only: "Alphabetic" and "everything else". The number of DFA states and their relationship remains the same. We just need an upstream translation of the UTF-32 Codepoint to the alternative alphabet, then we only need a DFA tables with two transitions per state.

This concept can be generalized by analyzing all transitions and building a map of transition characters which are always used together, and assign each of these to one letter of our alternative alphabet. The resulting alphabet has typically a letter count which is only a small fraction of the original possible inputs.

## Keeping track of the input

The consequence of using the alternative alphabet however is that information is lost at the translation step. Therefore, if the actually matched input is essential, it needs to be recorded before applying the translation, so that it can be produced again after running the state machine to an accept state.

## Implementation

Creating the alternative alphabet is implemented in the `AlphabetBuilder<>` class. It does its work in the invariant object model (e.g. `RxNode<>`), so that the NFA and DFA creation processes already benefit from the small alphabet.

The output is a `RxNode<LetterId>` object tree which has the same "shape" as the input object tree, and a translation table (exposed as `IDictionary<LetterId, RangeSet<TInput>>`).