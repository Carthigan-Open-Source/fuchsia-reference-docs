[TOC]

# fuchsia.feedback


## **PROTOCOLS**

## ComponentDataRegister {#ComponentDataRegister}
*Defined in [fuchsia.feedback/data_register.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_register.fidl#19)*

<p>Registers data useful to attach in feedback reports (crash, user feedback or bug reports).</p>
<p>This can be used by components to augment the data attached to all feedback reports. By default
the Feedback service attaches data exposed to the platform. This protocol is  useful for data
known by certain components in certain products, but that is not exposed to the platform.</p>
<p>The epitaph ZX_ERR_INVALID_ARGS indicates that the client is sending invalid requests. See
below for each request why they might be invalid.</p>
<p>The epitaph ZX_ERR_NO_RESOURCES indicates that the server can no longer store additional
component data and will not service new connections.</p>

### Upsert {#fuchsia.feedback/ComponentDataRegister.Upsert}

<p>Upserts, i.e. updates or inserts, extra component data to be included in feedback reports.</p>
<p>The namespace and each annotation key are used to decide whether to update or insert an
annotation. If an annotation is already present for a given key within the same namespace,
update the value, otherwise insert the annotation with that key under that namespace.</p>
<p>For instance, assuming these are the data already held by the server (from previous calls
to Upsert()):</p>
<pre><code>{
  &quot;bar&quot;: { # namespace
    &quot;channel&quot;: &quot;stable&quot;,
  },
  &quot;foo&quot;: { # namespace
    &quot;version&quot;: &quot;0.2&quot;,
  }
}
</code></pre>
<p>then:</p>
<pre><code>Upsert({
  &quot;namespace&quot;: &quot;bar&quot;,
  &quot;annotations&quot;: [
    &quot;version&quot;: &quot;1.2.3.45&quot;,
    &quot;channel&quot;: &quot;beta&quot;,
  ]
})
</code></pre>
<p>would result in the server now holding:</p>
<pre><code>{
  &quot;bar&quot;: { # namespace
    &quot;channel&quot;: &quot;beta&quot;, # updated
    &quot;version&quot;: &quot;1.2.3.45&quot; # inserted
  },
  &quot;foo&quot;: { # namespace
    &quot;version&quot;: &quot;0.2&quot;, # untouched
  }
}
</code></pre>
<p>Note that the server will only hold at most MAX_NUM_ANNOTATIONS_PER_NAMESPACE distinct
annotation keys per namespace, picking up the latest values.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#ComponentData'>ComponentData</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## CrashReporter {#CrashReporter}
*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#12)*

<p>Provides the ability to file crash reports.</p>

### File {#fuchsia.feedback/CrashReporter.File}

<p>Files a crash <code>report</code>.</p>
<p>This could mean generating a crash report in a local crash report database or uploading the
crash report to a remote crash server depending on the FIDL server's configuration.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>report</code></td>
            <td>
                <code><a class='link' href='#CrashReport'>CrashReport</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#CrashReporter_File_Result'>CrashReporter_File_Result</a></code>
            </td>
        </tr></table>

## CrashReportingProductRegister {#CrashReportingProductRegister}
*Defined in [fuchsia.feedback/crash_register.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_register.fidl#16)*

<p>Allows a component to choose a different crash reporting product to file crashes for that
component under.</p>
<p>By default, all crashes detected by the platform are filed under a single product on the crash
server. This API allows components to choose their own product while still benefiting from the
platform's exception handling and crash reporting.</p>

### Upsert {#fuchsia.feedback/CrashReportingProductRegister.Upsert}

<p>Upserts, i.e. updates or inserts, a crash reporting product for a given component URL.</p>
<p>Upsert() may be called multiple times for the same <code>component_url</code>, e.g., once for each
launch of the component, in which case only the most recent call's product information
will be used in crash reports.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>component_url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
        </tr><tr>
            <td><code>product</code></td>
            <td>
                <code><a class='link' href='#CrashReportingProduct'>CrashReportingProduct</a></code>
            </td>
        </tr></table>



## DataProvider {#DataProvider}
*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#13)*

<p>Provides data useful to attach in feedback reports (crash, user feedback or bug reports).</p>

### GetBugreport {#fuchsia.feedback/DataProvider.GetBugreport}

<p>Returns a bugreport containing all the feedback data except the screenshot, which is
provided separately.</p>
<p><code>bugreport</code> may be empty if there was an issue generating the bugreport.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#GetBugreportParameters'>GetBugreportParameters</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bugreport</code></td>
            <td>
                <code><a class='link' href='#Bugreport'>Bugreport</a></code>
            </td>
        </tr></table>

### GetScreenshot {#fuchsia.feedback/DataProvider.GetScreenshot}

<p>Returns an image of the current view encoded in the provided <code>encoding</code>.</p>
<p><code>screenshot</code> may be null if the encoding is not supported, the device does not have a
display, or there is not enough memory to allocate the screenshot image.</p>
<p>The screenshot is provided separately from the bugreport as callers might want to block on
this call before changing the view while collecting a bugreport in the background is fine.
There are also a lot of clients that are not interested in the screenshot.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>encoding</code></td>
            <td>
                <code><a class='link' href='#ImageEncoding'>ImageEncoding</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>screenshot</code></td>
            <td>
                <code><a class='link' href='#Screenshot'>Screenshot</a>?</code>
            </td>
        </tr></table>

### GetSnapshot {#fuchsia.feedback/DataProvider.GetSnapshot}

<p>Returns a snapshot of the device's state.</p>
<p><code>snpashot</code> may be empty if there was an issue generating the snpashot.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#GetSnapshotParameters'>GetSnapshotParameters</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>snapshot</code></td>
            <td>
                <code><a class='link' href='#Snapshot'>Snapshot</a></code>
            </td>
        </tr></table>

## DeviceIdProvider {#DeviceIdProvider}
*Defined in [fuchsia.feedback/device_id_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/device_id_provider.fidl#13)*

<p>Provides the device's feedback ID.</p>
<p>The feedback ID is a persisted UUID used to group feedback reports. The ID
is not intended to be used for any reporting purposes other than feedback,
e.g., not intended to be used for telemetry.</p>

### GetId {#fuchsia.feedback/DeviceIdProvider.GetId}

<p>Returns the device's feedback ID.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#DeviceIdProvider_GetId_Result'>DeviceIdProvider_GetId_Result</a></code>
            </td>
        </tr></table>

## LastRebootInfoProvider {#LastRebootInfoProvider}
*Defined in [fuchsia.feedback/last_reboot_info.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/last_reboot_info.fidl#11)*

<p>Get information about why a device last shutdown. The term reboot is used instead of shutdown
since many developers phrase their questions about shutdowns in terms of reboots and most
components are interested in knowing why the system just rebooted.</p>

### Get {#fuchsia.feedback/LastRebootInfoProvider.Get}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>last_reboot</code></td>
            <td>
                <code><a class='link' href='#LastReboot'>LastReboot</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Annotation {#Annotation}
*Defined in [fuchsia.feedback/annotation.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/annotation.fidl#9)*

<p>An annotation and its plain ASCII string key.
Annotations are short strings, e.g., the board name or the build version.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>key</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Attachment {#Attachment}
*Defined in [fuchsia.feedback/attachment.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/attachment.fidl#11)*

<p>An attachment and its plain ASCII string key.
Attachments are larger objects, e.g., log files. They may be binary or text data.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>key</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CrashReporter_File_Response {#CrashReporter_File_Response}
*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### DeviceIdProvider_GetId_Response {#DeviceIdProvider_GetId_Response}
*Defined in [fuchsia.feedback/device_id_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/device_id_provider.fidl#15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>feedback_id</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Screenshot {#Screenshot}
*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#117)*

<p>An encoded image of the screen.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>dimensions_in_px</code></td>
            <td>
                <code><a class='link' href='../fuchsia.math/'>fuchsia.math</a>/<a class='link' href='../fuchsia.math/#Size'>Size</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### DeviceIdError {#DeviceIdError}
Type: <code>uint32</code>

*Defined in [fuchsia.feedback/device_id_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/device_id_provider.fidl#20)*

<p>The DeviceIdError values are returned in the following circumstances:</p>
<ul>
<li>NOT_FOUND - a valid feedback id was not found by the server.</li>
</ul>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NOT_FOUND</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### ImageEncoding {#ImageEncoding}
Type: <code>uint32</code>

*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#112)*

<p>The encoding used for the image.</p>
<p>Today, only PNG is supported, but in the future the screenshot could be
returned in other encodings if need arises.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>PNG</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr></table>

### RebootReason {#RebootReason}
Type: <code>uint16</code>

*Defined in [fuchsia.feedback/last_reboot_info.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/last_reboot_info.fidl#37)*

<p>Reasons why a device last rebooted.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>COLD</code></td>
            <td><code>2</code></td>
            <td><p>The device booted from a cold state.</p>
<p>This is most likely the result of an extended period of time without power or a device
booting with Fuchsia for the first time.</p>
</td>
        </tr><tr>
            <td><code>BRIEF_POWER_LOSS</code></td>
            <td><code>3</code></td>
            <td><p>The device rebooted due to a brief loss of power.</p>
<p>On some hardware this could be the result of a user disconnecting, then reconnecting their
device's power supply in rapid succession.</p>
</td>
        </tr><tr>
            <td><code>BROWNOUT</code></td>
            <td><code>4</code></td>
            <td><p>The device rebooted because its voltage dipped below an allowable level without going to 0.</p>
</td>
        </tr><tr>
            <td><code>KERNEL_PANIC</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr>
            <td><code>SYSTEM_OUT_OF_MEMORY</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr>
            <td><code>HARDWARE_WATCHDOG_TIMEOUT</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr><tr>
            <td><code>SOFTWARE_WATCHDOG_TIMEOUT</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr><tr>
            <td><code>USER_REQUEST</code></td>
            <td><code>9</code></td>
            <td><p>The device rebooted because a user of the device initiated the reboot. A user can be a
human or a program that interacts with the device on behalf of a human, such as SL4F or RCS.</p>
</td>
        </tr><tr>
            <td><code>SYSTEM_UPDATE</code></td>
            <td><code>10</code></td>
            <td><p>The device rebooted because of an OTA.</p>
</td>
        </tr><tr>
            <td><code>HIGH_TEMPERATURE</code></td>
            <td><code>11</code></td>
            <td><p>The device rebooted because it was determined to be too hot.</p>
</td>
        </tr><tr>
            <td><code>SESSION_FAILURE</code></td>
            <td><code>12</code></td>
            <td><p>The device rebooted because of an issue with a session or because the session manager was
unable to  recover from an error.</p>
</td>
        </tr><tr>
            <td><code>SYSTEM_FAILURE</code></td>
            <td><code>13</code></td>
            <td><p>The device rebooted because a core component was unable to recover from an error, e.g., the
system manager crashed.</p>
</td>
        </tr><tr>
            <td><code>FACTORY_DATA_RESET</code></td>
            <td><code>14</code></td>
            <td><p>The device rebooted following a data reset to factory defaults.
See <a class='link' href='#fuchsia.recovery.FactoryReset'>fuchsia.recovery.FactoryReset</a>.</p>
</td>
        </tr></table>



## **TABLES**

### Bugreport {#Bugreport}


*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#59)*

<p>Represents a bugreport.</p>
<p>Clients typically upload the data straight to servers. So the data comes in the form of
arbitrary key-value pairs that clients can directly forward to the servers.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>bugreport</code></td>
            <td>
                <code><a class='link' href='#Attachment'>Attachment</a></code>
            </td>
            <td><p>A &lt;filename, ZIP archive&gt; pair.</p>
<p>The ZIP archive contains several files corresponding to the various data it collected from
the platform. There is typically one file for all the annotations (device uptime, build
version, etc.) and one file per attachment (logs, Inspect data, etc.).</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[64]</code>
            </td>
            <td><p>A vector of key-value string pairs. Keys are guaranteed to be unique.</p>
<p>While the annotations are included in the ZIP archive itself, some clients also want them
separately to index or augment them so we provide them separately as well.</p>
</td>
        </tr></table>

### ComponentData {#ComponentData}


*Defined in [fuchsia.feedback/data_register.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_register.fidl#70)*

<p>Data known to a component, but not exposed to the platform, to attach to feedback reports.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>namespace</code></td>
            <td>
                <code>string[32]</code>
            </td>
            <td><p>The top-level namespace associated with the data:</p>
<ul>
<li>Is intended to group related data together and reduce data key collisions across
namespaces.</li>
<li>May be shared by multiple clients, e.g., there could be multiple clients within the same
component or across components that want to expose related data and they would all use
the same namespace.</li>
<li>Will be prefixed to every data key passed within that namespace in all feedback reports,
e.g., the annotation &quot;version&quot; would appear as &quot;foo.version&quot; in all feedback reports if
the namespace is &quot;foo&quot;.</li>
<li>Must match [a-z-]+, i.e. only lowercase letters and hyphens or this will result in a
ZX_ERR_INVALID_ARGS epitaph.</li>
<li>Must not match a reserved namespace used internally for platform data, e.g., &quot;build&quot;, or
this will result in a ZX_ERR_INVALID_ARGS epitaph. The list of reserved namespaces is
internal and subject to change for now.</li>
</ul>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[16]</code>
            </td>
            <td><p>A vector of key-value string pairs, e.g., <code>&lt;&quot;version&quot;, &quot;1.2.3.45&quot;&gt;</code>.</p>
<p>Keys:</p>
<ul>
<li>Should be unique as only the latest value for a given key in the vector will be
considered.</li>
<li>Must match [a-z-.]+, i.e. only lowercase letters, hyphens and periods. Use periods for
sub-namespacing, e.g., &quot;build.label&quot; and &quot;build.type&quot;, so that related annotations are
grouped together (here related to &quot;build&quot;) when sorted lexicographically.</li>
</ul>
</td>
        </tr></table>

### CrashReport {#CrashReport}


*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#26)*

<p>Represents a crash report.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>program_name</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>The name of the program that crashed, e.g., the process or component's name.</p>
</td>
        </tr><tr>
            <td>6</td>
            <td><code>program_uptime</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>How long the program was running before it crashed.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>specific_report</code></td>
            <td>
                <code><a class='link' href='#SpecificCrashReport'>SpecificCrashReport</a></code>
            </td>
            <td><p>The specific report that depends on the type of crashes.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[32]</code>
            </td>
            <td><p>A vector of key-value string pairs representing arbitrary data that should be attached to a
crash report.</p>
<p>Keys should be unique as only the latest value for a given key in the vector will be
considered.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>attachments</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Attachment'>Attachment</a>&gt;[16]</code>
            </td>
            <td><p>A vector of key-value string-to-VMO pairs representing arbitrary data that should be
attached to a crash report.</p>
<p>Keys should be unique as only the latest value for a given key in the vector will be
considered.</p>
</td>
        </tr><tr>
            <td>5</td>
            <td><code>event_id</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>A text ID that the crash server can use to group multiple crash reports related to the
same event.</p>
<p>Unlike the crash signature, crash reports sharing the same ID correspond to different
crashes, but can be considered as belonging to the same event, e.g., a crash in a low-level
server causing a crash in a high-level UI widget.</p>
</td>
        </tr></table>

### CrashReportingProduct {#CrashReportingProduct}


*Defined in [fuchsia.feedback/crash_register.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_register.fidl#26)*

<p>Product release information to report to the crash server.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The product name on the crash server.</p>
<ul>
<li>Missing this required field will result in a ZX_ERR_INVALID_ARGS epitaph.</li>
</ul>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>version</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Optional product version of the component.</p>
<p>If no version is specified then none is reported to the crash server.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>channel</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Optional product release channel for the component, e.g., &quot;canary&quot;, &quot;beta&quot;, &quot;stable&quot;.</p>
<p>If no channel is specified then none is reported to the crash server.</p>
</td>
        </tr></table>

### GenericCrashReport {#GenericCrashReport}


*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#77)*

<p>Represents a generic crash report.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>crash_signature</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>A text signature that the crash server can use to track the same crash over time, e.g.,
&quot;kernel-panic&quot; or &quot;oom&quot;.</p>
<p>Unlike the event ID, crash reports sharing the same signature correspond to the same crash,
but happening over multiple events, e.g., a null pointer exception in a server whenever
asked the same request.</p>
</td>
        </tr></table>

### GetBugreportParameters {#GetBugreportParameters}


*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#41)*

<p>Parameters for the DataProvider::GetBugreport() method.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>collection_timeout_per_data</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>A bugreport aggregates various data from the platform (device uptime, logs, Inspect data,
etc.) that are collected in parallel. Internally, each data collection is done within a
timeout.</p>
<p><code>collection_timeout_per_data</code> allows clients to control how much time is given to each data
collection. It enables clients to get a partial yet valid bugreport under a certain time.</p>
<p>Note that this does not control how much total time the bugreport generation may take,
which is by construction higher than <code>collection_timeout_per_data</code>, as clients can control
the total time by using a timeout on the call to GetBugreport() on their side.</p>
</td>
        </tr></table>

### GetSnapshotParameters {#GetSnapshotParameters}


*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#75)*

<p>Parameters for the DataProvider::GetSnapshot() method.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>collection_timeout_per_data</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>A snapshot aggregates various data from the platform (device uptime, logs, Inspect data,
etc.) that are collected in parallel. Internally, each data collection is done within a
timeout.</p>
<p><code>collection_timeout_per_data</code> allows clients to control how much time is given to each data
collection. It enables clients to get a partial yet valid snapshot under a certain time.</p>
<p>Note that this does not control how much total time the snapshot generation may take,
which is by construction higher than <code>collection_timeout_per_data</code>, as clients can control
the total time by using a timeout on the call to GetSnapshot() on their side.</p>
</td>
        </tr></table>

### LastReboot {#LastReboot}


*Defined in [fuchsia.feedback/last_reboot_info.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/last_reboot_info.fidl#16)*

<p>Information about why a device last rebooted.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>graceful</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the last reboot was graceful, i.e. the device didn't reboot in response to an error
and rebooted in a controlled manner.</p>
<p>This field allows clients to know whether the last reboot was graceful without having to
parse the optional |reason| field. This is useful when |reason| is not set, i.e. because
the system doesn't know more than the fact that the reboot was graceful, or when the API
evolves to support new RebootReason values and the clients hasn't been updated yet.</p>
<p>This field is always has a value if |reason| is provided. However, |reason| might not
always have a value this field is provided.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#RebootReason'>RebootReason</a></code>
            </td>
            <td><p>Why a device last rebooted.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>uptime</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>The uptime of the device before it rebooted.</p>
</td>
        </tr></table>

### NativeCrashReport {#NativeCrashReport}


*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#88)*

<p>Represents a crash report for a native exception out of which the client has built a minidump.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>minidump</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>The core dump in the Minidump format.</p>
</td>
        </tr></table>

### RuntimeCrashReport {#RuntimeCrashReport}


*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#97)*

<p>Represents a crash report for a runtime exception, applicable to most languages.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>exception_type</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>The exception type, e.g., &quot;FileSystemException&quot;.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>exception_message</code></td>
            <td>
                <code>string[2048]</code>
            </td>
            <td><p>The exception message, e.g., &quot;cannot open file&quot;.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>exception_stack_trace</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>The text representation of the exception stack trace.</p>
</td>
        </tr></table>

### Snapshot {#Snapshot}


*Defined in [fuchsia.feedback/data_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#93)*

<p>Represents a snapshot.</p>
<p>Clients typically upload the data straight to servers. So the data comes in the form of
arbitrary key-value pairs that clients can directly forward to the servers.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>archive</code></td>
            <td>
                <code><a class='link' href='#Attachment'>Attachment</a></code>
            </td>
            <td><p>A &lt;filename, ZIP archive&gt; pair.</p>
<p>The ZIP archive contains several files corresponding to the various data it collected from
the platform. There is typically one file for all the annotations (device uptime, build
version, etc.) and one file per attachment (logs, Inspect data, etc.).</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>annotations</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Annotation'>Annotation</a>&gt;[64]</code>
            </td>
            <td><p>A vector of key-value string pairs. Keys are guaranteed to be unique.</p>
<p>While the annotations are included in the ZIP archive itself, some clients also want them
separately to index or augment them so we provide them separately as well.</p>
</td>
        </tr></table>



## **UNIONS**

### CrashReporter_File_Result {#CrashReporter_File_Result}
*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#17)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#CrashReporter_File_Response'>CrashReporter_File_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### DeviceIdProvider_GetId_Result {#DeviceIdProvider_GetId_Result}
*Defined in [fuchsia.feedback/device_id_provider.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/device_id_provider.fidl#15)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#DeviceIdProvider_GetId_Response'>DeviceIdProvider_GetId_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DeviceIdError'>DeviceIdError</a></code>
            </td>
            <td></td>
        </tr></table>

### SpecificCrashReport {#SpecificCrashReport}
*Defined in [fuchsia.feedback/crash_reporter.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#63)*

<p>Represents a specific crash report.</p>
<p>Add a new member when the server needs to special case how it handles certain annotations and
attachments for a given type of crashes, e.g., a <code>RuntimeCrashReport</code> for Javascript.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>generic</code></td>
            <td>
                <code><a class='link' href='#GenericCrashReport'>GenericCrashReport</a></code>
            </td>
            <td><p>Intended for arbitrary crashes, e.g., OOM, out-of-disk.</p>
</td>
        </tr><tr>
            <td><code>native</code></td>
            <td>
                <code><a class='link' href='#NativeCrashReport'>NativeCrashReport</a></code>
            </td>
            <td><p>Intended for a native exception.</p>
</td>
        </tr><tr>
            <td><code>dart</code></td>
            <td>
                <code><a class='link' href='#RuntimeCrashReport'>RuntimeCrashReport</a></code>
            </td>
            <td><p>Intended for a Dart exception.</p>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_CRASH_SIGNATURE_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#74">MAX_CRASH_SIGNATURE_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_EVENT_ID_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#23">MAX_EVENT_ID_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_EXCEPTION_MESSAGE_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#94">MAX_EXCEPTION_MESSAGE_LENGTH</a></td>
            <td>
                    <code>2048</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_EXCEPTION_TYPE_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#93">MAX_EXCEPTION_TYPE_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NAMESPACE_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_register.fidl#66">MAX_NAMESPACE_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NUM_ANNOTATIONS_PER_CRASH_REPORT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#21">MAX_NUM_ANNOTATIONS_PER_CRASH_REPORT</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NUM_ANNOTATIONS_PER_NAMESPACE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_register.fidl#67">MAX_NUM_ANNOTATIONS_PER_NAMESPACE</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NUM_ANNOTATIONS_PROVIDED">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/data_provider.fidl#38">MAX_NUM_ANNOTATIONS_PROVIDED</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NUM_ATTACHMENTS_PER_CRASH_REPORT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#22">MAX_NUM_ATTACHMENTS_PER_CRASH_REPORT</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PROGRAM_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.feedback/crash_reporter.fidl#20">MAX_PROGRAM_NAME_LENGTH</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



