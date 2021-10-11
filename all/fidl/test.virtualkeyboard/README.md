<link rel="stylesheet" href="../style.css" />

[TOC]

# test.virtualkeyboard



## **PROTOCOLS**

## InputPositionListener {#InputPositionListener}
*Defined in [test.virtualkeyboard/input_position_listener.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/virtual-keyboard/input_position_listener.test.fidl;l=17)*

<p>A test-specific scheme to gather signal from the client-under-test.</p>


### Notify {#InputPositionListener.Notify}

<p>Notify the test that client-under-test has computed the position of the input box.</p>


#### Request {#InputPositionListener.Notify_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bounding_box</code></td>
            <td>
                <code><a class='link' href='#BoundingBox'>BoundingBox</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### BoundingBox  {#BoundingBox data-text="BoundingBox"}
*Defined in [test.virtualkeyboard/input_position_listener.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/virtual-keyboard/input_position_listener.test.fidl;l=8)*

<p>The bounding box for a widget, in the client's coordinate system.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BoundingBox.x0">
            <td><code>x0</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BoundingBox.y0">
            <td><code>y0</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BoundingBox.x1">
            <td><code>x1</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BoundingBox.y1">
            <td><code>y1</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













