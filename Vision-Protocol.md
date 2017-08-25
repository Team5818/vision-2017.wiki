The vision server and client use a simple protocol written for protobuf, stored [here](https://github.com/Team5818/vision-client-2017/blob/master/src/main/proto/packet.proto).

Basically, the server and client exchange `SimplePacket`s, which each contain an associated message.

### Client Messaging

A message from the client can either be a `Signal` or a `SetFrameType`.

`Signal` either tells the server to switch to the other feed (camera), or to disconnect this client.

`SetFrameType` tells the server to switch to the provided frame type.

### Server Messaging

A message from the server can only be a `Frame`. This message contains a JPEG image.
