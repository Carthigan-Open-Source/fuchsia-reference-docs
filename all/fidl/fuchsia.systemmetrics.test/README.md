<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.systemmetrics.test



## **PROTOCOLS**

## SystemMetricsLogger {#SystemMetricsLogger}
*Defined in [fuchsia.systemmetrics.test/systemmetrics.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/system-metrics-logger/fuchsia.systemmetrics.test/systemmetrics.test.fidl;l=16)*

<p>A protocol for managing on-demand system metrics logging.</p>


### StartLogging {#SystemMetricsLogger.StartLogging}

<p>Initiates logging at the specified interval, for the provided duration. Logging may be
terminated early with a call to <code>StopLogging</code>.</p>
<p>This call will fail if logging is already active. For this reason, a client may wish to
precede a <code>StartLogging</code> call with a <code>StopLogging</code> call, after which the only reason for the
logger to be active would be a conflict with another client.</p>
<ul>
<li>request <code>interval_ms</code> Length of the polling interval in milliseconds; must be positive.</li>
<li>request <code>duration_ms</code> Duration of logging in milliseconds; must be positive and larger
than <code>interval_ms</code>. After this duration, polling and logging will cease.</li>
<li>error a [fuchsia.systemmetrics.test/SystemMeticsLoggerError] value indicating why the
request failed.</li>
</ul>


#### Request {#SystemMetricsLogger.StartLogging_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>duration_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SystemMetricsLogger.StartLogging_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SystemMetricsLogger_StartLogging_Result'>SystemMetricsLogger_StartLogging_Result</a></code>
            </td>
        </tr></table>

### StartLoggingForever {#SystemMetricsLogger.StartLoggingForever}

<p>Initiates logging at the specifed interval. Logging will only end upon a <code>StopLogging</code> call.</p>
<p><code>StartLogging</code> should be preferred for usage in automated tests to ensure that logging
terminates even if the test crashes.</p>
<ul>
<li>request <code>interval_ms</code> Length of the polling interval in milliseconds; must be positive.</li>
<li>error a [fuchsia.systemmetrics.test/SystemMetricsLoggerError] value indicating why the
request failed.</li>
</ul>


#### Request {#SystemMetricsLogger.StartLoggingForever_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interval_ms</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#SystemMetricsLogger.StartLoggingForever_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#SystemMetricsLogger_StartLoggingForever_Result'>SystemMetricsLogger_StartLoggingForever_Result</a></code>
            </td>
        </tr></table>

### StopLogging {#SystemMetricsLogger.StopLogging}

<p>Terminates logging if active. It is valid to call this method when logging is inactive.</p>


#### Request {#SystemMetricsLogger.StopLogging_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SystemMetricsLogger.StopLogging_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### SystemMetricsLogger_StartLoggingForever_Response  {#SystemMetricsLogger_StartLoggingForever_Response data-text="SystemMetricsLogger_StartLoggingForever_Response"}
*Defined in [fuchsia.systemmetrics.test/systemmetrics.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/system-metrics-logger/fuchsia.systemmetrics.test/systemmetrics.test.fidl;l=44)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SystemMetricsLogger_StartLogging_Response  {#SystemMetricsLogger_StartLogging_Response data-text="SystemMetricsLogger_StartLogging_Response"}
*Defined in [fuchsia.systemmetrics.test/systemmetrics.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/system-metrics-logger/fuchsia.systemmetrics.test/systemmetrics.test.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### SystemMetricsLoggerError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SystemMetricsLoggerError}
Type: <code>uint32</code>

*Defined in [fuchsia.systemmetrics.test/systemmetrics.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/system-metrics-logger/fuchsia.systemmetrics.test/systemmetrics.test.fidl;l=7)*

<p>Errors associated with SystemMetricsLogger methods.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SystemMetricsLoggerError.INVALID_ARGUMENT">
            <td><code>INVALID_ARGUMENT</code></td>
            <td><code>1</code></td>
            <td><p>Indicates that an invalid argument was provided.</p>

</td>
        </tr><tr id="SystemMetricsLoggerError.ALREADY_LOGGING">
            <td><code>ALREADY_LOGGING</code></td>
            <td><code>2</code></td>
            <td><p>Requests to start logging will fail if logging is already active.</p>

</td>
        </tr></table>





## **UNIONS**

### SystemMetricsLogger_StartLoggingForever_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#SystemMetricsLogger_StartLoggingForever_Result data-text="SystemMetricsLogger_StartLoggingForever_Result"}
*Defined in [fuchsia.systemmetrics.test/systemmetrics.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/system-metrics-logger/fuchsia.systemmetrics.test/systemmetrics.test.fidl;l=44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SystemMetricsLogger_StartLoggingForever_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SystemMetricsLogger_StartLoggingForever_Response'>SystemMetricsLogger_StartLoggingForever_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SystemMetricsLogger_StartLoggingForever_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SystemMetricsLoggerError'>SystemMetricsLoggerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### SystemMetricsLogger_StartLogging_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#SystemMetricsLogger_StartLogging_Result data-text="SystemMetricsLogger_StartLogging_Result"}
*Defined in [fuchsia.systemmetrics.test/systemmetrics.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/system-metrics-logger/fuchsia.systemmetrics.test/systemmetrics.test.fidl;l=32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="SystemMetricsLogger_StartLogging_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#SystemMetricsLogger_StartLogging_Response'>SystemMetricsLogger_StartLogging_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="SystemMetricsLogger_StartLogging_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#SystemMetricsLoggerError'>SystemMetricsLoggerError</a></code>
            </td>
            <td>
</td>
        </tr></table>







