## The meaning of push and pull

The .NET regex are synchronous, and can only be used on strings in memory. This unfortunately does not work well for streams of data. The .NET regex "randomly" *pulls* its data from the string.

In contrast to this, when processing a stream (or `IEnumerable<>`) of data, it would be better to *push* data into the state machine, so that the amount and frequency of data supplied to the regular expression processor is controlled by the caller. 

The state of the DFA can be captured easily; it's just the ID of the current DFA state. Therefore very little state information needs to be kept for processing DFA-based regular expressions asynchronously, allowing to process incoming data as it arrives with little buffering required (and the ability to detect errors early).

## Push lexer

The lexer implementation in Sirius.RegularExpressions works with a state machine with the following signature:

```cs
SymbolId? ProcessStateMachine(ref Id<DfaState<TInput>> state, TInput input)
```

The state must be initialized to the DFA start state (usually `0`). It then processes one input after the other until it reaches either an accept or reject state, at which time it wither yields the lexed token or throws a lexical error.

## Backtracking

It's however a bit more complicated than that, and there are still situations where backtracking may be required, even through the regular expression is matched linearly. This happens because the regex is greedy and when some symbols have common parts, for instance a reserved word like `if` and an identifier `[a-z]+` (could be `i`).

After matching the `i` in this example, the lexer gets the symbol ID for *identifier*, but it does not yet know if there is a `f` following, in which case it would be the symbol ID for *if*. Therefore, it has to remember the symbol and position and wait for more data.

If the next input is not an alpha, the *identifier* has to be yielded, and the parser resets its state and processes the new input. If the input is a `f` however, the symbol `if` is returned by the state machine but again more data is needed to determine if that is indeed the symbol to yield. If another alpha comes in, it will switch back to *identifier*, otherwise it will yield *if* and start over.

So far there has been no backtracking involved. But assuming two symbols for integers and floating-point numbers, e.g. `[0-9]+` and `[0-9]+\.[0-9]+` as patterns, the lexer may get in a situation where backtracking is required. After the input of `123.`, the current symbol is *integer* for the first 3 characters; it will only become a *float* if another digit is received as next input. If that is not the case, a *integer* must be yielded and the lexer has to start over at `.`, not the last input received, which is a backtracking operation.

## Buffering

To do this, the lexer works with a FIFO buffer made up of a linked list of reasonably-sized chunks of data which can be garbage-collected as soon as no-one references a chunk anymore. It keeps a reference to the buffer at the last reset position, and as soon as a token is yielded it advances the reference to the position after the token.

Unless a single token is very long, there will be only one or two active data buffers, so that very little memory is required even for long streams of data despite the need for buffering in order to enable said backtracking and also data capture when creating tokens.