<link rel="stylesheet" href="../style.css" />

[TOC]

# benchmarkfidlresult





## **STRUCTS**

### ErrorSyntaxResponse  {#ErrorSyntaxResponse data-text="ErrorSyntaxResponse"}
*Defined in [benchmarkfidlresult/benchmarkfidlresult_result.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlresult_result.test.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorSyntaxResponse.ptrs">
            <td><code>ptrs</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorSyntaxResponse.payload_buffer_id">
            <td><code>payload_buffer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorSyntaxResponse.payload_offset">
            <td><code>payload_offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorSyntaxResponse.payload_size">
            <td><code>payload_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorSyntaxResponse.flags">
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorSyntaxResponse.buffer_config">
            <td><code>buffer_config</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ErrorSyntaxResponse.stream_segment_id">
            <td><code>stream_segment_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ErrorSyntaxResultStruct  {#ErrorSyntaxResultStruct data-text="ErrorSyntaxResultStruct"}
*Defined in [benchmarkfidlresult/benchmarkfidlresult_result.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlresult_result.test.fidl;l=24)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ErrorSyntaxResultStruct.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxResult'>ErrorSyntaxResult</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### ErrorSyntaxResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ErrorSyntaxResult data-text="ErrorSyntaxResult"}
*Defined in [benchmarkfidlresult/benchmarkfidlresult_result.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:fidling/gen/src/tests/benchmarks/fidl/benchmark_suite/benchmarkfidlresult_result.test.fidl;l=19)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ErrorSyntaxResult.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ErrorSyntaxResponse'>ErrorSyntaxResponse</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ErrorSyntaxResult.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
        </tr></table>







