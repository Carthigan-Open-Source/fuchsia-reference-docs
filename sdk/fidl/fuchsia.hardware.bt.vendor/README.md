<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.bt.vendor



## **PROTOCOLS**

## BtVendor {#BtVendor}
*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=50)*

<p>The BtVendor protocol may be implemented by vendor drivers to support feature interrogation
and vendor command encoding.</p>


### EncodeCommand {#BtVendor.EncodeCommand}

<p>Encodes the vendor HCI command <code>command</code> using <code>params</code> and returns the encoded command as
a buffer. <code>params</code> must contain the parameter struct for the specified command, as
documented in <code>BtVendorCommand</code>.
Returns an error status if the command is not supported or the paramaters are invalid.</p>


#### Request {#BtVendor.EncodeCommand_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>command</code></td>
            <td>
                <code><a class='link' href='#BtVendorCommand'>BtVendorCommand</a></code>
            </td>
        </tr><tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#BtVendorParams'>BtVendorParams</a></code>
            </td>
        </tr></table>


#### Response {#BtVendor.EncodeCommand_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>encoded</code></td>
            <td>
                <code>vector&lt;uint8&gt;[16]</code>
            </td>
        </tr></table>

### GetFeatures {#BtVendor.GetFeatures}

<p>Returns bitmask of the features the vendor supports.</p>


#### Request {#BtVendor.GetFeatures_Request}
&lt;EMPTY&gt;


#### Response {#BtVendor.GetFeatures_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>features</code></td>
            <td>
                <code><a class='link' href='#BtVendorFeatures'>BtVendorFeatures</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BtVendorSetAclPriorityParams  {#BtVendorSetAclPriorityParams data-text="BtVendorSetAclPriorityParams"}
*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=28)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BtVendorSetAclPriorityParams.connection_handle">
            <td><code>connection_handle</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BtVendorSetAclPriorityParams.priority">
            <td><code>priority</code></td>
            <td>
                <code><a class='link' href='#BtVendorAclPriority'>BtVendorAclPriority</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BtVendorSetAclPriorityParams.direction">
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#BtVendorAclDirection'>BtVendorAclDirection</a></code>
            </td>
            <td><p>The direction data should be prioritized in. May not be supported by all
vendors. Ignored when priority is normal.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### BtVendorAclDirection [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtVendorAclDirection}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=23)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtVendorAclDirection.SOURCE">
            <td><code>SOURCE</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="BtVendorAclDirection.SINK">
            <td><code>SINK</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### BtVendorAclPriority [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtVendorAclPriority}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtVendorAclPriority.NORMAL">
            <td><code>NORMAL</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="BtVendorAclPriority.HIGH">
            <td><code>HIGH</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### BtVendorCommand [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtVendorCommand}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=40)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtVendorCommand.SET_ACL_PRIORITY">
            <td><code>SET_ACL_PRIORITY</code></td>
            <td><code>0</code></td>
            <td><p>Marks a connection as normal or high priority.
Parameters: <code>BtVendorSetAclPriorityParams</code></p>

</td>
        </tr></table>

### BtVendorFeatures [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BtVendorFeatures}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=13)*

<p>Bitmask of features supported by the vendor.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BtVendorFeatures.SET_ACL_PRIORITY_COMMAND">
            <td><code>SET_ACL_PRIORITY_COMMAND</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### BtVendorParams [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#BtVendorParams data-text="BtVendorParams"}
*Defined in [fuchsia.hardware.bt.vendor/bt-vendor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=36)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="BtVendorParams.set_acl_priority">
            <td>1</td>
            <td><code>set_acl_priority</code></td>
            <td>
                <code><a class='link' href='#BtVendorSetAclPriorityParams'>BtVendorSetAclPriorityParams</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="BT_VENDOR_MAX_COMMAND_BUFFER_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.bt.vendor/bt-vendor.fidl;l=10">BT_VENDOR_MAX_COMMAND_BUFFER_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>The maximum buffer length an encoded command might require.
Update when adding new commands that might require a larger buffer.</p>

</td>
        </tr>
    
</table>



