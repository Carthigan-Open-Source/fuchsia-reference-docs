[TOC]

# banjo.examples.passcallback


## **PROTOCOLS**

## ActionNotify {#ActionNotify}
*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=27)*


### Callback {#banjo.examples.passcallback/ActionNotify.Callback}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## ActionProtocol {#ActionProtocol}
*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=32)*


### GetCallback {#banjo.examples.passcallback/ActionProtocol.GetCallback}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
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

### RegisterCallback {#banjo.examples.passcallback/ActionProtocol.RegisterCallback}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Point {#Point}
*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Point.x">
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Point.y">
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Action {#Action}
Type: <code>uint32</code>

*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=21)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Action.START">
            <td><code>START</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Action.STOP">
            <td><code>STOP</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### Direction {#Direction}
Type: <code>uint8</code>

*Defined in [banjo.examples.passcallback/passcallback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/devices/tools/fidlgen_banjo/tests/fidl/passcallback.test.fidl;l=14)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Direction.UP">
            <td><code>UP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Direction.DOWN">
            <td><code>DOWN</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Direction.LEFT">
            <td><code>LEFT</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="Direction.RIGHT">
            <td><code>RIGHT</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr></table>











