[TOC]

# fuchsia.validate.logs


## **PROTOCOLS**

## Validate {#Validate}
*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/diagnostics/log-validator/fidl/validate_logs.test.fidl#15)*


### Log {#fuchsia.validate.logs/Validate.Log}

<p>Log takes a record and converts it into a buffer.
Returns an error if record contains unsupported type</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>record</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics.stream/'>fuchsia.diagnostics.stream</a>/<a class='link' href='../fuchsia.diagnostics.stream/#Record'>Record</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Validate_Log_Result'>Validate_Log_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Validate_Log_Response {#Validate_Log_Response}
*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/diagnostics/log-validator/fidl/validate_logs.test.fidl#18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Validate_Log_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ValidateError {#ValidateError}
Type: <code>uint32</code>

*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/diagnostics/log-validator/fidl/validate_logs.test.fidl#10)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ValidateError.UnsupportedRecord">
            <td><code>UnsupportedRecord</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Validate_Log_Result {#Validate_Log_Result}
*Defined in [fuchsia.validate.logs/validate_logs.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/diagnostics/log-validator/fidl/validate_logs.test.fidl#18)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Validate_Log_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Validate_Log_Response'>Validate_Log_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Validate_Log_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ValidateError'>ValidateError</a></code>
            </td>
            <td></td>
        </tr></table>







