<link rel="stylesheet" href="../style.css" />

[TOC]

# test.inspect.validate

<p>The Inspect VMO Validator program starts and controls a &quot;puppet&quot; program to
exercise each Inspect library. This file defines the protocol to exercise
the library (and report the result of commands). (After executing some
commands, the Validator program will analyze the VMO contents for
correctness and memory-packing efficiency.)</p>


## **PROTOCOLS**

## Validate {#Validate}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=247)*



### Act {#Validate.Act}

<p>Modifies the contents of the VMO.</p>


#### Request {#Validate.Act_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action</code></td>
            <td>
                <code><a class='link' href='#Action'>Action</a></code>
            </td>
        </tr></table>


#### Response {#Validate.Act_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResult'>TestResult</a></code>
            </td>
        </tr></table>

### ActLazy {#Validate.ActLazy}

<p>Modifies the contents of a lazy node.</p>


#### Request {#Validate.ActLazy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>lazy_action</code></td>
            <td>
                <code><a class='link' href='#LazyAction'>LazyAction</a></code>
            </td>
        </tr></table>


#### Response {#Validate.ActLazy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResult'>TestResult</a></code>
            </td>
        </tr></table>

### Initialize {#Validate.Initialize}

<p>Initializes the Inspect library being tested by the puppet.</p>


#### Request {#Validate.Initialize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#InitializationParams'>InitializationParams</a></code>
            </td>
        </tr></table>


#### Response {#Validate.Initialize_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
        </tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResult'>TestResult</a></code>
            </td>
        </tr></table>

### InitializeTree {#Validate.InitializeTree}

<p>Use instead of <code>Initialize</code> on puppets which support the Tree / Lazy method of getting VMOs.
The root VMO can be obtained via the returned Tree protocol.</p>


#### Request {#Validate.InitializeTree_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#InitializationParams'>InitializationParams</a></code>
            </td>
        </tr></table>


#### Response {#Validate.InitializeTree_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tree</code></td>
            <td>
                <code><a class='link' href='../fuchsia.inspect/'>fuchsia.inspect</a>/<a class='link' href='../fuchsia.inspect/#Tree'>Tree</a>?</code>
            </td>
        </tr><tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResult'>TestResult</a></code>
            </td>
        </tr></table>

### Publish {#Validate.Publish}

<p>Instruct the puppet to expose its current data in its out/diagnostics directory.</p>
<p>Note: It is an error for more than one Validate connection to
Publish at once. Unpublish must be called to cleanup.</p>


#### Request {#Validate.Publish_Request}
&lt;EMPTY&gt;


#### Response {#Validate.Publish_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResult'>TestResult</a></code>
            </td>
        </tr></table>

### Unpublish {#Validate.Unpublish}

<p>Instruct the puppet to unpublish any data it currently has present in out/diagnostics.</p>


#### Request {#Validate.Unpublish_Request}
&lt;EMPTY&gt;


#### Response {#Validate.Unpublish_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TestResult'>TestResult</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### AddNumber  {#AddNumber data-text="AddNumber"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=103)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="AddNumber.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="AddNumber.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ArrayAdd  {#ArrayAdd data-text="ArrayAdd"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=147)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArrayAdd.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ArrayAdd.index">
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ArrayAdd.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ArraySet  {#ArraySet data-text="ArraySet"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=141)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArraySet.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ArraySet.index">
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ArraySet.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ArraySubtract  {#ArraySubtract data-text="ArraySubtract"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=153)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ArraySubtract.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ArraySubtract.index">
            <td><code>index</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ArraySubtract.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateArrayProperty  {#CreateArrayProperty data-text="CreateArrayProperty"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=133)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateArrayProperty.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateArrayProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateArrayProperty.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateArrayProperty.slots">
            <td><code>slots</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateArrayProperty.number_type">
            <td><code>number_type</code></td>
            <td>
                <code><a class='link' href='#NumberType'>NumberType</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateBoolProperty  {#CreateBoolProperty data-text="CreateBoolProperty"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=91)*

<p>Tells the puppet to create a property with the given bool value.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateBoolProperty.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateBoolProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateBoolProperty.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateBoolProperty.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateBytesProperty  {#CreateBytesProperty data-text="CreateBytesProperty"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=75)*

<p>Tells the puppet to create a property with the given byte array value.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateBytesProperty.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateBytesProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateBytesProperty.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateBytesProperty.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateExponentialHistogram  {#CreateExponentialHistogram data-text="CreateExponentialHistogram"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=168)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateExponentialHistogram.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateExponentialHistogram.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateExponentialHistogram.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateExponentialHistogram.floor">
            <td><code>floor</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateExponentialHistogram.initial_step">
            <td><code>initial_step</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateExponentialHistogram.step_multiplier">
            <td><code>step_multiplier</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateExponentialHistogram.buckets">
            <td><code>buckets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateLazyNode  {#CreateLazyNode data-text="CreateLazyNode"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=191)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateLazyNode.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLazyNode.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLazyNode.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLazyNode.disposition">
            <td><code>disposition</code></td>
            <td>
                <code><a class='link' href='#LinkDisposition'>LinkDisposition</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLazyNode.actions">
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateLinearHistogram  {#CreateLinearHistogram data-text="CreateLinearHistogram"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=159)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateLinearHistogram.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLinearHistogram.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLinearHistogram.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLinearHistogram.floor">
            <td><code>floor</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLinearHistogram.step_size">
            <td><code>step_size</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateLinearHistogram.buckets">
            <td><code>buckets</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateNode  {#CreateNode data-text="CreateNode"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=43)*

<p>Tells the puppet to create a Node with the given name, parentage, and ID
(the id is specified so other nodes can later be created under it).</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateNode.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateNode.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateNode.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateNumericProperty  {#CreateNumericProperty data-text="CreateNumericProperty"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=67)*

<p>Tells the puppet to create a property with the given numeric value.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateNumericProperty.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateNumericProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateNumericProperty.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateNumericProperty.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CreateStringProperty  {#CreateStringProperty data-text="CreateStringProperty"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=83)*

<p>Tells the puppet to create a property with the given string value.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CreateStringProperty.parent">
            <td><code>parent</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateStringProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateStringProperty.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CreateStringProperty.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeleteLazyNode  {#DeleteLazyNode data-text="DeleteLazyNode"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=210)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteLazyNode.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeleteNode  {#DeleteNode data-text="DeleteNode"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=50)*

<p>Tells the puppet to delete the given node.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteNode.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### DeleteProperty  {#DeleteProperty data-text="DeleteProperty"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=99)*

<p>Tells the puppet to delete an existing property.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DeleteProperty.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Insert  {#Insert data-text="Insert"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=178)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Insert.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Insert.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### InsertMultiple  {#InsertMultiple data-text="InsertMultiple"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=183)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InsertMultiple.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InsertMultiple.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InsertMultiple.count">
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetBool  {#SetBool data-text="SetBool"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=128)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetBool.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetBool.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetBytes  {#SetBytes data-text="SetBytes"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=118)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetBytes.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetBytes.value">
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetNumber  {#SetNumber data-text="SetNumber"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=113)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetNumber.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetNumber.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SetString  {#SetString data-text="SetString"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=123)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SetString.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SetString.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SubtractNumber  {#SubtractNumber data-text="SubtractNumber"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=108)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="SubtractNumber.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="SubtractNumber.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### LinkDisposition [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LinkDisposition}
Type: <code>uint32</code>

*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=32)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LinkDisposition.CHILD">
            <td><code>CHILD</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="LinkDisposition.INLINE">
            <td><code>INLINE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### NumberType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NumberType}
Type: <code>uint8</code>

*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=54)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NumberType.INT">
            <td><code>INT</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="NumberType.UINT">
            <td><code>UINT</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="NumberType.DOUBLE">
            <td><code>DOUBLE</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### TestResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TestResult}
Type: <code>uint32</code>

*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=20)*

<p>TestResult tells the result of executing an Initialize or Act command.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TestResult.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td><p>The function call completed without error.</p>

</td>
        </tr><tr id="TestResult.UNIMPLEMENTED">
            <td><code>UNIMPLEMENTED</code></td>
            <td><code>1</code></td>
            <td><p>The Inspect library doesn't implement a requested feature.</p>

</td>
        </tr><tr id="TestResult.FAILED">
            <td><code>FAILED</code></td>
            <td><code>2</code></td>
            <td><p>The Inspect library reported a failure executing the function.</p>

</td>
        </tr><tr id="TestResult.ILLEGAL">
            <td><code>ILLEGAL</code></td>
            <td><code>3</code></td>
            <td><p>The driver and/or puppet-wrapper was in an illegal state.</p>

</td>
        </tr></table>



## **TABLES**

### InitializationParams  {#InitializationParams data-text="InitializationParams"}


*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=15)*

<p>InitializationParams tells how to initialize the Inspect library.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="InitializationParams.vmoSize">
            <td>1</td>
            <td><code>vmoSize</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Action [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Action data-text="Action"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=216)*

<p>Tells the puppet to do something to modify the VMO.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Action.create_node">
            <td>1</td>
            <td><code>create_node</code></td>
            <td>
                <code><a class='link' href='#CreateNode'>CreateNode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.delete_node">
            <td>2</td>
            <td><code>delete_node</code></td>
            <td>
                <code><a class='link' href='#DeleteNode'>DeleteNode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_numeric_property">
            <td>3</td>
            <td><code>create_numeric_property</code></td>
            <td>
                <code><a class='link' href='#CreateNumericProperty'>CreateNumericProperty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_bytes_property">
            <td>4</td>
            <td><code>create_bytes_property</code></td>
            <td>
                <code><a class='link' href='#CreateBytesProperty'>CreateBytesProperty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_string_property">
            <td>5</td>
            <td><code>create_string_property</code></td>
            <td>
                <code><a class='link' href='#CreateStringProperty'>CreateStringProperty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.delete_property">
            <td>6</td>
            <td><code>delete_property</code></td>
            <td>
                <code><a class='link' href='#DeleteProperty'>DeleteProperty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.set_number">
            <td>7</td>
            <td><code>set_number</code></td>
            <td>
                <code><a class='link' href='#SetNumber'>SetNumber</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.set_string">
            <td>8</td>
            <td><code>set_string</code></td>
            <td>
                <code><a class='link' href='#SetString'>SetString</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.set_bytes">
            <td>9</td>
            <td><code>set_bytes</code></td>
            <td>
                <code><a class='link' href='#SetBytes'>SetBytes</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.add_number">
            <td>10</td>
            <td><code>add_number</code></td>
            <td>
                <code><a class='link' href='#AddNumber'>AddNumber</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.subtract_number">
            <td>11</td>
            <td><code>subtract_number</code></td>
            <td>
                <code><a class='link' href='#SubtractNumber'>SubtractNumber</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_array_property">
            <td>12</td>
            <td><code>create_array_property</code></td>
            <td>
                <code><a class='link' href='#CreateArrayProperty'>CreateArrayProperty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.array_set">
            <td>13</td>
            <td><code>array_set</code></td>
            <td>
                <code><a class='link' href='#ArraySet'>ArraySet</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.array_add">
            <td>14</td>
            <td><code>array_add</code></td>
            <td>
                <code><a class='link' href='#ArrayAdd'>ArrayAdd</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.array_subtract">
            <td>15</td>
            <td><code>array_subtract</code></td>
            <td>
                <code><a class='link' href='#ArraySubtract'>ArraySubtract</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_linear_histogram">
            <td>16</td>
            <td><code>create_linear_histogram</code></td>
            <td>
                <code><a class='link' href='#CreateLinearHistogram'>CreateLinearHistogram</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_exponential_histogram">
            <td>17</td>
            <td><code>create_exponential_histogram</code></td>
            <td>
                <code><a class='link' href='#CreateExponentialHistogram'>CreateExponentialHistogram</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.insert">
            <td>18</td>
            <td><code>insert</code></td>
            <td>
                <code><a class='link' href='#Insert'>Insert</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.insert_multiple">
            <td>19</td>
            <td><code>insert_multiple</code></td>
            <td>
                <code><a class='link' href='#InsertMultiple'>InsertMultiple</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.create_bool_property">
            <td>20</td>
            <td><code>create_bool_property</code></td>
            <td>
                <code><a class='link' href='#CreateBoolProperty'>CreateBoolProperty</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Action.set_bool">
            <td>21</td>
            <td><code>set_bool</code></td>
            <td>
                <code><a class='link' href='#SetBool'>SetBool</a></code>
            </td>
            <td>
</td>
        </tr></table>

### LazyAction [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#LazyAction data-text="LazyAction"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=241)*

<p>Tells the puppet to do something to modify a lazy node.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="LazyAction.create_lazy_node">
            <td>1</td>
            <td><code>create_lazy_node</code></td>
            <td>
                <code><a class='link' href='#CreateLazyNode'>CreateLazyNode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="LazyAction.delete_lazy_node">
            <td>2</td>
            <td><code>delete_lazy_node</code></td>
            <td>
                <code><a class='link' href='#DeleteLazyNode'>DeleteLazyNode</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Number [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Number data-text="Number"}
*Defined in [test.inspect.validate/validate.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=60)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Number.int_t">
            <td>1</td>
            <td><code>int_t</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="Number.uint_t">
            <td>2</td>
            <td><code>uint_t</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="Number.double_t">
            <td>3</td>
            <td><code>double_t</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ROOT_ID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/validator/inspect/fidl/validate.test.fidl;l=39">ROOT_ID</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The data in the VMO is tree-structured, and
ROOT_ID identifies the (virtual) root node.</p>

</td>
        </tr>
    
</table>



