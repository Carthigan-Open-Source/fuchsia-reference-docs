<link rel="stylesheet" href="../style.css" />

[TOC]

# banjo.examples.interface



## **PROTOCOLS**

## Baker {#Baker}
*Defined in [banjo.examples.interface/interface.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/interface.test.fidl;l=50)*

<p>Protocol for a baker who outsources all of it's baking duties to others.</p>


### DeRegister {#Baker.DeRegister}

<p>De-registers a cookie maker device when it's no longer available.</p>


#### Request {#Baker.DeRegister_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Baker.DeRegister_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Register {#Baker.Register}

<p>Registers a cookie maker device which the baker can use.</p>


#### Request {#Baker.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>intf</code></td>
            <td>
                <code><a class='link' href='#CookieMaker'>CookieMaker</a></code>
            </td>
        </tr></table>


#### Response {#Baker.Register_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## CookieMaker {#CookieMaker}
*Defined in [banjo.examples.interface/interface.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/interface.test.fidl;l=21)*

<p>An interface for a device that's able to create and deliver cookies!</p>


### Bake {#CookieMaker.Bake}

<p>Asynchonously bakes a cookie.
Must only be called after preping finishes.</p>


#### Request {#CookieMaker.Bake_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
        </tr></table>


#### Response {#CookieMaker.Bake_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Deliver {#CookieMaker.Deliver}

<p>Synchronously deliver a cookie.
Must be called only after Bake finishes.</p>


#### Request {#CookieMaker.Deliver_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#CookieMaker.Deliver_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Prep {#CookieMaker.Prep}

<p>Asynchonously preps a cookie.</p>


#### Request {#CookieMaker.Prep_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>cookie</code></td>
            <td>
                <code><a class='link' href='#CookieKind'>CookieKind</a></code>
            </td>
        </tr></table>


#### Response {#CookieMaker.Prep_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### CookieKind [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CookieKind}
Type: <code>uint32</code>

*Defined in [banjo.examples.interface/interface.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/devices/tools/fidlgen_banjo/tests/fidl/interface.test.fidl;l=9)*

<p>Types of cookies CookieMaker can prep.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CookieKind.Chocolate">
            <td><code>Chocolate</code></td>
            <td><code>0</code></td>
            <td><p>Universal favorite.</p>

</td>
        </tr><tr id="CookieKind.Gingerbread">
            <td><code>Gingerbread</code></td>
            <td><code>1</code></td>
            <td><p>Holiday favorite.</p>

</td>
        </tr><tr id="CookieKind.Snickerdoodle">
            <td><code>Snickerdoodle</code></td>
            <td><code>2</code></td>
            <td><p>Test-writer's favorite.</p>

</td>
        </tr></table>











