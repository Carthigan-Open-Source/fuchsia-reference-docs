[TOC]

# test.componentmanager.stresstests


## **PROTOCOLS**

## ChildRealm {#ChildRealm}
*Defined in [test.componentmanager.stresstests/stress.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/sys/component_manager/stress_tests/stress.test.fidl;l=9)*

<p>The way for parent to conrtol lifecycle of its child in a stress test.</p>

### CreateChildren {#test.componentmanager.stresstests/ChildRealm.CreateChildren}

<p>Create nested children in this realm.
<code>direct_children</code> - Num of direct children of this realm.
<code>tree_height</code> - Height of the realm tree to create.
Returns once all children are running.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnConnected {#test.componentmanager.stresstests/ChildRealm.OnConnected}

<p>Fired when the server is connected</p>



#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Stop {#test.componentmanager.stresstests/ChildRealm.Stop}

<p>Component will gracefully exit.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### StopChildren {#test.componentmanager.stresstests/ChildRealm.StopChildren}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













