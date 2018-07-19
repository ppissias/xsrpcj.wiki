### This section explains a bit better the internal encoding of the messages going back and forth in xsrpcj

On our [service description](https://github.com/ppissias/xsrpcj-examples/blob/master/xsrpcj-simple/src/main/proto/service-desc.json) file, we define the messages (requests, replies and callback messages).

The on-the-wire encoding of these messages is defined by protocol buffers, as this is by default what we use to generate these data types.

For each server, xsrpcj generates a message container (such as the one here: [generated message container](https://github.com/ppissias/xsrpcj-examples/blob/master/xsrpcj-simple/src/main/proto/PersonsMessageContainer.proto) ) that can describes what message it contains. 

On top of this, 