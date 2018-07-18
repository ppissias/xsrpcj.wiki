**xsrpcj has been written with performance in mind**, it uses a simple and efficient communication model natively on top of sockets. 

As part of the [example applications](https://github.com/ppissias/xsrpcj-examples), a performance comparison test has been done with [Grpc java](https://github.com/grpc/grpc-java), the native RPC implementation for protocol buffers. 

You can run the performance tests on your reference machine, in principle the results are as follows:

* for small data interactions xsrpcj performs at least 50% faster. Many small data interactions bring out the processing delays of the framework itself. In this scenario xsrpcj performs very well in comparison. 
* for large data interactions xsrpcj performs marginally faster. Here the framework delays are dwarfed by the network delays, which is the dominant factor in large data interactions. 

as said in its title, xsrpcj is an extra small and **ultra fast** RPC implementation

