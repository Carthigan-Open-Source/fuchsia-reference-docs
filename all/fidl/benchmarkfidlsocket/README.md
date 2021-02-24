[TOC]

# benchmarkfidlsocket




## **STRUCTS**

### DatagramSocketRecvMsgRequest {#DatagramSocketRecvMsgRequest}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketRecvMsgRequest.addr_len">
            <td><code>addr_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgRequest.data_len">
            <td><code>data_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgRequest.control_len">
            <td><code>control_len</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgRequest.flags">
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketRecvMsgResponse {#DatagramSocketRecvMsgResponse}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketRecvMsgResponse.addr">
            <td><code>addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgResponse.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgResponse.control">
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketRecvMsgResponse.truncated">
            <td><code>truncated</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketRecvMsgResultStruct {#DatagramSocketRecvMsgResultStruct}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketRecvMsgResultStruct.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketRecvMsgResult'>DatagramSocketRecvMsgResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2Request {#DatagramSocketSendMsg2Request}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketSendMsg2Request.addr">
            <td><code>addr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketSendMsg2Request.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketSendMsg2Request.control">
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="DatagramSocketSendMsg2Request.flags">
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2Response {#DatagramSocketSendMsg2Response}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketSendMsg2Response.len">
            <td><code>len</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### DatagramSocketSendMsg2ResultStruct {#DatagramSocketSendMsg2ResultStruct}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DatagramSocketSendMsg2ResultStruct.result">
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
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=23)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocketRecvMsgResult.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketRecvMsgResponse'>DatagramSocketRecvMsgResponse</a></code>
            </td>
            <td></td>
        </tr><tr id="DatagramSocketRecvMsgResult.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### DatagramSocketSendMsg2Result {#DatagramSocketSendMsg2Result}
*Defined in [benchmarkfidlsocket/benchmarkfidlsocket_socket.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlsocket_socket.test.fidl;l=45)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="DatagramSocketSendMsg2Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DatagramSocketSendMsg2Response'>DatagramSocketSendMsg2Response</a></code>
            </td>
            <td></td>
        </tr><tr id="DatagramSocketSendMsg2Result.err">
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>







