<link rel="stylesheet" href="../style.css" />

[TOC]

# test.focus



## **PROTOCOLS**

## ResponseListener {#ResponseListener}
*Defined in [test.focus/response_listener.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/focus/response_listener.test.fidl;l=19)*

<p>A test-specific scheme to gather signal from  the client-under-test.</p>


### Respond {#ResponseListener.Respond}

<p>Notify the test that client-under-test has received expected input.</p>


#### Request {#ResponseListener.Respond_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>focus_data</code></td>
            <td>
                <code><a class='link' href='#Data'>Data</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### Data  {#Data data-text="Data"}


*Defined in [test.focus/response_listener.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/ui/tests/integration_input_tests/focus/response_listener.test.fidl;l=9)*

<p>A set of focus-related data that is returned to the test for verification.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Data.time_received">
            <td>1</td>
            <td><code>time_received</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>The monotonic time (ns) the focus data was received by the client.</p>

</td>
        </tr><tr id="Data.focus_status">
            <td>2</td>
            <td><code>focus_status</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The current state of focus for the client.</p>

</td>
        </tr></table>









