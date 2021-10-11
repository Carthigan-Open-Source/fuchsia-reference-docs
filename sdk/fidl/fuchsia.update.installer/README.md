<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.update.installer



## **PROTOCOLS**

## Installer {#Installer}
*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=15)*

<p>Updates the system.</p>
<p>This protocol is intended to be consumed by a component capable of
discovering when to update and what version of the system to install.</p>


### GetLastUpdateResult {#Installer.GetLastUpdateResult}

<p>Get the status of the last update attempt. If this device hasn't
attempted an update since the last factory reset, every field in the
result will be absent.</p>
<ul>
<li>response <code>info</code> the status of the last update attempt, if available.</li>
</ul>


#### Request {#Installer.GetLastUpdateResult_Request}
&lt;EMPTY&gt;


#### Response {#Installer.GetLastUpdateResult_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateResult'>UpdateResult</a></code>
            </td>
        </tr></table>

### GetUpdateResult {#Installer.GetUpdateResult}

<p>Get the status of the given update attempt, if it exists. If this device
hasn't attempted an update with the given <code>attempt_id</code> or forgotten about
that attempt, every field in the result will be absent.</p>
<ul>
<li>request <code>attempt_id</code> UUID identifying the requested update attempt.</li>
</ul>
<ul>
<li>response <code>info</code> the status of the last update attempt, if available.</li>
</ul>


#### Request {#Installer.GetUpdateResult_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attempt_id</code></td>
            <td>
                <code><a class='link' href='#AttemptId'>AttemptId</a></code>
            </td>
        </tr></table>


#### Response {#Installer.GetUpdateResult_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateResult'>UpdateResult</a></code>
            </td>
        </tr></table>

### MonitorUpdate {#Installer.MonitorUpdate}

<p>Attempt to monitor a specific update attempt, if it exists. This request
will not start an update if one is not already running.</p>
<ul>
<li>request <code>attempt_id</code> UUID identifying the requested update attempt. If
not given, monitor any active update attempt.</li>
<li>request <code>monitor</code> A protocol on which to receive progress updates.</li>
</ul>
<ul>
<li>response <code>attached</code> Whether or not the provided monitor was attached
to an in-progress update attempt. If false, monitor will be closed
by the server.</li>
</ul>


#### Request {#Installer.MonitorUpdate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attempt_id</code></td>
            <td>
                <code><a class='link' href='#AttemptId'>AttemptId</a></code>
            </td>
        </tr><tr>
            <td><code>monitor</code></td>
            <td>
                <code><a class='link' href='#Monitor'>Monitor</a></code>
            </td>
        </tr></table>


#### Response {#Installer.MonitorUpdate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attached</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### StartUpdate {#Installer.StartUpdate}

<p>Start an update if one is not running, or attach to a pending update
attempt if one is running and
<a class='link' href='#Options.allow_attach_to_existing_attempt'>Options.allow_attach_to_existing_attempt</a> is true. If an update
attempt is started or attached to, provide status updates through
<code>monitor</code>.</p>
<ul>
<li>request <code>url</code> The fuchsia-pkg URL of the update package to update to.</li>
<li>request <code>options</code> Configuration options for this update attempt.
Ignored or merged with the existing <code>options</code> if an update attempt
is already in progress.</li>
<li>request <code>monitor</code> A protocol on which to receive progress updates.</li>
<li>request <code>reboot_controller</code> An optional protocol to control the timing
of the reboot into the update system. If not provided, the update
attempt will initiate the reboot as soon as it is ready.</li>
</ul>
<ul>
<li>response <code>attempt_id</code> UUID identifying this update attempt. For
updates that require a reboot, components may use this identifier to
disambiguate the completion of this update attempt from new update
attempts that start post-reboot.</li>
</ul>


#### Request {#Installer.StartUpdate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.pkg/'>fuchsia.pkg</a>/<a class='link' href='../fuchsia.pkg/#PackageUrl'>PackageUrl</a></code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#Options'>Options</a></code>
            </td>
        </tr><tr>
            <td><code>monitor</code></td>
            <td>
                <code><a class='link' href='#Monitor'>Monitor</a></code>
            </td>
        </tr><tr>
            <td><code>reboot_controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RebootController'>RebootController</a>&gt;?</code>
            </td>
        </tr></table>


#### Response {#Installer.StartUpdate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Installer_StartUpdate_Result'>Installer_StartUpdate_Result</a></code>
            </td>
        </tr></table>

## Monitor {#Monitor}
*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=11)*

<p>Monitors a single update installation attempt.</p>
<p>Clients interested in receiving progress information for an update attempt
should implement this protocol and provide the client end to
<a class='link' href='#Installer.StartUpdate'>Installer.StartUpdate</a> or <a class='link' href='#Installer.MonitorUpdate'>Installer.MonitorUpdate</a>.</p>


### OnState {#Monitor.OnState}

<p>Receives a status update for this installation attempt.</p>
<p>This request will be called for all state changes, skipping none.
However, message delivery is throttled by the rate at which the
implementation acknowledges the messages.</p>
<p>The throttled delivery doesn't impact the underlying state of the
<a class='link' href='#Installer'>Installer</a>.  It does not wait for any acknowledgements before it
moves on to the next state in its state machine.  The <a class='link' href='#Installer'>Installer</a> will
simply queue up the states for the <a class='link' href='#Monitor'>Monitor</a> implementor to receive.</p>
<p>During states with data that changes as the updage progress, the
<a class='link' href='#Installer'>Installer</a> may, at its discretion, collapse redundant information
like the fraction completed, in the event that the <a class='link' href='#Monitor'>Monitor</a>
implementation is not responding to the <code>OnState()</code> requests in a timely
manner.</p>
<ul>
<li>request <code>state</code> The new state of the update installation attempt.</li>
</ul>
<ul>
<li>response        The implementation is ready to receive the next
<a class='link' href='#State'>State</a> from the <a class='link' href='#Installer'>Installer</a>.</li>
</ul>


#### Request {#Monitor.OnState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
        </tr></table>


#### Response {#Monitor.OnState_Response}
&lt;EMPTY&gt;

## RebootController {#RebootController}
*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=88)*

<p>Controls the timing of the reboot into the updated system.</p>
<p>If the client end of a <a class='link' href='#RebootController'>RebootController</a> is closed without calling
<a class='link' href='#RebootController.Detach()'>RebootController.Detach()</a>, the update attempt will fall back to the
default behavior of rebooting as soon as it is ready.</p>


### Detach {#RebootController.Detach}

<p>Informs the update attempt that it should wait to reboot indefinitely,
even if this <a class='link' href='#RebootController'>RebootController</a> connection is dropped.</p>


#### Request {#RebootController.Detach_Request}
&lt;EMPTY&gt;



### Unblock {#RebootController.Unblock}

<p>Informs the update attempt that it may reboot when ready, unblocking a
pending reboot if it is already ready to reboot.</p>
<p>If a controller is dropped without sending this request or
<a class='link' href='#RebootController.Detach'>RebootController.Detach</a>, the update attempt reclaims control of the
timing of the reboot, behaving as if the update attempt was not given a
<a class='link' href='#RebootController'>RebootController</a> at all.</p>


#### Request {#RebootController.Unblock_Request}
&lt;EMPTY&gt;





## **STRUCTS**

### Installer_StartUpdate_Response  {#Installer_StartUpdate_Response data-text="Installer_StartUpdate_Response"}
*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=61)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Installer_StartUpdate_Response.attempt_id">
            <td><code>attempt_id</code></td>
            <td>
                <code><a class='link' href='#AttemptId'>AttemptId</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### FetchFailureReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FetchFailureReason}
Type: <code>uint32</code>

*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=236)*

<p>The set of values provided when an installation attempt fails on <a class='link' href='#State.fetch'>State.fetch</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FetchFailureReason.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>0</code></td>
            <td><p>The fetch failed because of some other reason.</p>

</td>
        </tr><tr id="FetchFailureReason.OUT_OF_SPACE">
            <td><code>OUT_OF_SPACE</code></td>
            <td><code>1</code></td>
            <td><p>The fetch failed because the system does not have enough space to fetch a package.</p>

</td>
        </tr></table>

### Initiator [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Initiator}
Type: <code>uint32</code>

*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=139)*

<p>Who or what initiated the update installation.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Initiator.USER">
            <td><code>USER</code></td>
            <td><code>0</code></td>
            <td><p>The install was initiated by an interactive user, or the user is
otherwise blocked and waiting for the result of this update.</p>

</td>
        </tr><tr id="Initiator.SERVICE">
            <td><code>SERVICE</code></td>
            <td><code>1</code></td>
            <td><p>The install was initiated by a service, in the background.</p>

</td>
        </tr></table>

### PrepareFailureReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PrepareFailureReason}
Type: <code>uint32</code>

*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=221)*

<p>The set of values provided when an installation attempt fails on <a class='link' href='#State.prepare'>State.prepare</a>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PrepareFailureReason.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>0</code></td>
            <td><p>The prepare failed because of some other reason.</p>

</td>
        </tr><tr id="PrepareFailureReason.OUT_OF_SPACE">
            <td><code>OUT_OF_SPACE</code></td>
            <td><code>1</code></td>
            <td><p>The prepare failed because the system does not have enough space to fetch
the update package.</p>

</td>
        </tr><tr id="PrepareFailureReason.UNSUPPORTED_DOWNGRADE">
            <td><code>UNSUPPORTED_DOWNGRADE</code></td>
            <td><code>2</code></td>
            <td><p>The prepare failed because the system cannot downgrade across a version boundary. Not all
unsupported downgrades will fail with this error -- just the ones the system can detect. For
more context, see <a href="/docs/contribute/governance/rfcs/0071_ota_backstop.md">RFC-0071</a>.</p>

</td>
        </tr></table>

### UpdateNotStartedReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#UpdateNotStartedReason}
Type: <code>uint32</code>

*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=149)*

<p>The set of values that are returned by an request to start an update.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="UpdateNotStartedReason.ALREADY_IN_PROGRESS">
            <td><code>ALREADY_IN_PROGRESS</code></td>
            <td><code>1</code></td>
            <td><p>There was already another update attempt in progress when this request was
made.  A new update attempt will not be started.</p>

</td>
        </tr></table>



## **TABLES**

### CompleteData  {#CompleteData data-text="CompleteData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=178)*

<p>Data associated with <a class='link' href='#State.complete'>State.complete</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CompleteData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="CompleteData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>

### DeferRebootData  {#DeferRebootData data-text="DeferRebootData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=172)*

<p>Data associated with <a class='link' href='#State.defer_reboot'>State.defer_reboot</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="DeferRebootData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DeferRebootData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FailFetchData  {#FailFetchData data-text="FailFetchData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=189)*

<p>Data associated with <a class='link' href='#State.fail_fetch'>State.fail_fetch</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FailFetchData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FailFetchData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FailFetchData.reason">
            <td>3</td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#FetchFailureReason'>FetchFailureReason</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FailPrepareData  {#FailPrepareData data-text="FailPrepareData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=184)*

<p>Data associated with <a class='link' href='#State.fail_prepare'>State.fail_prepare</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FailPrepareData.reason">
            <td>1</td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#PrepareFailureReason'>PrepareFailureReason</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FailStageData  {#FailStageData data-text="FailStageData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=196)*

<p>Data associated with <a class='link' href='#State.fail_stage'>State.fail_stage</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FailStageData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FailStageData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FetchData  {#FetchData data-text="FetchData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=148)*

<p>Data associated with <a class='link' href='#State.fetch'>State.fetch</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="FetchData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FetchData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>

### InstallationProgress  {#InstallationProgress data-text="InstallationProgress"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=210)*

<p>Current progress for an installation attempt.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="InstallationProgress.fraction_completed">
            <td>1</td>
            <td><code>fraction_completed</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The fraction [0-1.0f] of the installation that has been completed.</p>

</td>
        </tr><tr id="InstallationProgress.bytes_downloaded">
            <td>2</td>
            <td><code>bytes_downloaded</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of bytes downloaded during this installation attempt. Less
than or equal to <a class='link' href='#UpdateInfo.download_size'>UpdateInfo.download_size</a> and only present if that
field is also present.</p>

</td>
        </tr></table>

### Options  {#Options data-text="Options"}


*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=121)*

<p>Configuration options for an update attempt.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Options.initiator">
            <td>1</td>
            <td><code>initiator</code></td>
            <td>
                <code><a class='link' href='#Initiator'>Initiator</a></code>
            </td>
            <td><p>What initiated this update attempt. Required.</p>

</td>
        </tr><tr id="Options.allow_attach_to_existing_attempt">
            <td>2</td>
            <td><code>allow_attach_to_existing_attempt</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If an update is already in progress, it's acceptable to instead attach a
Monitor to that in-progress update instead of failing this request to
install the update.  Setting this option to true may convert situations
that would have resulted in the ALREADY_IN_PROGRESS to be treated as
non-error cases. A controller, if provided, will be ignored if the
running update attempt already has a controller.</p>

</td>
        </tr><tr id="Options.should_write_recovery">
            <td>3</td>
            <td><code>should_write_recovery</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Determines if the installer should update the recovery partition if an
update is available.  Defaults to true.</p>

</td>
        </tr></table>

### PrepareData  {#PrepareData data-text="PrepareData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=145)*

<p>Data associated with <a class='link' href='#State.prepare'>State.prepare</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    </table>

### RebootData  {#RebootData data-text="RebootData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=166)*

<p>Data associated with <a class='link' href='#State.reboot'>State.reboot</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="RebootData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="RebootData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>

### StageData  {#StageData data-text="StageData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=154)*

<p>Data associated with <a class='link' href='#State.stage'>State.stage</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="StageData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="StageData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>

### UpdateInfo  {#UpdateInfo data-text="UpdateInfo"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=203)*

<p>Metadata for an update.  Once a field is populated during an installation
attempt, the value will not change.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="UpdateInfo.download_size">
            <td>1</td>
            <td><code>download_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total number of bytes that may be downloaded to apply this update.
Optional, the installer may not be able to provide this value.</p>

</td>
        </tr></table>

### UpdateResult  {#UpdateResult data-text="UpdateResult"}


*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=104)*

<p>Metadata about a prior update attempt.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="UpdateResult.attempt_id">
            <td>1</td>
            <td><code>attempt_id</code></td>
            <td>
                <code><a class='link' href='#AttemptId'>AttemptId</a></code>
            </td>
            <td><p>Unique identifier for this specific update attempt. Always present.</p>

</td>
        </tr><tr id="UpdateResult.url">
            <td>2</td>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.pkg/'>fuchsia.pkg</a>/<a class='link' href='../fuchsia.pkg/#PackageUrl'>PackageUrl</a></code>
            </td>
            <td><p>fuchsia-pkg:// url for the update package associated with this update
attempt. Always present.</p>

</td>
        </tr><tr id="UpdateResult.options">
            <td>3</td>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#Options'>Options</a></code>
            </td>
            <td><p>Configuration options for this update attempt. Always present.</p>

</td>
        </tr><tr id="UpdateResult.state">
            <td>4</td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
            <td><p>Terminal state of this update attempt. Always present if the update
failed. None if the update succeeded.</p>

</td>
        </tr></table>

### WaitToRebootData  {#WaitToRebootData data-text="WaitToRebootData"}


*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=160)*

<p>Data associated with <a class='link' href='#State.wait_to_reboot'>State.wait_to_reboot</a>.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="WaitToRebootData.info">
            <td>1</td>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td>
</td>
        </tr><tr id="WaitToRebootData.progress">
            <td>2</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Installer_StartUpdate_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Installer_StartUpdate_Result data-text="Installer_StartUpdate_Result"}
*Defined in [fuchsia.update.installer/installer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=61)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Installer_StartUpdate_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Installer_StartUpdate_Response'>Installer_StartUpdate_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Installer_StartUpdate_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#UpdateNotStartedReason'>UpdateNotStartedReason</a></code>
            </td>
            <td>
</td>
        </tr></table>

### State [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#State data-text="State"}
*Defined in [fuchsia.update.installer/progress.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/progress.fidl;l=73)*

<p>The set of states that a <a class='link' href='#Monitor'>Monitor</a> can receive during an update
installation attempt.</p>
<p>An installation attempt ends when it enters a terminal state, denoted below
as the states on the right-hand side of the diagram with no arrows leading
out of them.</p>
<h1>State Machine Diagram</h1>
<pre><code>    +----------------+     +----------------+
    |    prepare     |----&gt;|  fail_prepare  |
    +----------------+     +----------------+
            |
            v
    +----------------+     +----------------+
    |     fetch      |----&gt;|   fail_fetch   |
    +----------------+     +----------------+
            |
            v
    +----------------+     +----------------+
    |     stage      |----&gt;|   fail_stage   |
    +----------------+     +----------------+
            |
            |              +----------------+
            +-------------&gt;|    complete    |
            |              +----------------+
            v
    +----------------+     +----------------+
    | wait_to_reboot |----&gt;|  defer_reboot  |
    +----------------+     +----------------+
            |
            |              +----------------+
            +-------------&gt;|     reboot     |
                           +----------------+
</code></pre>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="State.prepare">
            <td>1</td>
            <td><code>prepare</code></td>
            <td>
                <code><a class='link' href='#PrepareData'>PrepareData</a></code>
            </td>
            <td><p>Fetching required metadata to begin the update and verifying system
state.</p>
<p>Next States:</p>
<ul>
<li><code>fetch</code> system is ready to install the update.</li>
<li><code>fail_prepare</code> on error.</li>
</ul>

</td>
        </tr><tr id="State.fetch">
            <td>2</td>
            <td><code>fetch</code></td>
            <td>
                <code><a class='link' href='#FetchData'>FetchData</a></code>
            </td>
            <td><p>Fetching packages and kernel images.</p>
<p>Next States:</p>
<ul>
<li><code>stage</code> required assets are ready to be staged for next boot.</li>
<li><code>fail_fetch</code> on error.</li>
</ul>

</td>
        </tr><tr id="State.stage">
            <td>3</td>
            <td><code>stage</code></td>
            <td>
                <code><a class='link' href='#StageData'>StageData</a></code>
            </td>
            <td><p>Writing kernel images and preparing to switch over to the new system.</p>
<p>Next States:</p>
<ul>
<li><code>wait_to_reboot</code> if a reboot is necessary to complete the update.</li>
<li><code>complete</code> if no reboot is necessary to complete the update.</li>
<li><code>fail_stage</code> on error.</li>
</ul>

</td>
        </tr><tr id="State.wait_to_reboot">
            <td>4</td>
            <td><code>wait_to_reboot</code></td>
            <td>
                <code><a class='link' href='#WaitToRebootData'>WaitToRebootData</a></code>
            </td>
            <td><p>The system is configured to boot the updated OS on next boot, and the
installer is waiting for the trigger to reboot the system.</p>
<p>Next States:</p>
<ul>
<li><code>reboot</code> when the installer decides it is time to initiate the reboot.</li>
<li><code>defer_reboot</code> if the initiator specifically requests to not reboot.</li>
</ul>

</td>
        </tr><tr id="State.reboot">
            <td>5</td>
            <td><code>reboot</code></td>
            <td>
                <code><a class='link' href='#RebootData'>RebootData</a></code>
            </td>
            <td><p>The installer has initiated a system reboot into the updated OS.</p>
<p><strong>This is a terminal state</strong></p>

</td>
        </tr><tr id="State.defer_reboot">
            <td>6</td>
            <td><code>defer_reboot</code></td>
            <td>
                <code><a class='link' href='#DeferRebootData'>DeferRebootData</a></code>
            </td>
            <td><p>The initiator specifically requested to skip the reboot, but a reboot is
still required to complete the update.</p>
<p><strong>This is a terminal state</strong></p>

</td>
        </tr><tr id="State.complete">
            <td>7</td>
            <td><code>complete</code></td>
            <td>
                <code><a class='link' href='#CompleteData'>CompleteData</a></code>
            </td>
            <td><p>The update is complete and no reboot was required.</p>
<p><strong>This is a terminal state</strong></p>

</td>
        </tr><tr id="State.fail_prepare">
            <td>8</td>
            <td><code>fail_prepare</code></td>
            <td>
                <code><a class='link' href='#FailPrepareData'>FailPrepareData</a></code>
            </td>
            <td><p>An error occured while preparing the install.</p>
<p><strong>This is a terminal state</strong></p>

</td>
        </tr><tr id="State.fail_fetch">
            <td>9</td>
            <td><code>fail_fetch</code></td>
            <td>
                <code><a class='link' href='#FailFetchData'>FailFetchData</a></code>
            </td>
            <td><p>An error occured while fetching the required artifacts.</p>
<p><strong>This is a terminal state</strong></p>

</td>
        </tr><tr id="State.fail_stage">
            <td>10</td>
            <td><code>fail_stage</code></td>
            <td>
                <code><a class='link' href='#FailStageData'>FailStageData</a></code>
            </td>
            <td><p>An error occured while staging the new OS.</p>
<p><strong>This is a terminal state</strong></p>

</td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AttemptId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/pkg/fidl/fuchsia.update.installer/installer.fidl;l=8">AttemptId</a></td>
            <td>
                <code>string</code>[<code>36</code>]</td>
            <td>
</td>
        </tr></table>

