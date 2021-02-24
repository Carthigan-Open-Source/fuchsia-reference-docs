[TOC]

# fuchsia.bluetooth.component


## **PROTOCOLS**

## Lifecycle {#Lifecycle}
*Defined in [fuchsia.bluetooth.component/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/connectivity/bluetooth/fidl/component.fidl;l=16)*

<p>Protocol for querying the lifecycle of a component beyond that which
is provided by zircon primitives.</p>

### GetState {#fuchsia.bluetooth.component/Lifecycle.GetState}

<p>Hanging Get method for querying the <code>LifecycleState</code> of a component</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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

### LifecycleState {#LifecycleState}
Type: <code>uint32</code>

*Defined in [fuchsia.bluetooth.component/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/connectivity/bluetooth/fidl/component.fidl;l=8)*

<p>States that a component can be in.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LifecycleState.INITIALIZING">
            <td><code>INITIALIZING</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="LifecycleState.READY">
            <td><code>READY</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>











