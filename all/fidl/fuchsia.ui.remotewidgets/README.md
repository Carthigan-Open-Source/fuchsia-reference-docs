<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.remotewidgets



## **PROTOCOLS**

## QuickUi {#QuickUi}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=129)*

<p>Defines a protocol for a component to provide specs for building UI for
quick settings or notifications, independent of any platform.</p>


### GetSpec {#QuickUi.GetSpec}

<p>Request [Spec] from the provider. The provider should return Spec
whenever it is ready to. Until then this request remains outstanding,
aka &quot;hanging get&quot;. The provider can return completely different set of
status on every invocation. The client can provide an optional [Value]
to allow the provider to customize the returned UI spec. Typically,
this value was part of previous [Spec] and identifies the part of
[Spec] the user interacted with.</p>


#### Request {#QuickUi.GetSpec_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Value'>Value</a>?</code>
            </td>
        </tr></table>


#### Response {#QuickUi.GetSpec_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>spec</code></td>
            <td>
                <code><a class='link' href='#Spec'>Spec</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### ButtonValue  {#ButtonValue data-text="ButtonValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=45)*

<p>Represents a button type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ButtonValue.label">
            <td><code>label</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ButtonValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>

### GraphValue  {#GraphValue data-text="GraphValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=87)*

<p>Represents a graph type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GraphValue.value">
            <td><code>value</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GraphValue.step">
            <td><code>step</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GraphValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>

### GridValue  {#GridValue data-text="GridValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=73)*

<p>Represents a grid of strings type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GridValue.columns">
            <td><code>columns</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="GridValue.values">
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TextValue'>TextValue</a>&gt;[256]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### IconValue  {#IconValue data-text="IconValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=66)*

<p>Represents an icon type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="IconValue.code_point">
            <td><code>code_point</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="IconValue.font_family">
            <td><code>font_family</code></td>
            <td>
                <code><a class='link' href='../fuchsia.fonts/'>fuchsia.fonts</a>/<a class='link' href='../fuchsia.fonts/#FamilyName'>FamilyName</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="IconValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>

### InputValue  {#InputValue data-text="InputValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=58)*

<p>Represents an input type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InputValue.text">
            <td><code>text</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InputValue.lines">
            <td><code>lines</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>1</td>
        </tr><tr id="InputValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>

### ListValue  {#ListValue data-text="ListValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=79)*

<p>Represents a list of strings type in a ui spec.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ListValue.multiselect">
            <td><code>multiselect</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>false</td>
        </tr><tr id="ListValue.popup">
            <td><code>popup</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>false</td>
        </tr><tr id="ListValue.title">
            <td><code>title</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ListValue.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TextValue'>TextValue</a>&gt;[1024]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### NumberValue  {#NumberValue data-text="NumberValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=33)*

<p>Represents a number type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NumberValue.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#Number'>Number</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NumberValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>

### ProgressValue  {#ProgressValue data-text="ProgressValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=51)*

<p>Represents a progress indicator type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProgressValue.value">
            <td><code>value</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProgressValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>

### TextValue  {#TextValue data-text="TextValue"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=39)*

<p>Represents a string type in a ui spec with an associated action.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="TextValue.text">
            <td><code>text</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="TextValue.action">
            <td><code>action</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>0</td>
        </tr>
</table>



## **ENUMS**

### QuickAction [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#QuickAction}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=10)*

<p>Defines special actions that are used on Values to control QuickUi
navigation or provide extra semantics to actions associated with them.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="QuickAction.DETAILS">
            <td><code>DETAILS</code></td>
            <td><code>2147483648</code></td>
            <td><p>Can be set on a button spec. Tells the client to navigate to a details
view reserved exclusively for specs from this server.</p>

</td>
        </tr><tr id="QuickAction.CANCEL">
            <td><code>CANCEL</code></td>
            <td><code>1073741824</code></td>
            <td><p>Can be set on a button spec. Tells the client to return to the previous
view and discard any changes in flight.</p>

</td>
        </tr><tr id="QuickAction.SUBMIT">
            <td><code>SUBMIT</code></td>
            <td><code>536870912</code></td>
            <td><p>Can be set on a button spec. Tells the client to return to the previous
view and send all changes in flight to the server.</p>

</td>
        </tr><tr id="QuickAction.SELECT">
            <td><code>SELECT</code></td>
            <td><code>268435456</code></td>
            <td><p>Can be set on a text spec used in a ListValue. Tells the client to
consider the associated list item as selected.</p>

</td>
        </tr></table>



## **TABLES**

### Group  {#Group data-text="Group"}


*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=109)*

<p>Represents a group of [Value]s with a title.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Group.title">
            <td>1</td>
            <td><code>title</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td>
</td>
        </tr><tr id="Group.icon">
            <td>2</td>
            <td><code>icon</code></td>
            <td>
                <code><a class='link' href='#IconValue'>IconValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Group.values">
            <td>3</td>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Value'>Value</a>&gt;[16]</code>
            </td>
            <td>
</td>
        </tr></table>

### Spec  {#Spec data-text="Spec"}


*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=119)*

<p>Describes a specification of quick UI.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Spec.title">
            <td>1</td>
            <td><code>title</code></td>
            <td>
                <code>string[128]</code>
            </td>
            <td>
</td>
        </tr><tr id="Spec.groups">
            <td>2</td>
            <td><code>groups</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Group'>Group</a>&gt;[8]</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Number [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Number data-text="Number"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=26)*

<p>The value to hold these numeric types.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Number.int_value">
            <td>1</td>
            <td><code>int_value</code></td>
            <td>
                <code>int64</code>
            </td>
            <td>
</td>
        </tr><tr id="Number.uint_value">
            <td>2</td>
            <td><code>uint_value</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
        </tr><tr id="Number.double_value">
            <td>3</td>
            <td><code>double_value</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr></table>

### Value [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Value data-text="Value"}
*Defined in [fuchsia.ui.remotewidgets/quickui.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.remotewidgets/quickui.fidl;l=96)*

<p>Represents a Value that is union of all types.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Value.number">
            <td>1</td>
            <td><code>number</code></td>
            <td>
                <code><a class='link' href='#NumberValue'>NumberValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.text">
            <td>2</td>
            <td><code>text</code></td>
            <td>
                <code><a class='link' href='#TextValue'>TextValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.progress">
            <td>3</td>
            <td><code>progress</code></td>
            <td>
                <code><a class='link' href='#ProgressValue'>ProgressValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.button">
            <td>4</td>
            <td><code>button</code></td>
            <td>
                <code><a class='link' href='#ButtonValue'>ButtonValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.input">
            <td>5</td>
            <td><code>input</code></td>
            <td>
                <code><a class='link' href='#InputValue'>InputValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.icon">
            <td>6</td>
            <td><code>icon</code></td>
            <td>
                <code><a class='link' href='#IconValue'>IconValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.grid">
            <td>7</td>
            <td><code>grid</code></td>
            <td>
                <code><a class='link' href='#GridValue'>GridValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.graph">
            <td>8</td>
            <td><code>graph</code></td>
            <td>
                <code><a class='link' href='#GraphValue'>GraphValue</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.list">
            <td>9</td>
            <td><code>list</code></td>
            <td>
                <code><a class='link' href='#ListValue'>ListValue</a></code>
            </td>
            <td>
</td>
        </tr></table>







