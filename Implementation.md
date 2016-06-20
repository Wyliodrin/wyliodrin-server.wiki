# Architecture





# Technologies used
  * CMake
  * SWIG
  * Jansson
  * Strophe
  * Redis Pub/Sub
  * MessagePack
  * Fuse
  * Base64 (Ryan Martell's implementation)





# Reading the configuration files using Jansson





# XMPP communication using Strophe





# Virtual filesystem

As the source code and all related files are stored in the **Wyliodrin Cloud**, there must be a way for the files to be fetched on the board. This is accomplished using **FUSE**.

## What is FUSE

**FUSE** (Filesystem in Userspace) is an interface for userspace programs to export a filesystem to the Linux kernel.

A high level overview of how FUSE work is this: 
  * The virtual filesystem in mapped to mount point (directory in your filesystem). This mount point will be the root of the virtual filesystem.
  * The userspace program implements the behaviour of the virtual filesystem via 4 major operations:
    * **getattr** - returns the attributes (directory or regular file, access rights, size, etc.) for a given virtual path
    * **readdir** - returns the content (other directories and regular files) for a given virtual path of a directory
    * **read** - returns the content of a file
    * **open** - allows a file to be opened or not

## Files Protocol

The **Files Protocol** wrap these 4 operations in an XMPP exchange of messages between **Wyliodrin Cloud** and **wyliodrind** using the **files** tag. The **action** attribute correlate to the FUSE operations as follows:
  * **getattr** - **attributes**
  * **readdir** - **list**
  * **read** - **read**
  * **open** - there is no correspondent, all files are opened

![Files protocol](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_files.png)

In the **settings_{BOARDTYPE}.json** file, the **mount_file** entry points to the mount point location of the virtual filesystem and the **build_file** entry points to a path where the projects will be built. When the user wants to launch a project, the **Build Protocol** is triggered. In the XMPP message exchange of the **Build Protocol**, the **Wyliodrin Cloud** sends the **PROJECT_ID**. Using this info, the following copy command will be executed: `cp -rf {MOUNT_PATH}/{PROJECT_ID} {BUILD_PATH}`. This is the moment when the **Files Protocol** is triggered**. FUSE will trigger its 4 major operations. When an operation is triggers, an XMPP message is sent to the **Wyliodrin Cloud** requesting the needed info** and the program's execution is mutex locked using conditional variables. Once the **Wyliodrin Cloud**'s response is received, the execution is unlocked.

Bellow is an example of XMPP message exchange between **Cloud** and **wyliodrind**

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

If for some reason FUSE is not available, the files will be fetched from **Wyliodrin Cloud** via HTTPS. The address from where the files should be fetched is passed to **wyliodrind** via the **Build Protocol**.





# Log protocol

The user must be able to investigate the status of his board. For this purpose, the **Wyliodrin Cloud** provides such an investigation tool.

The logs are buffered and sent to the **Wyliodrin Cloud** periodically via HTTPS. The buffered is emptied after every call.

The logs are sent via a POST method at `https://{DOMAIN}/gadgets/logs/{JID}`. The body of the POST method is a JSON with a **str** key whose value is a string representing the logs. The logs are separated via '\n' and have the following format: [{LOG_LEVEL} {TIME}] {LOG_MESSAGE}]

Example of such a JSON:

```JSON
{"str":"[INFO: Sun Jun 19 12:46:05 2016] IP address: eth0 <192.168.1.7>"}
```

![Logs protocol](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_logs.png)

In order to see the sent logs, follow the indications in the figures bellow.

![Logs screenshot 1](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/wylio_ss_logs_1.png)

![Logs screenshot 1](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/wylio_ss_logs_2.png)






# Task Manager Protocol

The user must be able to investigate the processes running on the device. For this purpose, the **Wyliodrin Cloud** provides such an investigation tool.

![Logs screenshot 1](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/wylio_ss_tasks_1.png)

![Logs screenshot 1](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/wylio_ss_tasks_2.png)

![Logs screenshot 1](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_tasks.png)

## Protocol description

The messages exchange for this protocol are enclosed in the **ps** tag. This tag contains the **action** attribute whose value can be:
  * **send** - Start sending processes status.
    * Now processes status info will be sent periodically to the **Wyliodrin Cloud**.
    * The processes status info is wrapped in a **info** tag.
    * The **info** tag has nested a **ps** tag for every process running on the device.
    * The **ps** tag contains the **pid**, **cpu** (for cpu load), **mem** (for memory usage) and **name**.
  * **kill** - Kill processes whose pid is equal to the value of the **pid** attribute.
  * **stop** - Stop sending processes status info

## Example of XMPP message exchange between Cloud and wyliodrind

``` xml
<!-- RECEIVED: Send processes status request --> 
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/64a51eaa">
  <ps gadgetid="matei94_pie@wyliodrin.com" xmlns="wyliodrin" action="send" request="52"/>
</message> 

<!-- SENT: Processes status -->
<message to="Matei94@wyliodrin.com">
   <info xmlns="wyliodrin" data="ps">
      <ps pid="1" cpu="50" mem="1334" name="(systemd)"/>
      <ps pid="2" cpu="50" mem="0" name="(kthreadd)"/>
      <ps pid="3" cpu="50" mem="0" name="(ksoftirqd/0)"/>
      ...
   </info>
</message>

<!-- RECEIVED: Kill process with pid = 627 -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/64a51eaa">
	<ps pid="627" gadgetid="matei94_pie@wyliodrin.com" xmlns="wyliodrin" action="kill" request="52"/>
</message>

<!-- RECEIVED: Stop sending processes status -->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/64a51eaa">
	<ps gadgetid="matei94_pie@wyliodrin.com" xmlns="wyliodrin" action="stop" request="52"/>
</message>
```





# Shells

A user must have access to a regular shell in order to supplement the functional of the **Wyliodrin Cloud**. A regular shell is opened when the user request a normal shell, or when the user runs a project.

The **Shell Protocol** messages are wrapped in the **shells** tag. This tag has 7 action values:
  * **open** - Open a new shell with specified width and height. In device's answer will be an **response** attribute whose values can be **done** or **error**. In case that the response is done, the **shellid** attribute is also included, letting the **Wyliodrin Cloud** know what id has received the requested shell.
  * **keys** - Sent from **Wyliodrin Cloud** to the device when the user types something in the shell. Sent also from the device to **Wyliodrin Cloud** when the shell has some data in its output pipe.
  * **resize** - Shell resize request with specified width and height.
  * **disconnect** - This means that the user is no longer connected to the shell and the device shouldn't sent any more data as the user will not see it. This is sent when project is running and the user closes the project tab.
  * **close** - Close a shell.
  * **status** - Request status info about a project's shell. The response will include the **running** attribute whose value can be true or false according whether the device runs the project at the moment or not.
  * **poweroff** - Power off the device.

It is important for the projects to run independently of the connection status between the device and **Wyliodrin Cloud**. If for some reason the connection becomes unavailable, the project must continue to run. For this reason, all the messages involved in the **Shell Protocol** are exchanges between **wyliodrind** and **hypervisor** via two Redis Pub/Sub channel: **whypsrv** and **wsrvhyp**. The messages exchanged over these channels are wrapped using MessagePack.

**wyliodrind** is subscribed to **whypsrv** and the **hypervisor** publishes here the messages related to the **Shell Protocol**. The messages are retrieved by **wyliodrind**, converted from the MessagePack format into XMPP compliant messages and sent to the **Wyliodrin Cloud**.

**hypervisor** is subscribed to **wsrvhyp** and **wyliodrind** publishes here the messages received from the **Wyliodrin Cloud**. Prior to publishing, the messages are converted in MessagePack format.

![Files protocol](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_shell.png)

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

The building of projects is done via Makefiles. The Makefiles are created by the **Wyliodrin Cloud** and fetched by the device via the **Files Protocol**. Multiple makefiles are fetched, but only one is run depending on the device type (Raspberry Pi, Intel Edison, etc.).

The **Build Protocol** is triggered when the user click the box corresponding to one of his devices below the **Run application on** section. The messages sent in this protocol are wrapped in the **make** tag. The stdout and stderr messages obtained during the **make build** phase are sent to the **Wyliodrin Cloud**, the difference between the two being made via the **source** attribute.

The **action** key that comes inside the **make** tag comes can hold two values: **build** and **close**. The **build** action is accompanied by the **projectid** attribute that will be used by the **Files Protocol** to fetch the project's files and the **address** attribute that will be used to fetch the files on the device in case FUSE is not available.

![Files protocol](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_build.png)

## Example of XMPP message exchange between Cloud and wyliodrind

``` xml
<!-- RECEIVED Build request-->
<message to="matei94_pie@wyliodrin.com" from="matei94@wyliodrin.com/1411b713">
    <make projectid="1e0104f7-44c1-4840-bb0c-499d9eb20be6" gadgetid="matei94_pie@wyliodrin.com" xmlns="wyliodrin" address="https://projects.wyliodrin.com/projects/download/9aead5e2-057b-47be-b163-b075fbe1ee16" action="build" request="53"/>
</message> 

<!-- SENT: An stdout output message -->
<message to="Matei94@wyliodrin.com">
    <make source="stdout" xmlns="wyliodrin" response="working" action="build" request="53">
        Z2NjICAtZyAtV2FsbCAtSS91c3IvbG9jYWwvaW5jbHVkZSAtRFJBU1BCRVJSWVBJICAtREVNQkVEREVEPXJhc3BiZXJyeXBpICAtYyAtbyBtYWluLm8gbWFpbi5jCg==
    </make>
</message> 

<!-- SENT: An sterr output message -->
<message to="Matei94@wyliodrin.com">
    <make source="stderr" xmlns="wyliodrin" response="working" action="build" request="53">
        bWFpbi5jOiBJbiBmdW5jdGlvbiAnbWFpbic6Cg==
    </make>
</message> 

<!-- SEND: Other stdout and/or stderr messages -->
<!-- All the stdout and agregated messages form the Base64 Encoding of the build output messages. Example:
Verifying Project
gcc  -g -Wall -I/usr/local/include -DRASPBERRYPI  -DEMBEDDED=raspberrypi  -c -o main.o main.c
main.c: In function 'main':
main.c:7:3: error: parameter 'i' is initialized
   int i = 0;
   ^
main.c:8:3: error: expected declaration specifiers before 'while'
   while(environ[i]) {
   ^
main.c:11:3: error: expected declaration specifiers before 'return'
   return 0;
   ^
main.c:12:1: error: expected declaration specifiers before '}' token
 }
 ^
main.c:7:7: error: declaration for parameter 'i' but no such parameter
   int i = 0;
       ^
main.c:12:1: error: expected '{' at end of input
 }
 ^
main.c:12:1: warning: control reaches end of non-void function [-Wreturn-type]
 }
 ^
make: *** [main.o] Error 1
<builtin>: recipe for target 'main.o' failed
Project has errors
-->

<!-- SENT: The response to the build request -->
<message to="Matei94@wyliodrin.com">
    <make code="512" xmlns="wyliodrin" response="done" action="build" request="53"/>
</message> 
```





# Communication protocol

One cool feature of Wyliodrin is that a device can send messages to other devices. The messages are filtered using labels.

The **Communication Protocol** happens between two devices. The messages that this protocol covers are wrapped in the **communication** tag. The protocol is to be analyzed from the perspective of the **Sender** and the **Receiver**.

  * The **Receiver** runs a program that waits for incoming messages. This is done using the **On message** block. He must set a handler function that will be triggered when a message with the specified label appears.
  * The **Sender** runs a program that sends a message to another device with a specified label. This message is passed from the running program to **wyliodrind** via a Redis Pub/Sub channel named **communication_server:{LABEL}**. The message is a JSON object with the **id** field containing the jid of the receiver and the **data** field containing the message.
  * **wyliodrind** is subscribe to the **communication_server:*** pattern. It gets the message and sends it via XMPP to the intended receiver. The label is put in the **port** attribute of the **communication** tag and the data is Base64 encoded.
  * The XMPP message is received by the **wyliodrind** daemon of the intended receiver. The message is packed in JSON format and sent to the **communication_client:{LABEL}** Redis Pub/Sub channel. The **{LABEL}** is the **port** value of the XMPP message.
  * The JSON message is received by the receiver's running program and calls the handler specified previously.

``` xml
3) "communication_server:greeting"
4) {"data": "Hello", "id": "matei94_pie@wyliodrin.com"}

<!-- SEND: Communication message to B -->
<message to="matei94_pieB@wyliodrin.com">
	<communication port="greeting" xmlns="wyliodrin">IkhlbGxvIg==</communication>
</message> 

<!-- RECEIVED: Message from A -->
<message to="matei94_pieB@wyliodrin.com" from="matei94_pieA@wyliodrin.com/c2b0c909">
	<communication port="greeting" xmlns="wyliodrin">
		IkhlbGxvIg==
	</communication>
</message> 

3) "communication_client:greeting"
4) {"from": "matei94_pie@wyliodrin.com/c2b0c909", "data": "Hello"}
```

![Files protocol](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_communication.png)





# Sensor Data

Another cool feature of **Wyliodrin** is that the user is able to see sensor data in a Dashboard. This means that the device can pick up data using different sensor and send it to the **Wyliodrin Cloud** in order to be displayed in a nice graph.

The project that runs on the board calls the **Send signal** method with the signal name and value. This method will push the signal values in JSON format in a Redis list named **{PROJECTID}**. After the push, the program will publish on the **wyliodrin** Redis Pub/Sub channel the value **signal:{PROJECTID}** in order to let **wyliodrind** know that there are some signals for the project with the id equals to **{PROJECTID}** that needs to be sent to the **Wyliodrin Cloud**. Now **wyliodrind** fetches the data from the **{PROJECTID}** list, packs it in JSON format and sends it to the **Wyliodrin Cloud** via HTTPS.

![Files protocol](https://raw.githubusercontent.com/Wyliodrin/wyliodrin-server/master/docs/images/protocol_signal.png)

```
http://wyliodrin.com/signals/send

{
  "projectid": "51de9855-37fd-421d-86bc-ed9ee1ffabfa",
  "gadgetid": "matei94_pie@wyliodrin.com",
  "userid": "0ad465cc-3b9f-4484-b54f-13b54d349fe0",
  "data": [
    {
      "timestamp": 1466347407.8789999,
      "signals": {
        "signal3": 100.0
      }
    }
  ],
  "session": "65"
}
```




# Wifi configuration