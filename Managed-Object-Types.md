Avers has three basic types of objects which it manages:

 - `Editable<T>`: An object whose content is fetched as a whole but parts
   of which can be edited selectively. These changes are submitted in small
   patches to the server.
 - `Static<T>`: An object which doesn't change once it is fetched from
   the server. 
 - `Ephemeral<T>`: An object which has a limited lifetime on the client.
   Once it expires the object becomes stale and is fetched again.

`Static<T>` can be viewed as a special case of `Ephemeral<T>` with an infinite
lifetime. Though internally the two are completely independent.

Both `Static<T>` and `Ephemeral<T>` have a similar API. First you need to define
a template for a value. It includes a unique identifier (pair of namespace + key),
and a function which provides means to fetch the value from the server. It's up
to you how you implement the fetching. You can use XHR, the new `fetch` API,
WebSockets, etc. This template is considered read-only, Avers will not modify
the object (you can `Object.freeze` it).

To extract the value from either, use the `staticValue` or `ephemeralValue`
functions. Both functions take the Avers Handle and use it to cache the actual
value and additional bookkeeping metadata. Those are the only functions you
can use to interact with the objects.

The namespace allows multiple independent parts of your application use
the same Avers Handle without interfering with each other. You are
encouraged to use a `Symbol` as the namespace, and keep the symbol
private to the part of the application which needs it.


```javascript
function fetchNumber(): Promise<number> {
    return Promise.resolve(42);
}

let ns = Symbol('yourNamespace');

let template = new Static<number>(ns, 'testNumber', fetchNumber);

let value = staticValue(aversH, template).get(-1);
```

In case of an `Ephemeral` the fetch function must return an object with `value` and `expiresAt`
properties. This gives you control over the expiration / caching behavior. In case
of a HTTP resource you could for example extract the expiration date from
the `Cache-Control` header.

```javascript
function fetchMyEph(): Promise<{ value: number, expiresAt: number }> {
    return fetch('/...').then(res => {
        return { value     : res.body
               , expiresAt : extractExpirationDate(res.headers)
               };
    });
}
```


### Use cases

#### Client version
 
In a Single Page Application (SPA) you want to notify
   users when you deploy a new version so they can reload the application.
   You store a plaintext or JSON file with the project version and other
   information on the server, and define a Ephemeral object with a lifetime
   of a few minutes. You also include the version in the application itself,
   to have a reference to compare against. When the Ephemeral value changes
   you can test if the version on the server is newer than the one currently
   running. In that case you notify the user and tell him to reload the app.

```javascript
let clientVersionE = new Avers.Ephemeral(ns, 'version', () => {
    return fetch('/version').then(res => {
        return { value     : res.body
               , expiresAt : Date.now() + 5 * 60 * 1000
               };
    });
});

// ...

let clientVersion = Avers.ephemeralValue(aversH, clientVersionE).get(undefined);
if (clientVersion !== runningApp.clientVersion) {
    alert('New client was deployed, please reload the application.');
}
```

#### Help pages

Help pages can be considered static, because they don't change
once they are loaded on the client.

```javascript
function lookupHelpArticle(name: string): Computation<T> {
    let s = new Avers.Static(ns, 'help:' + name, () => {
        fetch('/static/help/' + name + '.md');
    });
 
    return Avers.staticValue<T>(h, s);
});
```

#### Server status, health, response time, and other metrics

Those values change quite often. If polling is not efficient, you can
use WebSocket to push the data to the client and manually update either
an Ephemeral or Static value. Ephemeral makes more sense because then
you have automatic fallback to polling.

```javascript
let serverLatencyE = new Avers.Ephemeral(ns, 'serverLatency', () => {
    return fetch('/serverLatency').then(res => {
        return { value     : res.body
               , expiresAt : Date.now() + 60 * 1000
               };
    });
});

websocket.on(..., (latency) => {
    Avers.resolveEphemeral(h, serverLatencyE,
        latency, Date.now() + 60 * 1000);
});
```
