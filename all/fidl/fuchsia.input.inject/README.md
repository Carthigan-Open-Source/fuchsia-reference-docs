[TOC]

# fuchsia.input.inject


## **PROTOCOLS**

## FakeInputReportDevice {#FakeInputReportDevice}
*Defined in [fuchsia.input.inject/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.input.inject/device.fidl#10)*


### MakeDevice {#MakeDevice}

<p>Create a device with the given device descriptor.
Must be called before calling <code>SendInputReports</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>descriptor</code></td>
            <td>
                <code><a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#DeviceDescriptor'>DeviceDescriptor</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeInputReportDevice_MakeDevice_Result'>FakeInputReportDevice_MakeDevice_Result</a></code>
            </td>
        </tr></table>

### SendInputReports {#SendInputReports}

<p>Sends input-reports to the device.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reports</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input.report/'>fuchsia.input.report</a>/<a class='link' href='../fuchsia.input.report/#InputReport'>InputReport</a>&gt;[50]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FakeInputReportDevice_SendInputReports_Result'>FakeInputReportDevice_SendInputReports_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### FakeInputReportDevice_MakeDevice_Response {#FakeInputReportDevice_MakeDevice_Response}
*Defined in [fuchsia.input.inject/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.input.inject/device.fidl#13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### FakeInputReportDevice_SendInputReports_Response {#FakeInputReportDevice_SendInputReports_Response}
*Defined in [fuchsia.input.inject/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.input.inject/device.fidl#16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### FakeInputReportDevice_MakeDevice_Result {#FakeInputReportDevice_MakeDevice_Result}
*Defined in [fuchsia.input.inject/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.input.inject/device.fidl#13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeInputReportDevice_MakeDevice_Response'>FakeInputReportDevice_MakeDevice_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### FakeInputReportDevice_SendInputReports_Result {#FakeInputReportDevice_SendInputReports_Result}
*Defined in [fuchsia.input.inject/device.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.input.inject/device.fidl#16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FakeInputReportDevice_SendInputReports_Response'>FakeInputReportDevice_SendInputReports_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>









