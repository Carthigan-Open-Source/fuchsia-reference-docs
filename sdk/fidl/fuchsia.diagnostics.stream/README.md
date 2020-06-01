[TOC]

# fuchsia.diagnostics.stream


## **PROTOCOLS**

## Source {#Source}
*Defined in [fuchsia.diagnostics.stream/source.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/source.fidl#29)*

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

### OnBufferInit {#OnBufferInit}

<p>Notifies the connected retriever of a new stream buffer. Should be emitted as soon as each
buffer is (re)initialized.</p>
<p><code>latest</code> should be read-only.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>latest</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>

### OnBufferDone {#OnBufferDone}

<p>Asks the connected retriever to finish working with <code>buffer</code>, usually because the <code>Source</code>
does not intend to write further records.</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>

### RetireBuffer {#RetireBuffer}

<p>Notifies the <code>Source</code> that the retriever is done reading from the buffer. If the <code>Source</code>
wishes it should zero the buffer's contents and recycle it for future records. Buffers must
be re-sent via <code>OnBufferInit</code> after they're zeroed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
        </tr></table>



### RegisterInterest {#RegisterInterest}

<p>Notifies the component of interest in a subset of diagnostic records.</p>
<p>Before the component receives this request it should filter according to a default interest
specifier.</p>
<p>After receiving this message components begin writing records according to the new
specifier. <code>Source</code> components must be prepared to handle multiple client connections,
and may filter records according to the union of all interest specifiers. Clients may
receive records outside the scope of their interest.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>desired</code></td>
            <td>
                <code><a class='link' href='#Interest'>Interest</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Record {#Record}
*Defined in [fuchsia.diagnostics.stream/record.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/record.fidl#22)*

<p>A record in the diagnostic stream.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The monotonic time at which the record was generated.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>severity</code></td>
            <td>
                <code><a class='link' href='#Severity'>Severity</a></code>
            </td>
            <td><p>Severity of the record.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Argument'>Argument</a>&gt;[15]</code>
            </td>
            <td><p>The key-value pairs which make up this record.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Argument {#Argument}
*Defined in [fuchsia.diagnostics.stream/record.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/record.fidl#33)*

<p>A named key-value pair in the diagnostic record.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>The name of the argument.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a></code>
            </td>
            <td><p>The value of the argument.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Severity {#Severity}
Type: <code>int8</code>

*Defined in [fuchsia.diagnostics.stream/source.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/source.fidl#67)*

<p>The severity of a given record.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>ALL</code></td>
            <td><code>-127</code></td>
            <td><p>Components should include all records.</p>
</td>
        </tr><tr>
            <td><code>TRACE</code></td>
            <td><code>16</code></td>
            <td><p>Components should include trace records as well as more severe records.</p>
</td>
        </tr><tr>
            <td><code>DEBUG</code></td>
            <td><code>32</code></td>
            <td><p>Components should include developer-facing debug records as well as more severe records.</p>
</td>
        </tr><tr>
            <td><code>INFO</code></td>
            <td><code>48</code></td>
            <td><p>Components should include informative records as well as more severe records. (default)</p>
</td>
        </tr><tr>
            <td><code>WARN</code></td>
            <td><code>64</code></td>
            <td><p>Components should include warning records as well as more severe records.</p>
</td>
        </tr><tr>
            <td><code>ERROR</code></td>
            <td><code>80</code></td>
            <td><p>Components should include error records as well as more severe records.</p>
</td>
        </tr><tr>
            <td><code>FATAL</code></td>
            <td><code>96</code></td>
            <td><p>Components should include fatal records as well as more severe records.</p>
</td>
        </tr></table>



## **TABLES**

### Interest {#Interest}


*Defined in [fuchsia.diagnostics.stream/source.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/source.fidl#61)*

<p>The system's current interest in records.</p>
<p>Without having received an interest specifier or receiving one with empty fields, components
should assume a default interest specifier, as documented for each field in this table.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>min_severity</code></td>
            <td>
                <code><a class='link' href='#Severity'>Severity</a></code>
            </td>
            <td><p>Minimum desired severity. The default is <code>INFO</code>.</p>
</td>
        </tr></table>



## **UNIONS**

### Value {#Value}
*Defined in [fuchsia.diagnostics.stream/record.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/record.fidl#42)*

<p>An argument value which can be one of several types.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>signed_int</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>A signed integral argument.</p>
</td>
        </tr><tr>
            <td><code>unsigned_int</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>An unsigned integral argument.</p>
</td>
        </tr><tr>
            <td><code>floating</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>A double-precision floating-point argument.</p>
</td>
        </tr><tr>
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
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/record.fidl#11">MAX_ARGS</a></td>
            <td>
                    <code>15</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of arguments that can be encoded per record, as specified by the tracing format:</p>
<p>https://fuchsia.dev/fuchsia-src/development/tracing/trace-format#arguments</p>
</td>
        </tr>
    <tr id="MAX_ARG_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/record.fidl#15">MAX_ARG_NAME_LENGTH</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A small(ish) limit on the length of argument names is used because argument names are expected
to be used repeatedly, many times.</p>
</td>
        </tr>
    <tr id="MAX_TEXT_ARG_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.diagnostics.stream/record.fidl#18">MAX_TEXT_ARG_LENGTH</a></td>
            <td>
                    <code>32768</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum string length which we can encode into the tracing format.</p>
</td>
        </tr>
    
</table>



