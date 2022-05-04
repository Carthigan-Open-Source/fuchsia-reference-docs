<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.cobalt

<p>Cobalt is the Fuchsia service used to log, collect and analyze metrics.
The two main pillars of Cobalt are protecting user privacy and providing
high-quality, aggregate metrics to serve system and component software
developers' needs.</p>
<p>This file contains interfaces that allow clients to log Events to
Cobalt.</p>
<p>To use Cobalt, you must have a Project and one or more Metrics registered
with the Cobalt registration system. You must also register one or more
Reports in order to see the results of your logging aggregated over
all Fuchsia devices. Registration of Projects, Metrics and Reports consists
of entries in the YAML files in this repo:
https:///cobalt-analytics.googlesource.com/config/.
In a Garnet checkout that is mapped to ///third_party/cobalt_config.
Each registered object has an integer ID and those IDs are used as
parameters in the methods in this file.</p>
<p>While Cobalt's code and registration files are open source, the running
system being managed by the Cobalt team is currently intended to be used by
software engineers at Google in order to collect metrics in a way that
preserves our users' privacy. If you are a Google software engineer
please see our internal <a href="http://go/fuchsia-cobalt-userguide">user guide</a> or
ask for assistance from the Cobalt <a href="http://go/fuchsia-cobalt#comms">team</a>.</p>
<p>Usage: First use LoggerFactory to get a Logger for your
project. Then you log Events using the Log*() methods.
Events are accumulated by the cobalt FIDL service and periodically
Observations, derived from the logged Events, are sent to the Cobalt server,
where they are used to generate Reports.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>

## **PROTOCOLS**

## Controller {#Controller}
*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt_controller.fidl;l=24)*
<p>The Controller is primarily useful for testing the Cobalt service.
Cobalt clients should use the Logger.</p>

### BlockUntilEmpty {#Controller.BlockUntilEmpty}

<p>The Cobalt FIDL service will block, not processing any further FIDL
requests or responses, on either this interface or the Logger interface,
until either <code>max_wait_seconds</code> have elapsed or the Cobalt service's
worker thread has successfully sent all previously added Observations to
the Shuffler. The response will be returned after the blocking period has
ended. Note that this method does not request an expedited send and so it
is possible that the worker thread is currently waiting for the next
scheduled send time and so the empty state will not be achieved prior
that time.</p>

#### Request {#Controller.BlockUntilEmpty_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>max_wait_seconds</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Controller.BlockUntilEmpty_Response}

&lt;EMPTY&gt;

### GenerateAggregatedObservations {#Controller.GenerateAggregatedObservations}

<p>Triggers Cobalt to generate Observations based on locally aggregated
event data and write them to the local ObservationStore. In a non-test
environment this would normally be done periodically by a background
thread. In a test environment this method should be invoked against an
instance of the Cobalt FIDL service that was passed the flag
--start_event_aggregator_worker=false.</p>
<p><code>day_index</code> The index of the day for which locally aggregated
Observations should be generated.</p>
<p><code>report_specs</code> A vector of specifications identifying the reports to
return the number of observations for.</p>
<p>Returns a vector whose k-th element is the number of observations
generated for the k-th element of <code>report_specs</code>. If <code>report_specs</code>
is the empty vector, then an empty vector is returned.</p>

#### Request {#Controller.GenerateAggregatedObservations_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>day_index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>report_specs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ReportSpec'>ReportSpec</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Controller.GenerateAggregatedObservations_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>num_obs</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
        </tr>
</table>

### GetFailedSendAttempts {#Controller.GetFailedSendAttempts}


#### Request {#Controller.GetFailedSendAttempts_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetFailedSendAttempts_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>num</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### GetNumEventAggregatorRuns {#Controller.GetNumEventAggregatorRuns}


#### Request {#Controller.GetNumEventAggregatorRuns_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetNumEventAggregatorRuns_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>num_runs</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

### GetNumObservationsAdded {#Controller.GetNumObservationsAdded}


#### Request {#Controller.GetNumObservationsAdded_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetNumObservationsAdded_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>num_obs</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>

### GetNumSendAttempts {#Controller.GetNumSendAttempts}

<p>These diagnostic stats are mostly useful in a testing environment but
may possibly prove useful in production also.</p>

#### Request {#Controller.GetNumSendAttempts_Request}

&lt;EMPTY&gt;


#### Response {#Controller.GetNumSendAttempts_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>num</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### ListenForInitialized {#Controller.ListenForInitialized}

<p>Requests that the caller be notified after the Cobalt FIDL service
is in the fully-initialized state.</p>
<p>Cobalt starts serving requests before it is fully initialized. In this
pre-initialized state it will buffer incoming log events in memory
but not complete their processing. After Cobalt becomes fully
initialized the events in the bufer are fully processed.</p>
<p>A partial list of things that must happen before Cobalt enters the
fully-initialized state are:</p>
<ul>
<li>Cobalt must by notified by the timekeeper service that the system
clock has become accurate--usually because the time has been
fetched from a trusted network resource.</li>
</ul>
<p>The callback to this method will be invoked after Cobalt transistions</p>

#### Request {#Controller.ListenForInitialized_Request}

&lt;EMPTY&gt;


#### Response {#Controller.ListenForInitialized_Response}

&lt;EMPTY&gt;

### RequestSendSoon {#Controller.RequestSendSoon}

<p>Requests that the collection of Observations that are currently cached
locally be sent to the Cobalt server soon. Cobalt will send the
Observations in one or more batches and will retry several times upon
failure. The response occurs only after that procedure is completed. A
return value of true indicates that all Observations were successfully
sent. A return value of false indicates otherwise.</p>

#### Request {#Controller.RequestSendSoon_Request}

&lt;EMPTY&gt;


#### Response {#Controller.RequestSendSoon_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>

## Logger {#Logger}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=482)*
<p>Logger is an extension of the LoggerBase interface that adds some additional
methods that do not naturally conform to the Simple layout. We opt for
a natural easy-to-understand interface at the cost of not being &quot;Simple&quot;.
See the interface LoggerSimple below for versions of some of these methods
that do conform to the Simple layout.</p>

### EndTimer {#Logger.EndTimer}

<p>This method is part of Cobalt's helper service for measuring the time
delta between two events that occur in different processes. This ends
the timer. A corresponding invocation of StartTimer() with the same
<code>timer_id</code> starts the timer. After both StartTimer() and EndTimer() have
been invoked, LogElapsedTime() will be invoked with the difference
between the end timestamp and the start timestamp as the value of
<code>duration_microseconds</code>. It is OK if Cobalt receives the EndTimer()
call before the StartTimer() call.</p>
<p><code>timer_id</code> The ID of the timer being ended. This is an arbitrary
non-empty string provided by the caller and it is the caller's
responsibility to ensure that Cobalt receives a pair of StartTimer(),
EndTimer() calls with this id before the timeout and without any
intervening additional calls to StartTimer() or EndTimer() using the same
id. Once such a pair is received Cobalt will delete the timer with this
ID and after that the ID may be re-used.</p>
<p><code>timestamp</code> The timestamp to set as the end of the timer. The units must
be microseconds. The absolute value does not matter, only the difference
between the end and start timestamps will be used.</p>
<p><code>timeout_s</code> The number of seconds Cobalt should wait to receive the
corresponding EndTimer() call with the same <code>timer_id</code>. If Cobalt has
already received the corresponding EndTimer() call before receiving this
StartTimer() call then this value is ignored as the timeout has already
been set by the EndTimer() call. If Cobalt does not receive the
corresponding EndTimer() call before the timeout then the timer will be
deleted and this invocation of StartTimer() will be forgotten. Must be a
positive value less than 300.</p>
<p><code>status</code> Returns OK on success. There are two success cases:
(i) Cobalt does not currently have any timers with the given
timer_id. In that case this call creates a new timer with
the given ID and end timestamp.
(ii) Cobalt currently has a timer with the given timer_id for
which it has received exactly one StartTimer() call and no
EndTimer() calls. In this case Cobalt will delete the
timer and invoke LogElapsedTime() using the difference
between the end timestamp and the start timestamp as the
value of <code>duration_micros</code>. It is ok if this value is
negative.
Returns INVALID_ARGUMENTS if <code>timer_id</code> is empty, the timeout
is not positive and less than 5 minutes or Cobalt currently
has a timer with the given timer_ID and it already has an end
timestamp. In the last case Cobalt will delete the timer with
the given <code>timer_id</code> and this invocation of EndTimer()
will be forgotten.
Any error returned by LogElapsedTime() may also be returned by this
method.</p>

#### Request {#Logger.EndTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Logger.EndTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogCobaltEvent {#Logger.LogCobaltEvent}

<p>Logs a CobaltEvent. This method offers an alternative API to Cobalt that
uses a single method with a variadic parameter instead of the multiple
methods defined above. The reason to use this method is that a
CobaltEvent allows multiple event codes to be specified whereas the
methods above allow only a single event code.</p>

#### Request {#Logger.LogCobaltEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#CobaltEvent'>CobaltEvent</a></code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogCobaltEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogCobaltEvents {#Logger.LogCobaltEvents}

<p>Logs a list of CobaltEvents. This method is equivalent to invoking
LogCobaltEvent() multiple times but is more efficient as it requires only
a single FIDL call.</p>

#### Request {#Logger.LogCobaltEvents_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>events</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CobaltEvent'>CobaltEvent</a>&gt;[500]</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogCobaltEvents_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogCustomEvent {#Logger.LogCustomEvent}

<p>Logs a custom Event. The semantics of the Metric are specified in the
Metric definition.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type CUSTOM.</p>
<p><code>event_values</code> The values for the custom Event. There is one value for
each dimension of the Metric. The number and types of the values must
be consistent with the dimensions declared in the Metric definition.</p>

#### Request {#Logger.LogCustomEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CustomEventValue'>CustomEventValue</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogCustomEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogElapsedTime {#Logger.LogElapsedTime}

<p>Logs that an event lasted a given amount of time.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type ELAPSED_TIME.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. Any notion of component that makes sense may be used or use the
empty string if there is no natural notion of component.</p>
<p><code>elapsed_micros</code> The elapsed time of the event, specified as a number of
microseconds.</p>

#### Request {#Logger.LogElapsedTime_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogElapsedTime_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogEvent {#Logger.LogEvent}

<p>Logs the fact that an event has occurred.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type EVENT_OCCURRED.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>

#### Request {#Logger.LogEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogEventCount {#Logger.LogEventCount}

<p>Logs that an event has occurred a given number of times.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type EVENT_COUNT.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. Any notion of component that makes sense may be used or use the
empty string if there is no natural notion of component.</p>
<p><code>period_duration_micros</code> Optionally, the period of time over which the
<code>count</code> events occurred may be logged. If this is not relevant the value
may be set to 0. Otherwise specify the period duration as a number of
microseconds.</p>
<p><code>count</code> The number of times the event occurred. One may choose to always
set this value to 1 and always set</p>
<p><code>period_duration_micros</code> to 0 in order to achieve a semantics similar to
the LogEventOccurred() method, but with a <code>component</code>.</p>

#### Request {#Logger.LogEventCount_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
        <tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogEventCount_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogFrameRate {#Logger.LogFrameRate}

<p>Logs a measured average frame rate.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type FRAME_RATE.</p>
<p><code>event_code</code> The index of the event that associated with the frame-rate
measurement. The indexed set of all event codes and their labels is
specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the frame-rate
measurement may also be logged. Any notion of component that makes sense
may be used or use the empty string if there is no natural notion of
component.</p>
<p><code>fps</code> The average-frame rate in frames-per-second.</p>

#### Request {#Logger.LogFrameRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogFrameRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogIntHistogram {#Logger.LogIntHistogram}

<p>Logs a histogram over a set of integer buckets. The meaning of the
Metric and the buckets is specified in the Metric definition.</p>
<p>This method is intended to be used in situations where the client
wishes to aggregate a large number of integer-valued measurements
<em>in-process</em>, prior to submitting the data to Cobalt.
One reason a client may wish to do this is that the measurements occur
with very high frequency and it is not practical to make a FIDL call
for each individual measurement.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type INT_HISTOGRAM.</p>
<p><code>event_code</code> The index of the event type associated with the
integer-valued measurement. The indexed set of all event codes and their
labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with integer-valued
measurements may also be logged. Any notion of component that makes sense
may be used or use the empty string if there is no natural notion of
component.</p>
<p><code>histogram</code> The histogram to log. Each HistogramBucket gives the count
for one bucket of the histogram. The definitions of the buckets is given
in the Metric definition.</p>

#### Request {#Logger.LogIntHistogram_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>histogram</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistogramBucket'>HistogramBucket</a>&gt;[500]</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogIntHistogram_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogMemoryUsage {#Logger.LogMemoryUsage}

<p>Logs a measured memory usage.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type MEMORY_USAGE.</p>
<p><code>event_code</code> The index of the event type associated with the memory
usage. The indexed set of all event codes and their labels is specified
in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the memory usage may
also be logged. Any notion of component that makes sense may be used or
use the empty string if there is no natural notion of component.</p>
<p><code>bytes</code> The memory used, in bytes.</p>

#### Request {#Logger.LogMemoryUsage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#Logger.LogMemoryUsage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### StartTimer {#Logger.StartTimer}

<p>This method is part of Cobalt's helper service for measuring the time
delta between two events that occur in different processes. This starts
the timer. A corresponding invocation of EndTimer() with the same
<code>timer_id</code> ends the timer. After both StartTimer() and EnvdTimer() have
been invoked, LogElapsedTime() will be invoked with the difference
between the end timestamp and the start timestamp as the value of
<code>duration_microseconds</code>. It is OK if Cobalt receives the EndTimer()
call before the StartTimer() call.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type ELAPSED_TIME.</p>
<p><code>event_code</code> The index of the event type to associate with the elapsed
time. This is passed to LogElapsedTime()</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. See the description at LogElapsedTime().</p>
<p><code>timer_id</code> The ID of the timer being started. This is an arbitrary
non-empty string provided by the caller and it is the caller's
responsibility to ensure that Cobalt receives a pair of StartTimer(),
EndTimer() calls with this id before the timeout and without any
intervening additional calls to StartTimer() or EndTimer() using the same
id. Once such a pair is received Cobalt will delete the timer with this
ID and after that the ID may be re-used.</p>
<p><code>timestamp</code> The timestamp to set as the start of the timer. The units
must be microseconds. The absolute value does not matter, only the
difference between the end and start timestamps will be used.</p>
<p><code>timeout_s</code> The number of seconds Cobalt should wait to receive the
corresponding EndTimer() call with the same <code>timer_id</code>. If Cobalt has
already received the corresponding EndTimer() call before receiving this
StartTimer() call then this value is ignored as the timeout has already
been set by the EndTimer() call. If Cobalt does not receive the
corresponding EndTimer() call before the timeout then the timer will be
deleted and this invocation of StartTimer() will be forgotten. Must be a
positive value less than 300.</p>
<p><code>status</code> Returns OK on success. There are two success cases:
(i) Cobalt does not currently have any timers with the given
timer_id. In that case this call creates a new timer with
the given ID and start timestamp.
(ii) Cobalt currently has a timer with the given timer_id for
which it has received exactly one EndTimer() call and no
StartTimer() calls. In this case Cobalt will delete the
timer and invoke LogElapsedTime() using the difference
between the end timestamp and the start timestamp as the
value of <code>duration_micros</code>. It is ok if this value is
negative.
Returns INVALID_ARGUMENTS if <code>timer_id</code> is empty, the timeout
is not positive and less than 5 minutes or Cobalt currently
has a timer with the given timer_ID and it already has a start
timestamp. In the last case Cobalt will delete the timer with
the given <code>timer_id</code> and this invocation of StartTimer()
will be forgotten.
Any error returned by LogElapsedTime() may also be returned by this
method.</p>

#### Request {#Logger.StartTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Logger.StartTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

## LoggerBase {#LoggerBase}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=129)*
<p>LoggerBase and its extensions are used to log Events to the Cobalt system.
The Cobalt FIDL service stores the Events locally for some period of time,
processes the Events to form Observations, and periodically uploads batches
of Observations to the Cobalt server. The Cobalt server processes the
Observations and generates Reports. See [TODO(rudominer)] for more
description of the Cobalt server and Reports.</p>
<p>LoggerBase or one of its extensions is associated with a single Cobalt
project.</p>
<p>This interface conforms to the Simple layout so that Simple bindings
may be generated for it. For the full interfaces, see Logger and LoggerSimple
below.</p>

### EndTimer {#LoggerBase.EndTimer}

<p>This method is part of Cobalt's helper service for measuring the time
delta between two events that occur in different processes. This ends
the timer. A corresponding invocation of StartTimer() with the same
<code>timer_id</code> starts the timer. After both StartTimer() and EndTimer() have
been invoked, LogElapsedTime() will be invoked with the difference
between the end timestamp and the start timestamp as the value of
<code>duration_microseconds</code>. It is OK if Cobalt receives the EndTimer()
call before the StartTimer() call.</p>
<p><code>timer_id</code> The ID of the timer being ended. This is an arbitrary
non-empty string provided by the caller and it is the caller's
responsibility to ensure that Cobalt receives a pair of StartTimer(),
EndTimer() calls with this id before the timeout and without any
intervening additional calls to StartTimer() or EndTimer() using the same
id. Once such a pair is received Cobalt will delete the timer with this
ID and after that the ID may be re-used.</p>
<p><code>timestamp</code> The timestamp to set as the end of the timer. The units must
be microseconds. The absolute value does not matter, only the difference
between the end and start timestamps will be used.</p>
<p><code>timeout_s</code> The number of seconds Cobalt should wait to receive the
corresponding EndTimer() call with the same <code>timer_id</code>. If Cobalt has
already received the corresponding EndTimer() call before receiving this
StartTimer() call then this value is ignored as the timeout has already
been set by the EndTimer() call. If Cobalt does not receive the
corresponding EndTimer() call before the timeout then the timer will be
deleted and this invocation of StartTimer() will be forgotten. Must be a
positive value less than 300.</p>
<p><code>status</code> Returns OK on success. There are two success cases:
(i) Cobalt does not currently have any timers with the given
timer_id. In that case this call creates a new timer with
the given ID and end timestamp.
(ii) Cobalt currently has a timer with the given timer_id for
which it has received exactly one StartTimer() call and no
EndTimer() calls. In this case Cobalt will delete the
timer and invoke LogElapsedTime() using the difference
between the end timestamp and the start timestamp as the
value of <code>duration_micros</code>. It is ok if this value is
negative.
Returns INVALID_ARGUMENTS if <code>timer_id</code> is empty, the timeout
is not positive and less than 5 minutes or Cobalt currently
has a timer with the given timer_ID and it already has an end
timestamp. In the last case Cobalt will delete the timer with
the given <code>timer_id</code> and this invocation of EndTimer()
will be forgotten.
Any error returned by LogElapsedTime() may also be returned by this
method.</p>

#### Request {#LoggerBase.EndTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.EndTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogElapsedTime {#LoggerBase.LogElapsedTime}

<p>Logs that an event lasted a given amount of time.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type ELAPSED_TIME.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. Any notion of component that makes sense may be used or use the
empty string if there is no natural notion of component.</p>
<p><code>elapsed_micros</code> The elapsed time of the event, specified as a number of
microseconds.</p>

#### Request {#LoggerBase.LogElapsedTime_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.LogElapsedTime_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogEvent {#LoggerBase.LogEvent}

<p>Logs the fact that an event has occurred.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type EVENT_OCCURRED.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>

#### Request {#LoggerBase.LogEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.LogEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogEventCount {#LoggerBase.LogEventCount}

<p>Logs that an event has occurred a given number of times.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type EVENT_COUNT.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. Any notion of component that makes sense may be used or use the
empty string if there is no natural notion of component.</p>
<p><code>period_duration_micros</code> Optionally, the period of time over which the
<code>count</code> events occurred may be logged. If this is not relevant the value
may be set to 0. Otherwise specify the period duration as a number of
microseconds.</p>
<p><code>count</code> The number of times the event occurred. One may choose to always
set this value to 1 and always set</p>
<p><code>period_duration_micros</code> to 0 in order to achieve a semantics similar to
the LogEventOccurred() method, but with a <code>component</code>.</p>

#### Request {#LoggerBase.LogEventCount_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
        <tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.LogEventCount_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogFrameRate {#LoggerBase.LogFrameRate}

<p>Logs a measured average frame rate.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type FRAME_RATE.</p>
<p><code>event_code</code> The index of the event that associated with the frame-rate
measurement. The indexed set of all event codes and their labels is
specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the frame-rate
measurement may also be logged. Any notion of component that makes sense
may be used or use the empty string if there is no natural notion of
component.</p>
<p><code>fps</code> The average-frame rate in frames-per-second.</p>

#### Request {#LoggerBase.LogFrameRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.LogFrameRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogMemoryUsage {#LoggerBase.LogMemoryUsage}

<p>Logs a measured memory usage.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type MEMORY_USAGE.</p>
<p><code>event_code</code> The index of the event type associated with the memory
usage. The indexed set of all event codes and their labels is specified
in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the memory usage may
also be logged. Any notion of component that makes sense may be used or
use the empty string if there is no natural notion of component.</p>
<p><code>bytes</code> The memory used, in bytes.</p>

#### Request {#LoggerBase.LogMemoryUsage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.LogMemoryUsage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### StartTimer {#LoggerBase.StartTimer}

<p>This method is part of Cobalt's helper service for measuring the time
delta between two events that occur in different processes. This starts
the timer. A corresponding invocation of EndTimer() with the same
<code>timer_id</code> ends the timer. After both StartTimer() and EnvdTimer() have
been invoked, LogElapsedTime() will be invoked with the difference
between the end timestamp and the start timestamp as the value of
<code>duration_microseconds</code>. It is OK if Cobalt receives the EndTimer()
call before the StartTimer() call.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type ELAPSED_TIME.</p>
<p><code>event_code</code> The index of the event type to associate with the elapsed
time. This is passed to LogElapsedTime()</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. See the description at LogElapsedTime().</p>
<p><code>timer_id</code> The ID of the timer being started. This is an arbitrary
non-empty string provided by the caller and it is the caller's
responsibility to ensure that Cobalt receives a pair of StartTimer(),
EndTimer() calls with this id before the timeout and without any
intervening additional calls to StartTimer() or EndTimer() using the same
id. Once such a pair is received Cobalt will delete the timer with this
ID and after that the ID may be re-used.</p>
<p><code>timestamp</code> The timestamp to set as the start of the timer. The units
must be microseconds. The absolute value does not matter, only the
difference between the end and start timestamps will be used.</p>
<p><code>timeout_s</code> The number of seconds Cobalt should wait to receive the
corresponding EndTimer() call with the same <code>timer_id</code>. If Cobalt has
already received the corresponding EndTimer() call before receiving this
StartTimer() call then this value is ignored as the timeout has already
been set by the EndTimer() call. If Cobalt does not receive the
corresponding EndTimer() call before the timeout then the timer will be
deleted and this invocation of StartTimer() will be forgotten. Must be a
positive value less than 300.</p>
<p><code>status</code> Returns OK on success. There are two success cases:
(i) Cobalt does not currently have any timers with the given
timer_id. In that case this call creates a new timer with
the given ID and start timestamp.
(ii) Cobalt currently has a timer with the given timer_id for
which it has received exactly one EndTimer() call and no
StartTimer() calls. In this case Cobalt will delete the
timer and invoke LogElapsedTime() using the difference
between the end timestamp and the start timestamp as the
value of <code>duration_micros</code>. It is ok if this value is
negative.
Returns INVALID_ARGUMENTS if <code>timer_id</code> is empty, the timeout
is not positive and less than 5 minutes or Cobalt currently
has a timer with the given timer_ID and it already has a start
timestamp. In the last case Cobalt will delete the timer with
the given <code>timer_id</code> and this invocation of StartTimer()
will be forgotten.
Any error returned by LogElapsedTime() may also be returned by this
method.</p>

#### Request {#LoggerBase.StartTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerBase.StartTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

## LoggerFactory {#LoggerFactory}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=57)*
<p>LoggerFactory creates Loggers.</p>

### CreateLoggerFromProjectId {#LoggerFactory.CreateLoggerFromProjectId}

<p>Creates a Logger for the project with the given ID, using the state of
the metrics registry that is bundled with Cobalt. The project must be in
the &quot;fuchsia&quot; customer.</p>
<p><code>project_id</code> The ID of the client's Cobalt project.</p>
<p><code>status</code> Returns OK on success, SHUT_DOWN if the factory is no longer
creating new loggers, or INVALID_ARGUMENTS if there is no project with
the given ID in the version of the metrics registry that is bundled
with Cobalt.</p>

#### Request {#LoggerFactory.CreateLoggerFromProjectId_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Logger'>Logger</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#LoggerFactory.CreateLoggerFromProjectId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### CreateLoggerFromProjectSpec {#LoggerFactory.CreateLoggerFromProjectSpec}

<p>Creates a Logger for the project specified, using the state of the
metrics registry that is bundled with Cobalt.</p>
<p><code>customer_id</code> The ID of the client's Cobalt customer.</p>
<p><code>project_id</code> The ID of the client's Cobalt project.</p>
<p><code>status</code> Returns OK on success or INVALID_ARGUMENTS if there is no
project with the given IDs in the version of the metrics registry that
is bundled with Cobalt.</p>

#### Request {#LoggerFactory.CreateLoggerFromProjectSpec_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>customer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Logger'>Logger</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#LoggerFactory.CreateLoggerFromProjectSpec_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### CreateLoggerSimpleFromProjectId {#LoggerFactory.CreateLoggerSimpleFromProjectId}

<p>Creates a LoggerSimple for the project with the given ID, using the
state of the metrics registry that is bundled with Cobalt. The project
must be in the &quot;fuchsia&quot; customer.</p>
<p><code>project_id</code> The ID of the client's Cobalt project.</p>
<p><code>status</code> Returns OK on success or INVALID_ARGUMENTS if there is no
project with the given ID in the version of the metrics registry that
is bundled with Cobalt.</p>

#### Request {#LoggerFactory.CreateLoggerSimpleFromProjectId_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>logger</code></td>
            <td>
                <code>request&lt;<a class='link' href='#LoggerSimple'>LoggerSimple</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#LoggerFactory.CreateLoggerSimpleFromProjectId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

## LoggerSimple {#LoggerSimple}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=569)*
<p>LoggerSimple is an extension of the LoggerBase interface that adds some
additional methods intended to be used by lower-levels of the Fuchsia system.</p>
<p>This interface conforms to the Simple layout so that Simple bindings
may be generated for it.</p>

### EndTimer {#LoggerSimple.EndTimer}

<p>This method is part of Cobalt's helper service for measuring the time
delta between two events that occur in different processes. This ends
the timer. A corresponding invocation of StartTimer() with the same
<code>timer_id</code> starts the timer. After both StartTimer() and EndTimer() have
been invoked, LogElapsedTime() will be invoked with the difference
between the end timestamp and the start timestamp as the value of
<code>duration_microseconds</code>. It is OK if Cobalt receives the EndTimer()
call before the StartTimer() call.</p>
<p><code>timer_id</code> The ID of the timer being ended. This is an arbitrary
non-empty string provided by the caller and it is the caller's
responsibility to ensure that Cobalt receives a pair of StartTimer(),
EndTimer() calls with this id before the timeout and without any
intervening additional calls to StartTimer() or EndTimer() using the same
id. Once such a pair is received Cobalt will delete the timer with this
ID and after that the ID may be re-used.</p>
<p><code>timestamp</code> The timestamp to set as the end of the timer. The units must
be microseconds. The absolute value does not matter, only the difference
between the end and start timestamps will be used.</p>
<p><code>timeout_s</code> The number of seconds Cobalt should wait to receive the
corresponding EndTimer() call with the same <code>timer_id</code>. If Cobalt has
already received the corresponding EndTimer() call before receiving this
StartTimer() call then this value is ignored as the timeout has already
been set by the EndTimer() call. If Cobalt does not receive the
corresponding EndTimer() call before the timeout then the timer will be
deleted and this invocation of StartTimer() will be forgotten. Must be a
positive value less than 300.</p>
<p><code>status</code> Returns OK on success. There are two success cases:
(i) Cobalt does not currently have any timers with the given
timer_id. In that case this call creates a new timer with
the given ID and end timestamp.
(ii) Cobalt currently has a timer with the given timer_id for
which it has received exactly one StartTimer() call and no
EndTimer() calls. In this case Cobalt will delete the
timer and invoke LogElapsedTime() using the difference
between the end timestamp and the start timestamp as the
value of <code>duration_micros</code>. It is ok if this value is
negative.
Returns INVALID_ARGUMENTS if <code>timer_id</code> is empty, the timeout
is not positive and less than 5 minutes or Cobalt currently
has a timer with the given timer_ID and it already has an end
timestamp. In the last case Cobalt will delete the timer with
the given <code>timer_id</code> and this invocation of EndTimer()
will be forgotten.
Any error returned by LogElapsedTime() may also be returned by this
method.</p>

#### Request {#LoggerSimple.EndTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.EndTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogElapsedTime {#LoggerSimple.LogElapsedTime}

<p>Logs that an event lasted a given amount of time.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type ELAPSED_TIME.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. Any notion of component that makes sense may be used or use the
empty string if there is no natural notion of component.</p>
<p><code>elapsed_micros</code> The elapsed time of the event, specified as a number of
microseconds.</p>

#### Request {#LoggerSimple.LogElapsedTime_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.LogElapsedTime_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogEvent {#LoggerSimple.LogEvent}

<p>Logs the fact that an event has occurred.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type EVENT_OCCURRED.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>

#### Request {#LoggerSimple.LogEvent_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.LogEvent_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogEventCount {#LoggerSimple.LogEventCount}

<p>Logs that an event has occurred a given number of times.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type EVENT_COUNT.</p>
<p><code>event_code</code> The index of the event that occurred. The indexed set of all
event codes and their labels is specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. Any notion of component that makes sense may be used or use the
empty string if there is no natural notion of component.</p>
<p><code>period_duration_micros</code> Optionally, the period of time over which the
<code>count</code> events occurred may be logged. If this is not relevant the value
may be set to 0. Otherwise specify the period duration as a number of
microseconds.</p>
<p><code>count</code> The number of times the event occurred. One may choose to always
set this value to 1 and always set</p>
<p><code>period_duration_micros</code> to 0 in order to achieve a semantics similar to
the LogEventOccurred() method, but with a <code>component</code>.</p>

#### Request {#LoggerSimple.LogEventCount_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
        <tr>
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.LogEventCount_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogFrameRate {#LoggerSimple.LogFrameRate}

<p>Logs a measured average frame rate.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type FRAME_RATE.</p>
<p><code>event_code</code> The index of the event that associated with the frame-rate
measurement. The indexed set of all event codes and their labels is
specified in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the frame-rate
measurement may also be logged. Any notion of component that makes sense
may be used or use the empty string if there is no natural notion of
component.</p>
<p><code>fps</code> The average-frame rate in frames-per-second.</p>

#### Request {#LoggerSimple.LogFrameRate_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.LogFrameRate_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogIntHistogram {#LoggerSimple.LogIntHistogram}

<p>Logs a histogram over a set of integer buckets. The meaning of the
Metric and the buckets is specified in the Metric definition.</p>
<p>See the method LogIntHistogram() in the Logger interface for more
information. This method is similar except that it adheres to the
requirements of Simple layout. Instead of a vector of HistogramBucekts
this version takes two parallel vectors of bucket indices and the
corresponding bucket counts.</p>

#### Request {#LoggerSimple.LogIntHistogram_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>bucket_indices</code></td>
            <td>
                <code>vector&lt;uint32&gt;[500]</code>
            </td>
        </tr>
        <tr>
            <td><code>bucket_counts</code></td>
            <td>
                <code>vector&lt;uint64&gt;[500]</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.LogIntHistogram_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### LogMemoryUsage {#LoggerSimple.LogMemoryUsage}

<p>Logs a measured memory usage.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type MEMORY_USAGE.</p>
<p><code>event_code</code> The index of the event type associated with the memory
usage. The indexed set of all event codes and their labels is specified
in the metric definition.</p>
<p><code>component</code> Optionally, a component associated with the memory usage may
also be logged. Any notion of component that makes sense may be used or
use the empty string if there is no natural notion of component.</p>
<p><code>bytes</code> The memory used, in bytes.</p>

#### Request {#LoggerSimple.LogMemoryUsage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>bytes</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.LogMemoryUsage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

### StartTimer {#LoggerSimple.StartTimer}

<p>This method is part of Cobalt's helper service for measuring the time
delta between two events that occur in different processes. This starts
the timer. A corresponding invocation of EndTimer() with the same
<code>timer_id</code> ends the timer. After both StartTimer() and EnvdTimer() have
been invoked, LogElapsedTime() will be invoked with the difference
between the end timestamp and the start timestamp as the value of
<code>duration_microseconds</code>. It is OK if Cobalt receives the EndTimer()
call before the StartTimer() call.</p>
<p><code>metric_id</code> ID of the metric to use. It must be one of the Metrics
from the ProjectProfile used to obtain this Logger, and it must be of
type ELAPSED_TIME.</p>
<p><code>event_code</code> The index of the event type to associate with the elapsed
time. This is passed to LogElapsedTime()</p>
<p><code>component</code> Optionally, a component associated with the event may also be
logged. See the description at LogElapsedTime().</p>
<p><code>timer_id</code> The ID of the timer being started. This is an arbitrary
non-empty string provided by the caller and it is the caller's
responsibility to ensure that Cobalt receives a pair of StartTimer(),
EndTimer() calls with this id before the timeout and without any
intervening additional calls to StartTimer() or EndTimer() using the same
id. Once such a pair is received Cobalt will delete the timer with this
ID and after that the ID may be re-used.</p>
<p><code>timestamp</code> The timestamp to set as the start of the timer. The units
must be microseconds. The absolute value does not matter, only the
difference between the end and start timestamps will be used.</p>
<p><code>timeout_s</code> The number of seconds Cobalt should wait to receive the
corresponding EndTimer() call with the same <code>timer_id</code>. If Cobalt has
already received the corresponding EndTimer() call before receiving this
StartTimer() call then this value is ignored as the timeout has already
been set by the EndTimer() call. If Cobalt does not receive the
corresponding EndTimer() call before the timeout then the timer will be
deleted and this invocation of StartTimer() will be forgotten. Must be a
positive value less than 300.</p>
<p><code>status</code> Returns OK on success. There are two success cases:
(i) Cobalt does not currently have any timers with the given
timer_id. In that case this call creates a new timer with
the given ID and start timestamp.
(ii) Cobalt currently has a timer with the given timer_id for
which it has received exactly one EndTimer() call and no
StartTimer() calls. In this case Cobalt will delete the
timer and invoke LogElapsedTime() using the difference
between the end timestamp and the start timestamp as the
value of <code>duration_micros</code>. It is ok if this value is
negative.
Returns INVALID_ARGUMENTS if <code>timer_id</code> is empty, the timeout
is not positive and less than 5 minutes or Cobalt currently
has a timer with the given timer_ID and it already has a start
timestamp. In the last case Cobalt will delete the timer with
the given <code>timer_id</code> and this invocation of StartTimer()
will be forgotten.
Any error returned by LogElapsedTime() may also be returned by this
method.</p>

#### Request {#LoggerSimple.StartTimer_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>event_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>component</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timer_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr>
        <tr>
            <td><code>timestamp</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>timeout_s</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#LoggerSimple.StartTimer_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>

## SystemDataUpdater {#SystemDataUpdater}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=612)*
<p>The SystemDataUpdater interface allows callers to update the state of
the SystemProfile in Cobalt. The changes are global and affect all loggers
running on the device.</p>

### SetSoftwareDistributionInfo {#SystemDataUpdater.SetSoftwareDistributionInfo}

<p>Sets Cobalt's view of the system-wide distribution information replacing the
existing values.</p>
<p><code>info</code> The specifications of the current system's software distribution.</p>

#### Request {#SystemDataUpdater.SetSoftwareDistributionInfo_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#SoftwareDistributionInfo'>SoftwareDistributionInfo</a></code>
            </td>
        </tr>
</table>


#### Response {#SystemDataUpdater.SetSoftwareDistributionInfo_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#Status'>Status</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### CobaltEvent  {#CobaltEvent data-text="CobaltEvent"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=458)*
<p>A specification of an event that occurred to be passed to LogCobaltEvent().
This is part of an alternative API to cobalt that uses a single method with a
variadic parameter instead of the multiple methods above. This technique
allows multiple event codes to be passed whereas the methods above support
only a single event code.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CobaltEvent.metric_id">
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID of the metric to use. It must be one of the Metrics from the
ProjectProfile used to obtain this Logger, and its type must match the
<code>payload</code> type.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CobaltEvent.event_codes">
            <td><code>event_codes</code></td>
            <td>
                <code>vector&lt;uint32&gt;[5]</code>
            </td>
            <td><p>The event codes for the event that occurred. There must be one event code
given for each dimension specified in the metric definition.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CobaltEvent.component">
            <td><code>component</code></td>
            <td>
                <code>string[64]?</code>
            </td>
            <td><p>Optionally, a component associated with the event that occurred may also
be logged also be logged. Any notion of component that makes sense may be
used or use the empty string if there is no natural notion of component.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CobaltEvent.payload">
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#EventPayload'>EventPayload</a></code>
            </td>
            <td><p>The event-specific information for the event to be logged.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CountEvent  {#CountEvent data-text="CountEvent"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=417)*
<p>Used to log that an event has occurred a given number of times. Using this
struct with LogCobaltEvent() is equivalent to invoking LogEventCount().</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CountEvent.period_duration_micros">
            <td><code>period_duration_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The number of microseconds over which this count was observed.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CountEvent.count">
            <td><code>count</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>The number of times the event occurred</p>
</td>
            <td>No default</td>
        </tr>
</table>

### CustomEventValue  {#CustomEventValue data-text="CustomEventValue"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=387)*
<p>A value for a custom Event. This is used by the method LogCustomEvent().</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="CustomEventValue.dimension_name">
            <td><code>dimension_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The name of the Metric dimension this value is for.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="CustomEventValue.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a></code>
            </td>
            <td><p>The value for that dimension.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### Event  {#Event data-text="Event"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=427)*
<p>Used to log an event that has no extra fields. Using this struct with
LogCobaltEvent() is equivalent to invoking LogEvent().</p>

&lt;EMPTY&gt;

### HistogramBucket  {#HistogramBucket data-text="HistogramBucket"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=405)*
<p>One bucket of histogram. This is used by the methods LogIntHistogram() from
Cobalt 1.0 and LogIntegerHistogram from Cobalt 1.1.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="HistogramBucket.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The index of the bucket. The MetricDefinition includes a specification
of a sequence of N+1 integer-range buckets that are indexed from
0, the underflow bucket, to N, the overflow bucket.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="HistogramBucket.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of values in that bucket.</p>
</td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### Status [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Status data-text="Status"}
Type: <code>int32</code>

*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=32)*
<p>Response codes for Logger operations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Status.OK">
<td><h3 id="Status.OK" class="add-link hide-from-toc">OK</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="Status.INVALID_ARGUMENTS">
<td><h3 id="Status.INVALID_ARGUMENTS" class="add-link hide-from-toc">INVALID_ARGUMENTS</h3></td>
            <td><code>1</code></td>
            <td><p>For example the supplied metric id is invalid.</p>
</td>
        </tr>
        <tr id="Status.EVENT_TOO_BIG">
<td><h3 id="Status.EVENT_TOO_BIG" class="add-link hide-from-toc">EVENT_TOO_BIG</h3></td>
            <td><code>2</code></td>
            <td><p>An attempt was made to log an Event whose serialized size exceeds
MAX_BYTES_PER_EVENT.</p>
</td>
        </tr>
        <tr id="Status.BUFFER_FULL">
<td><h3 id="Status.BUFFER_FULL" class="add-link hide-from-toc">BUFFER_FULL</h3></td>
            <td><code>3</code></td>
            <td><p>Cobalt's local buffer is temporarily full and cannot handle any more
Events at this time. Try again later. This condition should be rare</p>
</td>
        </tr>
        <tr id="Status.SHUT_DOWN">
<td><h3 id="Status.SHUT_DOWN" class="add-link hide-from-toc">SHUT_DOWN</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="Status.INTERNAL_ERROR">
<td><h3 id="Status.INTERNAL_ERROR" class="add-link hide-from-toc">INTERNAL_ERROR</h3></td>
            <td><code>-1</code></td>
            <td><p>Catch-all for unexpected errors.</p>
</td>
        </tr>
</table>


## **TABLES**

### ReportSpec  {#ReportSpec data-text="ReportSpec"}


*Defined in [fuchsia.cobalt/cobalt_controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt_controller.fidl;l=7)*
<p>A specification to identify a single Cobalt report.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ReportSpec.customer_id">
<td><h3 id="ReportSpec.customer_id" class="add-link hide-from-toc">1</h3></td>
            <td><code>customer_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The customer ID, as specified in Cobalt's metrics registry.</p>
</td>
        </tr>
        <tr id="ReportSpec.project_id">
<td><h3 id="ReportSpec.project_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>project_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The ID of the project, as specified in Cobalt's metrics registry.</p>
</td>
        </tr>
        <tr id="ReportSpec.metric_id">
<td><h3 id="ReportSpec.metric_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>metric_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The ID of the metric, as specified in Cobalt's metrics registry.</p>
</td>
        </tr>
        <tr id="ReportSpec.report_id">
<td><h3 id="ReportSpec.report_id" class="add-link hide-from-toc">4</h3></td>
            <td><code>report_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The ID of the report, as specified in Cobalt's metrics registry.</p>
</td>
        </tr>
</table>

### SoftwareDistributionInfo  {#SoftwareDistributionInfo data-text="SoftwareDistributionInfo"}


*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=597)*
<p>A collection of fields describing a system's software distribution.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="SoftwareDistributionInfo.current_channel">
<td><h3 id="SoftwareDistributionInfo.current_channel" class="add-link hide-from-toc">1</h3></td>
            <td><code>current_channel</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>The channel that the device last used as an update source. This value
may be empty to indicate that the device is not currently associated
with any channel.</p>
</td>
        </tr>
        <tr id="SoftwareDistributionInfo.current_realm">
<td><h3 id="SoftwareDistributionInfo.current_realm" class="add-link hide-from-toc">2</h3></td>
            <td><code>current_realm</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td><p>The realm of the device represented by the Omaha App ID. This value
may be empty to indicate that the device is not currently associated
with any realm.</p>
</td>
        </tr>
</table>


## **UNIONS**

### EventPayload [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#EventPayload data-text="EventPayload"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=430)*
<p>The variadic part of a CobaltEvent.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="EventPayload.event">
<td><h3 id="EventPayload.event" class="add-link hide-from-toc">1</h3></td>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#Event'>Event</a></code>
            </td>
            <td><p>This maps to a call to LogEvent().</p>
</td>
        </tr>
        <tr id="EventPayload.event_count">
<td><h3 id="EventPayload.event_count" class="add-link hide-from-toc">2</h3></td>
            <td><code>event_count</code></td>
            <td>
                <code><a class='link' href='#CountEvent'>CountEvent</a></code>
            </td>
            <td><p>This maps to a call to LogEventCount().</p>
</td>
        </tr>
        <tr id="EventPayload.elapsed_micros">
<td><h3 id="EventPayload.elapsed_micros" class="add-link hide-from-toc">3</h3></td>
            <td><code>elapsed_micros</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>This maps to a call to LogElapsedTime().</p>
</td>
        </tr>
        <tr id="EventPayload.fps">
<td><h3 id="EventPayload.fps" class="add-link hide-from-toc">4</h3></td>
            <td><code>fps</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>This maps to a call to LogFrameRate().</p>
</td>
        </tr>
        <tr id="EventPayload.memory_bytes_used">
<td><h3 id="EventPayload.memory_bytes_used" class="add-link hide-from-toc">5</h3></td>
            <td><code>memory_bytes_used</code></td>
            <td>
                <code>int64</code>
            </td>
            <td><p>This maps to a call to LogMemoryUsage().</p>
</td>
        </tr>
        <tr id="EventPayload.">
<td><h3 id="EventPayload." class="add-link hide-from-toc">6</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="EventPayload.int_histogram">
<td><h3 id="EventPayload.int_histogram" class="add-link hide-from-toc">7</h3></td>
            <td><code>int_histogram</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#HistogramBucket'>HistogramBucket</a>&gt;[500]</code>
            </td>
            <td><p>This maps to a call to LogIntHistogram().</p>
</td>
        </tr>
</table>

### Value [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Value data-text="Value"}
*Defined in [fuchsia.cobalt/cobalt.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=396)*
<p>A value that may be a string, int, double, or index.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Value.string_value">
<td><h3 id="Value.string_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>string_value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr>
        <tr id="Value.int_value">
<td><h3 id="Value.int_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr>
        <tr id="Value.double_value">
<td><h3 id="Value.double_value" class="add-link hide-from-toc">3</h3></td>
            <td><code>double_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr>
        <tr id="Value.index_value">
<td><h3 id="Value.index_value" class="add-link hide-from-toc">4</h3></td>
            <td><code>index_value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_BATCHED_EVENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=14">MAX_BATCHED_EVENTS</a></td>
                <td>
                    <code>500</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum number of Cobalt events that may be logged in a single
FIDL call.</p>
</td>
        </tr>
        <tr id="MAX_BYTES_PER_EVENT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=7">MAX_BYTES_PER_EVENT</a></td>
                <td>
                    <code>102400</code>
                </td>
                <td><code>int64</code></td>
            <td><p>The maximum size of a single Event is 100 KB.</p>
</td>
        </tr>
        <tr id="MAX_CHANNEL_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=26">MAX_CHANNEL_NAME_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Channels should not be longer than this.</p>
</td>
        </tr>
        <tr id="MAX_COMPONENT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=17">MAX_COMPONENT_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Component strings should not be longer than this.</p>
</td>
        </tr>
        <tr id="MAX_EVENT_CODE_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=23">MAX_EVENT_CODE_COUNT</a></td>
                <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>We only support up to 5 event_codes</p>
</td>
        </tr>
        <tr id="MAX_HISTOGRAM_BUCKETS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=10">MAX_HISTOGRAM_BUCKETS</a></td>
                <td>
                    <code>500</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>This is intended as a reasonable maximum number of histogram buckets per event.</p>
</td>
        </tr>
        <tr id="MAX_REALM_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=29">MAX_REALM_NAME_LENGTH</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Realm names should not be longer than this.</p>
</td>
        </tr>
        <tr id="MAX_TIMER_ID_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.cobalt/cobalt.fidl;l=20">MAX_TIMER_ID_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Timer ids should not be longer than this.</p>
</td>
        </tr>
</table>
