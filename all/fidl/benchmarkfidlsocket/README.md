[TOC]

# benchmarkfidlsocket




## **STRUCTS**

### DatagramSocketRecvMsgRequest {#DatagramSocketRecvMsgRequest}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>addr_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>control_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketRecvMsgResponse {#DatagramSocketRecvMsgResponse}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketRecvMsgResultStruct {#DatagramSocketRecvMsgResultStruct}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketRecvMsgResult'>DatagramSocketRecvMsgResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2Request {#DatagramSocketSendMsg2Request}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2Response {#DatagramSocketSendMsg2Response}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#47)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>len</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2ResultStruct {#DatagramSocketSendMsg2ResultStruct}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketSendMsg2Result'>DatagramSocketSendMsg2Result</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### DatagramSocketRecvMsgResult {#DatagramSocketRecvMsgResult}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#26)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketRecvMsgResponse'>DatagramSocketRecvMsgResponse</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### DatagramSocketSendMsg2Result {#DatagramSocketSendMsg2Result}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl#52)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketSendMsg2Response'>DatagramSocketSendMsg2Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>







