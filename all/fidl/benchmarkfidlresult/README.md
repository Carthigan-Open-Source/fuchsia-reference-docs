[TOC]

# benchmarkfidlresult




## **STRUCTS**

### ErrorSyntaxResponse {#ErrorSyntaxResponse}
*Defined in [benchmarkfidlresult/benchmarkfidlresult_result.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlresult_result.test.fidl#9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>ptrs</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>payload_buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>payload_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>payload_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>buffer_config</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>stream_segment_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ErrorSyntaxResultStruct {#ErrorSyntaxResultStruct}
*Defined in [benchmarkfidlresult/benchmarkfidlresult_result.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlresult_result.test.fidl#25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxResult'>ErrorSyntaxResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### ErrorSyntaxResult {#ErrorSyntaxResult}
*Defined in [benchmarkfidlresult/benchmarkfidlresult_result.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlresult_result.test.fidl#20)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxResponse'>ErrorSyntaxResponse</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>







