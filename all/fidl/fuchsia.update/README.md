[TOC]

# fuchsia.update


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#13)*

<p>The Manager protocol is used by a client that wishes to either check for an
update, or follow the status of ongoing updates.</p>
<p>The Manager provides a mechanism for checking for updates via the
[fuchsia.update2/Manager.CheckNow] message.</p>

### CheckNow {#fuchsia.update/Manager.CheckNow}

<p>Immediately check for an update, and optionally track the state and
progress of that update check.</p>
<ul>
<li>
<p>request <code>options</code>:  Options for how this request should be performed.
E.g. What kind of entity initiated this request?
E.g. Is monitoring an existing update check that
is already in process an acceptable
alternative?</p>
</li>
<li>
<p>request <code>monitor</code>:  An interface on which to receive the status events
for this update check.  The monitor is only valid
for this single update check, after that it will
not receive any more notifications and will be
closed.</p>
</li>
</ul>
<ul>
<li>error If an update check cannot be started, an error will be returned.
The Monitor, if provided, will not receive any notifications.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#CheckOptions'>CheckOptions</a></code>
            </td>
        </tr><tr>
            <td><code>monitor</code></td>
            <td>
                <code><a class='link' href='#Monitor'>Monitor</a>?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Manager_CheckNow_Result'>Manager_CheckNow_Result</a></code>
            </td>
        </tr></table>

## Monitor {#Monitor}
*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#69)*

<p>This is a protocol that clients which wish to receive of updates for an
individual update check should implement.  This will not receive the events
for more than one update check attempt.</p>

### OnState {#fuchsia.update/Monitor.OnState}

<p>This method is used to receive the current state as it changes.  This
receive all state changes, skipping none.  However, message delivery is
throttled by the rate at which the implementation acknowledges the
messages.</p>
<p>The throttled delivery doesn't impact the underlying state of the
Manager.  It does not wait for any acknowledgements before it moves on
to the next state in its state machine.  The Manager will simply queue
up the states for the Monitor implementor to receive.</p>
<p>During the installing_update state, the Manager implementation may, at
its discretion, collapse redundant information like the fraction
completed, in the event that the Monitor implementor is not
acknowledging the OnState() messages in a timely manner.</p>
<p>'state': The new state from the Manager.</p>
<p>-&gt; The implementor is ready to receive the next State from the Manager.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#State'>State</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Manager_CheckNow_Response {#Manager_CheckNow_Response}
*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#32)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### CheckNotStartedReason {#CheckNotStartedReason}
Type: <code>uint32</code>

*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#232)*

<p>This is the set of values that are returned by an request to immediately
check for an update.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>There was an internal error in starting the update check.  The client
is not expected to be able to do something meaningful about this error,
except to try again later (after an appropriate delay and back-off in
the event of multiple errors.</p>
</td>
        </tr><tr>
            <td><code>INVALID_OPTIONS</code></td>
            <td><code>2</code></td>
            <td><p>If there are required options (or option values in conflict), provided
via the CheckOptions table to CheckNow, this error will be returned.</p>
</td>
        </tr><tr>
            <td><code>ALREADY_IN_PROGRESS</code></td>
            <td><code>3</code></td>
            <td><p>There was already another update check in progress when this request was
made.  A new update check will not be started.</p>
</td>
        </tr><tr>
            <td><code>THROTTLED</code></td>
            <td><code>4</code></td>
            <td><p>The update check was not started, because too many requests to check for
updates have been made by clients in a short period of time.</p>
<p><strong>NOTE:</strong> Clients MUST NOT attempt to cause background update checks to
happen at a more frequent rate than the fuchsia.update.Manager will do
them.</p>
<p>If a client attempts to abuse this, it will be throttled.</p>
</td>
        </tr></table>

### Initiator {#Initiator}
Type: <code>uint32</code>

*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#53)*

<p>Who or what initiated the update check.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>USER</code></td>
            <td><code>1</code></td>
            <td><p>The update check was initiated by an interactive user, or the user is
otherwise blocked and waiting for the result of this update check.  This
SHOULD only be used when there is a UI element or flow that a user has
interacted with which has initiated this update check.</p>
</td>
        </tr><tr>
            <td><code>SERVICE</code></td>
            <td><code>2</code></td>
            <td><p>The update check was initiated by a service, not a user-facing aspect
of the system.</p>
</td>
        </tr></table>



## **TABLES**

### CheckOptions {#CheckOptions}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#36)*

<p>These are configuration options for an update check.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>initiator</code></td>
            <td>
                <code><a class='link' href='#Initiator'>Initiator</a></code>
            </td>
            <td><p>Who or what initiated this update attempt.  This is taken as input to
Policy, and may influence how the update check is performed.</p>
<p><strong>This is a required field.</strong></p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>allow_attaching_to_existing_update_check</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>If an update check is already in progress, it's acceptable to instead
attach a Monitor to that in-progress update instead of failing this
request to check for updates.  This may convert situations that would
have resulted in the ALREADY_IN_PROGRESS to be treated as non-error
cases.</p>
</td>
        </tr></table>

### CheckingForUpdatesData {#CheckingForUpdatesData}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#173)*

<p>This is the set of data associated with <code>checking_for_updates</code>.
(currently none)</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### ErrorCheckingForUpdateData {#ErrorCheckingForUpdateData}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#179)*

<p>This is the set of data associated with the <code>error_checking_for_update</code>
state.
(currently none)</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### InstallationDeferredData {#InstallationDeferredData}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#189)*

<p>This is the set of data associated with the
<code>installation_deferred_by_policy</code> state.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>update</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td></td>
        </tr></table>

### InstallationErrorData {#InstallationErrorData}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#204)*

<p>This is the set of data associated with the <code>installation_error</code> state.
(currently none)</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>update</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>installation_progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td></td>
        </tr></table>

### InstallationProgress {#InstallationProgress}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#225)*

<p>This describes the progress installing the update that has been made so far.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>fraction_completed</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The fraction [0-1.0f] of the installation that has been completed.</p>
</td>
        </tr></table>

### InstallingData {#InstallingData}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#197)*

<p>This is the set of data associated with the states involved with installing
an update:</p>
<ul>
<li><code>installing_update</code></li>
<li><code>waiting_for_reboot</code></li>
</ul>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>update</code></td>
            <td>
                <code><a class='link' href='#UpdateInfo'>UpdateInfo</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>installation_progress</code></td>
            <td>
                <code><a class='link' href='#InstallationProgress'>InstallationProgress</a></code>
            </td>
            <td></td>
        </tr></table>

### NoUpdateAvailableData {#NoUpdateAvailableData}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#184)*

<p>This is the set of data associated with the <code>no_update_available</code> state.
(currently none)</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    </table>

### UpdateInfo {#UpdateInfo}


*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#210)*

<p>This describes the update that is available to be installed.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>version_available</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td><p>A string that describes the version that is available.  This may be
either a semantic version (A.B.C.D) or an opaque hash.  Clients MUST
not attempt to inspect this value, it is for display purposes only.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>download_size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The total number of bytes that may be downloaded to apply this update.</p>
</td>
        </tr></table>



## **UNIONS**

### Manager_CheckNow_Result {#Manager_CheckNow_Result}
*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#32)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_CheckNow_Response'>Manager_CheckNow_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#CheckNotStartedReason'>CheckNotStartedReason</a></code>
            </td>
            <td></td>
        </tr></table>

### State {#State}
*Defined in [fuchsia.update/update.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#118)*

<pre><code>The set of states that a Monitor can receive as part of an update check are
as follows.  There are a number of terminal states for a single update
check.  They are the ones on the right-hand side of the diagram (and have no
arrows leading out of them).

    +----------------------+     +---------------------------------+
    | checking_for_updates |----&gt;|    error_checking_for_update    |
    +----------------------+     +---------------------------------+
               |
               |                 +---------------------------------+
               +----------------&gt;|       no_update_available       |
               |                 +---------------------------------+
               |
               |                 +---------------------------------+
               +----------------&gt;| installation_deferred_by_policy |
               |                 +---------------------------------+
               v
    +----------------------+     +---------------------------------+
    |  installing_update   |----&gt;|       installation_error        |
    +----------------------+     +---------------------------------+
               |
               |                 +---------------------------------+
               +----------------&gt;|       waiting_for_reboot        |
                                 +---------------------------------+

</code></pre>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>checking_for_updates</code></td>
            <td>
                <code><a class='link' href='#CheckingForUpdatesData'>CheckingForUpdatesData</a></code>
            </td>
            <td><p>The Manager is currently checking for an update.</p>
<p>Next states:</p>
<ul>
<li><code>installing_update</code> update is available and allowed by policy</li>
<li><code>error_checking_for_update</code> on error</li>
<li><code>update_deferred_by_policy</code> update is available but deferred by policy</li>
</ul>
</td>
        </tr><tr>
            <td><code>error_checking_for_update</code></td>
            <td>
                <code><a class='link' href='#ErrorCheckingForUpdateData'>ErrorCheckingForUpdateData</a></code>
            </td>
            <td><p>The Manager encountered an error while checking for the existence of a
a new update.</p>
<p><strong>This is a terminal state</strong></p>
</td>
        </tr><tr>
            <td><code>no_update_available</code></td>
            <td>
                <code><a class='link' href='#NoUpdateAvailableData'>NoUpdateAvailableData</a></code>
            </td>
            <td><p>There is not update available at this time.</p>
<p><strong>This is a terminal state</strong></p>
</td>
        </tr><tr>
            <td><code>installation_deferred_by_policy</code></td>
            <td>
                <code><a class='link' href='#InstallationDeferredData'>InstallationDeferredData</a></code>
            </td>
            <td><p>The Manager has found an available update but is not acting on it at
this time due to policy restrictions.</p>
<p><strong>This is a terminal state</strong></p>
</td>
        </tr><tr>
            <td><code>installing_update</code></td>
            <td>
                <code><a class='link' href='#InstallingData'>InstallingData</a></code>
            </td>
            <td><p>The Manager is installing the available update.</p>
<p>Next states:</p>
<ul>
<li><code>waiting_for_reboot</code> on success</li>
<li><code>installation_error</code> on error</li>
</ul>
</td>
        </tr><tr>
            <td><code>waiting_for_reboot</code></td>
            <td>
                <code><a class='link' href='#InstallingData'>InstallingData</a></code>
            </td>
            <td><p>The update has been installed, and the device is waiting to be rebooted.</p>
<p>Next states:</p>
<ul>
<li>(none, the device reboots)</li>
</ul>
<p><strong>This is a terminal state</strong></p>
</td>
        </tr><tr>
            <td><code>installation_error</code></td>
            <td>
                <code><a class='link' href='#InstallationErrorData'>InstallationErrorData</a></code>
            </td>
            <td><p>The Manager encountered an update in the installation of the update.</p>
<p><strong>This is a terminal state</strong></p>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_VERSION_STRING_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.update/update.fidl#222">MAX_VERSION_STRING_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>This is the maximum length of a version string that will be returned by the
protocol</p>
</td>
        </tr>
    
</table>



