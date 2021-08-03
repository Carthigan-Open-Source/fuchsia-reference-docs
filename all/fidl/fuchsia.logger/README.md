<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.logger



## **PROTOCOLS**

## Log {#Log}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=113)*

<p>Interface for LogListenerSafe to register to listen to logs.</p>


### DumpLogs {#Log.DumpLogs}

<p><b>DEPRECATED </b></p>

#### Request {#Log.DumpLogs_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListener'>LogListener</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### DumpLogsSafe {#Log.DumpLogsSafe}

<p>Dumps all cached logs by calling LogMany() followed by Done() on <code>log_listener</code>.
A null <code>options</code> indicates no filtering is requested.</p>


#### Request {#Log.DumpLogsSafe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListenerSafe'>LogListenerSafe</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### Listen {#Log.Listen}

<p><b>DEPRECATED </b></p>

#### Request {#Log.Listen_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListener'>LogListener</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### ListenSafe {#Log.ListenSafe}

<p>Dumps all cached logs by calling LogMany() in batches followed by Log() for each new log
message.
A null <code>options</code> indicates no filtering is requested.</p>


#### Request {#Log.ListenSafe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListenerSafe'>LogListenerSafe</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr></table>



### ListenSafeWithSelectors {#Log.ListenSafeWithSelectors}

<p>Listens to new log entries by calling Log() on <code>log_listener</code>.
A null <code>options</code> indicates no filtering is requested.</p>


#### Request {#Log.ListenSafeWithSelectors_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log_listener</code></td>
            <td>
                <code><a class='link' href='#LogListenerSafe'>LogListenerSafe</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#LogFilterOptions'>LogFilterOptions</a>?</code>
            </td>
        </tr><tr>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LogInterestSelector'>LogInterestSelector</a>&gt;[5]</code>
            </td>
        </tr></table>



## LogListener {#LogListener}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=194)*

<p>Included temporarily for backwards compatiblity. Use <code>LogListenerSafe</code>.</p>
<p><b>DEPRECATED </b></p>

### Done {#LogListener.Done}



#### Request {#LogListener.Done_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Log {#LogListener.Log}



#### Request {#LogListener.Log_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code><a class='link' href='#LogMessage'>LogMessage</a></code>
            </td>
        </tr></table>



### LogMany {#LogListener.LogMany}



#### Request {#LogListener.LogMany_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LogMessage'>LogMessage</a>&gt;</code>
            </td>
        </tr></table>



## LogListenerSafe {#LogListenerSafe}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=205)*

<p>A listener who will notify the <code>Log</code> of the receipt of each message.</p>


### Done {#LogListenerSafe.Done}

<p>Called when this listener was passed to <code>DumpLogsSafe()</code> and all cached logs have been sent.</p>


#### Request {#LogListenerSafe.Done_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Log {#LogListenerSafe.Log}

<p>Called for single messages.</p>
<p>The return value is used for flow control, and implementers should acknowledge receipt of
each message in order to continue receiving future messages.</p>


#### Request {#LogListenerSafe.Log_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code><a class='link' href='#LogMessage'>LogMessage</a></code>
            </td>
        </tr></table>


#### Response {#LogListenerSafe.Log_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### LogMany {#LogListenerSafe.LogMany}

<p>Called when serving cached logs.</p>
<p>Max logs size per call is <code>MAX_LOG_MANY_SIZE_BYTES</code> bytes.</p>
<p>The return value is used for flow control, and implementers should acknowledge receipt of
each batch in order to continue receiving future messages.</p>


#### Request {#LogListenerSafe.LogMany_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LogMessage'>LogMessage</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#LogListenerSafe.LogMany_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## LogSink {#LogSink}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=155)*

<p>Drains a program's logs.</p>


### Connect {#LogSink.Connect}

<p>Send this socket to be drained.</p>
<p>See //zircon/system/ulib/syslog/include/lib/syslog/wire_format.h for what is expected to be
received over the socket.</p>


#### Request {#LogSink.Connect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



### ConnectStructured {#LogSink.ConnectStructured}

<p>Send this socket to be drained, using the structured logs format.</p>
<p>See //docs/reference/diagnostics/logs/encoding.md for what is expected to be recieved over
the socket.</p>


#### Request {#LogSink.ConnectStructured_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>socket</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr></table>



### OnInterestChanged {#LogSink.OnInterestChanged}

<p>Use OnRegisterInterest instead.</p>
<p><b>DEPRECATED </b></p>



#### Response {#LogSink.OnInterestChanged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Interest'>Interest</a></code>
            </td>
        </tr></table>

### OnRegisterInterest {#LogSink.OnRegisterInterest}

<p>LogSink implementers emit this event whenever the scope of their
interest changes. Clients are expected to emit messages based on
the registered Interest. In the event that an empty interest is
conveyed, clients should emit messages based on their default
(compile time) configuration.</p>




#### Response {#LogSink.OnRegisterInterest_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Interest'>Interest</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### LogFilterOptions  {#LogFilterOptions data-text="LogFilterOptions"}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=58)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LogFilterOptions.filter_by_pid">
            <td><code>filter_by_pid</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogFilterOptions.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogFilterOptions.filter_by_tid">
            <td><code>filter_by_tid</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogFilterOptions.tid">
            <td><code>tid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogFilterOptions.verbosity">
            <td><code>verbosity</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>If more than zero, logs would be filtered based on verbosity and
<code>min_severity</code> would be ignored.</p>

</td>
            <td>No default</td>
        </tr><tr id="LogFilterOptions.min_severity">
            <td><code>min_severity</code></td>
            <td>
                <code><a class='link' href='#LogLevelFilter'>LogLevelFilter</a></code>
            </td>
            <td><p>Severity used as threshold to determine logging level.</p>

</td>
            <td>No default</td>
        </tr><tr id="LogFilterOptions.tags">
            <td><code>tags</code></td>
            <td>
                <code>vector&lt;string&gt;[16]</code>
            </td>
            <td><p>If non-empty, return all messages which contain at least one specified
tag.  If empty, messages will not be filtered by tag.
Passed tags should not be more than <code>MAX_TAG_LEN_BYTES</code> bytes in length
and max tags can be <code>MAX_TAGS</code>.
Listener would be discarded if the limit is not followed.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### LogInterestSelector  {#LogInterestSelector data-text="LogInterestSelector"}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=85)*

<p>Conveyance to couple a specified Interest with its designated target,
specified via a ComponentSelector.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LogInterestSelector.selector">
            <td><code>selector</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#ComponentSelector'>ComponentSelector</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogInterestSelector.interest">
            <td><code>interest</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#Interest'>Interest</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### LogMessage  {#LogMessage data-text="LogMessage"}
*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=96)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LogMessage.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogMessage.tid">
            <td><code>tid</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogMessage.time">
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>https://fuchsia.dev/fuchsia-src/reference/syscalls/clock_get_monotonic.md</p>

</td>
            <td>No default</td>
        </tr><tr id="LogMessage.severity">
            <td><code>severity</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogMessage.dropped_logs">
            <td><code>dropped_logs</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>See //zircon/system/ulib/syslog/include/lib/syslog/wire_format.h. As messages
can be served out of order, this should only be logged if more than last
count.</p>

</td>
            <td>No default</td>
        </tr><tr id="LogMessage.tags">
            <td><code>tags</code></td>
            <td>
                <code>vector&lt;string&gt;[5]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LogMessage.msg">
            <td><code>msg</code></td>
            <td>
                <code>string[32768]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### LogLevelFilter [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LogLevelFilter}
Type: <code>int8</code>

*Defined in [fuchsia.logger/logger.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=14)*

<p>Log levels used with log related filtering.
Filtering uses a heuristic based on a threshold of
minimum severity level - with any log equal to or
greater than the threshold being included in the
printable logs.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LogLevelFilter.DEPRECATED_NONE">
            <td><code>DEPRECATED_NONE</code></td>
            <td><code>-1</code></td>
            <td><p><b>DEPRECATED </b>- Use NONE instead</p>
</td>
        </tr><tr id="LogLevelFilter.DEPRECATED_INFO">
            <td><code>DEPRECATED_INFO</code></td>
            <td><code>0</code></td>
            <td><p><b>DEPRECATED </b>- Use INFO instead</p>
</td>
        </tr><tr id="LogLevelFilter.DEPRECATED_WARN">
            <td><code>DEPRECATED_WARN</code></td>
            <td><code>1</code></td>
            <td><p><b>DEPRECATED </b>- Use WARN instead</p>
</td>
        </tr><tr id="LogLevelFilter.DEPRECATED_ERROR">
            <td><code>DEPRECATED_ERROR</code></td>
            <td><code>2</code></td>
            <td><p><b>DEPRECATED </b>- Use ERROR instead</p>
</td>
        </tr><tr id="LogLevelFilter.DEPRECATED_FATAL">
            <td><code>DEPRECATED_FATAL</code></td>
            <td><code>3</code></td>
            <td><p><b>DEPRECATED </b>- Use FATAL instead</p>
</td>
        </tr><tr id="LogLevelFilter.ALL">
            <td><code>ALL</code></td>
            <td><code>-127</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.TRACE">
            <td><code>TRACE</code></td>
            <td><code>16</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.DEBUG">
            <td><code>DEBUG</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.INFO">
            <td><code>INFO</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.WARN">
            <td><code>WARN</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.ERROR">
            <td><code>ERROR</code></td>
            <td><code>80</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.FATAL">
            <td><code>FATAL</code></td>
            <td><code>96</code></td>
            <td>
</td>
        </tr><tr id="LogLevelFilter.NONE">
            <td><code>NONE</code></td>
            <td><code>127</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="COMPONENT_NAME_PLACEHOLDER_TAG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=56">COMPONENT_NAME_PLACEHOLDER_TAG</a></td>
            <td><code>COMPONENT_NAME</code></td>
                    <td><code>String</code></td>
            <td><p>A placeholder tag which indicates to a <code>LogSink</code> that the tag should be replaced with
the actual name of the logging component. If that name is unavailable, <code>LogSink</code>
implementations should replace this value with <code>UNKNOWN</code>.</p>

</td>
        </tr>
    <tr id="LOG_LEVEL_DEFAULT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=45">LOG_LEVEL_DEFAULT</a></td>
            <td>
                    <code>48</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Default log level used to initialize loggers.</p>

</td>
        </tr>
    <tr id="LOG_SEVERITY_MAX_STEP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=39">LOG_SEVERITY_MAX_STEP</a></td>
            <td>
                    <code>6</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Maximum available log severity.</p>

</td>
        </tr>
    <tr id="LOG_SEVERITY_STEP_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=36">LOG_SEVERITY_STEP_SIZE</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The interval between discrete log severity levels</p>

</td>
        </tr>
    <tr id="LOG_VERBOSITY_STEP_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=42">LOG_VERBOSITY_STEP_SIZE</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The interval between discrete log verbosity levels</p>

</td>
        </tr>
    <tr id="MAX_DATAGRAM_LEN_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=94">MAX_DATAGRAM_LEN_BYTES</a></td>
            <td>
                    <code>32768</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Max byte size for message payload.</p>

</td>
        </tr>
    <tr id="MAX_LOG_MANY_SIZE_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=190">MAX_LOG_MANY_SIZE_BYTES</a></td>
            <td>
                    <code>16384</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>Max log bytes per call to a listener.</p>

</td>
        </tr>
    <tr id="MAX_LOG_SELECTORS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=81">MAX_LOG_SELECTORS</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max number of LogInterestSelectors that can be specified via a listener.</p>

</td>
        </tr>
    <tr id="MAX_TAGS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=48">MAX_TAGS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max number of tags that can be passed to filter by listener.</p>

</td>
        </tr>
    <tr id="MAX_TAGS_PER_LOG_MESSAGE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=91">MAX_TAGS_PER_LOG_MESSAGE</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max tags that will be attached to a LogMessage.</p>

</td>
        </tr>
    <tr id="MAX_TAG_LEN_BYTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.logger/logger.fidl;l=51">MAX_TAG_LEN_BYTES</a></td>
            <td>
                    <code>63</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>Max tag length that can be passed to filter by listener.</p>

</td>
        </tr>
    
</table>



