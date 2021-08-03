<link rel="stylesheet" href="../style.css" />

[TOC]

# test.thermal



## **PROTOCOLS**

## Control {#Control}
*Defined in [test.thermal/thermal_test_control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/power/fidl/testing/thermal_test_control.fidl;l=29)*

<p>test.thermal.Control</p>
<p>This protocol enables tests to manipulate thermal states via a test service.
A service would implement both this protocol and fuchsia::thermal::Controller.
It would be injected into the environment of the component under test. Once
thermal actors have subscribed, a test suite would retrieve the number of
subscribed thermal actors and their supported thermal states, and would
directly trigger state-change commands sent to subscribed actors.</p>


### GetSubscriberInfo {#Control.GetSubscriberInfo}

<p>Retrieve the subscriber type and the number of thermal states supported by
each subscriber, sorted by time of subscription (from earliest to latest).</p>


#### Request {#Control.GetSubscriberInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Control.GetSubscriberInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>subscribers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#SubscriberInfo'>SubscriberInfo</a>&gt;[256]</code>
            </td>
        </tr></table>

### SetThermalState {#Control.SetThermalState}

<p>Send a thermal state change to the specified subscriber.
This method's completion occurs only after its internal
fuchsia.thermal.Agent.SetThermalState call has completed.</p>


#### Request {#Control.SetThermalState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>subscriber</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>state</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Control.SetThermalState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### SubscriberInfo  {#SubscriberInfo data-text="SubscriberInfo"}
*Defined in [test.thermal/thermal_test_control.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/power/fidl/testing/thermal_test_control.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SubscriberInfo.actor_type">
            <td><code>actor_type</code></td>
            <td>
                <code><a class='link' href='../fuchsia.thermal/'>fuchsia.thermal</a>/<a class='link' href='../fuchsia.thermal/#ActorType'>ActorType</a></code>
            </td>
            <td><p>A value to indicate which type of subsystem an Actor connection represents.</p>

</td>
            <td>No default</td>
        </tr><tr id="SubscriberInfo.num_thermal_states">
            <td><code>num_thermal_states</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of states (including 0) supported by this subscriber.</p>

</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_SUBSCRIBER_COUNT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/power/fidl/testing/thermal_test_control.fidl;l=18">MAX_SUBSCRIBER_COUNT</a></td>
            <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>This arbitrarily-chosen value is the maximum number of entries in the vector
<code>thermal_states_for_subscribers</code> returned by <code>GetSupportedThermalStates</code>.</p>

</td>
        </tr>
    
</table>



