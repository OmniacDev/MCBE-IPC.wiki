Say we have a pack that handles IPC invokes, that looks something like this:
```js
// Pack 1
import IPC from 'ipc'

IPC.handle('get_time', () => { // IPC.handle(channel: string, listener: (...args: any[]) => any): void
  return Date.now()
})
```

We can see here that the handle is returning a `number`.

However, if we were to call invoke with this channel, the return type would be `any`, instead of `number`:
```js
// Pack 2
import IPC from 'ipc'

IPC.invoke('get_time').then(result => { // IPC.invoke(channel: string, ...args: any[]): Promise<any>
  console.log(result)
})
```

This can become confusing for developers if they are expecting certain values from the functions, which aren't being displayed correctly.

To fix this, we can define types in the `ipc.d.ts` file for our invoke and handle functions:
```ts
// ipc.d.ts
// ...
    /** Sends an `invoke` message through IPC, and expects a result asynchronously. */
    function invoke(channel: string, ...args: any[]): Promise<any>;

    function invoke(channel: 'get_time'): Promise<number>; // Define types for 'get_time'

    /** Adds a handler for an `invoke` IPC. This handler will be called whenever `invoke(channel, ...args)` is called */
    function handle(channel: string, listener: (...args: any[]) => any): void;

    function handle(channel: 'get_time', listener: () => number): void; // Define types for 'get_time'
// ...
```

If we now look at our code again, we should see the correct types displayed for the functions:
```js
// Pack 1
import IPC from 'ipc'

IPC.handle('get_time', () => { // IPC.handle(channel: 'get_time', listener: () => number): void
  return Date.now()
})
```
```js
// Pack 2
import IPC from 'ipc'

IPC.invoke('get_time').then(result => { // IPC.invoke(channel: 'get_time'): Promise<number>
  console.log(result)
})
```