# Buffer2


`Buffer` objects are used for working with binary data. They can be used much like arrays, but are much more efficient since they only store bytes.


{{ constructors }}

```{js:class} Buffer()

Creates a new empty buffer.

:rtype: `Buffer`.

```
	var buffer = new mupdf.Buffer();

```{js:class} Buffer(data: string)

Creates a new Buffer initialized with string contents as UTF-8.

:arg data: `string`.

:rtype: `Buffer`.
```


```{js:class} Buffer(data: ArrayBuffer | Uint8Array)

Creates a new Buffer initialized with typed array contents.

:arg data: `ArrayBuffer` | `Uint8Array`.

:rtype: `Buffer`.

```
	let buffer = new mupdf.Buffer(fs.readFileSync("test.pdf"))


{{ instanceproperties }}

```{js:attribute} length

{{ onlymutoolrun }}

The number of bytes in the buffer. `Read-only`.
```


```{js:attribute} [n]

{{ onlymutoolrun }}

Read/write the byte at index 'n'. Will throw exceptions on out of bounds accesses.
```
	var byte = buffer[0];


{{ instancemethods }}

```{js:method} getLength()

Returns the number of bytes in the buffer.

:return: `number`.
```
        var length = buffer.getLength();


```{js:method} writeByte(byte:number)

Append a single byte to the end of the buffer.

:arg byte: `number`. The byte value. Only the least significant 8 bits of the value are appended to the buffer.

```
        buffer.writeByte(0x2a);


```{js:method} readByte(at:number)

Read the byte at the supplied index.

:arg at: `number`.

```
        buffer.readByte(0);


```{js:method} write(str: string)

Append string to the end of the buffer.

:arg str: `string`.

```
        buffer.write("hello world");

```{js:method} writeLine(str: string)

Append string to the end of the buffer ending with a newline.

:arg str: `string`.

```
        buffer.writeLine("a line");

```{js:method} writeBuffer(data: Buffer | ArrayBuffer | Uint8Array | string)

Append the contents of the `data` buffer to the end of the buffer.

:arg data: `Buffer` | `ArrayBuffer` | `Uint8Array` | `string`. Data buffer.

```
        buffer.writeBuffer(anotherBuffer);


```{js:method} slice(start: number, end: number)

Create a new buffer containing a (subset of) the data in this buffer. Start and end are offsets from the beginning of this buffer, and if negative from the end of this buffer.

:arg start: `number`. Start index.
:arg end: `number`. End index.

:return: `Buffer`.

```
        var buffer = new mupdf.Buffer();
        buffer.write("hello world"); // buffer contains "hello world"
        var newBuffer = buffer.slice(1, -1); // newBuffer contains "ello worl"


```{js:method} asUint8Array()

Returns the buffer as a `Uint8Array`.

:return: `Uint8Array`.

```
        var arr = buffer.asUint8Array();


```{js:method} asString()

Returns the buffer as a `string`.

:return: `string`.

```
        var str = buffer.asString();
