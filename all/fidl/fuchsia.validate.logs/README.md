<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.validate.logs



## **PROTOCOLS**

## EncodingPuppet {#EncodingPuppet}
*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/encoding/fidl/validate_logs.test.fidl;l=14)*



### Encode {#EncodingPuppet.Encode}

<p>Log takes a record and converts it into a buffer.
Returns an error if record contains unsupported type</p>


#### Request {#EncodingPuppet.Encode_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics.stream/'>fuchsia.diagnostics.stream</a>/<a class='link' href='../fuchsia.diagnostics.stream/#Record'>Record</a></code>
            </td>
        </tr></table>


#### Response {#EncodingPuppet.Encode_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#EncodingPuppet_Encode_Result'>EncodingPuppet_Encode_Result</a></code>
            </td>
        </tr></table>

## LogSinkPuppet {#LogSinkPuppet}
*Defined in [fuchsia.validate.logs/sink-puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/sink/fidl/sink-puppet.test.fidl;l=39)*



### EmitLog {#LogSinkPuppet.EmitLog}

<p>Logs a record.</p>


#### Request {#LogSinkPuppet.EmitLog_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#RecordSpec'>RecordSpec</a></code>
            </td>
        </tr></table>


#### Response {#LogSinkPuppet.EmitLog_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### EmitPrintfLog {#LogSinkPuppet.EmitPrintfLog}

<p>Logs a printf record.</p>


#### Request {#LogSinkPuppet.EmitPrintfLog_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#PrintfRecordSpec'>PrintfRecordSpec</a></code>
            </td>
        </tr></table>


#### Response {#LogSinkPuppet.EmitPrintfLog_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetInfo {#LogSinkPuppet.GetInfo}

<p>Returns the information the puppet knows about itself.</p>


#### Request {#LogSinkPuppet.GetInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#LogSinkPuppet.GetInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#PuppetInfo'>PuppetInfo</a></code>
            </td>
        </tr></table>

### StopInterestListener {#LogSinkPuppet.StopInterestListener}

<p>Disables the interest listener</p>


#### Request {#LogSinkPuppet.StopInterestListener_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#LogSinkPuppet.StopInterestListener_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### EncodingPuppet_Encode_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EncodingPuppet_Encode_Response data-text="EncodingPuppet_Encode_Response"}
*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/encoding/fidl/validate_logs.test.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EncodingPuppet_Encode_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PrintfRecordSpec  {#PrintfRecordSpec data-text="PrintfRecordSpec"}
*Defined in [fuchsia.validate.logs/sink-puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/sink/fidl/sink-puppet.test.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PrintfRecordSpec.record">
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='#RecordSpec'>RecordSpec</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PrintfRecordSpec.printf_arguments">
            <td><code>printf_arguments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PrintfValue'>PrintfValue</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PrintfRecordSpec.msg">
            <td><code>msg</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PuppetInfo  {#PuppetInfo data-text="PuppetInfo"}
*Defined in [fuchsia.validate.logs/sink-puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/sink/fidl/sink-puppet.test.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PuppetInfo.tag">
            <td><code>tag</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PuppetInfo.pid">
            <td><code>pid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PuppetInfo.tid">
            <td><code>tid</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#koid'>koid</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RecordSpec  {#RecordSpec data-text="RecordSpec"}
*Defined in [fuchsia.validate.logs/sink-puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/sink/fidl/sink-puppet.test.fidl;l=26)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RecordSpec.file">
            <td><code>file</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RecordSpec.line">
            <td><code>line</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RecordSpec.record">
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics.stream/'>fuchsia.diagnostics.stream</a>/<a class='link' href='../fuchsia.diagnostics.stream/#Record'>Record</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### PuppetError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PuppetError}
Type: <code>uint32</code>

*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/encoding/fidl/validate_logs.test.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PuppetError.UnsupportedRecord">
            <td><code>UnsupportedRecord</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### EncodingPuppet_Encode_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#EncodingPuppet_Encode_Result data-text="EncodingPuppet_Encode_Result"}
*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/encoding/fidl/validate_logs.test.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="EncodingPuppet_Encode_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#EncodingPuppet_Encode_Response'>EncodingPuppet_Encode_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="EncodingPuppet_Encode_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#PuppetError'>PuppetError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PrintfValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PrintfValue data-text="PrintfValue"}
*Defined in [fuchsia.validate.logs/sink-puppet.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/sink/fidl/sink-puppet.test.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PrintfValue.unsigned_integer_value">
            <td><code>unsigned_integer_value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="PrintfValue.string_value">
            <td><code>string_value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="PrintfValue.float_value">
            <td><code>float_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr><tr id="PrintfValue.integer_value">
            <td><code>integer_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ARG_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/logs/sink/fidl/sink-puppet.test.fidl;l=11">MAX_ARG_NAME_LENGTH</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A small(ish) limit on the length of argument names is used because argument names are expected
to be used repeatedly, many times.</p>

</td>
        </tr>
    
</table>



