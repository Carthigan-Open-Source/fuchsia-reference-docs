<link rel="stylesheet" href="../style.css" />

[TOC]

# test.componentmanager.stresstests



## **PROTOCOLS**

## ChildRealm {#ChildRealm}
*Defined in [test.componentmanager.stresstests/stress.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/component_manager/stress_tests/stress.test.fidl;l=8)*

<p>The way for parent to conrtol lifecycle of its child in a stress test.</p>


### CreateChildren {#ChildRealm.CreateChildren}

<p>Create nested children in this realm.
<code>direct_children</code> - Num of direct children of this realm.
<code>tree_height</code> - Height of the realm tree to create.
Returns once all children are running.</p>


#### Request {#ChildRealm.CreateChildren_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>direct_children</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>tree_height</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>


#### Response {#ChildRealm.CreateChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnConnected {#ChildRealm.OnConnected}

<p>Fired when the server is connected</p>




#### Response {#ChildRealm.OnConnected_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Stop {#ChildRealm.Stop}

<p>Component will gracefully exit.</p>


#### Request {#ChildRealm.Stop_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StopChildren {#ChildRealm.StopChildren}



#### Request {#ChildRealm.StopChildren_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ChildRealm.StopChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













