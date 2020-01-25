[TOC]

# fuchsia.hardware.audio


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.audio/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/audio.fidl#10)*


### GetChannel {#GetChannel}

<p>This method obtains a channel in order to serve FIDL over it outside the devhost's control.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StreamConfig'>StreamConfig</a>&gt;</code>
            </td>
        </tr></table>

## RingBuffer {#RingBuffer}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#90)*


### GetProperties {#GetProperties}

<p>Accessor for top level static properties.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#RingBufferProperties'>RingBufferProperties</a></code>
            </td>
        </tr></table>

### WatchClockRecoveryPositionInfo {#WatchClockRecoveryPositionInfo}

<p>Gets the ring buffer current position via a hanging get. The driver must immediately
respond to a client's first |WatchClockRecoveryPositionInfo| call, but will not respond to
subsequent client calls until the position information has changed from what was most
recently provided to that client. If |clock_recovery_notifications_per_ring| is not zero,
the driver will reply with its estimated position to be used for clock recovery at most at
|clock_recovery_notifications_per_ring| frequency.
Must be delivered with timestamps that are monotonically increasing.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>position_info</code></td>
            <td>
                <code><a class='link' href='#RingBufferPositionInfo'>RingBufferPositionInfo</a></code>
            </td>
        </tr></table>

### GetVmo {#GetVmo}

<p>Requests a shared buffer to be used for moving bulk audio data. Requests the buffer size to
fit at least |min_frames|, and returns the actual |num_frames| allocated in
|ring_buffer|.</p>
<p>If |clock_recovery_notifications_per_ring| is non-zero, the driver will send replies to
|WatchClockRecoveryPositionInfo| client requests at most at
|clock_recovery_notifications_per_ring| frequency. These notifications are meant to be used
for clock recovery.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>clock_recovery_notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_GetVmo_Result'>RingBuffer_GetVmo_Result</a></code>
            </td>
        </tr></table>

### Start {#Start}

<p>Start the ring buffer.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### Stop {#Stop}

<p>Stop the ring buffer. Once this call's response is received, no further position
notifications will be sent until Start() is called again. TODO(39494): Add timestamp
parameter.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## StreamConfig {#StreamConfig}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#158)*


### GetProperties {#GetProperties}

<p>Retrieves top level static properties.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#StreamProperties'>StreamProperties</a></code>
            </td>
        </tr></table>

### GetSupportedFormats {#GetSupportedFormats}

<p>Gets formats supported by a given driver. When not all combinations supported by the
driver can be described with one |SupportedFormats|, the driver returns more than one
|SupportedFormats| in the returned vector. For example, if one |SupportedFormats| allows
for 32 bits samples at 48KHz, and 16 bits samples at 96KHz, but not 32 bits samples at
96KHz, then the driver replies with 2 |SupportedFormats|: &lt;&lt;32bits&gt;,&lt;48KHz&gt;&gt; and
&lt;&lt;16bits&gt;,&lt;96KHz&gt;&gt;. For simplicity, this example ignores parameters other than rate and
bits per sample. In the case where the driver supports either 16 or 32 bits samples at
either 48 or 96KHz, the driver would reply with 1 |SupportedFormats|:
&lt;&lt;16bits,32bits&gt;,&lt;48KHz,96KHz&gt;&gt;.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>supported_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;[64]</code>
            </td>
        </tr></table>

### CreateRingBuffer {#CreateRingBuffer}

<p>|CreateRingBuffer| is sent by clients to select a stream format based on information that
the driver provides in |GetSupportedFormats| what is supported by the client, and any other
requirement. The |ring_buffer| channel is used to control the audio buffer, if a previous
ring buffer channel had been established and was still active, the driver must close that
(ring buffer) channel and make every attempt to gracefully quiesce any on-going streaming
operations in the process.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
        </tr><tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RingBuffer'>RingBuffer</a>&gt;</code>
            </td>
        </tr></table>



### WatchGainState {#WatchGainState}

<p>Get the gain state via a hanging get. The driver will reply to the first |WatchGainState|
sent by the client. The driver will not respond to subsequent client |WatchGainState| calls
until the gain state changes from what was most recently reported.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr></table>

### SetGain {#SetGain}

<p>Client update of the gain state.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
        </tr></table>



### WatchPlugState {#WatchPlugState}

<p>Get the plug detect state via a hanging get. The driver will reply to the first
|WatchPlugState| sent by the client. The driver will not respond to subsequent client
|WatchPlugState| calls until the plug state changes from what was most recently reported.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.hardware.audio/audio.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/audio.fidl#12)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>channel</code></td>
            <td>
                <code>request&lt;<a class='link' href='#StreamConfig'>StreamConfig</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#92)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#RingBufferProperties'>RingBufferProperties</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#101)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>position_info</code></td>
            <td>
                <code><a class='link' href='#RingBufferPositionInfo'>RingBufferPositionInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix6 {#SomeLongAnonymousPrefix6}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#112)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>min_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>clock_recovery_notifications_per_ring</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RingBuffer_GetVmo_Response {#RingBuffer_GetVmo_Response}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#113)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>num_frames</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix7 {#SomeLongAnonymousPrefix7}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#113)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_GetVmo_Result'>RingBuffer_GetVmo_Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix9 {#SomeLongAnonymousPrefix9}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#117)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>start_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RingBufferPositionInfo {#RingBufferPositionInfo}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#72)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The driver's best estimate of the time at which the playback/capture pointer reached the
position indicated by |position|.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>position</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The playback/capture pointer position (in bytes) in the ring buffer at time
|timestamp| as estimated by the driver.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix13 {#SomeLongAnonymousPrefix13}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#160)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#StreamProperties'>StreamProperties</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix15 {#SomeLongAnonymousPrefix15}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#171)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>supported_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SupportedFormats'>SupportedFormats</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix16 {#SomeLongAnonymousPrefix16}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#179)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>format</code></td>
            <td>
                <code><a class='link' href='#Format'>Format</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ring_buffer</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RingBuffer'>RingBuffer</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix18 {#SomeLongAnonymousPrefix18}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#184)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>gain_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix19 {#SomeLongAnonymousPrefix19}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#187)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>target_state</code></td>
            <td>
                <code><a class='link' href='#GainState'>GainState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix21 {#SomeLongAnonymousPrefix21}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#192)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>plug_state</code></td>
            <td>
                <code><a class='link' href='#PlugState'>PlugState</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PcmSupportedFormats {#PcmSupportedFormats}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#43)*



<p>Format supporting non-compressed PCM audio. Frames are made up of |number_of_channels| samples
which have |valid_bits_per_sample| bits of left-justified data within |bytes_per_sample|
bytes. All values listed in each vector are supported. When not all combinations supported by
the driver can be described with one |SupportedFormats| (and hence one |PcmSupportedFormats|),
|GetSupportedFormats| returns more than one |SupportedFormats| in the returned vector.
For more detailed information see //zircon/driver_interfaces/audio_streaming.md.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>number_of_channels</code></td>
            <td>
                <code>vector&lt;uint8&gt;[64]</code>
            </td>
            <td><p>Vector of possible number of channels supported in ascending order.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>sample_formats</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SampleFormat'>SampleFormat</a>&gt;[3]</code>
            </td>
            <td><p>Vector of possible |SampleFormat|s supported.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Vector of possible number of bits allocated to hold a sample,
equal or bigger than the actual sample size in |valid_bits_per_sample| in ascending order.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8]</code>
            </td>
            <td><p>Vector of possible number of bits in a sample in ascending order, must be equal or smaller
than |bytes_per_channel| for samples to fit. If smaller, bits are left justified, and any
additional bits will be ignored.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>frame_rates</code></td>
            <td>
                <code>vector&lt;uint32&gt;[64]</code>
            </td>
            <td><p>Vector of possible frame rates supported in ascending order.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### PcmFormat {#PcmFormat}
*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#71)*



<p>Format supporting non-compressed PCM audio. Frames are made up of |number_of_channels| samples
which have |valid_bits_per_sample| bits of left-justified data within |bytes_per_channel|.
bytes. For more detailed information see //zircon/driver_interfaces/audio_streaming.md.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>number_of_channels</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of channels.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>channels_to_use_bitmask</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Which channels to use as a bitmask. Channels not set in the bitmask are ignored.
The least significant bit corresponds to index 0.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>sample_format</code></td>
            <td>
                <code><a class='link' href='#SampleFormat'>SampleFormat</a></code>
            </td>
            <td><p>The format of all samples.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Bytes allocated to hold a sample, equal or bigger than the valid sample size in
|valid_bits_per_sample|.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>valid_bits_per_sample</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Number of valid bits in a sample, must be equal or smaller than bits in |bytes_per_sample|.
If smaller, bits are left justified, and any additional bits must be ignored by the
receiver.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>frame_rate</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The frame rate for all samples.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### GetVmoError {#GetVmoError}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#82)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INVALID_ARGS</code></td>
            <td><code>1</code></td>
            <td><p>The ring buffer setup failed due to an invalid argument, e.g. min_frames is too big.</p>
</td>
        </tr><tr>
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>2</code></td>
            <td><p>The ring buffer setup failed due to an internal error.</p>
</td>
        </tr></table>

### SampleFormat {#SampleFormat}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#21)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>PCM_SIGNED</code></td>
            <td><code>1</code></td>
            <td><p>Signed Linear Pulse Code Modulation samples at the host endianness.</p>
</td>
        </tr><tr>
            <td><code>PCM_UNSIGNED</code></td>
            <td><code>2</code></td>
            <td><p>Unsigned Linear Pulse Code Modulation samples at the host endianness.</p>
</td>
        </tr><tr>
            <td><code>PCM_FLOAT</code></td>
            <td><code>3</code></td>
            <td><p>Floating point samples IEEE-754 encoded.</p>
</td>
        </tr></table>

### PlugDetectCapabilities {#PlugDetectCapabilities}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#117)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>HARDWIRED</code></td>
            <td><code>0</code></td>
            <td><p>Stream is hardwired (will always be plugged in).</p>
</td>
        </tr><tr>
            <td><code>CAN_ASYNC_NOTIFY</code></td>
            <td><code>1</code></td>
            <td><p>Stream is able to asynchronously notify of plug state changes.</p>
</td>
        </tr></table>



## **TABLES**

### RingBufferProperties {#RingBufferProperties}


*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#15)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>external_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The driver's best estimate of the external delay (in nanoseconds) present in the
presentation pipeline for the chosen format. When precisely synchronizing presentation
across multiple entities (e.g. devices), the external delay should be taken into account.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>fifo_depth</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size (in bytes) representing a temporary buffer used by the driver in order to consume or
generate the ring buffer contents. The ring buffer contents must be produced and consumed
at the rate specified with the |CreateRingBuffer| command, however some amount of buffering
is required when the data is written into and read from the ring buffer. For playback the
data is consumed by the driver by reading ahead up to |fifo_depth| bytes. For capture the
data is produced by the driver holding up to |fifo_depth| bytes at the time before
committing it to main system memory. Hence |fifo_depth| must be taken into account by the
client when determining either the minimum lead time requirement (for playback) or the
maximum capture delay (for capture).</p>
<p>To convert |fifo_depth| to the corresponding number of audio frames, use the frame size
returned by |CreateRingBuffer| in the |StreamConfig| protocol, note that the |fifo_depth|
is not necessarily a multiple size of an audio frame.</p>
<p>The ring buffer data may be directly consumed/generated by hardware, in this case
|fifo_depth| maps directly to the size of a hardware FIFO block, since the hardware FIFO
block determines the amount of data read ahead or held back.</p>
<p>The ring buffer data may instead be consumed/generated by audio driver software that is
conceptually situated between the ring buffer and the audio hardware. In this case, for
playback the |fifo_depth| read ahead amount is set large enough such that the driver
guarantees no undetected underruns, this assuming the client is generating the data as
determined by the |CreateRingBuffer| and |Start| commands. For capture, the
|fifo_depth| held back amount is set large enough such that the driver guarantees no
undetected underruns when generating the data as determined by the |CreateRingBuffer| and
|Start| commands. The driver must set |fifo_depth| big enough such that the potential
delays added by any software interfacing with the audio hardware do not occur under most
scenarios, and must detect and report underruns. How an underrun is reported is not defined
in this API.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>clock_domain</code></td>
            <td>
                <code><a class='link' href='#clock_domain'>clock_domain</a></code>
            </td>
            <td><p>An identifier for the clock domain in which this hardware operates. If the hardware is
operating in CLOCK_DOMAIN_MONOTONIC, its nominal rate is locked to that of the
ZX_CLOCK_MONOTONIC time reference. Given the start time, and a nominal rate, the position
of the playback/capture pointer may always be calculated using a clock monotonic timestamp
as the pointer's movement is locked to that of ZX_CLOCK_MONOTONIC.</p>
<p>Other values indicate that playback/capture is not locked to ZX_CLOCK_MONOTONIC, and moves
at its own rate depending on a number of factors. Client will need to make use of the
timing information present in the position notification updates in order to recover the
clock of the audio stream. The clock_domain comes from an system wide entity (or instance a
platform bus or clock tree/global driver). Audio drivers retrieve clock_domain from such
system wide entity.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>needs_cache_flush_or_invalidate</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>When set to true, indicates that clients need to make sure that their data has been flushed
all the way to physical memory (in the case of playback) or that their view of the ring
buffer will need to be invalidated before read (in the case of capture).</p>
</td>
        </tr></table>

### SupportedFormats {#SupportedFormats}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#32)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>pcm_supported_formats</code></td>
            <td>
                <code><a class='link' href='#PcmSupportedFormats'>PcmSupportedFormats</a></code>
            </td>
            <td><p>Supported formats for non-compressed PCM samples.</p>
</td>
        </tr></table>

### Format {#Format}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#63)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>pcm_format</code></td>
            <td>
                <code><a class='link' href='#PcmFormat'>PcmFormat</a></code>
            </td>
            <td><p>Format supporting non-compressed PCM samples.</p>
</td>
        </tr></table>

### GainState {#GainState}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#96)*

<p>Gain state requested by the client or returned a current by the driver.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>muted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Current mute state. If not included, the state is unmuted.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>agc_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Current Automatic Gain Control (AGC) state. If not included, AGC is disabled.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Current gain in decibels. Must be included.</p>
</td>
        </tr></table>

### PlugState {#PlugState}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#108)*

<p>Plug state as returned by the driver.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>plugged</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Stream is currently plugged in. Must be included.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>plug_state_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Timestamps the information provided in the rest of the fields of this struct.
Must be included.</p>
</td>
        </tr></table>

### StreamProperties {#StreamProperties}


*Defined in [fuchsia.hardware.audio/stream.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#125)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>unique_id</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td><p>A unique identifier. If not included, there is no unique id for the StreamConfig.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>is_input</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Stream type is input or output. Must be included.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>can_mute</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Gain mute capability. If not included, the StreamConfig can't mute.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>can_agc</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Automatic Gain Control (AGC) capability. If not included, the StreamConfig can't AGC.</p>
</td>
        </tr><tr>
            <td>5</td>
            <td><code>min_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Minimum gain in decibels. Must be included.</p>
</td>
        </tr><tr>
            <td>6</td>
            <td><code>max_gain_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Maximum gain in decibels. Must be included.</p>
</td>
        </tr><tr>
            <td>7</td>
            <td><code>gain_step_db</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Gain step in decibels, this value must not be negative, but may be zero to convey an
effectively continuous range of values. Must be included.</p>
</td>
        </tr><tr>
            <td>8</td>
            <td><code>plug_detect_capabilities</code></td>
            <td>
                <code><a class='link' href='#PlugDetectCapabilities'>PlugDetectCapabilities</a></code>
            </td>
            <td><p>Plug Detect Capabilities. Must be included.</p>
</td>
        </tr><tr>
            <td>9</td>
            <td><code>manufacturer</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>UI string for the manufacturer name. If not included, the manufacturer is unspecified.</p>
</td>
        </tr><tr>
            <td>10</td>
            <td><code>product</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>UI string for the product name. If not included, the product name is unspecified.</p>
</td>
        </tr></table>



## **UNIONS**

### RingBuffer_GetVmo_Result {#RingBuffer_GetVmo_Result}
*Defined in [fuchsia.hardware.audio/ring_buffer.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#113)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RingBuffer_GetVmo_Response'>RingBuffer_GetVmo_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetVmoError'>GetVmoError</a></code>
            </td>
            <td></td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="CLOCK_DOMAIN_MONOTONIC">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#12">CLOCK_DOMAIN_MONOTONIC</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="CLOCK_DOMAIN_EXTERNAL">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#13">CLOCK_DOMAIN_EXTERNAL</a></td>
            <td>
                    <code>4294967295</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="UNIQUE_ID_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#11">UNIQUE_ID_SIZE</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_UI_STRING_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#12">MAX_UI_STRING_SIZE</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_CHANNELS_TO_USE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#13">MAX_COUNT_CHANNELS_TO_USE</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#14">MAX_COUNT_SUPPORTED_NUMBER_OF_CHANNELS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_SAMPLE_FORMATS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#15">MAX_COUNT_SUPPORTED_SAMPLE_FORMATS</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_RATES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#16">MAX_COUNT_SUPPORTED_RATES</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#17">MAX_COUNT_SUPPORTED_BYTES_PER_SAMPLE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#18">MAX_COUNT_SUPPORTED_VALID_BITS_PER_SAMPLE</a></td>
            <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COUNT_FORMATS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/stream.fidl#19">MAX_COUNT_FORMATS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="clock_domain">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-hardware-audio/ring_buffer.fidl#11">clock_domain</a></td>
            <td>
                <code>uint32</code></td>
            <td></td>
        </tr></table>

