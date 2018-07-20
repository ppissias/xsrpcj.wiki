### This section explains a bit better the internal encoding of the messages going back and forth in xsrpcj

In our [service description](https://github.com/ppissias/xsrpcj-examples/blob/master/xsrpcj-simple/src/main/proto/service-desc.json) file, we define the messages (requests, replies and callback messages).

The on-the-wire encoding of these messages is defined by protocol buffers, as this is by default what we use to generate these data types.

For each server, xsrpcj generates a message container (such as the one here: [generated message container](https://github.com/ppissias/xsrpcj-examples/blob/master/xsrpcj-simple/src/main/proto/PersonsMessageContainer.proto) ) that can describes what message it contains. 

On top of this, a 32-bit packet length is added. 

So in summary each "rpc packet" going back and forth between the server and its clients consists of:

`|32-bit length header | [ message container [message] ]|`

**extending the protocol**

Having the message container containing a generic array of bytes as the message, allows easy extensions such as message compression and custom message encryption to be added if needed. We would just need to extend the message container to include this information (if the message is encrypted or compressed). 

**extending for supporting other languages**

It should be straightforward generating similar code for any programming language since the packet encoding is based on protocol buffers ( [ message container [message] ] ). The 32-bit header indicating the size of the rest of the packet is a big endian 32-bit signed two's complement integer (Java's default int encoding). 
