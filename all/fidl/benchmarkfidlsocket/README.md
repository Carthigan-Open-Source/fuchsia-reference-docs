<link rel="stylesheet" href="../style.css" />

[TOC]

# benchmarkfidlsocket





## **STRUCTS**

### DatagramSocketRecvMsgRequest  {#DatagramSocketRecvMsgRequest data-text="DatagramSocketRecvMsgRequest"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketRecvMsgRequest.addr_len">
            <td><code>addr_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgRequest.data_len">
            <td><code>data_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgRequest.control_len">
            <td><code>control_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgRequest.flags">
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketRecvMsgResponse  {#DatagramSocketRecvMsgResponse data-text="DatagramSocketRecvMsgResponse"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=15)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketRecvMsgResponse.addr">
            <td><code>addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgResponse.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgResponse.control">
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgResponse.truncated">
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketRecvMsgResultStruct  {#DatagramSocketRecvMsgResultStruct data-text="DatagramSocketRecvMsgResultStruct"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=27)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketRecvMsgResultStruct.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketRecvMsgResult'>DatagramSocketRecvMsgResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2Request  {#DatagramSocketSendMsg2Request data-text="DatagramSocketSendMsg2Request"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=33)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketSendMsg2Request.addr">
            <td><code>addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketSendMsg2Request.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketSendMsg2Request.control">
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DatagramSocketSendMsg2Request.flags">
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2Response  {#DatagramSocketSendMsg2Response data-text="DatagramSocketSendMsg2Response"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=40)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketSendMsg2Response.len">
            <td><code>len</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2ResultStruct  {#DatagramSocketSendMsg2ResultStruct data-text="DatagramSocketSendMsg2ResultStruct"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=49)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketSendMsg2ResultStruct.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketSendMsg2Result'>DatagramSocketSendMsg2Result</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### DatagramSocketRecvMsgResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocketRecvMsgResult data-text="DatagramSocketRecvMsgResult"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=22)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocketRecvMsgResult.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketRecvMsgResponse'>DatagramSocketRecvMsgResponse</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocketRecvMsgResult.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>

### DatagramSocketSendMsg2Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#DatagramSocketSendMsg2Result data-text="DatagramSocketSendMsg2Result"}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=44)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocketSendMsg2Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketSendMsg2Response'>DatagramSocketSendMsg2Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DatagramSocketSendMsg2Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>







