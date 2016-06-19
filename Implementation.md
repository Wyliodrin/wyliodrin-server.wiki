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

## Example of XMPP message exchange between Cloud and wyliodrind

``` xml
<!-- SEND Get attributes for a project path -->
<!-- 1e0104f7-44c1-4840-bb0c-499d9eb20be6 is a project id -->
<message to="Matei94@wyliodrin.com">
  <files xmlns="wyliodrin" path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6" action="attributes" />
</message>


<!-- RECEIVE Directory attributes -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1a6675bb">
  <files xmlns="wyliodrin" path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6" size="4096" type="directory" action="attributes" error="0" />
</message>


<!-- SEND Get directory listing -->
<message to="Matei94@wyliodrin.com">
  <files xmlns="wyliodrin" path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6" action="list" />
</message>


<!-- RECEIVE Directory listing -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1a6675bb">
  <files xmlns="wyliodrin" path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6" action="list" error="0">
    <file filename="Makefile.arduinogalileo" size="524" />
    <file filename="Makefile.beagleboneblack" size="451" />
    <file filename="Makefile.edison" size="500" />
    <file filename="Makefile.raspberrypi" size="526" />
    <file filename="Makefile.server" size="492" />
    <file filename="Makefile.udooneo" size="486" />
    <file filename="license.txt" size="7732" />
    <file filename="main.c" size="164" />
    <file filename="widgets.json" size="326" />
  </files>
</message>

<!-- SEND Get attributes for main.c -->
<message to="Matei94@wyliodrin.com">
  <files path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6/main.c" xmlns="wyliodrin" action="attributes"/>
</message>

<!-- RECEIVE Attributes for main.c -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1a6675bb">
  <files path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6/main.c" xmlns="wyliodrin" size="164" type="file" action="attributes" error="0"/>
</message>

<!-- SEND Read content of main.c -->
SEND READ: <message to="Matei94@wyliodrin.com"><files path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6/main.c" xmlns="wyliodrin" action="read"/></message>

<!-- RECEIVE Content of main.c -->
<!-- The content inside the files tag is the Base64Encoding of the following C source code:
#include <unistd.h>
#include <stdio.h>

extern char **environ;

int main() {
  int i = 0;
  while(environ[i]) {
    printf("%s\n", environ[i++]);
  }
  return 0;
}
-->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1a6675bb">
  <files length="164" path="/1e0104f7-44c1-4840-bb0c-499d9eb20be6/main.c" xmlns="wyliodrin" action="read" error="0">
    I2luY2x1ZGUgPHVuaXN0ZC5oPgojaW5jbHVkZSA8c3RkaW8uaD4KCmV4dGVybiBjaGFyICoqZW52aXJvbjsKCmludCBtYWluKCkgewogIGludCBpID0gMDsKICB3aGlsZShlbnZpcm9uW2ldKSB7CiAgICBwcmludGYoIiVzXG4iLCBlbnZpcm9uW2krK10pOwogIH0KICByZXR1cm4gMDsKfQo=
  </files>
</message>

<!-- Same flow is followed for the rest of the files listed in the project's directory -->
```

## Alternative to FUSE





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