The default communication is UART(Serial), with also Micro USB type B supported. The default
configuration parameters of PiFinger UART is as follow:

* Baud rate: 115200
* Parity: NO
* Data bits: 8
* Stop bit: 1

<b>Can be changed to:</b>

* Baud rate: 9600 / 19200 / 38400 / 57600 / 115200
* Parity: NO
* Data bits: 8
* Stop bit: 1

## Protocol Format

The communication protocol format is in simply string form and it is case-sensitive.
Host sends command string to Device, all the command string is enclosed by `<C>` and
`</C>`, and Device responds with string enclosed by `<R>` and `</R>`.

#### Basic response string:

* OK_String: ``<R>OK</R>``
* NG_String: ``<R>NG</R>``
* FINISHED_String: ``<R>FINISHED</R>``
* PASS_String: ``<R>PASS</R>``, ``<R>PASS_0</R>`` or ``<R>PASS_1</R>``
* FAIL_String: ``<R>FAIL</R>``
* OK_String: ``<R>OK</R>``
* INFO_String: ``<R>W=(width),H=(height)</R>``

The (width) and (height) from "INFO String" are the width and height of fingerprint image dimension.

## Command String

### 1. Register Fingerprint

Command string: ``<C>RegisterFingerprint</C>``

Host requests Device to register fingerprint, it will overwrite the stored registered fingerprint. It will
register more fingerprints one by one up to 24 fingerprints at most, each one needs to enroll 3 times to do it.

<b> Basic response string: </b>

* OK_String: ``<R>OK</R>``
* NG_String: ``<R>NG</R>``

<b> Device 's response: </b>

1. Return OK_String
2. Device outputs fingerprint enroll and remove instructions to user
3. Return FINISHED_String when registration is complete

User can reset Device at any time when the registered fingerprint ID is stored. 

### 2. Register One Fingerprint

<b>Command string:</b> ``<C>RegisterOneFp=xxx</C>``

"xxx" is the index to register fingerprint, and index 0 means the first registered fingerprint.
Host requests Device to register one fingerprint, it will overwrite the stored registered
fingerprint with the same index. Each registration needs to enroll 3 times to do it.

<b>Device 's response:</b>

1. Device outputs fingerprint enroll and remove instructions to user
2. Return FINISHED_String when registration is complete, return FAIL_String if enroll is not well enough

### 3. Compare Fingerprint

<b>Command string:</b> ``<C>CompareFingerprint</C>``

Host requests Device to compare fingerprint. If there is no registered fingerprint, Device returns NG_
String, otherwise it will act as below:

1. Return OK_String
2. Device outputs fingerprint enroll and remove instructions to user
3. If compare fails, it return FAIL_String

If compare succeeds, it returns:
``<R>PASS_0</R>`` <= It matches with the first registered fingerprint.
``<R>PASS_1</R>`` <= It matches with the second registered fingerprint.
And so on.

### 4. Query Fingerprint Information

<b>Command string:</b> ``<C>FpImageInformation</C>``

Host queries Device for the fingerprint image dimension, Device returns INFO_String, for example:
``<R>W=300,H=600</R>``

It means the fingerprint image is 300 pixels in width and 600 pixels in height. The image is a 8-bit gray image.

### 5. Scan and Upload Fingerprint Image

<b>Command string:</b> ``<C>ScanFpImage</C>``

Host requests Device to scan fingerprint image and send to Host, Device returns NG_String if it does not
support this command, otherwise it will respond as below:

1. Return OK_String
2. Device outputs fingerprint enroll and remove instructions to user
3. Device enclose image binary data by <I> and </I> and send to Host

### 6. Check Number of Registered Fingerprint

Command string: ``<C>CheckRegisteredNo</C>``

Device returns this value by ``<R>`` and ``</R>``, for example:

``<R>0<R>`` It means there is no registered fingerprint.
``<R>2<R>`` It means there are 2 registered fingerprints.
``<R>10<R>`` It means there are 10 registered fingerprints.

### 7. Set Baudrate
Command string: ``<C>Baudrate=(baudrate)</C>``

* ``<C>Baudrate=9600</C>`` <= Set baudrate as 9600,N,8,1
* ``<C>Baudrate=19200</C>`` <= Set baudrate as 19200,N,8,1
* ``<C>Baudrate=38400</C>`` <= Set baudrate as 38400,N,8,1
* ``<C>Baudrate=57600</C>`` <= Set baudrate as 57600,N,8,1
* ``<C>Baudrate=115200</C>`` <= Set baudrate as 115200,N,8,1

If the baud value is not supported, Device will have no response, for example, PiFinger will not respond to
<C>Baudrate=20000</C>. If the setting value is supported, Device returns OK_String to change baudrate
accordingly, and then Device will reset itself to run from beginning. Device will keep this new baudrate until being changed again.

### 8. Clear Registered Fingerprint

Command string: ``<C>ClearRegisteredFp</C>``

Device clear all registered fingerprints and the returns OK_String.

### 9. Clear One Fingerprint
Command string: ``<C>ClearOneFp=xxx</C>``

Device clear the registered fingerprint with index "xxx"(ID of registered Fingerprint) and the returns OK_String or FAIL_String. Index 0
means the first registered fingerprint.
