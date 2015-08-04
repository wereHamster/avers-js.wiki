The Avers Handle manages and caches all your Avers Objects (Editable, Static, Ephemeral) and
collections. Usually you'll have one handle in your whole application. For testing though
you may choose to create a fresh handle for each test to keep them isolated.

All properties on the Handle should be considered private. To access the data use one of the
many functions (e.g. `lookupEditable`, `staticValue`, ...).

The Handle abstracts interaction with the outside world. To create a new Handle you have
to supply it with callbacks which it uses to send network requests, access the clock etc.

One important configuration detail is the `infoTable`. That is a map from object type to
Avers object constructor. It tells Avers how to parse JSON into proper JavaScript classes.


#### Example

```javascript
// Define a 'Account' object type.
class Account {
    login : string;
}
Avers.definePrimitive(Account, 'login', '');

// Create an info table with the mapping from 'acconut'
// to the Account type.
let infoTable = new Map();
infoTable.set('account', Account);

let aversH = new Avers.Handle
    ( '//example.com/api/'
    , window.fetch.bind(window.fetch)
    , window.performance.now.bind(window.performance)
    , infoTable
    );
    
Avers.lookupEditable<Account>(aversH, 'some-223-account-id').fmap(accountE => {
    return accountE.content.login;
}).get();
```
