<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.diagnostics.stream



## **PROTOCOLS**

## Source {#Source}
*Defined in [fuchsia.diagnostics.stream/source.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/source.fidl;l=28)*

<p>A component with records for the Diagnostics system to retrieve.</p>
<p>To record diagnostics, a component allocates a VMO and begins writing records into the buffer,
incrementing a header value after each write to inform readers how much of the buffer has been
filled.</p>
<p>If any retrievers are connected, the <code>Source</code> sends them <code>OnBufferInit</code> events for each
diagnostic buffer created.</p>
<p>When the buffer fills, the <code>Source</code> sends <code>OnBufferDone</code> to the retrievers, and will wait for
all notified retrievers to reply with <code>RetireBuffer</code> when they have finished reading from the
buffer.</p>
<p>When all readers of the buffer have finished, the <code>Source</code> may recycle the buffer by zeroing it
and sending <code>OnBufferInit</code> again to connected retrievers.</p>
<p>Once a <code>Source</code> has sent <code>OnBufferDone</code> to a retriever, it is up to the <code>Source</code> to handle new
records that are generated while the retriever drains the buffer. Double buffering is
recommended to prevent excessive blocking, but this protocol does not mandate a specific
approach to handling records generated while buffers are full.</p>


### OnBufferDone {#Source.OnBufferDone}

<p>Asks the connected retriever to finish working with <code>buffer</code>, usually because the <code>Source</code>
does not intend to write further records.</p>




#### Response {#Source.OnBufferDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>

### OnBufferInit {#Source.OnBufferInit}

<p>Notifies the connected retriever of a new stream buffer. Should be emitted as soon as each
buffer is (re)initialized.</p>
<p><code>latest</code> should be read-only.</p>




#### Response {#Source.OnBufferInit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>latest</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### RetireBuffer {#Source.RetireBuffer}

<p>Notifies the <code>Source</code> that the retriever is done reading from the buffer. If the <code>Source</code>
wishes it should zero the buffer's contents and recycle it for future records. Buffers must
be re-sent via <code>OnBufferInit</code> after they're zeroed.</p>


#### Request {#Source.RetireBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Argument  {#Argument data-text="Argument"}
*Defined in [fuchsia.diagnostics.stream/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/record.fidl;l=33)*

<p>A named key-value pair in the diagnostic record.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Argument.name">
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>The name of the argument.</p>

</td>
            <td>No default</td>
        </tr><tr id="Argument.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a></code>
            </td>
            <td><p>The value of the argument.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Record  {#Record data-text="Record"}
*Defined in [fuchsia.diagnostics.stream/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/record.fidl;l=22)*

<p>A record in the diagnostic stream.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Record.timestamp">
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The monotonic time at which the record was generated.</p>

</td>
            <td>No default</td>
        </tr><tr id="Record.severity">
            <td><code>severity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Severity'>Severity</a></code>
            </td>
            <td><p>Severity of the record.</p>

</td>
            <td>No default</td>
        </tr><tr id="Record.arguments">
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Argument'>Argument</a>&gt;[15]</code>
            </td>
            <td><p>The key-value pairs which make up this record.</p>

</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Value [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Value data-text="Value"}
*Defined in [fuchsia.diagnostics.stream/record.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/record.fidl;l=42)*

<p>An argument value which can be one of several types.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Value.signed_int">
            <td>1</td>
            <td><code>signed_int</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>A signed integral argument.</p>

</td>
        </tr><tr id="Value.unsigned_int">
            <td>2</td>
            <td><code>unsigned_int</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An unsigned integral argument.</p>

</td>
        </tr><tr id="Value.floating">
            <td>3</td>
            <td><code>floating</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>A double-precision floating-point argument.</p>

</td>
        </tr><tr id="Value.text">
            <td>4</td>
            <td><code>text</code></td>
            <td>
                <code>string[32768]</code>
            </td>
            <td><p>A UTF8 text argument.</p>

</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ARGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/record.fidl;l=11">MAX_ARGS</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of arguments that can be encoded per record, as specified by the tracing format:</p>
<p>https://fuchsia.dev/fuchsia-src/development/tracing/trace-format#arguments</p>

</td>
        </tr>
    <tr id="MAX_ARG_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/record.fidl;l=15">MAX_ARG_NAME_LENGTH</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A small(ish) limit on the length of argument names is used because argument names are expected
to be used repeatedly, many times.</p>

</td>
        </tr>
    <tr id="MAX_TEXT_ARG_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.stream/record.fidl;l=18">MAX_TEXT_ARG_LENGTH</a></td>
            <td>
                    <code>32768</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum string length which we can encode into the tracing format.</p>

</td>
        </tr>
    
</table>



