For each service that defines a callback data type, we have a single callback handler. 

When we create the client side service implementation object, for example ( see the complete [example JSON service description](https://github.com/ppissias/xsrpcj-examples/blob/master/xsrpcj-simple/src/main/proto/service-desc.json)):

`PersonsClientService serverRef = new PersonsClientServiceImpl(serverHost, cbHandler);`

we pass a callback handler `cbHandler`. 

When we later invoke the service (that has also a callback data type):

`PersonNotificationRequest notificationRequest = ... ;`

`serverRef.notify(notificationRequest);`

any asynchronous replies sent by the server, as a result of the service invocation, will be handled by the callback handler we passed to the service implementation constructor. 

### Using multiple callback handlers

If you have a scenario that you want different callback handlers for each service invocation, then you need to create multiple instances of the service implementation, passing a different callback handler in each instance. 

`PersonsClientService serverRef1 = new PersonsClientServiceImpl(serverHost, cbHandler1);`

`PersonsClientService serverRef2 = new PersonsClientServiceImpl(serverHost, cbHandler2);`

However normally you do not need to do this, as the information in the callback data can contain an application specific id that can be used to identify the originator of the service call.

A different design choice would be to pass callback handler on each method invocation, however then we would need to have further semantics in order to unregister a callback handler when we no longer need it (i.e. something to indicate that we start a callback interaction and then we end a callback interaction). As with the current design we can have both a single or multiple callback handlers depending on the application design and keep it simple, it is considered the better choice. 

