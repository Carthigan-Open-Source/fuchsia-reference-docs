<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.avrcp



## **PROTOCOLS**

## AbsoluteVolumeHandler {#AbsoluteVolumeHandler}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=36)*

<p>Handler for absolute volume requests from a remote peer. See AVRCP v 1.6.2 section 6.13.2.
Absolute volume is represented as a percentage using one byte with the most significant bit
reserved. 0% is represented as 0x0 and 100% as 0x7f. Volume should scaled between the
two values.</p>


### GetCurrentVolume {#AbsoluteVolumeHandler.GetCurrentVolume}

<p>Returns the current volume immediately.</p>


#### Request {#AbsoluteVolumeHandler.GetCurrentVolume_Request}
&lt;EMPTY&gt;


#### Response {#AbsoluteVolumeHandler.GetCurrentVolume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>volume</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### OnVolumeChanged {#AbsoluteVolumeHandler.OnVolumeChanged}

<p>Returns latest volume of the handler to the AVRCP service. This function should return
immediately on the first call and if the volume has changed since the last call to this
function, otherwise it should only return when the volume has been changed.
Multiple outstanding <code>OnVolumeChanged</code> requests can be made - all outstanding calls will
return when the volume has been changed.</p>


#### Request {#AbsoluteVolumeHandler.OnVolumeChanged_Request}
&lt;EMPTY&gt;


#### Response {#AbsoluteVolumeHandler.OnVolumeChanged_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new_volume</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### SetVolume {#AbsoluteVolumeHandler.SetVolume}

<p>Requests that the absolute volume of the player be changed.
<code>requested_volume</code> is the requested volume by the peer.
Returns the actual volume set locally by the handler.</p>


#### Request {#AbsoluteVolumeHandler.SetVolume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_volume</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#AbsoluteVolumeHandler.SetVolume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>set_volume</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

## Controller {#Controller}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=66)*

<p>Client wrapper for local controller (CT) -&gt; remote target (TG) AVCTP connections between devices.
A client is high level construct and does not represent a connection with a device.
Connections are internally managed and may be shared by multiple clients.
The actual connection may be opened on-demand after any command here is called.</p>


### GetMediaAttributes {#Controller.GetMediaAttributes}

<p>Returns the currently playing media attributes.
May send either the GetElementAttributes or GetItemAttributes command depending on what
is supported.</p>


#### Request {#Controller.GetMediaAttributes_Request}
&lt;EMPTY&gt;


#### Response {#Controller.GetMediaAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_GetMediaAttributes_Result'>Controller_GetMediaAttributes_Result</a></code>
            </td>
        </tr></table>

### GetPlayStatus {#Controller.GetPlayStatus}

<p>Returns the status of the currently playing media.</p>


#### Request {#Controller.GetPlayStatus_Request}
&lt;EMPTY&gt;


#### Response {#Controller.GetPlayStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_GetPlayStatus_Result'>Controller_GetPlayStatus_Result</a></code>
            </td>
        </tr></table>

### GetPlayerApplicationSettings {#Controller.GetPlayerApplicationSettings}

<p>Returns currently set player application setting values for the <code>attribute_ids</code>.
If no <code>attribute_ids</code> are provided, this method will query the TG for all valid
attribute ID's, and return the currently set player application setting values.</p>


#### Request {#Controller.GetPlayerApplicationSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attribute_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PlayerApplicationSettingAttributeId'>PlayerApplicationSettingAttributeId</a>&gt;[131]</code>
            </td>
        </tr></table>


#### Response {#Controller.GetPlayerApplicationSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_GetPlayerApplicationSettings_Result'>Controller_GetPlayerApplicationSettings_Result</a></code>
            </td>
        </tr></table>

### InformBatteryStatus {#Controller.InformBatteryStatus}

<p>Inform target of the controller's battery level.</p>


#### Request {#Controller.InformBatteryStatus_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>battery_status</code></td>
            <td>
                <code><a class='link' href='#BatteryStatus'>BatteryStatus</a></code>
            </td>
        </tr></table>


#### Response {#Controller.InformBatteryStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_InformBatteryStatus_Result'>Controller_InformBatteryStatus_Result</a></code>
            </td>
        </tr></table>

### NotifyNotificationHandled {#Controller.NotifyNotificationHandled}

<p>Call to acknowledge handling of a notification from <a class='link' href='#OnNotification'>OnNotification</a>.</p>


#### Request {#Controller.NotifyNotificationHandled_Request}
&lt;EMPTY&gt;



### OnNotification {#Controller.OnNotification}

<p>Incoming notification events from the target peer. <code>timestamp</code> is monotonic wall time
of when the event was received by the peer.
You must call <a class='link' href='#NotifyNotificationHandled'>NotifyNotificationHandled</a> after receving a notification event to
acknowledge delivery. Multiple non-discrete events may be combined into a single
notification if acknowledged after a new event arrives from a peer.
Call <a class='link' href='#SetNotificationFilter'>SetNotificationFilter</a> to set the notifications that are requested of the peer.
All notifications are discrete state changes except volume change and position change
notifications.</p>




#### Response {#Controller.OnNotification_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr><tr>
            <td><code>notification</code></td>
            <td>
                <code><a class='link' href='#Notification'>Notification</a></code>
            </td>
        </tr></table>

### SendCommand {#Controller.SendCommand}

<p>Send an AV\C passthrough key command. Sends both a key down and key up event.</p>


#### Request {#Controller.SendCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#AvcPanelCommand'>AvcPanelCommand</a></code>
            </td>
        </tr></table>


#### Response {#Controller.SendCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SendCommand_Result'>Controller_SendCommand_Result</a></code>
            </td>
        </tr></table>

### SetAbsoluteVolume {#Controller.SetAbsoluteVolume}

<p>Request the absolute volume on the peer be changed. Returns the actual volume set by the
peer. Values can range from 0x00 to 0x7F (with 100% volume being 0x7F). You may not get a
volume changed notification event from the remote peer as result of changing this.</p>


#### Request {#Controller.SetAbsoluteVolume_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_volume</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Controller.SetAbsoluteVolume_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SetAbsoluteVolume_Result'>Controller_SetAbsoluteVolume_Result</a></code>
            </td>
        </tr></table>

### SetAddressedPlayer {#Controller.SetAddressedPlayer}

<p>Changes the addressed <code>player_id</code> on the target when multiple are supported.</p>


#### Request {#Controller.SetAddressedPlayer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>player_id</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#Controller.SetAddressedPlayer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SetAddressedPlayer_Result'>Controller_SetAddressedPlayer_Result</a></code>
            </td>
        </tr></table>

### SetNotificationFilter {#Controller.SetNotificationFilter}

<p>Filters notifications that will be received with <a class='link' href='#OnNotification'>OnNotification</a>. Not all notifications
are supported by all peers. Resetting the notification filter may trigger all requested
notification types to post their current value to <a class='link' href='#OnNotification'>OnNotification</a> immediately.</p>
<p>The <code>position_change_interval</code> argument is used to set the interval in seconds that the
controller client would like to be notified of <code>TRACK_POS_CHANGED</code> events.
<code>position_change_interval</code> is ignored if <code>TRACK_POS</code> is not set. The position change interval
is best effort and not a guarantee and events may arrive more frequently or less frequently
than requested.</p>


#### Request {#Controller.SetNotificationFilter_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>notifications</code></td>
            <td>
                <code><a class='link' href='#Notifications'>Notifications</a></code>
            </td>
        </tr><tr>
            <td><code>position_change_interval</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### SetPlayerApplicationSettings {#Controller.SetPlayerApplicationSettings}

<p>Sets the player application settings specified by <code>requested_settings</code>. Only
settings specified in the input <code>requested_settings</code> will be overwritten.
Returns the actual settings that were set.
Settings provided in the <code>requested_settings</code> that are unsupported or unknown
will not be set; the returned <code>set_settings</code> will include only the settings
that were successfully set on the remote target.</p>


#### Request {#Controller.SetPlayerApplicationSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
        </tr></table>


#### Response {#Controller.SetPlayerApplicationSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Controller_SetPlayerApplicationSettings_Result'>Controller_SetPlayerApplicationSettings_Result</a></code>
            </td>
        </tr></table>

## PeerManager {#PeerManager}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=10)*



### GetControllerForTarget {#PeerManager.GetControllerForTarget}

<p>Returns a controller client to a remote target (TG) service at the peer specified by
<code>peer_id</code>.</p>


#### Request {#PeerManager.GetControllerForTarget_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>peer_id</code></td>
            <td>
                <code><a class='link' href='../fuchsia.bluetooth/'>fuchsia.bluetooth</a>/<a class='link' href='../fuchsia.bluetooth/#PeerId'>PeerId</a></code>
            </td>
        </tr><tr>
            <td><code>client</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Controller'>Controller</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#PeerManager.GetControllerForTarget_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerManager_GetControllerForTarget_Result'>PeerManager_GetControllerForTarget_Result</a></code>
            </td>
        </tr></table>

### RegisterTargetHandler {#PeerManager.RegisterTargetHandler}

<p>Sets an implementation of target handler that will vend delegates for each incoming
remote TG -&gt; local CT connections to handle the commands being sent by the remote TG.</p>


#### Request {#PeerManager.RegisterTargetHandler_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#TargetHandler'>TargetHandler</a></code>
            </td>
        </tr></table>


#### Response {#PeerManager.RegisterTargetHandler_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerManager_RegisterTargetHandler_Result'>PeerManager_RegisterTargetHandler_Result</a></code>
            </td>
        </tr></table>

### SetAbsoluteVolumeHandler {#PeerManager.SetAbsoluteVolumeHandler}

<p>Set the absolute volume handler.  Only one handler may be set  at at time.
If a second handler is registered it will be dropped and an error will
be returned.</p>


#### Request {#PeerManager.SetAbsoluteVolumeHandler_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>handler</code></td>
            <td>
                <code><a class='link' href='#AbsoluteVolumeHandler'>AbsoluteVolumeHandler</a></code>
            </td>
        </tr></table>


#### Response {#PeerManager.SetAbsoluteVolumeHandler_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PeerManager_SetAbsoluteVolumeHandler_Result'>PeerManager_SetAbsoluteVolumeHandler_Result</a></code>
            </td>
        </tr></table>

## TargetHandler {#TargetHandler}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=8)*

<p>Client wrapper for the local target.
A client is a high level construct and does not represent a connection with a device.</p>


### GetEventsSupported {#TargetHandler.GetEventsSupported}

<p>Returns the event notification ids that are supported by the TG.</p>


#### Request {#TargetHandler.GetEventsSupported_Request}
&lt;EMPTY&gt;


#### Response {#TargetHandler.GetEventsSupported_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetEventsSupported_Result'>TargetHandler_GetEventsSupported_Result</a></code>
            </td>
        </tr></table>

### GetMediaAttributes {#TargetHandler.GetMediaAttributes}

<p>Returns the currently playing media attributes.
May send either the GetElementAttributes or GetItemAttributes command depending on what
is supported.</p>


#### Request {#TargetHandler.GetMediaAttributes_Request}
&lt;EMPTY&gt;


#### Response {#TargetHandler.GetMediaAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetMediaAttributes_Result'>TargetHandler_GetMediaAttributes_Result</a></code>
            </td>
        </tr></table>

### GetMediaPlayerItems {#TargetHandler.GetMediaPlayerItems}

<p>Returns a list of media player information about the players on the target.</p>


#### Request {#TargetHandler.GetMediaPlayerItems_Request}
&lt;EMPTY&gt;


#### Response {#TargetHandler.GetMediaPlayerItems_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetMediaPlayerItems_Result'>TargetHandler_GetMediaPlayerItems_Result</a></code>
            </td>
        </tr></table>

### GetNotification {#TargetHandler.GetNotification}

<p>Returns the current value for the notification specified by <code>event_id</code>.</p>


#### Request {#TargetHandler.GetNotification_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event_id</code></td>
            <td>
                <code><a class='link' href='#NotificationEvent'>NotificationEvent</a></code>
            </td>
        </tr></table>


#### Response {#TargetHandler.GetNotification_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetNotification_Result'>TargetHandler_GetNotification_Result</a></code>
            </td>
        </tr></table>

### GetPlayStatus {#TargetHandler.GetPlayStatus}

<p>Returns the status of the currently playing media.</p>


#### Request {#TargetHandler.GetPlayStatus_Request}
&lt;EMPTY&gt;


#### Response {#TargetHandler.GetPlayStatus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetPlayStatus_Result'>TargetHandler_GetPlayStatus_Result</a></code>
            </td>
        </tr></table>

### GetPlayerApplicationSettings {#TargetHandler.GetPlayerApplicationSettings}

<p>Returns currently set player application setting values for the <code>attribute_ids</code>.
If no <code>attribute_ids</code> are provided, this method will query the TG for all valid
attribute ID's, and return the currently set player application setting values.</p>


#### Request {#TargetHandler.GetPlayerApplicationSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>attribute_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PlayerApplicationSettingAttributeId'>PlayerApplicationSettingAttributeId</a>&gt;[131]</code>
            </td>
        </tr></table>


#### Response {#TargetHandler.GetPlayerApplicationSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetPlayerApplicationSettings_Result'>TargetHandler_GetPlayerApplicationSettings_Result</a></code>
            </td>
        </tr></table>

### ListPlayerApplicationSettingAttributes {#TargetHandler.ListPlayerApplicationSettingAttributes}

<p>Request the target device to provide all the target supported player application
setting attributes.</p>


#### Request {#TargetHandler.ListPlayerApplicationSettingAttributes_Request}
&lt;EMPTY&gt;


#### Response {#TargetHandler.ListPlayerApplicationSettingAttributes_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_ListPlayerApplicationSettingAttributes_Result'>TargetHandler_ListPlayerApplicationSettingAttributes_Result</a></code>
            </td>
        </tr></table>

### SendCommand {#TargetHandler.SendCommand}

<p>Send an AV\C passthrough key command.
If <code>key_pressed</code>, then the AV\C passthrough command shall be interpreted as a key
press down event. Otherwise, the command shall be interpreted as a key release event.</p>


#### Request {#TargetHandler.SendCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#AvcPanelCommand'>AvcPanelCommand</a></code>
            </td>
        </tr><tr>
            <td><code>pressed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#TargetHandler.SendCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_SendCommand_Result'>TargetHandler_SendCommand_Result</a></code>
            </td>
        </tr></table>

### SetAddressedPlayer {#TargetHandler.SetAddressedPlayer}

<p>Changes the addressed <code>player_id</code> on the target when multiple are supported.</p>


#### Request {#TargetHandler.SetAddressedPlayer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>player_id</code></td>
            <td>
                <code><a class='link' href='#AddressedPlayerId'>AddressedPlayerId</a></code>
            </td>
        </tr></table>


#### Response {#TargetHandler.SetAddressedPlayer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_SetAddressedPlayer_Result'>TargetHandler_SetAddressedPlayer_Result</a></code>
            </td>
        </tr></table>

### SetPlayerApplicationSettings {#TargetHandler.SetPlayerApplicationSettings}

<p>Sets the player application settings specified by <code>requested_settings</code>. Only
settings specified in the input <code>requested_settings</code> will be overwritten.
Returns the actual settings that were set.
Settings provided in the <code>requested_settings</code> that are unsupported or unknown
will not be set; and <code>SetPlayerApplicationSettings</code> will not return an error.
Instead, the returned <code>set_settings</code> will include only the settings that were
successfully set on the remote target.</p>


#### Request {#TargetHandler.SetPlayerApplicationSettings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>requested_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
        </tr></table>


#### Response {#TargetHandler.SetPlayerApplicationSettings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_SetPlayerApplicationSettings_Result'>TargetHandler_SetPlayerApplicationSettings_Result</a></code>
            </td>
        </tr></table>

### WatchNotification {#TargetHandler.WatchNotification}

<p>Returns the changed value of the notification specified by 'event_id'.
A changed value refers to any value that is different than the input parameter
<code>current</code> Notification value.
<code>WatchNotification</code> will not respond until the Notification value associated
with <code>event_id</code> has changed from the <code>current</code> Notification.</p>


#### Request {#TargetHandler.WatchNotification_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event_id</code></td>
            <td>
                <code><a class='link' href='#NotificationEvent'>NotificationEvent</a></code>
            </td>
        </tr><tr>
            <td><code>current</code></td>
            <td>
                <code><a class='link' href='#Notification'>Notification</a></code>
            </td>
        </tr><tr>
            <td><code>pos_change_interval</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#TargetHandler.WatchNotification_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_WatchNotification_Result'>TargetHandler_WatchNotification_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AddressedPlayerId  {#AddressedPlayerId data-text="AddressedPlayerId"}
*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=50)*

<p>The <code>AddressedPlayerId</code> is a unique identifier, assigned by AVRCP, for a media player.
This ID is only used for AVRCP purposes, and should not be interpreted as an
identification created, assigned, or used by MediaSession or any other API surfaces.</p>
<p>Defined in AVRCP 1.6, Section 6.10.2.1.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddressedPlayerId.id">
            <td><code>id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_GetMediaAttributes_Response  {#Controller_GetMediaAttributes_Response data-text="Controller_GetMediaAttributes_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=91)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_GetMediaAttributes_Response.attributes">
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#MediaAttributes'>MediaAttributes</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_GetPlayStatus_Response  {#Controller_GetPlayStatus_Response data-text="Controller_GetPlayStatus_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=96)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_GetPlayStatus_Response.play_status">
            <td><code>play_status</code></td>
            <td>
                <code><a class='link' href='#PlayStatus'>PlayStatus</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_GetPlayerApplicationSettings_Response  {#Controller_GetPlayerApplicationSettings_Response data-text="Controller_GetPlayerApplicationSettings_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=72)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_GetPlayerApplicationSettings_Response.current_settings">
            <td><code>current_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_InformBatteryStatus_Response  {#Controller_InformBatteryStatus_Response data-text="Controller_InformBatteryStatus_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=112)*




&lt;EMPTY&gt;

### Controller_SendCommand_Response  {#Controller_SendCommand_Response data-text="Controller_SendCommand_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=152)*




&lt;EMPTY&gt;

### Controller_SetAbsoluteVolume_Response  {#Controller_SetAbsoluteVolume_Response data-text="Controller_SetAbsoluteVolume_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=105)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_SetAbsoluteVolume_Response.set_volume">
            <td><code>set_volume</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Controller_SetAddressedPlayer_Response  {#Controller_SetAddressedPlayer_Response data-text="Controller_SetAddressedPlayer_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=147)*




&lt;EMPTY&gt;

### Controller_SetPlayerApplicationSettings_Response  {#Controller_SetPlayerApplicationSettings_Response data-text="Controller_SetPlayerApplicationSettings_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=84)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Controller_SetPlayerApplicationSettings_Response.set_settings">
            <td><code>set_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CustomAttributeValue  {#CustomAttributeValue data-text="CustomAttributeValue"}
*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=223)*

<p>The custom attribute value and its description.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CustomAttributeValue.description">
            <td><code>description</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CustomAttributeValue.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PeerManager_GetControllerForTarget_Response  {#PeerManager_GetControllerForTarget_Response data-text="PeerManager_GetControllerForTarget_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=16)*




&lt;EMPTY&gt;

### PeerManager_RegisterTargetHandler_Response  {#PeerManager_RegisterTargetHandler_Response data-text="PeerManager_RegisterTargetHandler_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=29)*




&lt;EMPTY&gt;

### PeerManager_SetAbsoluteVolumeHandler_Response  {#PeerManager_SetAbsoluteVolumeHandler_Response data-text="PeerManager_SetAbsoluteVolumeHandler_Response"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=23)*




&lt;EMPTY&gt;

### TargetHandler_GetEventsSupported_Response  {#TargetHandler_GetEventsSupported_Response data-text="TargetHandler_GetEventsSupported_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=10)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_GetEventsSupported_Response.notification_ids">
            <td><code>notification_ids</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#NotificationEvent'>NotificationEvent</a>&gt;[255]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_GetMediaAttributes_Response  {#TargetHandler_GetMediaAttributes_Response data-text="TargetHandler_GetMediaAttributes_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_GetMediaAttributes_Response.attributes">
            <td><code>attributes</code></td>
            <td>
                <code><a class='link' href='#MediaAttributes'>MediaAttributes</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_GetMediaPlayerItems_Response  {#TargetHandler_GetMediaPlayerItems_Response data-text="TargetHandler_GetMediaPlayerItems_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=88)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_GetMediaPlayerItems_Response.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MediaPlayerItem'>MediaPlayerItem</a>&gt;[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_GetNotification_Response  {#TargetHandler_GetNotification_Response data-text="TargetHandler_GetNotification_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=65)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_GetNotification_Response.current_value">
            <td><code>current_value</code></td>
            <td>
                <code><a class='link' href='#Notification'>Notification</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_GetPlayStatus_Response  {#TargetHandler_GetPlayStatus_Response data-text="TargetHandler_GetPlayStatus_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=22)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_GetPlayStatus_Response.play_status">
            <td><code>play_status</code></td>
            <td>
                <code><a class='link' href='#PlayStatus'>PlayStatus</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_GetPlayerApplicationSettings_Response  {#TargetHandler_GetPlayerApplicationSettings_Response data-text="TargetHandler_GetPlayerApplicationSettings_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=45)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_GetPlayerApplicationSettings_Response.current_settings">
            <td><code>current_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_ListPlayerApplicationSettingAttributes_Response  {#TargetHandler_ListPlayerApplicationSettingAttributes_Response data-text="TargetHandler_ListPlayerApplicationSettingAttributes_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=36)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_ListPlayerApplicationSettingAttributes_Response.attributes">
            <td><code>attributes</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PlayerApplicationSettingAttributeId'>PlayerApplicationSettingAttributeId</a>&gt;[131]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_SendCommand_Response  {#TargetHandler_SendCommand_Response data-text="TargetHandler_SendCommand_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=32)*




&lt;EMPTY&gt;

### TargetHandler_SetAddressedPlayer_Response  {#TargetHandler_SetAddressedPlayer_Response data-text="TargetHandler_SetAddressedPlayer_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=85)*




&lt;EMPTY&gt;

### TargetHandler_SetPlayerApplicationSettings_Response  {#TargetHandler_SetPlayerApplicationSettings_Response data-text="TargetHandler_SetPlayerApplicationSettings_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=58)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_SetPlayerApplicationSettings_Response.set_settings">
            <td><code>set_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### TargetHandler_WatchNotification_Response  {#TargetHandler_WatchNotification_Response data-text="TargetHandler_WatchNotification_Response"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=78)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TargetHandler_WatchNotification_Response.new_value">
            <td><code>new_value</code></td>
            <td>
                <code><a class='link' href='#Notification'>Notification</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### AvcPanelCommand [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AvcPanelCommand}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=347)*

<p>Defined by AV\C Panel specification.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AvcPanelCommand.SELECT">
            <td><code>SELECT</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.UP">
            <td><code>UP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.DOWN">
            <td><code>DOWN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.LEFT">
            <td><code>LEFT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.RIGHT">
            <td><code>RIGHT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.ROOT_MENU">
            <td><code>ROOT_MENU</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.CONTENTS_MENU">
            <td><code>CONTENTS_MENU</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.FAVORITE_MENU">
            <td><code>FAVORITE_MENU</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.EXIT">
            <td><code>EXIT</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.ON_DEMAND_MENU">
            <td><code>ON_DEMAND_MENU</code></td>
            <td><code>14</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.APPS_MENU">
            <td><code>APPS_MENU</code></td>
            <td><code>15</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_0">
            <td><code>KEY_0</code></td>
            <td><code>32</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_1">
            <td><code>KEY_1</code></td>
            <td><code>33</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_2">
            <td><code>KEY_2</code></td>
            <td><code>34</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_3">
            <td><code>KEY_3</code></td>
            <td><code>35</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_4">
            <td><code>KEY_4</code></td>
            <td><code>36</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_5">
            <td><code>KEY_5</code></td>
            <td><code>37</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_6">
            <td><code>KEY_6</code></td>
            <td><code>38</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_7">
            <td><code>KEY_7</code></td>
            <td><code>39</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_8">
            <td><code>KEY_8</code></td>
            <td><code>40</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.KEY_9">
            <td><code>KEY_9</code></td>
            <td><code>41</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.DOT">
            <td><code>DOT</code></td>
            <td><code>42</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.ENTER">
            <td><code>ENTER</code></td>
            <td><code>43</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.CHANNEL_UP">
            <td><code>CHANNEL_UP</code></td>
            <td><code>48</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.CHANNEL_DOWN">
            <td><code>CHANNEL_DOWN</code></td>
            <td><code>49</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.CHANNEL_PREVIOUS">
            <td><code>CHANNEL_PREVIOUS</code></td>
            <td><code>50</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.INPUT_SELECT">
            <td><code>INPUT_SELECT</code></td>
            <td><code>52</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.INFO">
            <td><code>INFO</code></td>
            <td><code>53</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.HELP">
            <td><code>HELP</code></td>
            <td><code>54</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.PAGE_UP">
            <td><code>PAGE_UP</code></td>
            <td><code>55</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.PAGE_DOWN">
            <td><code>PAGE_DOWN</code></td>
            <td><code>56</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.LOCK">
            <td><code>LOCK</code></td>
            <td><code>58</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.POWER">
            <td><code>POWER</code></td>
            <td><code>64</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.VOLUME_UP">
            <td><code>VOLUME_UP</code></td>
            <td><code>65</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.VOLUME_DOWN">
            <td><code>VOLUME_DOWN</code></td>
            <td><code>66</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.MUTE">
            <td><code>MUTE</code></td>
            <td><code>67</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.PLAY">
            <td><code>PLAY</code></td>
            <td><code>68</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.STOP">
            <td><code>STOP</code></td>
            <td><code>69</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.PAUSE">
            <td><code>PAUSE</code></td>
            <td><code>70</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.RECORD">
            <td><code>RECORD</code></td>
            <td><code>71</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.REWIND">
            <td><code>REWIND</code></td>
            <td><code>72</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.FAST_FORWARD">
            <td><code>FAST_FORWARD</code></td>
            <td><code>73</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.EJECT">
            <td><code>EJECT</code></td>
            <td><code>74</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.FORWARD">
            <td><code>FORWARD</code></td>
            <td><code>75</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.BACKWARD">
            <td><code>BACKWARD</code></td>
            <td><code>76</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.LIST">
            <td><code>LIST</code></td>
            <td><code>77</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F1">
            <td><code>F1</code></td>
            <td><code>113</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F2">
            <td><code>F2</code></td>
            <td><code>114</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F3">
            <td><code>F3</code></td>
            <td><code>115</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F4">
            <td><code>F4</code></td>
            <td><code>116</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F5">
            <td><code>F5</code></td>
            <td><code>117</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F6">
            <td><code>F6</code></td>
            <td><code>118</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F7">
            <td><code>F7</code></td>
            <td><code>119</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F8">
            <td><code>F8</code></td>
            <td><code>120</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.F9">
            <td><code>F9</code></td>
            <td><code>121</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.RED">
            <td><code>RED</code></td>
            <td><code>122</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.GREEN">
            <td><code>GREEN</code></td>
            <td><code>123</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.BLUE">
            <td><code>BLUE</code></td>
            <td><code>124</code></td>
            <td>
</td>
        </tr><tr id="AvcPanelCommand.YELLOW">
            <td><code>YELLOW</code></td>
            <td><code>125</code></td>
            <td>
</td>
        </tr></table>

### BatteryStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BatteryStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=164)*

<p>Defined by AVRCP 1.6.2 section 6.7.2 (RegisterNotification).
Format for <code>EVENT_BATT_STATUS_CHANGED</code>.
Same encoding also defined by 6.5.8 (InformBatteryStatusOfCT).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BatteryStatus.NORMAL">
            <td><code>NORMAL</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="BatteryStatus.WARNING">
            <td><code>WARNING</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="BatteryStatus.CRITICAL">
            <td><code>CRITICAL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="BatteryStatus.EXTERNAL">
            <td><code>EXTERNAL</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="BatteryStatus.FULL_CHARGE">
            <td><code>FULL_CHARGE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="BatteryStatus.RESERVED">
            <td><code>RESERVED</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr></table>

### ControllerError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ControllerError}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=11)*

<p>Status codes for commands sent as the controller.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ControllerError.UNKOWN_FAILURE">
            <td><code>UNKOWN_FAILURE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.TIMED_OUT">
            <td><code>TIMED_OUT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.REMOTE_NOT_CONNECTED">
            <td><code>REMOTE_NOT_CONNECTED</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.COMMAND_NOT_IMPLEMENTED">
            <td><code>COMMAND_NOT_IMPLEMENTED</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.COMMAND_REJECTED">
            <td><code>COMMAND_REJECTED</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.COMMAND_UNEXPECTED">
            <td><code>COMMAND_UNEXPECTED</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.INVALID_ARGUMENTS">
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.PACKET_ENCODING">
            <td><code>PACKET_ENCODING</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.PROTOCOL_ERROR">
            <td><code>PROTOCOL_ERROR</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.CONNECTION_ERROR">
            <td><code>CONNECTION_ERROR</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="ControllerError.UNEXPECTED_RESPONSE">
            <td><code>UNEXPECTED_RESPONSE</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr></table>

### Equalizer [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Equalizer}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=196)*

<p>Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Equalizer.OFF">
            <td><code>OFF</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Equalizer.ON">
            <td><code>ON</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### NotificationEvent [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NotificationEvent}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=61)*

<p>Defined by AVRCP 1.6.2 section 6.7.2 (RegisterNotification) and Appendix H.
Style note: named exactly as they are in the specification with the &quot;EVENT_&quot; prefix.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NotificationEvent.PLAYBACK_STATUS_CHANGED">
            <td><code>PLAYBACK_STATUS_CHANGED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.TRACK_CHANGED">
            <td><code>TRACK_CHANGED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.TRACK_REACHED_END">
            <td><code>TRACK_REACHED_END</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.TRACK_REACHED_START">
            <td><code>TRACK_REACHED_START</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.TRACK_POS_CHANGED">
            <td><code>TRACK_POS_CHANGED</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.BATT_STATUS_CHANGED">
            <td><code>BATT_STATUS_CHANGED</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.SYSTEM_STATUS_CHANGED">
            <td><code>SYSTEM_STATUS_CHANGED</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.PLAYER_APPLICATION_SETTING_CHANGED">
            <td><code>PLAYER_APPLICATION_SETTING_CHANGED</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.NOW_PLAYING_CONTENT_CHANGED">
            <td><code>NOW_PLAYING_CONTENT_CHANGED</code></td>
            <td><code>9</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.AVAILABLE_PLAYERS_CHANGED">
            <td><code>AVAILABLE_PLAYERS_CHANGED</code></td>
            <td><code>10</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.ADDRESSED_PLAYER_CHANGED">
            <td><code>ADDRESSED_PLAYER_CHANGED</code></td>
            <td><code>11</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.UIDS_CHANGED">
            <td><code>UIDS_CHANGED</code></td>
            <td><code>12</code></td>
            <td>
</td>
        </tr><tr id="NotificationEvent.VOLUME_CHANGED">
            <td><code>VOLUME_CHANGED</code></td>
            <td><code>13</code></td>
            <td>
</td>
        </tr></table>

### PlaybackStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PlaybackStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=152)*

<p>Defined by AVRCP 1.6.2 section 6.7.2 (RegisterNotification).
Format for <code>EVENT_PLAYBACK_STATUS_CHANGED</code>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PlaybackStatus.STOPPED">
            <td><code>STOPPED</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="PlaybackStatus.PLAYING">
            <td><code>PLAYING</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PlaybackStatus.PAUSED">
            <td><code>PAUSED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PlaybackStatus.FWD_SEEK">
            <td><code>FWD_SEEK</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PlaybackStatus.REV_SEEK">
            <td><code>REV_SEEK</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="PlaybackStatus.ERROR">
            <td><code>ERROR</code></td>
            <td><code>255</code></td>
            <td>
</td>
        </tr></table>

### PlayerApplicationSettingAttributeId [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PlayerApplicationSettingAttributeId}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=215)*

<p>0x80 - 0xFF is reserved for custom player application settings.
Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PlayerApplicationSettingAttributeId.EQUALIZER">
            <td><code>EQUALIZER</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PlayerApplicationSettingAttributeId.REPEAT_STATUS_MODE">
            <td><code>REPEAT_STATUS_MODE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PlayerApplicationSettingAttributeId.SHUFFLE_MODE">
            <td><code>SHUFFLE_MODE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PlayerApplicationSettingAttributeId.SCAN_MODE">
            <td><code>SCAN_MODE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### RepeatStatusMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#RepeatStatusMode}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=174)*

<p>Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RepeatStatusMode.OFF">
            <td><code>OFF</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="RepeatStatusMode.SINGLE_TRACK_REPEAT">
            <td><code>SINGLE_TRACK_REPEAT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="RepeatStatusMode.ALL_TRACK_REPEAT">
            <td><code>ALL_TRACK_REPEAT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="RepeatStatusMode.GROUP_REPEAT">
            <td><code>GROUP_REPEAT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### ScanMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ScanMode}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=189)*

<p>Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ScanMode.OFF">
            <td><code>OFF</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ScanMode.ALL_TRACK_SCAN">
            <td><code>ALL_TRACK_SCAN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ScanMode.GROUP_SCAN">
            <td><code>GROUP_SCAN</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### ShuffleMode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ShuffleMode}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=182)*

<p>Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ShuffleMode.OFF">
            <td><code>OFF</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ShuffleMode.ALL_TRACK_SHUFFLE">
            <td><code>ALL_TRACK_SHUFFLE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ShuffleMode.GROUP_SHUFFLE">
            <td><code>GROUP_SHUFFLE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### SystemStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SystemStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=144)*

<p>Defined by AVRCP 1.6.2 section 6.7.2 (RegisterNotification).
Format for <code>EVENT_SYSTEM_STATUS_CHANGED</code>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SystemStatus.POWER_ON">
            <td><code>POWER_ON</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="SystemStatus.POWER_OFF">
            <td><code>POWER_OFF</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SystemStatus.UNPLUGGED">
            <td><code>UNPLUGGED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### TargetAvcError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TargetAvcError}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=34)*

<p>Status codes for AVRCP specific AV/C commands.
Defined in AVRCP 1.6.2 section 6.15.3, Table 6.49.
Style note: named exactly as they are in Table 6.49 with the &quot;REJECTED_&quot; prefix.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetAvcError.REJECTED_INVALID_COMMAND">
            <td><code>REJECTED_INVALID_COMMAND</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_INVALID_PARAMETER">
            <td><code>REJECTED_INVALID_PARAMETER</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_PARAMETER_CONTENT_ERROR">
            <td><code>REJECTED_PARAMETER_CONTENT_ERROR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_INTERNAL_ERROR">
            <td><code>REJECTED_INTERNAL_ERROR</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_UID_CHANGED">
            <td><code>REJECTED_UID_CHANGED</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_INVALID_PLAYER_ID">
            <td><code>REJECTED_INVALID_PLAYER_ID</code></td>
            <td><code>17</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_NO_AVAILABLE_PLAYERS">
            <td><code>REJECTED_NO_AVAILABLE_PLAYERS</code></td>
            <td><code>21</code></td>
            <td>
</td>
        </tr><tr id="TargetAvcError.REJECTED_ADDRESSED_PLAYER_CHANGED">
            <td><code>REJECTED_ADDRESSED_PLAYER_CHANGED</code></td>
            <td><code>22</code></td>
            <td>
</td>
        </tr></table>

### TargetPassthroughError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TargetPassthroughError}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=26)*

<p>Status codes for passthrough responses received from the target.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TargetPassthroughError.COMMAND_NOT_IMPLEMENTED">
            <td><code>COMMAND_NOT_IMPLEMENTED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TargetPassthroughError.COMMAND_REJECTED">
            <td><code>COMMAND_REJECTED</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### CustomPlayerApplicationSetting  {#CustomPlayerApplicationSetting data-text="CustomPlayerApplicationSetting"}


*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=230)*

<p>Specification allowed player application settings.
Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CustomPlayerApplicationSetting.attribute_id">
            <td>1</td>
            <td><code>attribute_id</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The attribute id for the custom setting. Must be between 0x80-0xFF, as
defined in AVRCP 1.6.2 Appendix F.</p>

</td>
        </tr><tr id="CustomPlayerApplicationSetting.attribute_name">
            <td>2</td>
            <td><code>attribute_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td><p>The string descriptor of the custom attribute.</p>

</td>
        </tr><tr id="CustomPlayerApplicationSetting.possible_values">
            <td>3</td>
            <td><code>possible_values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CustomAttributeValue'>CustomAttributeValue</a>&gt;[255]</code>
            </td>
            <td><p>The possible values the custom attribute can take.</p>

</td>
        </tr><tr id="CustomPlayerApplicationSetting.current_value">
            <td>4</td>
            <td><code>current_value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>The current value that the custom setting is set to.</p>

</td>
        </tr></table>

### MediaAttributes  {#MediaAttributes data-text="MediaAttributes"}


*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=268)*

<p>Defined by AVRCP 1.6.2 Appendix E (media attributes).</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MediaAttributes.title">
            <td>1</td>
            <td><code>title</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The title, song name, or content description.</p>

</td>
        </tr><tr id="MediaAttributes.artist_name">
            <td>2</td>
            <td><code>artist_name</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The artist, performer, or group.</p>

</td>
        </tr><tr id="MediaAttributes.album_name">
            <td>3</td>
            <td><code>album_name</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The title of the source of media.</p>

</td>
        </tr><tr id="MediaAttributes.track_number">
            <td>4</td>
            <td><code>track_number</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The order number of the media on its original recording.</p>

</td>
        </tr><tr id="MediaAttributes.total_number_of_tracks">
            <td>5</td>
            <td><code>total_number_of_tracks</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The total number of tracks in the media.</p>

</td>
        </tr><tr id="MediaAttributes.genre">
            <td>6</td>
            <td><code>genre</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The category of composition of the media,</p>

</td>
        </tr><tr id="MediaAttributes.playing_time">
            <td>7</td>
            <td><code>playing_time</code></td>
            <td>
                <code>string[65535]</code>
            </td>
            <td><p>The length of the media in milliseconds (ms).</p>

</td>
        </tr></table>

### MediaPlayerItem  {#MediaPlayerItem data-text="MediaPlayerItem"}


*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=334)*

<p>Response data for the browseable items associated with a media player.
Defined by AVRCP 1.6.2 section 6.10.2.1.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="MediaPlayerItem.player_id">
            <td>1</td>
            <td><code>player_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
        </tr><tr id="MediaPlayerItem.major_type">
            <td>2</td>
            <td><code>major_type</code></td>
            <td>
                <code><a class='link' href='#MajorPlayerType'>MajorPlayerType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MediaPlayerItem.sub_type">
            <td>3</td>
            <td><code>sub_type</code></td>
            <td>
                <code><a class='link' href='#PlayerSubType'>PlayerSubType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MediaPlayerItem.playback_status">
            <td>4</td>
            <td><code>playback_status</code></td>
            <td>
                <code><a class='link' href='#PlaybackStatus'>PlaybackStatus</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MediaPlayerItem.displayable_name">
            <td>5</td>
            <td><code>displayable_name</code></td>
            <td>
                <code>string[255]</code>
            </td>
            <td>
</td>
        </tr></table>

### Notification  {#Notification data-text="Notification"}


*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=113)*

<p>Event data from incoming target notifications.
Defined by AVRCP 1.6.2 Sec 6.7.2.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Notification.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#PlaybackStatus'>PlaybackStatus</a></code>
            </td>
            <td><p><code>EVENT_PLAYBACK_STATUS_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.track_id">
            <td>2</td>
            <td><code>track_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p><code>EVENT_TRACK_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.pos">
            <td>3</td>
            <td><code>pos</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p><code>EVENT_TRACK_POS_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.battery_status">
            <td>4</td>
            <td><code>battery_status</code></td>
            <td>
                <code><a class='link' href='#BatteryStatus'>BatteryStatus</a></code>
            </td>
            <td><p><code>EVENT_BATT_STATUS_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.system_status">
            <td>5</td>
            <td><code>system_status</code></td>
            <td>
                <code><a class='link' href='#SystemStatus'>SystemStatus</a></code>
            </td>
            <td><p><code>EVENT_SYSTEM_STATUS_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.application_settings">
            <td>6</td>
            <td><code>application_settings</code></td>
            <td>
                <code><a class='link' href='#PlayerApplicationSettings'>PlayerApplicationSettings</a></code>
            </td>
            <td><p><code>EVENT_PLAYER_APPLICATION_SETTINGS_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.player_id">
            <td>7</td>
            <td><code>player_id</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p><code>EVENT_ADDRESSED_PLAYER_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.volume">
            <td>8</td>
            <td><code>volume</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p><code>EVENT_VOLUME_CHANGED</code> event data</p>

</td>
        </tr><tr id="Notification.device_connected">
            <td>9</td>
            <td><code>device_connected</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p><code>CONNECTION_CHANGE</code> event data</p>

</td>
        </tr></table>

### PlayStatus  {#PlayStatus data-text="PlayStatus"}


*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=288)*

<p>Status of currently playing media on the TG.
Defined by AVRCP 1.6.2 section 6.7.1, Table 6.29.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="PlayStatus.song_length">
            <td>1</td>
            <td><code>song_length</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The total length of the currently playing media, in milliseconds.
Optional, if the TG does not support song length.</p>

</td>
        </tr><tr id="PlayStatus.song_position">
            <td>2</td>
            <td><code>song_position</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The current position of the playing media, in milliseconds elapsed.
Optional, if the TG does not support song position.</p>

</td>
        </tr><tr id="PlayStatus.playback_status">
            <td>3</td>
            <td><code>playback_status</code></td>
            <td>
                <code><a class='link' href='#PlaybackStatus'>PlaybackStatus</a></code>
            </td>
            <td><p>The playback status of the currently playing media.
Mandatory, the TG must respond with a PlaybackStatus.</p>

</td>
        </tr></table>

### PlayerApplicationSettings  {#PlayerApplicationSettings data-text="PlayerApplicationSettings"}


*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=246)*

<p>Defined by AVRCP 1.6.2 Appendix F (player application settings).</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="PlayerApplicationSettings.equalizer">
            <td>1</td>
            <td><code>equalizer</code></td>
            <td>
                <code><a class='link' href='#Equalizer'>Equalizer</a></code>
            </td>
            <td><p>The equalizer status of the remote target.</p>

</td>
        </tr><tr id="PlayerApplicationSettings.repeat_status_mode">
            <td>2</td>
            <td><code>repeat_status_mode</code></td>
            <td>
                <code><a class='link' href='#RepeatStatusMode'>RepeatStatusMode</a></code>
            </td>
            <td><p>The repeat mode status of the remote target.</p>

</td>
        </tr><tr id="PlayerApplicationSettings.shuffle_mode">
            <td>3</td>
            <td><code>shuffle_mode</code></td>
            <td>
                <code><a class='link' href='#ShuffleMode'>ShuffleMode</a></code>
            </td>
            <td><p>The shuffle mode status of the remote target.</p>

</td>
        </tr><tr id="PlayerApplicationSettings.scan_mode">
            <td>4</td>
            <td><code>scan_mode</code></td>
            <td>
                <code><a class='link' href='#ScanMode'>ScanMode</a></code>
            </td>
            <td><p>The scan mode status of the remote target.</p>

</td>
        </tr><tr id="PlayerApplicationSettings.custom_settings">
            <td>5</td>
            <td><code>custom_settings</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CustomPlayerApplicationSetting'>CustomPlayerApplicationSetting</a>&gt;[127]</code>
            </td>
            <td><p>Custom settings that are specification allowed.</p>

</td>
        </tr></table>



## **UNIONS**

### Controller_GetMediaAttributes_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetMediaAttributes_Result data-text="Controller_GetMediaAttributes_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=91)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_GetMediaAttributes_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetMediaAttributes_Response'>Controller_GetMediaAttributes_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_GetMediaAttributes_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_GetPlayStatus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetPlayStatus_Result data-text="Controller_GetPlayStatus_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=96)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_GetPlayStatus_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetPlayStatus_Response'>Controller_GetPlayStatus_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_GetPlayStatus_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_GetPlayerApplicationSettings_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_GetPlayerApplicationSettings_Result data-text="Controller_GetPlayerApplicationSettings_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=72)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_GetPlayerApplicationSettings_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_GetPlayerApplicationSettings_Response'>Controller_GetPlayerApplicationSettings_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_GetPlayerApplicationSettings_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_InformBatteryStatus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_InformBatteryStatus_Result data-text="Controller_InformBatteryStatus_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=112)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_InformBatteryStatus_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_InformBatteryStatus_Response'>Controller_InformBatteryStatus_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_InformBatteryStatus_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_SendCommand_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_SendCommand_Result data-text="Controller_SendCommand_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=152)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_SendCommand_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SendCommand_Response'>Controller_SendCommand_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_SendCommand_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_SetAbsoluteVolume_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_SetAbsoluteVolume_Result data-text="Controller_SetAbsoluteVolume_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=105)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_SetAbsoluteVolume_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SetAbsoluteVolume_Response'>Controller_SetAbsoluteVolume_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_SetAbsoluteVolume_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_SetAddressedPlayer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_SetAddressedPlayer_Result data-text="Controller_SetAddressedPlayer_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=147)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_SetAddressedPlayer_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SetAddressedPlayer_Response'>Controller_SetAddressedPlayer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_SetAddressedPlayer_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Controller_SetPlayerApplicationSettings_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Controller_SetPlayerApplicationSettings_Result data-text="Controller_SetPlayerApplicationSettings_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=84)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Controller_SetPlayerApplicationSettings_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controller_SetPlayerApplicationSettings_Response'>Controller_SetPlayerApplicationSettings_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Controller_SetPlayerApplicationSettings_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ControllerError'>ControllerError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerManager_GetControllerForTarget_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerManager_GetControllerForTarget_Result data-text="PeerManager_GetControllerForTarget_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=16)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="PeerManager_GetControllerForTarget_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerManager_GetControllerForTarget_Response'>PeerManager_GetControllerForTarget_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerManager_GetControllerForTarget_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerManager_RegisterTargetHandler_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerManager_RegisterTargetHandler_Result data-text="PeerManager_RegisterTargetHandler_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=29)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="PeerManager_RegisterTargetHandler_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerManager_RegisterTargetHandler_Response'>PeerManager_RegisterTargetHandler_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerManager_RegisterTargetHandler_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### PeerManager_SetAbsoluteVolumeHandler_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PeerManager_SetAbsoluteVolumeHandler_Result data-text="PeerManager_SetAbsoluteVolumeHandler_Result"}
*Defined in [fuchsia.bluetooth.avrcp/controller.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/controller.fidl;l=23)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="PeerManager_SetAbsoluteVolumeHandler_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PeerManager_SetAbsoluteVolumeHandler_Response'>PeerManager_SetAbsoluteVolumeHandler_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="PeerManager_SetAbsoluteVolumeHandler_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_GetEventsSupported_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_GetEventsSupported_Result data-text="TargetHandler_GetEventsSupported_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=10)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_GetEventsSupported_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetEventsSupported_Response'>TargetHandler_GetEventsSupported_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_GetEventsSupported_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_GetMediaAttributes_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_GetMediaAttributes_Result data-text="TargetHandler_GetMediaAttributes_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=17)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_GetMediaAttributes_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetMediaAttributes_Response'>TargetHandler_GetMediaAttributes_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_GetMediaAttributes_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_GetMediaPlayerItems_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_GetMediaPlayerItems_Result data-text="TargetHandler_GetMediaPlayerItems_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=88)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_GetMediaPlayerItems_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetMediaPlayerItems_Response'>TargetHandler_GetMediaPlayerItems_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_GetMediaPlayerItems_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_GetNotification_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_GetNotification_Result data-text="TargetHandler_GetNotification_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=65)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_GetNotification_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetNotification_Response'>TargetHandler_GetNotification_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_GetNotification_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_GetPlayStatus_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_GetPlayStatus_Result data-text="TargetHandler_GetPlayStatus_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=22)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_GetPlayStatus_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetPlayStatus_Response'>TargetHandler_GetPlayStatus_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_GetPlayStatus_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_GetPlayerApplicationSettings_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_GetPlayerApplicationSettings_Result data-text="TargetHandler_GetPlayerApplicationSettings_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=45)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_GetPlayerApplicationSettings_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_GetPlayerApplicationSettings_Response'>TargetHandler_GetPlayerApplicationSettings_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_GetPlayerApplicationSettings_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_ListPlayerApplicationSettingAttributes_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_ListPlayerApplicationSettingAttributes_Result data-text="TargetHandler_ListPlayerApplicationSettingAttributes_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_ListPlayerApplicationSettingAttributes_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_ListPlayerApplicationSettingAttributes_Response'>TargetHandler_ListPlayerApplicationSettingAttributes_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_ListPlayerApplicationSettingAttributes_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_SendCommand_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_SendCommand_Result data-text="TargetHandler_SendCommand_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=32)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_SendCommand_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_SendCommand_Response'>TargetHandler_SendCommand_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_SendCommand_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetPassthroughError'>TargetPassthroughError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_SetAddressedPlayer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_SetAddressedPlayer_Result data-text="TargetHandler_SetAddressedPlayer_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=85)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_SetAddressedPlayer_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_SetAddressedPlayer_Response'>TargetHandler_SetAddressedPlayer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_SetAddressedPlayer_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_SetPlayerApplicationSettings_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_SetPlayerApplicationSettings_Result data-text="TargetHandler_SetPlayerApplicationSettings_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=58)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_SetPlayerApplicationSettings_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_SetPlayerApplicationSettings_Response'>TargetHandler_SetPlayerApplicationSettings_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_SetPlayerApplicationSettings_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### TargetHandler_WatchNotification_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TargetHandler_WatchNotification_Result data-text="TargetHandler_WatchNotification_Result"}
*Defined in [fuchsia.bluetooth.avrcp/target.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/target.fidl;l=78)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="TargetHandler_WatchNotification_Result.response">
            <td>1</td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TargetHandler_WatchNotification_Response'>TargetHandler_WatchNotification_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="TargetHandler_WatchNotification_Result.err">
            <td>2</td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#TargetAvcError'>TargetAvcError</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### MajorPlayerType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MajorPlayerType}
Type: <code>uint8</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=310)*

<p>The Major Player Type associated with a media player.
Defined by AVRCP 1.6.2 section 6.10.2.1.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MajorPlayerType.AUDIO">
            <td>AUDIO</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="MajorPlayerType.VIDEO">
            <td>VIDEO</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="MajorPlayerType.BROADCASTING_AUDIO">
            <td>BROADCASTING_AUDIO</td>
            <td>4</td>
            <td>
</td>
        </tr><tr id="MajorPlayerType.BROADCASTING_VIDEO">
            <td>BROADCASTING_VIDEO</td>
            <td>8</td>
            <td>
</td>
        </tr></table>

### Notifications [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Notifications}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=78)*

<p>Change notifications that a controller client can register.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Notifications.PLAYBACK_STATUS">
            <td>PLAYBACK_STATUS</td>
            <td>1</td>
            <td><p>AVRCP <code>EVENT_PLAYBACK_STATUS_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.TRACK">
            <td>TRACK</td>
            <td>2</td>
            <td><p>AVRCP <code>EVENT_TRACK_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.TRACK_POS">
            <td>TRACK_POS</td>
            <td>4</td>
            <td><p>AVRCP <code>EVENT_TRACK_POS_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.BATT_STATUS">
            <td>BATT_STATUS</td>
            <td>8</td>
            <td><p>AVRCP <code>EVENT_BATT_STATUS_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.SYSTEM_STATUS">
            <td>SYSTEM_STATUS</td>
            <td>16</td>
            <td><p>AVRCP <code>EVENT_SYSTEM_STATUS_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.PLAYER_APPLICATION_SETTINGS">
            <td>PLAYER_APPLICATION_SETTINGS</td>
            <td>32</td>
            <td><p>AVRCP <code>EVENT_PLAYER_APPLICATION_SETTINGS_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.ADDRESSED_PLAYER">
            <td>ADDRESSED_PLAYER</td>
            <td>64</td>
            <td><p>AVRCP <code>EVENT_ADDRESSED_PLAYER_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.VOLUME">
            <td>VOLUME</td>
            <td>128</td>
            <td><p>AVRCP <code>EVENT_VOLUME_CHANGED</code> Notification</p>

</td>
        </tr><tr id="Notifications.CONNECTION">
            <td>CONNECTION</td>
            <td>65536</td>
            <td><p>Internal connection change event.</p>

</td>
        </tr></table>

### PlayerSubType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PlayerSubType}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.avrcp/types.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=324)*

<p>The Player Sub Type associated with a media player.
Defined by AVRCP 1.6.2 section 6.10.2.1.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PlayerSubType.AUDIO_BOOK">
            <td>AUDIO_BOOK</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="PlayerSubType.PODCAST">
            <td>PODCAST</td>
            <td>2</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ATTRIBUTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=211">MAX_ATTRIBUTES</a></td>
            <td>
                    <code>131</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The total number of attributes that can be set. The custom attributes + the 4
defined attributes, <code>PlayerApplicationSettingAttributeId</code>. 4 + 127 = 131.</p>

</td>
        </tr>
    <tr id="MAX_ATTRIBUTE_VALUES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=207">MAX_ATTRIBUTE_VALUES</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of possible values an attribute can take on.
Defined by AVRCP 1.6.2 Sec 6.5.2</p>

</td>
        </tr>
    <tr id="MAX_ATTRIBUTE_VALUE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=265">MAX_ATTRIBUTE_VALUE_LENGTH</a></td>
            <td>
                    <code>65535</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum length of an attribute value in the media attributes.
Defined by AVRCP 1.6.2 Sec 6.6.1.</p>

</td>
        </tr>
    <tr id="MAX_CUSTOM_ATTRIBUTES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=203">MAX_CUSTOM_ATTRIBUTES</a></td>
            <td>
                    <code>127</code>
                </td>
                <td><code>uint64</code></td>
            <td><p>The maximum number of custom attributes that can be used.
Defined by AVRCP 1.6.2 Appendix F.</p>

</td>
        </tr>
    <tr id="MAX_MEDIA_PLAYER_ITEMS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=306">MAX_MEDIA_PLAYER_ITEMS</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum number of MediaPlayerItems that can be returned from a call to
GetMediaPlayerItems.
This value is arbitrary and is meant to limit the number of items that can be returned.
AVRCP 1.6.2, Section 6.10.4.2.2 defines the <code>Number of Items</code> parameter as a uint16.</p>

</td>
        </tr>
    <tr id="MAX_NOTIFICATIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.bluetooth.avrcp/types.fidl;l=57">MAX_NOTIFICATIONS</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td><p>The maximum number of Notification Event IDs that can be supported by the TG.
0x0E to 0xFF are reserved for future use.
Defined by AVRCP 1.6.2 Appendix H.</p>

</td>
        </tr>
    
</table>



