<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.callback



## **PROTOCOLS**

## Draw {#Draw}
*Defined in [banjo.examples.callback/callback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/callback.test.fidl;l=23)*



### Callback {#Draw.Callback}



#### Request {#Draw.Callback_Request}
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


#### Response {#Draw.Callback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Drawing {#Drawing}
*Defined in [banjo.examples.callback/callback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/callback.test.fidl;l=32)*



### DeregisterCallback {#Drawing.DeregisterCallback}



#### Request {#Drawing.DeregisterCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Drawing.DeregisterCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Describe {#Drawing.Describe}



#### Request {#Drawing.Describe_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>one</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Drawing.Describe_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>two</code></td>
            <td>
                <code>string[128]</code>
            </td>
        </tr></table>

### DrawArray {#Drawing.DrawArray}



#### Request {#Drawing.DrawArray_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>points</code></td>
            <td>
                <code>[4]</code>
            </td>
        </tr></table>


#### Response {#Drawing.DrawArray_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rv</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### DrawLots {#Drawing.DrawLots}



#### Request {#Drawing.DrawLots_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>commands</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#Drawing.DrawLots_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>p</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
        </tr></table>

### RegisterCallback {#Drawing.RegisterCallback}



#### Request {#Drawing.RegisterCallback_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='#Draw'>Draw</a></code>
            </td>
        </tr></table>


#### Response {#Drawing.RegisterCallback_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### RegisterCallback2 {#Drawing.RegisterCallback2}



#### Request {#Drawing.RegisterCallback2_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cb</code></td>
            <td>
                <code><a class='link' href='../banjo.examples.callback2/'>banjo.examples.callback2</a>/<a class='link' href='../banjo.examples.callback2/#DrawCallback'>DrawCallback</a></code>
            </td>
        </tr></table>


#### Response {#Drawing.RegisterCallback2_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Point  {#Point data-text="Point"}
*Defined in [banjo.examples.callback/callback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/callback.test.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Point.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Point.y">
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Direction [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Direction}
Type: <code>uint32</code>

*Defined in [banjo.examples.callback/callback.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/callback.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Direction.Up">
            <td><code>Up</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Direction.Down">
            <td><code>Down</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Direction.Left">
            <td><code>Left</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Direction.Right">
            <td><code>Right</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>











