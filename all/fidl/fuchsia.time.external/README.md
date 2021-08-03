<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.time.external

<p>Defines the protocols used to sample UTC time using time synchronization
protocols such as NTP.</p>
<p>New time protocols may be added to the system by implementing the server
side of one or more of these protocols. The core timekeeper system acts as
the client and uses produced samples to update the system time.</p>
<p>Implementing PushSource is preferred, as it allows the server to decide when
to produce samples. The server has knowledge of the particular protocol it
understands and is therefore better informed when to produce a timesample.</p>
<p>UTC time is distributed by the system. Clients that need to obtain UTC time
should use the standard libraries provided by their runtime.</p>


## **PROTOCOLS**

## PullSource {#PullSource}
*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=32)*

<p>A protocol for time sources that produce time samples on demand.</p>


### NextPossibleSampleTime {#PullSource.NextPossibleSampleTime}

<p>Returns the monotonic time at which the PullSource is willing to produce
another sample. If the PullSource is not rate limited it may return the
current monotonic time or earlier.</p>


#### Request {#PullSource.NextPossibleSampleTime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PullSource.NextPossibleSampleTime_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>next_possible_time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>

### Sample {#PullSource.Sample}

<p>Produce a new time sample.</p>
<p>Returns a RATE_LIMITED error if the client should wait before requesting
another sample. For example, this can occur if a server requests that the
source make less frequent requests. In this case, the client should call
<code>NextSampleTime</code> to retrieve the next time it may request a sample.</p>


#### Request {#PullSource.Sample_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PullSource.Sample_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PullSource_Sample_Result'>PullSource_Sample_Result</a></code>
            </td>
        </tr></table>

### UpdateDeviceProperties {#PullSource.UpdateDeviceProperties}

<p>Notifies the time source of changes to global properties of the device
that it may use to increase accuracy of time measurements.</p>


#### Request {#PullSource.UpdateDeviceProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#Properties'>Properties</a></code>
            </td>
        </tr></table>



## PushSource {#PushSource}
*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=58)*

<p>A protocol for time sources that produce time samples on a schedule that it
dictates. A PushSource does not report errors to clients as it is responsible
for handling them internally. Instead, a PushSource reports a general health
indication through the <code>WatchHealth</code> method to reflect whether or not it
expects to successfully produce time samples.</p>


### UpdateDeviceProperties {#PushSource.UpdateDeviceProperties}

<p>Notifies the time source of changes to global properties of the device
that it may use to increase accuracy of time measurements.</p>


#### Request {#PushSource.UpdateDeviceProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#Properties'>Properties</a></code>
            </td>
        </tr></table>



### WatchSample {#PushSource.WatchSample}

<p>Watch for new time samples from the time source. This method is a hanging
get and returns the latest time sample if one is available and has not
already been returned to the client. If no such sample is available, the
method will hang until one is produced and return it then.</p>
<p>Note that it is entirely at the discretion of the PushSource
implementation when to produce a sample and a call to WatchSample does
not necessarily trigger sample collection.</p>
<p>In the case a client sends a second WatchSample request while another
request is active, the channel is closed with a ZX_ERR_BAD_STATE
epitaph.</p>


#### Request {#PushSource.WatchSample_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PushSource.WatchSample_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sample</code></td>
            <td>
                <code><a class='link' href='#TimeSample'>TimeSample</a></code>
            </td>
        </tr></table>

### WatchStatus {#PushSource.WatchStatus}

<p>Watch for changes in the status of the time source.</p>
<p>This method is a hanging get that returns when the status changes from
the last status reported to the client.</p>
<p>In the case a client sends a second WatchStatus request while another
request is active, the channel is closed with a ZX_ERR_BAD_STATE
epitaph.</p>


#### Request {#PushSource.WatchStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#PushSource.WatchStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## TimeSource {#TimeSource}
*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=22)*

<p>A protocol which defines common methods for all time sources. Should not be
implemented directly.</p>


### UpdateDeviceProperties {#TimeSource.UpdateDeviceProperties}

<p>Notifies the time source of changes to global properties of the device
that it may use to increase accuracy of time measurements.</p>


#### Request {#TimeSource.UpdateDeviceProperties_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>properties</code></td>
            <td>
                <code><a class='link' href='#Properties'>Properties</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### PullSource_Sample_Response  {#PullSource_Sample_Response data-text="PullSource_Sample_Response"}
*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=40)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PullSource_Sample_Response.sample">
            <td><code>sample</code></td>
            <td>
                <code><a class='link' href='#TimeSample'>TimeSample</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=125)*

<p>Enum of reasons why producing a time sample failed.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>1</code></td>
            <td><p>An error occurred that cannot be classified as one of the more specific
error statuses.</p>

</td>
        </tr><tr id="Error.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>2</code></td>
            <td><p>An internal error occurred. This usually indicates a bug in the
component implementation.</p>

</td>
        </tr><tr id="Error.RESOURCE">
            <td><code>RESOURCE</code></td>
            <td><code>3</code></td>
            <td><p>A local resource error occurred such as IO, FIDL, or memory allocation
failure.</p>

</td>
        </tr><tr id="Error.NETWORK">
            <td><code>NETWORK</code></td>
            <td><code>4</code></td>
            <td><p>A network error occurred.</p>

</td>
        </tr><tr id="Error.HARDWARE">
            <td><code>HARDWARE</code></td>
            <td><code>5</code></td>
            <td><p>Some hardware that the time source depends on failed.</p>

</td>
        </tr><tr id="Error.PROTOCOL">
            <td><code>PROTOCOL</code></td>
            <td><code>6</code></td>
            <td><p>A retriable error specific to the implemented time protocol occurred, such
as a malformed response from a remote server.</p>

</td>
        </tr><tr id="Error.PROTOCOL_UNRECOVERABLE">
            <td><code>PROTOCOL_UNRECOVERABLE</code></td>
            <td><code>7</code></td>
            <td><p>Sampling failed in a nonretriable way. Examples include failed
authentication, or a missing configuration.</p>

</td>
        </tr><tr id="Error.RATE_LIMITED">
            <td><code>RATE_LIMITED</code></td>
            <td><code>8</code></td>
            <td><p>The request was made too soon and the client should wait before making
another request.</p>

</td>
        </tr></table>

### Status [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Status}
Type: <code>uint32</code>

*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=102)*

<p>Enum of states a PullSource may be in.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Status.INITIALIZING">
            <td><code>INITIALIZING</code></td>
            <td><code>0</code></td>
            <td><p>The time source is performing setup steps or waiting for dependencies such
as network to become available.</p>

</td>
        </tr><tr id="Status.OK">
            <td><code>OK</code></td>
            <td><code>1</code></td>
            <td><p>The time source is healthy and expects to produce time samples.</p>

</td>
        </tr><tr id="Status.UNKNOWN_UNHEALTHY">
            <td><code>UNKNOWN_UNHEALTHY</code></td>
            <td><code>2</code></td>
            <td><p>The time source does not expect to produce time samples for reasons that
cannot be classified as one of the more specific statuses.</p>

</td>
        </tr><tr id="Status.NETWORK">
            <td><code>NETWORK</code></td>
            <td><code>3</code></td>
            <td><p>The time source is unable to produce time samples due to network availability
issues.</p>

</td>
        </tr><tr id="Status.HARDWARE">
            <td><code>HARDWARE</code></td>
            <td><code>4</code></td>
            <td><p>The time source is unable to produce time samples due to hardware issues.</p>

</td>
        </tr><tr id="Status.PROTOCOL">
            <td><code>PROTOCOL</code></td>
            <td><code>5</code></td>
            <td><p>The time source is unable to produce time samples due to errors specific to
the implemented time protocol.</p>

</td>
        </tr><tr id="Status.RESOURCE">
            <td><code>RESOURCE</code></td>
            <td><code>6</code></td>
            <td><p>The time source is unable to produce time samples due to local resource errors
such as IO, FIDL, or memory allocation.</p>

</td>
        </tr></table>



## **TABLES**

### Properties  {#Properties data-text="Properties"}


*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=151)*

<p>Device global properties a time source may use to help it sample time.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### TimeSample  {#TimeSample data-text="TimeSample"}


*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=91)*

<p>A correspondence pair that describes a UTC time and the monotonic time at
which the time was measured.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TimeSample.utc">
            <td>1</td>
            <td><code>utc</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The UTC time sample. Must always be provided.</p>

</td>
        </tr><tr id="TimeSample.monotonic">
            <td>2</td>
            <td><code>monotonic</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The monotonic time at which the sample was most valid. Must always be provided.</p>

</td>
        </tr><tr id="TimeSample.standard_deviation">
            <td>3</td>
            <td><code>standard_deviation</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The standard deviation representing the error distribution of the UTC measurement.
Must always be provided.</p>

</td>
        </tr></table>



## **UNIONS**

### PullSource_Sample_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PullSource_Sample_Result data-text="PullSource_Sample_Result"}
*Defined in [fuchsia.time.external/external.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.time.external/external.fidl;l=40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PullSource_Sample_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PullSource_Sample_Response'>PullSource_Sample_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PullSource_Sample_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







