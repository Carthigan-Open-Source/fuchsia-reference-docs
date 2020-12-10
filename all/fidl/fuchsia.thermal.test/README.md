[TOC]

# fuchsia.thermal.test


## **PROTOCOLS**

## Control {#Control}
*Defined in [fuchsia.thermal.test/thermal_test_control.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.thermal.test/thermal_test_control.fidl#20)*

<p>fuchsia.thermal.test.Control</p>
<p>This protocol enables tests to manipulate thermal states via a test service.
A service would implement this protocol and fuchsia::thermal::Controller,
and would be injected into the environment of the component under test. Once
thermal actors have subscribed, a test suite would retrieve the number of
subscribed thermal actors and their supported thermal states, and would
directly trigger state-change commands sent to subscribed actors.</p>

### GetSupportedThermalStates {#fuchsia.thermal.test/Control.GetSupportedThermalStates}

<p>Retrieve the number of thermal states (including 0) supported by each
subscriber, sorted by time of subscription (from earliest to latest).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>thermal_states_for_subscribers</code></td>
            <td>
                <code>vector&lt;uint32&gt;[256]</code>
            </td>
        </tr></table>

### SetThermalState {#fuchsia.thermal.test/Control.SetThermalState}

<p>Send a thermal state change to the subscriber at the specified index.
This method's completion occurs only after its internal
fuchsia.thermal.Agent.SetThermalState call has completed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>subscriber</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TemperatureLogger {#TemperatureLogger}
*Defined in [fuchsia.thermal.test/temperaturelogger.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/power/temperature-logger/fuchsia.thermal.test/temperaturelogger.test.fidl#17)*

<p>A protocol for managing on-demand temperature logging.</p>

### StartLogging {#fuchsia.thermal.test/TemperatureLogger.StartLogging}

<p>Initiates logging at the specified interval, for the provided duration. Logging may be
terminated early with a call to <code>StopLogging</code>.</p>
<p>This call will fail if logging is already active. For this reason, a client may wish to
precede a <code>StartLogging</code> call with a <code>StopLogging</code> call, after which the only reason for the
logger to be active would be a conflict with another client.</p>
<ul>
<li>request <code>interval_ms</code> Length of the polling interval in milliseconds; must be positive.
All configured sensors will be polled, and temperatures logged to Inspect and trace, at
this interval.</li>
<li>request <code>duration_ms</code> Duration of logging in milliseconds; must be positive and larger
than <code>interval_ms</code>. After this duration, temperature polling and logging will cease.</li>
<li>error a [fuchsia.thermal.test/TemperatureLoggerError] value indicating why the request
failed.</li>
</ul>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TemperatureLogger_StartLogging_Result'>TemperatureLogger_StartLogging_Result</a></code>
            </td>
        </tr></table>

### StartLoggingForever {#fuchsia.thermal.test/TemperatureLogger.StartLoggingForever}

<p>Initiates logging at the specifed interval. Logging will only end upon a <code>StopLogging</code> call.</p>
<p><code>StartLogging</code> should be preferred for usage in automated tests to ensure that logging
terminates even if the test crashes.</p>
<ul>
<li>request <code>interval_ms</code> Length of the polling interval in milliseconds; must be positive.
All configured sensors will be polled, and temperatures logged to Inspect and trace, at
this interval.</li>
<li>error a [fuchsia.thermal.test/TemperatureLoggerError] value indicating why the request
failed.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interval_ms</code></td>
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
                <code><a class='link' href='#TemperatureLogger_StartLoggingForever_Result'>TemperatureLogger_StartLoggingForever_Result</a></code>
            </td>
        </tr></table>

### StopLogging {#fuchsia.thermal.test/TemperatureLogger.StopLogging}

<p>Terminates logging if active. It is valid to call this method when logging is inactive.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>





## **STRUCTS**

### TemperatureLogger_StartLoggingForever_Response {#TemperatureLogger_StartLoggingForever_Response}
*Defined in [fuchsia.thermal.test/temperaturelogger.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/power/temperature-logger/fuchsia.thermal.test/temperaturelogger.test.fidl#44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### TemperatureLogger_StartLogging_Response {#TemperatureLogger_StartLogging_Response}
*Defined in [fuchsia.thermal.test/temperaturelogger.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/power/temperature-logger/fuchsia.thermal.test/temperaturelogger.test.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### TemperatureLoggerError {#TemperatureLoggerError}
Type: <code>uint32</code>

*Defined in [fuchsia.thermal.test/temperaturelogger.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/power/temperature-logger/fuchsia.thermal.test/temperaturelogger.test.fidl#8)*

<p>Errors associated with TemperatureLogger methods.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TemperatureLoggerError.INVALID_ARGUMENT">
            <td><code>INVALID_ARGUMENT</code></td>
            <td><code>1</code></td>
            <td><p>Indicates that an invalid argument was provided.</p>
</td>
        </tr><tr id="TemperatureLoggerError.ALREADY_LOGGING">
            <td><code>ALREADY_LOGGING</code></td>
            <td><code>2</code></td>
            <td><p>Requests to start logging will fail if logging is already active.</p>
</td>
        </tr></table>





## **UNIONS**

### TemperatureLogger_StartLoggingForever_Result {#TemperatureLogger_StartLoggingForever_Result}
*Defined in [fuchsia.thermal.test/temperaturelogger.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/power/temperature-logger/fuchsia.thermal.test/temperaturelogger.test.fidl#44)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TemperatureLogger_StartLoggingForever_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TemperatureLogger_StartLoggingForever_Response'>TemperatureLogger_StartLoggingForever_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TemperatureLogger_StartLoggingForever_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TemperatureLoggerError'>TemperatureLoggerError</a></code>
            </td>
            <td></td>
        </tr></table>

### TemperatureLogger_StartLogging_Result {#TemperatureLogger_StartLogging_Result}
*Defined in [fuchsia.thermal.test/temperaturelogger.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/src/power/temperature-logger/fuchsia.thermal.test/temperaturelogger.test.fidl#32)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TemperatureLogger_StartLogging_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TemperatureLogger_StartLogging_Response'>TemperatureLogger_StartLogging_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="TemperatureLogger_StartLogging_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TemperatureLoggerError'>TemperatureLoggerError</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SUBSCRIBER_COUNT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.thermal.test/thermal_test_control.fidl#9">MAX_SUBSCRIBER_COUNT</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>This arbitrarily-chosen value is the maximum number of entries in the vector
<code>thermal_states_for_subscribers</code> returned by <code>GetSupportedThermalStates</code>.</p>
</td>
        </tr>
    
</table>



