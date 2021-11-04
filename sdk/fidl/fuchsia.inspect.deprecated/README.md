<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.inspect.deprecated



## **PROTOCOLS**

## Inspect {#Inspect}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=43)*



### ListChildren {#Inspect.ListChildren}



#### Request {#Inspect.ListChildren_Request}
&lt;EMPTY&gt;


#### Response {#Inspect.ListChildren_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>children_names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

### OpenChild {#Inspect.OpenChild}



#### Request {#Inspect.OpenChild_Request}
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


#### Response {#Inspect.OpenChild_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>success</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReadData {#Inspect.ReadData}



#### Request {#Inspect.ReadData_Request}
&lt;EMPTY&gt;


#### Response {#Inspect.ReadData_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>object</code></td>
            <td>
                <code><a class='link' href='#Object'>Object</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Metric  {#Metric data-text="Metric"}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=28)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Metric.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Metric.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#MetricValue'>MetricValue</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Object  {#Object data-text="Object"}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=34)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Object.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Object.properties">
            <td><code>properties</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Property'>Property</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Object.metrics">
            <td><code>metrics</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Metric'>Metric</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Property  {#Property data-text="Property"}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=15)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Property.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Property.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#PropertyValue'>PropertyValue</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### MetricValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MetricValue data-text="MetricValue"}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=21)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MetricValue.int_value">
            <td>1</td>
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="MetricValue.uint_value">
            <td>2</td>
            <td><code>uint_value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="MetricValue.double_value">
            <td>3</td>
            <td><code>double_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr></table>

### PropertyValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#PropertyValue data-text="PropertyValue"}
*Defined in [fuchsia.inspect.deprecated/inspect.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.inspect.deprecated/inspect.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="PropertyValue.str">
            <td>1</td>
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="PropertyValue.bytes">
            <td>2</td>
            <td><code>bytes</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr></table>







