# Architecture
# Technologies used
  * CMake
  * Jansson
  * Strophe
  * Redis Pub/Sub
  * MessagePack
  * Fuse
  * Base64 (Ryan Martell's implementation)

# Reading the configuration files using Jansson
# XMPP communication using Strophe
# Virtual filesystem using FUSE protocol
# Log protocol
# Processes status protocol
# Shell protocol

## Example of XMPP message exchange between Cloud and wyliodrind

``` xml
<!-- RECEIVED Open Shell Request -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com">
  <shells xmlns="wyliodrin" gadgetid="matei94_pie@wyliodrin.com" request="42" action="open" height="21" width="90" />
</message>

<!-- SENT Open Shell Response -->
<!-- The device can hold multiple open shell, so it tells the cloud that the shell it requested to open has the shellid equal to 0 -->
<message from="matei94_pie@wyliodrin.com" to="matei94@wyliodrin.com">
  <shells xmlns="wyliodrin" request="42" action="open" response="done" shellid="0" running="false" />
</message>

<!-- SENT Text to display in the shell -->
<!-- In this example the prompt in sent. The Base64 decoded text is: ]0;pi@raspberrypi: ~[01;32mpi@raspberrypi[00m:[01;34m~ $[00m -->
<!-- The unreadable characters are used for text coloring. The promt is: pi@raspberrypi:~ $ -->
<message from="matei94_pie@wyliodrin.com" to="matei94@wyliodrin.com">  
  <shells xmlns="wyliodrin" request="42" action="keys" shellid="0">
    G10wO3BpQHJhc3BiZXJyeXBpOiB+BxtbMDE7MzJtcGlAcmFzcGJlcnJ5cGkbWzAwbTobWzAxOzM0bX4gJBtbMDBtIA==
  </shells>
</message>

<!-- RECEIVED Shell Resize Request -->
<!-- Note that from the original size of 21 x 90, the shell is now resized to 25 x 96 -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1a6675bb">
  <shells xmlns="wyliodrin" gadgetid="matei94_pie@wyliodrin.com" request="42" action="resize" shellid="0" width="96" height="25" />
</message>

<!-- RECEIVED Close Request -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1a6675bb">
  <shells xmlns="wyliodrin" gadgetid="matei94_pie@wyliodrin.com" request="42" action="close" shellid="0" />
</message>

<!-- SENT Close Response -->
<!-- The shell with the shellid equal to 0 was closed successfully with code 0 -->
<message from="matei94_pie@wyliodrin.com" to="matei94@wyliodrin.com">
  <shells xmlns="wyliodrin" request="42" action="close" shellid="0" code="0"/>
</message>
```

# Build protocol
# Communication protocol
# Signals handling protocol
# Wifi configuration