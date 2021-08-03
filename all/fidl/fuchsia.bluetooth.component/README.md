<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.bluetooth.component



## **PROTOCOLS**

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.bluetooth.component/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/component.fidl;l=15)*

<p>Protocol for querying the lifecycle of a component beyond that which
is provided by zircon primitives.</p>


### GetState {#Lifecycle.GetState}

<p>Hanging Get method for querying the <code>LifecycleState</code> of a component</p>


#### Request {#Lifecycle.GetState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Lifecycle.GetState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#LifecycleState'>LifecycleState</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### LifecycleState [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LifecycleState}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.component/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/connectivity/bluetooth/fidl/component.fidl;l=7)*

<p>States that a component can be in.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LifecycleState.INITIALIZING">
            <td><code>INITIALIZING</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="LifecycleState.READY">
            <td><code>READY</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>











