<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.pty

<p>A PTY (pseudoterminal) emulates terminal devices, with a &quot;server&quot; side
(which represents the keyboard+monitor side of the terminal and is obtained
by opening /dev/misc/ptmx) and a number of &quot;client&quot; sides which are obtained
by calling <code>OpenClient</code>.</p>
<p>Client PTYs are identified by the <code>id</code> used in the <code>OpenClient</code> call. The
first Client PTY <em>must</em> be 0, and it is the only Client PTY that is allowed
to create additional Client PTYs, receive Events, etc. It is the
Controlling PTY.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 11</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.pty/pty.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=46)*


### Clone {#Device.Clone}

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 26</span></div>



#### Request {#Device.Clone_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>server_end:<a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Cloneable'>Cloneable</a></code>
            </td>
        </tr>
</table>


### Close {#Device.Close}

<p>Terminates the connection.</p>
<p>After calling <code>Close</code>, the client must not send any other requests.</p>
<p>Servers, after sending the status response, should close the connection
regardless of status and without sending an epitaph.</p>
<p>Closing the client end of the channel should be semantically equivalent
to calling <code>Close</code> without knowing when the close has completed or its
status.</p>



#### Request {#Device.Close_Request}

&lt;EMPTY&gt;


#### Response {#Device.Close_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.unknown/'>fuchsia.unknown</a>/<a class='link' href='../fuchsia.unknown/#Closeable_Close_Result'>Closeable_Close_Result</a></code>
            </td>
        </tr>
</table>

### ClrSetFeature {#Device.ClrSetFeature}

<h2>allowed on Client PTYs</h2>
<p>Clear and/or Set PTY Features</p>



#### Request {#Device.ClrSetFeature_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>clr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>set</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.ClrSetFeature_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>features</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### Describe {#Device.Describe}




#### Request {#Device.Describe_Request}

&lt;EMPTY&gt;


#### Response {#Device.Describe_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#DeviceDescribeResponse'>DeviceDescribeResponse</a></code>
            </td>
        </tr>
</table>

### GetWindowSize {#Device.GetWindowSize}

<p>Obtain the window size (in character cells)</p>



#### Request {#Device.GetWindowSize_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetWindowSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='#WindowSize'>WindowSize</a></code>
            </td>
        </tr>
</table>

### MakeActive {#Device.MakeActive}

<h2>allowed on the Controlling PTY</h2>
<p>Select which Client PTY receives input.
Reads will simply block on non-active PTYs.</p>



#### Request {#Device.MakeActive_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>client_pty_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.MakeActive_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### OpenClient {#Device.OpenClient}

<p>Open a client PTY device with a unique <code>id</code>. <code>client</code> should be a handle
to one endpoint of a channel that (on success) will become an open
connection to the newly created device. On failure, the channel will be
closed. Closing the channel will close the connection and release the
device. If the provided <code>id</code> is 0, then the new client is a controlling
client and has the capability to open additional clients. If the
current device is not a controlling client, <code>ZX_ERR_ACCESS_DENIED</code> will be
returned. If <code>id</code> is not unique, <code>ZX_ERR_INVALID_ARGS</code> will be returned.
Otherwise the status code from <code>device_add</code> is passed on.</p>



#### Request {#Device.OpenClient_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>client</code></td>
            <td>
                <code>server_end:<a class='link' href='#Device'>Device</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.OpenClient_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### Query {#Device.Query}




#### Request {#Device.Query_Request}

&lt;EMPTY&gt;


#### Response {#Device.Query_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>protocol</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
        </tr>
</table>

### Read {#Device.Read}

<p>Reads up to 'count' bytes at the seek offset.
The seek offset is moved forward by the number of bytes read.</p>
<h2>Invariants</h2>
<ul>
<li>The returned <code>data.length</code> will never be greater than <code>count</code>.</li>
<li>If <code>data.length</code> is less than <code>count</code>, it means that the seek offset
has reached the end of file as part of this operation.</li>
<li>If <code>data.length</code> is zero while <code>count</code> is not, it means that the
seek offset is already at or beyond the end of file, and no data could
be read.</li>
<li>If <code>count</code> is zero, the server should perform all the checks ensuring
read access without actually read anything, and return an empty
<code>data</code> vector.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.READ_BYTES'>Rights.READ_BYTES</a> right.</p>
<p>Returns <code>ZX_ERR_OUT_OF_RANGE</code> if <code>count</code> is greater than <code>MAX_TRANSFER_SIZE</code>.</p>



#### Request {#Device.Read_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Device.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Readable_Read_Result'>Readable_Read_Result</a></code>
            </td>
        </tr>
</table>

### ReadEvents {#Device.ReadEvents}

<p>Returns pending OOB events, simultaneously clearing them</p>



#### Request {#Device.ReadEvents_Request}

&lt;EMPTY&gt;


#### Response {#Device.ReadEvents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### SetWindowSize {#Device.SetWindowSize}

<h2>allowed on the Server PTY</h2>
<p>Sets the window size</p>



#### Request {#Device.SetWindowSize_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>size</code></td>
            <td>
                <code><a class='link' href='#WindowSize'>WindowSize</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.SetWindowSize_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
        </tr>
</table>

### Write {#Device.Write}

<p>Writes data at the seek offset.
The seek offset is moved forward by the number of bytes written.
If the file is in append mode, the seek offset is first set to the end
of the file, followed by the write, in one atomic step.</p>
<p>The file size may grow if the seek offset plus <code>data.length</code> is beyond
the current end of file.</p>
<ul>
<li>request <code>data</code> the byte buffer to write to the file.</li>
</ul>
<ul>
<li>response <code>actual_count</code> the number of bytes written.</li>
</ul>
<h2>Invariants</h2>
<ul>
<li>The returned <code>actual_count</code> will never be greater than <code>data.length</code>.</li>
<li>If the server is unable to write all the data due to e.g. not enough
space, <code>actual_count</code> may be less than <code>data.length</code>.  If no bytes
could be written, an error is returned.</li>
<li>If <code>data.length</code> is zero, the server should perform all the checks
ensuring write access without mutating the file and return a
successful write of zero bytes.  The seek offset is still updated if
in append mode.</li>
</ul>
<p>This method requires the <a class='link' href='#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a> right.</p>



#### Request {#Device.Write_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Transfer'>Transfer</a></code>
            </td>
        </tr>
</table>


#### Response {#Device.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Writable_Write_Result'>Writable_Write_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### WindowSize  {#WindowSize data-text="WindowSize"}
*Defined in [fuchsia.hardware.pty/pty.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=24)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="WindowSize.width">
            <td><code>width</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="WindowSize.height">
            <td><code>height</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### DeviceDescribeResponse [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DeviceDescribeResponse data-text="DeviceDescribeResponse"}


*Defined in [fuchsia.hardware.pty/pty.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=54)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DeviceDescribeResponse.event">
<td><h3 id="DeviceDescribeResponse.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>An optional event which transmits information about a device's state.</p>
<p>The <a class='link' href='#DeviceSignal'>DeviceSignal</a> values may be observed on this event.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="DEVICE_PROTOCOL_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=43">DEVICE_PROTOCOL_NAME</a></td>
                    <td><code>fuchsia.hardware.pty/Device</code></td>
                    <td><code>String</code></td>
            <td><p>Legacy protocol name. Use the generated discoverable protocol name instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>
</td>
        </tr>
        <tr id="EVENT_HANGUP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=30">EVENT_HANGUP</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The terminal has no active client.</p>
</td>
        </tr>
        <tr id="EVENT_INTERRUPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=32">EVENT_INTERRUPT</a></td>
                <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The terminal received a ^C control character.</p>
</td>
        </tr>
        <tr id="EVENT_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=39">EVENT_MASK</a></td>
                <td>
                    <code>15</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>All events</p>
</td>
        </tr>
        <tr id="EVENT_SUSPEND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=34">EVENT_SUSPEND</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The terminal received a ^Z control character.</p>
</td>
        </tr>
        <tr id="EVENT_WINDOW_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=36">EVENT_WINDOW_SIZE</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The terminal window has resized.</p>
</td>
        </tr>
        <tr id="FEATURE_RAW">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=22">FEATURE_RAW</a></td>
                <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>When Feature Raw is enabled, OOB Events like ^c, ^z, etc are not generated.
Instead the character is read from the read() input path.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.pty/pty.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=121)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pty/pty.fidl;l=122">device</a></td>
            <td>
                <code>fuchsia.hardware.pty/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
