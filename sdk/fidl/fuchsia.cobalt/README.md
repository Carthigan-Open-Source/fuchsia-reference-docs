[TOC]

# fuchsia.cobalt


## **PROTOCOLS**

## LoggerFactory {#LoggerFactory}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#81)*


### CreateLoggerFromProjectId {#CreateLoggerFromProjectId}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Logger'>Logger</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### CreateLoggerSimpleFromProjectId {#CreateLoggerSimpleFromProjectId}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#LoggerSimple'>LoggerSimple</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## LoggerBase {#LoggerBase}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#126)*

<p>LoggerBase Interface</p>

### LogEvent {#LogEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogEventCount {#LogEventCount}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogElapsedTime {#LogElapsedTime}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogFrameRate {#LogFrameRate}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogMemoryUsage {#LogMemoryUsage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### StartTimer {#StartTimer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### EndTimer {#EndTimer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## Logger {#Logger}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#441)*


### LogEvent {#LogEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogEventCount {#LogEventCount}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogElapsedTime {#LogElapsedTime}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogFrameRate {#LogFrameRate}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogMemoryUsage {#LogMemoryUsage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### StartTimer {#StartTimer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### EndTimer {#EndTimer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogIntHistogram {#LogIntHistogram}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>histogram</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistogramBucket'>HistogramBucket</a>&gt;[500]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogCustomEvent {#LogCustomEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CustomEventValue'>CustomEventValue</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogCobaltEvent {#LogCobaltEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#CobaltEvent'>CobaltEvent</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogCobaltEvents {#LogCobaltEvents}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CobaltEvent'>CobaltEvent</a>&gt;[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## LoggerSimple {#LoggerSimple}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#511)*

<p>LoggerSimple Interface</p>

### LogEvent {#LogEvent}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogEventCount {#LogEventCount}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogElapsedTime {#LogElapsedTime}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogFrameRate {#LogFrameRate}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogMemoryUsage {#LogMemoryUsage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### StartTimer {#StartTimer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### EndTimer {#EndTimer}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### LogIntHistogram {#LogIntHistogram}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>bucket_indices</code></td>
            <td>
                <code>vector&lt;uint32&gt;[500]</code>
            </td>
        </tr><tr>
            <td><code>bucket_counts</code></td>
            <td>
                <code>vector&lt;uint64&gt;[500]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## SystemDataUpdater {#SystemDataUpdater}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#546)*


### SetExperimentState {#SetExperimentState}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>experiments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Experiment'>Experiment</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

### SetChannel {#SetChannel}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>current_channel</code></td>
            <td>
                <code>string[256]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr></table>

## Controller {#Controller}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#11)*


### RequestSendSoon {#RequestSendSoon}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### BlockUntilEmpty {#BlockUntilEmpty}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>max_wait_seconds</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### GetNumSendAttempts {#GetNumSendAttempts}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetFailedSendAttempts {#GetFailedSendAttempts}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetNumObservationsAdded {#GetNumObservationsAdded}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_obs</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GenerateAggregatedObservations {#GenerateAggregatedObservations}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>day_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>report_ids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_obs</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#90)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Logger'>Logger</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#92)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#102)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#LoggerSimple'>LoggerSimple</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#104)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#135)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#136)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix6 {#SomeLongAnonymousPrefix6}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#161)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix7 {#SomeLongAnonymousPrefix7}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#163)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix8 {#SomeLongAnonymousPrefix8}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#180)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix9 {#SomeLongAnonymousPrefix9}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#182)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix10 {#SomeLongAnonymousPrefix10}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#200)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix11 {#SomeLongAnonymousPrefix11}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#202)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix12 {#SomeLongAnonymousPrefix12}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#219)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix13 {#SomeLongAnonymousPrefix13}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#221)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix14 {#SomeLongAnonymousPrefix14}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#282)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix15 {#SomeLongAnonymousPrefix15}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#284)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix16 {#SomeLongAnonymousPrefix16}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#335)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix17 {#SomeLongAnonymousPrefix17}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#336)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix18 {#SomeLongAnonymousPrefix18}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#470)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>histogram</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistogramBucket'>HistogramBucket</a>&gt;[500]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix19 {#SomeLongAnonymousPrefix19}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#472)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix20 {#SomeLongAnonymousPrefix20}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#484)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CustomEventValue'>CustomEventValue</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix21 {#SomeLongAnonymousPrefix21}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#485)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix22 {#SomeLongAnonymousPrefix22}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#492)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#CobaltEvent'>CobaltEvent</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix23 {#SomeLongAnonymousPrefix23}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#492)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix24 {#SomeLongAnonymousPrefix24}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#497)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CobaltEvent'>CobaltEvent</a>&gt;[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix25 {#SomeLongAnonymousPrefix25}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#497)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix26 {#SomeLongAnonymousPrefix26}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#522)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bucket_indices</code></td>
            <td>
                <code>vector&lt;uint32&gt;[500]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bucket_counts</code></td>
            <td>
                <code>vector&lt;uint64&gt;[500]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix27 {#SomeLongAnonymousPrefix27}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#526)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix28 {#SomeLongAnonymousPrefix28}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#553)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>experiments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Experiment'>Experiment</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix29 {#SomeLongAnonymousPrefix29}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#554)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix30 {#SomeLongAnonymousPrefix30}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#560)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>current_channel</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix31 {#SomeLongAnonymousPrefix31}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#560)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CustomEventValue {#CustomEventValue}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#347)*



<p>Logger Interface</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>dimension_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### HistogramBucket {#HistogramBucket}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#364)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CountEvent {#CountEvent}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#375)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Event {#Event}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#385)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### CobaltEvent {#CobaltEvent}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#417)*





<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_codes</code></td>
            <td>
                <code>vector&lt;uint32&gt;[5]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EventPayload'>EventPayload</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Experiment {#Experiment}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#535)*



<p>SystemProfileUpdater Interface</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>experiment_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>arm_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix33 {#SomeLongAnonymousPrefix33}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#18)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix34 {#SomeLongAnonymousPrefix34}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#29)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>max_wait_seconds</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix37 {#SomeLongAnonymousPrefix37}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#33)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>num</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix39 {#SomeLongAnonymousPrefix39}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#34)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>num</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix41 {#SomeLongAnonymousPrefix41}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#35)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>num_obs</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix42 {#SomeLongAnonymousPrefix42}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#52)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>day_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>report_ids</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix43 {#SomeLongAnonymousPrefix43}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt_controller.fidl#53)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>num_obs</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#135)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#136)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix6 {#SomeLongAnonymousPrefix6}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#161)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix7 {#SomeLongAnonymousPrefix7}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#163)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix8 {#SomeLongAnonymousPrefix8}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#180)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix9 {#SomeLongAnonymousPrefix9}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#182)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix10 {#SomeLongAnonymousPrefix10}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#200)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix11 {#SomeLongAnonymousPrefix11}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#202)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix12 {#SomeLongAnonymousPrefix12}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#219)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix13 {#SomeLongAnonymousPrefix13}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#221)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix14 {#SomeLongAnonymousPrefix14}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#282)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix15 {#SomeLongAnonymousPrefix15}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#284)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix16 {#SomeLongAnonymousPrefix16}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#335)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix17 {#SomeLongAnonymousPrefix17}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#336)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix4 {#SomeLongAnonymousPrefix4}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#135)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix5 {#SomeLongAnonymousPrefix5}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#136)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix6 {#SomeLongAnonymousPrefix6}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#161)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix7 {#SomeLongAnonymousPrefix7}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#163)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix8 {#SomeLongAnonymousPrefix8}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#180)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix9 {#SomeLongAnonymousPrefix9}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#182)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix10 {#SomeLongAnonymousPrefix10}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#200)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix11 {#SomeLongAnonymousPrefix11}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#202)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix12 {#SomeLongAnonymousPrefix12}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#219)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix13 {#SomeLongAnonymousPrefix13}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#221)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix14 {#SomeLongAnonymousPrefix14}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#282)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix15 {#SomeLongAnonymousPrefix15}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#284)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix16 {#SomeLongAnonymousPrefix16}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#335)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix17 {#SomeLongAnonymousPrefix17}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#336)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Status {#Status}
Type: <code>int32</code>

*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#61)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr>
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>EVENT_TOO_BIG</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>BUFFER_FULL</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>-1</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Value {#Value}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#356)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>string_value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>double_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>index_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr></table>

### EventPayload {#EventPayload}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#389)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#Event'>Event</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>event_count</code></td>
            <td>
                <code><a class='link' href='#CountEvent'>CountEvent</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>memory_bytes_used</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>int_histogram</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistogramBucket'>HistogramBucket</a>&gt;[500]</code>
            </td>
            <td></td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_BYTES_PER_EVENT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#39">MAX_BYTES_PER_EVENT</a></td>
            <td>
                    <code>102400</code>
                </td>
                <td><code>int64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_HISTOGRAM_BUCKETS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#42">MAX_HISTOGRAM_BUCKETS</a></td>
            <td>
                    <code>500</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_BATCHED_EVENTS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#46">MAX_BATCHED_EVENTS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COMPONENT_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#49">MAX_COMPONENT_LENGTH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_TIMER_ID_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#52">MAX_TIMER_ID_LENGTH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_EVENT_CODE_COUNT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#55">MAX_EVENT_CODE_COUNT</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_CHANNEL_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-cobalt/cobalt.fidl#58">MAX_CHANNEL_NAME_LENGTH</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



