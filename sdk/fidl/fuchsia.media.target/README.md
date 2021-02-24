[TOC]

# fuchsia.media.target

<p>A library of protocols for routing media between devices.</p>
<p>This library is based on &quot;targets&quot;, which are devices or groups of devices
which can render media sessions. See <code>fuchsia.media.sessions2</code> for media
session details.</p>
<p>Through the <code>Discovery</code> protocol, clients can discover what media targets
are available on the network, and select them to render media sessions.</p>

## **PROTOCOLS**

## Discovery {#Discovery}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=28)*

<p>A protocol for discovering media targets.</p>

### BindGroupTarget {#fuchsia.media.target/Discovery.BindGroupTarget}

<p>Renders the media session specified by <code>session_id</code> on the set of
targets specified by <code>target_ids</code>.</p>
<p>This may create a new group target which contains all the specified
targets as members, if one does not exist. The group target may be
temporary, only existing for the lifetime of playback, and not
discoverable through <code>Discovery</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media.sessions2/'>fuchsia.media.sessions2</a>/<a class='link' href='../fuchsia.media.sessions2/#SessionId'>SessionId</a></code>
            </td>
        </tr><tr>
            <td><code>target_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;[100]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Selector_BindGroupTarget_Result'>Selector_BindGroupTarget_Result</a></code>
            </td>
        </tr></table>

### BindTarget {#fuchsia.media.target/Discovery.BindTarget}

<p>Renders the media session specified by <code>session_id</code> on the target
specified by <code>target_id</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media.sessions2/'>fuchsia.media.sessions2</a>/<a class='link' href='../fuchsia.media.sessions2/#SessionId'>SessionId</a></code>
            </td>
        </tr><tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Selector_BindTarget_Result'>Selector_BindTarget_Result</a></code>
            </td>
        </tr></table>

### ConnectToTarget {#fuchsia.media.target/Discovery.ConnectToTarget}

<p>Connects to a target by id. Drops the given channel if no such
target exists.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>target_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Target'>Target</a>&gt;</code>
            </td>
        </tr></table>



### WatchSessionBindings {#fuchsia.media.target/Discovery.WatchSessionBindings}

<p>Watches for bindings of media sessions to targets.</p>
<p>A media session is rendered on the target to which it is bound.</p>
<p>Bindings are returned as deltas between the watch calls, leave a
request hanging to get the latest updates.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#SessionBindingsWatchEvent'>SessionBindingsWatchEvent</a></code>
            </td>
        </tr></table>

### WatchTargets {#fuchsia.media.target/Discovery.WatchTargets}

<p>Watches for changes to the set of registered targets. Leave a request
hanging to get replies when changes occur. New clients will be caught
up with the state of the world.</p>
<p>Targets are returned as deltas between the watch calls.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>targets_watch_event</code></td>
            <td>
                <code><a class='link' href='#TargetsWatchEvent'>TargetsWatchEvent</a></code>
            </td>
        </tr></table>

## Group {#Group}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=91)*

<p>A protocol for watching the members of a group.</p>

### WatchTargets {#fuchsia.media.target/Group.WatchTargets}

<p>Watches for changes to the set of registered targets. Leave a request
hanging to get replies when changes occur. New clients will be caught
up with the state of the world.</p>
<p>Targets are returned as deltas between the watch calls.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>targets_watch_event</code></td>
            <td>
                <code><a class='link' href='#TargetsWatchEvent'>TargetsWatchEvent</a></code>
            </td>
        </tr></table>

## GroupEditor {#GroupEditor}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=75)*

<p>A protocol for adding and removing members of a group target.</p>

### AddTarget {#fuchsia.media.target/GroupEditor.AddTarget}

<p>Adds a target to this group target.</p>
<p>If the added target is a group of devices, all the devices in that group
are added to this group. A group itself cannot be a member of a group.</p>
<p>Returns the id of the new target if a new group was created to fulfill this
request.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#GroupEditor_AddTarget_Result'>GroupEditor_AddTarget_Result</a></code>
            </td>
        </tr></table>

### RemoveTarget {#fuchsia.media.target/GroupEditor.RemoveTarget}

<p>Removes a target from this group. Returns the id of the new target
if a new group was created to fulfill this request.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#GroupEditor_RemoveTarget_Result'>GroupEditor_RemoveTarget_Result</a></code>
            </td>
        </tr></table>

## Selector {#Selector}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=154)*

<p>A protocol for selecting a media target. Commands on this protocol can
change the target on which a media session is rendered.</p>

### BindGroupTarget {#fuchsia.media.target/Selector.BindGroupTarget}

<p>Renders the media session specified by <code>session_id</code> on the set of
targets specified by <code>target_ids</code>.</p>
<p>This may create a new group target which contains all the specified
targets as members, if one does not exist. The group target may be
temporary, only existing for the lifetime of playback, and not
discoverable through <code>Discovery</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media.sessions2/'>fuchsia.media.sessions2</a>/<a class='link' href='../fuchsia.media.sessions2/#SessionId'>SessionId</a></code>
            </td>
        </tr><tr>
            <td><code>target_ids</code></td>
            <td>
                <code>vector&lt;uint64&gt;[100]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Selector_BindGroupTarget_Result'>Selector_BindGroupTarget_Result</a></code>
            </td>
        </tr></table>

### BindTarget {#fuchsia.media.target/Selector.BindTarget}

<p>Renders the media session specified by <code>session_id</code> on the target
specified by <code>target_id</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media.sessions2/'>fuchsia.media.sessions2</a>/<a class='link' href='../fuchsia.media.sessions2/#SessionId'>SessionId</a></code>
            </td>
        </tr><tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Selector_BindTarget_Result'>Selector_BindTarget_Result</a></code>
            </td>
        </tr></table>

## Target {#Target}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=64)*

<p>A target is a device or group of devices on which media can be rendered,
such as a speaker which renders audio.</p>

### AddTarget {#fuchsia.media.target/Target.AddTarget}

<p>Adds a target to this group target.</p>
<p>If the added target is a group of devices, all the devices in that group
are added to this group. A group itself cannot be a member of a group.</p>
<p>Returns the id of the new target if a new group was created to fulfill this
request.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#GroupEditor_AddTarget_Result'>GroupEditor_AddTarget_Result</a></code>
            </td>
        </tr></table>

### BindMemberVolumeControl {#fuchsia.media.target/Target.BindMemberVolumeControl}

<p>Binds to the target's volume control as a member of the given group.
The request channel is dropped if the target is not a member of the group.</p>
<p>This volume control influences the volume of this target only when it is
participating as a member of the group. This is used to adjust the balance
of volume among members of a group. These settings persist for the lifetime
of the target</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>volume_control_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.media.audio/'>fuchsia.media.audio</a>/<a class='link' href='../fuchsia.media.audio/#VolumeControl'>VolumeControl</a>&gt;</code>
            </td>
        </tr></table>



### BindVolumeControl {#fuchsia.media.target/Target.BindVolumeControl}

<p>Binds to the target's volume control. If this target is a group,
all member volumes are influenced. These settings persist
for the lifetime of the target.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>volume_control_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.media.audio/'>fuchsia.media.audio</a>/<a class='link' href='../fuchsia.media.audio/#VolumeControl'>VolumeControl</a>&gt;</code>
            </td>
        </tr></table>



### RemoveTarget {#fuchsia.media.target/Target.RemoveTarget}

<p>Removes a target from this group. Returns the id of the new target
if a new group was created to fulfill this request.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#GroupEditor_RemoveTarget_Result'>GroupEditor_RemoveTarget_Result</a></code>
            </td>
        </tr></table>

### WatchTargets {#fuchsia.media.target/Target.WatchTargets}

<p>Watches for changes to the set of registered targets. Leave a request
hanging to get replies when changes occur. New clients will be caught
up with the state of the world.</p>
<p>Targets are returned as deltas between the watch calls.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>targets_watch_event</code></td>
            <td>
                <code><a class='link' href='#TargetsWatchEvent'>TargetsWatchEvent</a></code>
            </td>
        </tr></table>

## VolumeControl {#VolumeControl}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=109)*

<p>A protocol to control the volume of target.</p>

### BindMemberVolumeControl {#fuchsia.media.target/VolumeControl.BindMemberVolumeControl}

<p>Binds to the target's volume control as a member of the given group.
The request channel is dropped if the target is not a member of the group.</p>
<p>This volume control influences the volume of this target only when it is
participating as a member of the group. This is used to adjust the balance
of volume among members of a group. These settings persist for the lifetime
of the target</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>group</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
        </tr><tr>
            <td><code>volume_control_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.media.audio/'>fuchsia.media.audio</a>/<a class='link' href='../fuchsia.media.audio/#VolumeControl'>VolumeControl</a>&gt;</code>
            </td>
        </tr></table>



### BindVolumeControl {#fuchsia.media.target/VolumeControl.BindVolumeControl}

<p>Binds to the target's volume control. If this target is a group,
all member volumes are influenced. These settings persist
for the lifetime of the target.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>volume_control_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.media.audio/'>fuchsia.media.audio</a>/<a class='link' href='../fuchsia.media.audio/#VolumeControl'>VolumeControl</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**

### GroupEditor_AddTarget_Response {#GroupEditor_AddTarget_Response}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GroupEditor_AddTarget_Response.target_change">
            <td><code>target_change</code></td>
            <td>
                <code><a class='link' href='#TargetChange'>TargetChange</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GroupEditor_RemoveTarget_Response {#GroupEditor_RemoveTarget_Response}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GroupEditor_RemoveTarget_Response.target_change">
            <td><code>target_change</code></td>
            <td>
                <code><a class='link' href='#TargetChange'>TargetChange</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Selector_BindGroupTarget_Response {#Selector_BindGroupTarget_Response}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=171)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Selector_BindGroupTarget_Response.target_id">
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Selector_BindTarget_Response {#Selector_BindTarget_Response}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=159)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### SessionBinding {#SessionBinding}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=47)*

<p>A binding between a session and a target, indicating the media session
is rendered on the target.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SessionBinding.session_id">
            <td><code>session_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media.sessions2/'>fuchsia.media.sessions2</a>/<a class='link' href='../fuchsia.media.sessions2/#SessionId'>SessionId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="SessionBinding.target_id">
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TargetChange {#TargetChange}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=70)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetChange.new_target_id">
            <td><code>new_target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=174)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.NOT_A_GROUP">
            <td><code>NOT_A_GROUP</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Error.UNKNOWN_ON_DOMAIN">
            <td><code>UNKNOWN_ON_DOMAIN</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Error.CANNOT_BE_GROUPED">
            <td><code>CANNOT_BE_GROUPED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Error.NOT_MEMBER_OF_GROUP">
            <td><code>NOT_MEMBER_OF_GROUP</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="Error.TRANSFER_FROM_TARGET_UNSUPPORTED">
            <td><code>TRANSFER_FROM_TARGET_UNSUPPORTED</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="Error.TRANSFER_TO_TARGET_UNSUPPORTED">
            <td><code>TRANSFER_TO_TARGET_UNSUPPORTED</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="Error.MULTI_TARGET_PLAYBACK_UNSUPPORTED">
            <td><code>MULTI_TARGET_PLAYBACK_UNSUPPORTED</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### Description {#Description}


*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=128)*

<p>A description of a target.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Description.target_id">
            <td>1</td>
            <td><code>target_id</code></td>
            <td>
                <code><a class='link' href='#Id'>Id</a></code>
            </td>
            <td><p>Identifies the target.</p>
</td>
        </tr><tr id="Description.capability_flags">
            <td>2</td>
            <td><code>capability_flags</code></td>
            <td>
                <code><a class='link' href='#CapabilityFlags'>CapabilityFlags</a></code>
            </td>
            <td><p>Enumerates of the interoperability features the device supports.</p>
</td>
        </tr><tr id="Description.display_name">
            <td>3</td>
            <td><code>display_name</code></td>
            <td>
                <code><a class='link' href='#DisplayName'>DisplayName</a></code>
            </td>
            <td></td>
        </tr><tr id="Description.metadata">
            <td>4</td>
            <td><code>metadata</code></td>
            <td>
                <code><a class='link' href='../fuchsia.media/'>fuchsia.media</a>/<a class='link' href='../fuchsia.media/#Metadata'>Metadata</a></code>
            </td>
            <td></td>
        </tr></table>

### SessionBindingsWatchEvent {#SessionBindingsWatchEvent}


*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=52)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="SessionBindingsWatchEvent.updated">
            <td>1</td>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SessionBinding'>SessionBinding</a>&gt;</code>
            </td>
            <td><p>A list of active session bindings added or updated in the network
at any point in time.</p>
</td>
        </tr><tr id="SessionBindingsWatchEvent.removed">
            <td>2</td>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SessionBinding'>SessionBinding</a>&gt;</code>
            </td>
            <td><p>A list of session bindings that are removed in the network since
notified.</p>
</td>
        </tr></table>

### TargetsWatchEvent {#TargetsWatchEvent}


*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=100)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TargetsWatchEvent.updated">
            <td>1</td>
            <td><code>updated</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Description'>Description</a>&gt;</code>
            </td>
            <td><p>Targets added or updated on the network at any point in time.</p>
</td>
        </tr><tr id="TargetsWatchEvent.removed">
            <td>2</td>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;uint64&gt;</code>
            </td>
            <td><p>Targets that are removed since last notified.</p>
</td>
        </tr></table>



## **UNIONS**

### GroupEditor_AddTarget_Result {#GroupEditor_AddTarget_Result}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=83)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="GroupEditor_AddTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GroupEditor_AddTarget_Response'>GroupEditor_AddTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="GroupEditor_AddTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### GroupEditor_RemoveTarget_Result {#GroupEditor_RemoveTarget_Result}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=87)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="GroupEditor_RemoveTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GroupEditor_RemoveTarget_Response'>GroupEditor_RemoveTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="GroupEditor_RemoveTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Selector_BindGroupTarget_Result {#Selector_BindGroupTarget_Result}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=171)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Selector_BindGroupTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Selector_BindGroupTarget_Response'>Selector_BindGroupTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Selector_BindGroupTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>

### Selector_BindTarget_Result {#Selector_BindTarget_Result}
*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=159)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Selector_BindTarget_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Selector_BindTarget_Response'>Selector_BindTarget_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Selector_BindTarget_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### CapabilityFlags {#CapabilityFlags}
Type: <code>uint64</code>

*Defined in [fuchsia.media.target/target_discovery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=138)*

<p>Capabilities of the target.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CapabilityFlags.TRANSFER_TO">
            <td>TRANSFER_TO</td>
            <td>1</td>
            <td><p>Indicates the target can receive a transfer of a
media session from another target.</p>
</td>
        </tr><tr id="CapabilityFlags.TRANSFER_FROM">
            <td>TRANSFER_FROM</td>
            <td>2</td>
            <td><p>Indicates the target can transfer a media session
to another target.</p>
</td>
        </tr><tr id="CapabilityFlags.MULTI_TARGET_PLAYBACK">
            <td>MULTI_TARGET_PLAYBACK</td>
            <td>4</td>
            <td><p>Indicates the target can participate in rendering
media with other devices.</p>
</td>
        </tr><tr id="CapabilityFlags.VIDEO">
            <td>VIDEO</td>
            <td>8</td>
            <td><p>Indicates the target can render video.</p>
</td>
        </tr></table>





## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DisplayName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=24">DisplayName</a></td>
            <td>
                <code>string</code>[<code>200</code>]</td>
            <td><p>A user-visible name for a target to display in user interface or read
in voice interfaces.</p>
</td>
        </tr><tr id="Id">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.media.target/target_discovery.fidl;l=20">Id</a></td>
            <td>
                <code>uint64</code></td>
            <td><p>A unique id for a target.</p>
</td>
        </tr></table>

