[TOC]

# benchmarkfidlmedia


## **PROTOCOLS**

## StreamPacketEchoCall {#StreamPacketEchoCall}
*Defined in [benchmarkfidlmedia/benchmarkfidlmedia_media.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlmedia_media.test.fidl;l=23)*


### Echo {#benchmarkfidlmedia/StreamPacketEchoCall.Echo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#StreamPacket'>StreamPacket</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#StreamPacket'>StreamPacket</a></code>
            </td>
        </tr></table>

## StreamPacketEventProtocol {#StreamPacketEventProtocol}
*Defined in [benchmarkfidlmedia/benchmarkfidlmedia_media.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlmedia_media.test.fidl;l=19)*


### Send {#benchmarkfidlmedia/StreamPacketEventProtocol.Send}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>val</code></td>
            <td>
                <code><a class='link' href='#StreamPacket'>StreamPacket</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### StreamPacket {#StreamPacket}
*Defined in [benchmarkfidlmedia/benchmarkfidlmedia_media.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlmedia_media.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StreamPacket.pts">
            <td><code>pts</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>9223372036854775807</td>
        </tr><tr id="StreamPacket.payload_buffer_id">
            <td><code>payload_buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StreamPacket.payload_offset">
            <td><code>payload_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StreamPacket.payload_size">
            <td><code>payload_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StreamPacket.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>0</td>
        </tr><tr id="StreamPacket.buffer_config">
            <td><code>buffer_config</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>0</td>
        </tr><tr id="StreamPacket.stream_segment_id">
            <td><code>stream_segment_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>0</td>
        </tr>
</table>













