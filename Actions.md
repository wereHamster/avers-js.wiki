Actions describe the ways how a [Handle](Handle) can be modified. You don't dispatch actions directly. They are emitted when you use one of the public API functions which need to modify the [Handle](Handle).


#### attachNetworkRequest(entity)

Attach a network request to the entity on whose behalf it was initiated.


#### reportNetworkFailure(entity, err)

A network request has failed (server responded with 4xx or 5xx). Attach the error to the entity.


#### resolveEditable(objId, json)

Initialize the content of an Editable with a valid JSON response.


#### captureChanges(objId, ops)




#### prepareLocalChanges(objId)
#### applyServerResponse(objId)
#### restoreLocalChanges(objId)
#### updateObjectCollection(collectionName)
#### resetObjectCollection(collectionName)
#### resolveStatic(ns, key)