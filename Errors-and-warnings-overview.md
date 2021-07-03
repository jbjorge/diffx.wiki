# Errors and warnings overview

## core-10

If `setState()` returns a `Promise`, an onDone handler (and optionally an onError handler) is required to do any state
changes.

Yes:

```javascript
setState(
    'reason',
    async () => {
        state1.counter++;
        const value = await fetchSomeData();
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
        const value = await fetchSomeData();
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

## core-12

If `setState()` returns a `Promise`, an `onDone` handler needs to be provided to further change the state after the
promise has resolved (while still in the same `setState` context).

Yes:

```javascript
setState(
    'reason',
    async () => {
        state1.counter++;
        const value = await fetchSomeData();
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
        const value = await fetchSomeData();
        state1.greeting = (value % 3 === 0) ? 'hello' : 'howdy';
    }
)
```

```javascript
setState(
    'reason',
    async () => {
        state1.counter++;
        const value = await fetchSomeData();
        state1.requestCount++; // <-- state changed after await
        return (value % 3 === 0) ? 'hello' : 'howdy';
    },
    value => state1.greeting = value, // <-- onDone handler
    error => state1.errors.push(error.message) // <-- onError handler
)
```

## core-13

A call has been made to `watchState(_, options)` without providing a callback for when state changes.

* `options` - options object which describes how to watch the state
    * An error will be thrown if both `onChanged` and `onEachChange` are `undefined` (one of them needs to be set).

## core-14

Namespaces must be unique. When Diffx stores your state it does so by having an object with all state in, where
the `namespace` is used as the key, and the state is the value.

```javascript
createState('myUniqueNamespace', { a: 1 });
createState('my other unique namespace', { b: 1 });

// Diffx will internally store the above as
const rootState = {
    myUniqueNamespace: { a: 1 },
    'my other unique namespace': { b: 1 }
}
```

If createState is called again with the same `namespace`, Diffx will throw an error.  
If you are developing in e.g. React, the hot reload of the code will automatically call `createState` with the same
namespace again. To avoid throwing, use `setDiffxOptions({ devtools: true })`.

## core-15

export const replacingStateForNamespace = namespace
=> `[diffx] Replacing the state for "${namespace}".\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-15`
;

export const missingReason = '[diffx] setState(reason, mutatorFunc) - reason must be a string.\nhttps:
//github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-16';

export const missingMutatorFunc = '[diffx] setState(reason, mutatorFunc) - mutatorFunc must be a function.\nhttps:
//github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-17';

export const pausedStateMessage = reason
=> `[diffx] State is paused, skipped processing of "${reason}".\nhttps://github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-18`
;

export const missingOnErrorHandler = '[diffx] setStateAsync() threw an error, but no error handler was provided.\nhttps:
//github.com/jbjorge/diffx/wiki/Errors-and-warnings-overview#core-19\nThe error was:';