[TOC]

# fuchsia.inspect.deprecated


## **PROTOCOLS**

## Inspect {#Inspect}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=44)*


### ListChildren {#fuchsia.inspect.deprecated/Inspect.ListChildren}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>children_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

### OpenChild {#fuchsia.inspect.deprecated/Inspect.OpenChild}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>child_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>child_channel</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Inspect'>Inspect</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReadData {#fuchsia.inspect.deprecated/Inspect.ReadData}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>object</code></td>
            <td>
                <code><a class='link' href='#Object'>Object</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Metric {#Metric}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=29)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Metric.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Metric.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#MetricValue'>MetricValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Object {#Object}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Object.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Object.properties">
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Property'>Property</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Object.metrics">
            <td><code>metrics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Metric'>Metric</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Property {#Property}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Property.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Property.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#PropertyValue'>PropertyValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### MetricValue {#MetricValue}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MetricValue.int_value">
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr id="MetricValue.uint_value">
            <td><code>uint_value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
        </tr><tr id="MetricValue.double_value">
            <td><code>double_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr></table>

### PropertyValue {#PropertyValue}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=10)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PropertyValue.str">
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr><tr id="PropertyValue.bytes">
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
        </tr></table>







