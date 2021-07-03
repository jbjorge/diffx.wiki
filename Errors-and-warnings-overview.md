# Errors and warnings overview

## core-10
If `setState()` returns a `Promise`, an onDone handler (and optionally an onError handler) is required to do any state changes.

Yes:
```javascript
setState(
    'reason',
    async () => {
        state1.counter++;
        var value = await fetchSomeData();
        return (value % 3 === 0) ? 'hello' : 'howdy';
    },
    value => state1.greeting = value, // <-- onDone handler
    error => state1.errors.push(error.message) // <-- onError handler
);
```

No:
```javascript
setState(
    'reason',
    async () => {
        state1.counter++;
        var value = await fetchSomeData();
        return (value % 3 === 0) ? 'hello' : 'howdy';
    }
)
```

## core-11
State can not be manipulated outside of `setState()`.

Yes:
```javascript
setState('reason', () => state1.counter++);

setState(
    'reason',
    () => Promise.resolve(state1.counter + 1),
    newCount => state1.counter = newCount
)
```

No:
```javascript
state1.counter++;
state1.counter = state1.counter + 1;
```
export const stateChangedWithoutSetState = '[diffx] State was changed outside of .setState().\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-11';

export const stateChangedInPromise = '[diffx] setState() returned a promise that changed the state after setState finished running.\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-12';

export const missingWatchCallbacks = '[diffx] No callback specified for watchState(_, Options). Options.onChanged and/or Options.onEachChange needs to be assigned a callback function.\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-13';

export const duplicateNamespace = namespace => `[diffx] The state "${namespace}" already exists.` +
	"\ncreateState() should only be called once per namespace." +
	"\nIf you meant to replace the state, use replaceState() instead." +
	"\nIf you are running in a development environment, use setDiffxOptions({ devtools: true })." +
	"\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-14";

export const replacingStateForNamespace = namespace => `[diffx] Replacing the state for "${namespace}".\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-15`;

export const missingReason = '[diffx] setState(reason, mutatorFunc) - reason must be a string.\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-16';

export const missingMutatorFunc = '[diffx] setState(reason, mutatorFunc) - mutatorFunc must be a function.\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-17';

export const pausedStateMessage = reason => `[diffx] State is paused, skipped processing of "${reason}".\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-18`;

export const missingOnErrorHandler = '[diffx] setStateAsync() threw an error, but no error handler was provided.\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-19\nThe error was:';