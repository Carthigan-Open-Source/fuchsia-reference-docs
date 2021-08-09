<link rel="stylesheet" href="../style.css" />

[TOC]

# test.touch



## **PROTOCOLS**

## ResponseListener {#ResponseListener}
*Defined in [test.touch/response_listener.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/touch/response_listener.test.fidl;l=28)*

<p>A test-specific scheme to gather signal from the client-under-test.</p>


### Respond {#ResponseListener.Respond}

<p>Notify the test that client-under-test has received expected input.</p>


#### Request {#ResponseListener.Respond_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>pointer_data</code></td>
            <td>
                <code><a class='link' href='#PointerData'>PointerData</a></code>
            </td>
        </tr></table>



## TestAppLauncher {#TestAppLauncher}
*Defined in [test.touch/test_app_launcher.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/touch/test_app_launcher.test.fidl;l=10)*

<p>A test-specific protocol to launch a child test app under a test app.</p>


### Launch {#TestAppLauncher.Launch}



#### Request {#TestAppLauncher.Launch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#component_url'>component_url</a></code>
            </td>
        </tr></table>


#### Response {#TestAppLauncher.Launch_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**





## **TABLES**

### PointerData  {#PointerData data-text="PointerData"}


*Defined in [test.touch/response_listener.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/touch/response_listener.test.fidl;l=9)*

<p>A set of pointer event-related data that is returned to the test for verification.</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PointerData.local_x">
            <td>1</td>
            <td><code>local_x</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>The horizontal coordinate reported in the client's coordinate system.</p>

</td>
        </tr><tr id="PointerData.local_y">
            <td>2</td>
            <td><code>local_y</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>The vertical coordinate reported in the client's coordinate system.</p>

</td>
        </tr><tr id="PointerData.time_received">
            <td>3</td>
            <td><code>time_received</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The monotonic time (ns) the pointer data was received by the client.</p>

</td>
        </tr><tr id="PointerData.device_pixel_ratio">
            <td>4</td>
            <td><code>device_pixel_ratio</code></td>
            <td>
                <code>float64</code>
            </td>
            <td><p>The number of physical pixels, per logical pixel, as reported by the client.</p>

</td>
        </tr><tr id="PointerData.component_name">
            <td>5</td>
            <td><code>component_name</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
        </tr></table>









