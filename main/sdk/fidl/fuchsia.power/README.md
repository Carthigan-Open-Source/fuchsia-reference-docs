<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.power

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


## **PROTOCOLS**

## CollaborativeRebootInitiator {#CollaborativeRebootInitiator}
*Defined in [fuchsia.power/collaborative_reboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/collaborative_reboot.fidl;l=27)*
<p>An initiator of collaborative device reboots.</p>
<p>Collaborative reboot is a mechanism that allows multiple actors to work
together to schedule a device reboot at a time that avoids user disruption.
Actors fulfill one of two roles: Scheduler or Initiator. The scheduler
registers the desire to reboot the device at a later point in time, while
the initiator identifies appropriate times to perform a reboot and actuates
any scheduled requests. This protocol fulfills the initiator role.</p>
<p>Collaborative reboot can be used when the platform is configured to let the
product drive reboot scheduling.</p>
<p>As a concrete example, this mechanism can be used to drive software updates.
When the platform identifies that there is an outstanding software update to
apply, it can download the update, and schedule a collaborative reboot.
Later, when the product identifies that it is an appropriate time for the
device to reboot (say, after it's observed a sufficient period of user
inactivity), it can initate the collaborative reboot.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


### PerformPendingReboot {#CollaborativeRebootInitiator.PerformPendingReboot}

<p>Initiates a collaborative reboot.</p>
<p>Initiates a device reboot if there is one or more pending reboot
requests from a collaborative reboot scheduler.</p>
<p>Response:</p>
<ul>
<li>rebooting: True if there was a pending reboot request and the device
will immediately reboot. False if there were no pending
reboot requests and the device will not reboot.</li>
</ul>



#### Request {#CollaborativeRebootInitiator.PerformPendingReboot_Request}

&lt;EMPTY&gt;


#### Response {#CollaborativeRebootInitiator.PerformPendingReboot_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#CollaborativeRebootInitiatorPerformPendingRebootResponse'>CollaborativeRebootInitiatorPerformPendingRebootResponse</a></code>
            </td>
        </tr>
</table>




## **TABLES**

### CollaborativeRebootInitiatorPerformPendingRebootResponse  {#CollaborativeRebootInitiatorPerformPendingRebootResponse data-text="CollaborativeRebootInitiatorPerformPendingRebootResponse"}


*Defined in [fuchsia.power/collaborative_reboot.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/collaborative_reboot.fidl;l=37)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="CollaborativeRebootInitiatorPerformPendingRebootResponse.rebooting">
<td><h3 id="CollaborativeRebootInitiatorPerformPendingRebootResponse.rebooting" class="add-link hide-from-toc">1</h3></td>
            <td><code>rebooting</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
</table>




