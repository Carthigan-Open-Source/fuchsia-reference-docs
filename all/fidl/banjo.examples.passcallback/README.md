<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.passcallback



## **PROTOCOLS**

## ActionNotify {#ActionNotify}
*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=27)*



### Callback {#ActionNotify.Callback}



#### Request {#ActionNotify.Callback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>p</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code><a class='link' href='#Direction'>Direction</a></code>
            </td>
        </tr></table>


#### Response {#ActionNotify.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## ActionProtocol {#ActionProtocol}
*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=36)*



### GetCallback {#ActionProtocol.GetCallback}



#### Request {#ActionProtocol.GetCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#ActionProtocol.GetCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#ActionNotify'>ActionNotify</a></code>
            </td>
        </tr></table>

### RegisterCallback {#ActionProtocol.RegisterCallback}



#### Request {#ActionProtocol.RegisterCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#ActionNotify'>ActionNotify</a></code>
            </td>
        </tr></table>


#### Response {#ActionProtocol.RegisterCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Point  {#Point data-text="Point"}
*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Point.x">
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Point.y">
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Action [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Action}
Type: <code>uint32</code>

*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=20)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Action.START">
            <td><code>START</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Action.STOP">
            <td><code>STOP</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### Direction [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Direction}
Type: <code>uint8</code>

*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=13)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Direction.UP">
            <td><code>UP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Direction.DOWN">
            <td><code>DOWN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Direction.LEFT">
            <td><code>LEFT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="Direction.RIGHT">
            <td><code>RIGHT</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>











