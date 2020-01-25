[TOC]

# fuchsia.camera3


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#17)*

<p>A Device represents a unique physical camera present in the system. Only one client may connect
to an unbound physical camera, however the &quot;Rebind&quot; method can be used to create multiple
connections to it to be used by a coordinated set of clients.</p>

### GetIdentifier {#GetIdentifier}

<p>Returns an identifier for the camera. If present, identical devices on different systems
will have the same identifier. Clients may use this to determine if additional semantics
known a priori for a given device apply to the current camera.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>identifier</code></td>
            <td>
                <code>string[256]?</code>
            </td>
        </tr></table>

### GetConfigurations {#GetConfigurations}

<p>Returns a list of configurations supported by the camera. All cameras will have at least
one configuration. The values returned are immutable - they will not change for the
lifetime of the client's connection to the Camera.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>configurations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Configuration'>Configuration</a>&gt;[256]</code>
            </td>
        </tr></table>

### WatchCurrentConfiguration {#WatchCurrentConfiguration}

<p>Returns the index of the current configuration when it has changed from a previously
returned configuration, or is called by a client for the first time.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SetCurrentConfiguration {#SetCurrentConfiguration}

<p>Sets the configuration using the provided index. Calling this method disconnects any
existing Stream clients associated with this camera.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### WatchMuteState {#WatchMuteState}

<p>Returns the camera's current mute state when it has changed from a previously returned
state, or is called by a client for the first time. A camera may be muted using
SetSoftwareMuteState or by a physical switch. If either muted mode is active, stream
clients associated with this physical camera will stop receiving new frames.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>software_muted</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr><tr>
            <td><code>hardware_muted</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### SetSoftwareMuteState {#SetSoftwareMuteState}

<p>Sets the current camera's software mute state. When transitioning to the muted state, this
method returns when the camera has successfully ceased sending new frames to stream
clients. When transitioning to the unmuted state, this method returns immediately.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ConnectToStream {#ConnectToStream}

<p>Connects to the Stream at the provided stream, using the provided token to negotiate
buffers. If any clients already exist for this stream, the request is closed with the
ZX_ERR_ALREADY_BOUND epitaph.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Stream'>Stream</a>&gt;</code>
            </td>
        </tr></table>



### Rebind {#Rebind}

<p>Request another connection to this Device. This allows a client to delegate different
operations to different coordinated clients.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



## DeviceWatcher {#DeviceWatcher}
*Defined in [fuchsia.camera3/device_watcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device_watcher.fidl#17)*

<p>The DeviceWatcher provides clients a mechanism to discover camera devices present on the
system. This is a temporary mechanism intended to be replaced by go/drivers-as-components,
which will allow multiple instances of the same protocol to exist side-by-side. Clients are
not required to maintain a connection to the Watcher in order to use established Camera
connections.</p>

### WatchDevices {#WatchDevices}

<p>Returns a list of available camera IDs when it has changed from the previously returned
list of IDs, or when it is called by a client for the first time. The returned list may be
empty, indicating no cameras are available. The IDs returned to the client will remain
consistent with respect to the physical devices they represent for the duration of the
client's connection. Events will be sorted first by event type - |existing|, |added|,
|removed|. Within each event type range, IDs will be provided in ascending order. Events
are coalesced by the server, so a given ID will only appear once in each list of events.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WatchDevicesEvent'>WatchDevicesEvent</a>&gt;[256]</code>
            </td>
        </tr></table>

### ConnectToDevice {#ConnectToDevice}

<p>Acquires a camera interface for the given ID. If any clients already exist for this camera,
the request is closed with the ZX_ERR_ALREADY_BOUND epitaph.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#DeviceId'>DeviceId</a></code>
            </td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
        </tr></table>



## Stream {#Stream}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#13)*

<p>A Stream represents timing, sequencing, and other camera-specific properties that apply to a set
of buffers.</p>

### SetCropRegion {#SetCropRegion}

<p>Sets the Stream's crop region to the provided region, with the top-left of the image
represented by (0,0) and the bottom-right of the image represented by (1,1). The resulting
content is subsequently scaled to fill the output buffer. If the implementation does not
precisely support the provided value, it will be expanded to the minimum region that covers
the provided region. If region is set to null, the crop region is unset, which is
equivalent to specifying a region covering the entire image. Upon initial connection, the
region is unset. Frames requested after calling this method will return with the new
region, however previously sent frames may still be in flight using the previous region.
If the stream does not support crop region, the connection is closed with the
ZX_ERR_NOT_SUPPORTED epitaph.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>region</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a>?</code>
            </td>
        </tr></table>



### WatchCropRegion {#WatchCropRegion}

<p>Returns the crop region if it has changed from a previously returned value, or is called by
a client for the first time. Frame callbacks received after receiving this callback reflect
the use of the new region. See SetCropRegion for a description of the region parameter.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>region</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a>?</code>
            </td>
        </tr></table>

### SetResolution {#SetResolution}

<p>Sets the resolution of the stream to the provided index. Frames requested after calling
this method will return with the new resolution, however previously sent frames may still
be in flight using the previous resolution. Upon initial connection, the resolution used is
index 0.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### WatchResolution {#WatchResolution}

<p>Returns the resolution index if it has changed from a previously returned value, or is
called by a client for the first time. Frame callbacks received after receiving this
callback reflect the new resolution.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetNextFrame {#GetNextFrame}

<p>Request the next available frame for this stream. Returns when the stream has completed
populating the buffer and may be read by the client, provided the number of unreleased
buffers held by the client is less than the count provided in the buffer collection token
used to connect to this stream.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameInfo'>FrameInfo</a></code>
            </td>
        </tr></table>

### Rebind {#Rebind}

<p>Request another connection to this Stream. This allows a client to delegate different
operations to different coordinated clients.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Stream'>Stream</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#23)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>identifier</code></td>
            <td>
                <code>string[256]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#28)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>configurations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Configuration'>Configuration</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#32)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix6 {#SomeLongAnonymousPrefix6}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#36)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix8 {#SomeLongAnonymousPrefix8}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#42)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>software_muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>hardware_muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix9 {#SomeLongAnonymousPrefix9}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#47)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix11 {#SomeLongAnonymousPrefix11}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#52)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#BufferCollectionToken'>BufferCollectionToken</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Stream'>Stream</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix12 {#SomeLongAnonymousPrefix12}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#58)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Configuration {#Configuration}
*Defined in [fuchsia.camera3/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#62)*



<p>Describes a distinct configuration for the camera.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>streams</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StreamProperties'>StreamProperties</a>&gt;[256]</code>
            </td>
            <td><p>Descriptions of streams that are concurrently available in the configuration.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix14 {#SomeLongAnonymousPrefix14}
*Defined in [fuchsia.camera3/device_watcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device_watcher.fidl#25)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#WatchDevicesEvent'>WatchDevicesEvent</a>&gt;[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix15 {#SomeLongAnonymousPrefix15}
*Defined in [fuchsia.camera3/device_watcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device_watcher.fidl#29)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#DeviceId'>DeviceId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Device'>Device</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix16 {#SomeLongAnonymousPrefix16}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#24)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>region</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix18 {#SomeLongAnonymousPrefix18}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#29)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>region</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#RectF'>RectF</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix19 {#SomeLongAnonymousPrefix19}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#35)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix21 {#SomeLongAnonymousPrefix21}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#40)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix23 {#SomeLongAnonymousPrefix23}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#46)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#FrameInfo'>FrameInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix24 {#SomeLongAnonymousPrefix24}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#50)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Stream'>Stream</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FrameInfo {#FrameInfo}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#54)*



<p>Metadata concerning a given frame.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>buffer_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The buffer index of the associated buffer collection.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>frame_counter</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A monotonically increasing counter indicating the number of frames written to buffers
associated with this stream's buffer collection. Clients can use this to detect dropped
frames, or generate nominal timestamps using the associated stream's framerate.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The value of the system monotonic clock, measured at the time the hardware completed
populating the buffer.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>release_fence</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
            <td><p>The client must close this when it has completed reading from the buffer.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Resolution {#Resolution}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#72)*



<p>Properties describing image data in a buffer.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>coded_size</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Size'>Size</a></code>
            </td>
            <td><p>Extents of the image in pixels.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes_per_row</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of bytes between each row in the image. This may be larger than the value
implied by the image width.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### FrameRate {#FrameRate}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#83)*



<p>The frequency at which a Stream produces frames. The value is |numerator| / |denominator|, with
units of frames-per-second (Hz). The representation is not necessarily an irreducible fraction.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>numerator</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Fraction numerator.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>denominator</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Fraction denominator. This value will not be zero.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### StreamProperties {#StreamProperties}
*Defined in [fuchsia.camera3/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/stream.fidl#92)*



<p>Describes the properties of a given stream.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>image_format</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sysmem/'>fuchsia.sysmem</a>/<a class='link' href='../fuchsia.sysmem/#ImageFormat_2'>ImageFormat_2</a></code>
            </td>
            <td><p>Describes the image format used by a stream. The resolution indicated has the same values
as the first element of supported_resolutions (below).</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>frame_rate</code></td>
            <td>
                <code><a class='link' href='#FrameRate'>FrameRate</a></code>
            </td>
            <td><p>Describes the framerate used by a stream.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>supported_resolutions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Resolution'>Resolution</a>&gt;[1024]</code>
            </td>
            <td><p>Describes the supported resolutions of a stream. Elements are provided in decreasing order
of total coded pixels (i.e. width * height). All streams will have at least one supported
resolution, and that resolution will match that specified by image_format.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>supports_crop_region</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether a stream supports the SetCropRegion method.</p>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### WatchDevicesEvent {#WatchDevicesEvent}
*Defined in [fuchsia.camera3/device_watcher.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device_watcher.fidl#32)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>existing</code></td>
            <td>
                <code><a class='link' href='#DeviceId'>DeviceId</a></code>
            </td>
            <td><p>Indicates an existing camera with the provided ID is still available.</p>
</td>
        </tr><tr>
            <td><code>added</code></td>
            <td>
                <code><a class='link' href='#DeviceId'>DeviceId</a></code>
            </td>
            <td><p>Indicates a new camera with the provided ID is now available.</p>
</td>
        </tr><tr>
            <td><code>removed</code></td>
            <td>
                <code><a class='link' href='#DeviceId'>DeviceId</a></code>
            </td>
            <td><p>Indicates an existing camera with the provided ID is no longer available.</p>
</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_IDENTIFIER_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#9">MAX_IDENTIFIER_LENGTH</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_CONFIGURATIONS_PER_CAMERA">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#10">MAX_CONFIGURATIONS_PER_CAMERA</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_STREAMS_PER_CONFIGURATION">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#11">MAX_STREAMS_PER_CONFIGURATION</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_RESOLUTIONS_PER_STREAM">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device.fidl#12">MAX_RESOLUTIONS_PER_STREAM</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_WATCH_DEVICES_EVENTS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device_watcher.fidl#7">MAX_WATCH_DEVICES_EVENTS</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DeviceId">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.camera3/device_watcher.fidl#9">DeviceId</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr></table>

