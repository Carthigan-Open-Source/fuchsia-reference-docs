<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.boot



## **PROTOCOLS**

## Arguments {#Arguments}
*Defined in [fuchsia.boot/arguments.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/arguments.fidl;l=19)*

<p>Protocol for retrieving boot arguments.</p>


### Collect {#Arguments.Collect}

<p>Get all boot arguments with keys starting with
<code>prefix</code>. Returns a vector with strings of the form 'key=value'.
TODO(fxbug.dev/33460) - remove Collect once boot arguments have been componentised.</p>


#### Request {#Arguments.Collect_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefix</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Arguments.Collect_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>results</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>

### GetBool {#Arguments.GetBool}

<p>Get the boolean value of a boot argument <code>keys</code>,
or return <code>defaultval</code> if the argument is not present.
A key is considered to be false if its string value is exactly
&quot;off&quot;, &quot;0&quot;, or &quot;false&quot;. Any other value (including empty) is returned
as true.</p>


#### Request {#Arguments.GetBool_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr><tr>
            <td><code>defaultval</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response {#Arguments.GetBool_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetBools {#Arguments.GetBools}

<p>Get the boolean values of a list of boot arguments <code>keys.key</code>,
or return <code>keys.defaultval</code> for each if not present.</p>


#### Request {#Arguments.GetBools_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BoolPair'>BoolPair</a>&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#Arguments.GetBools_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;bool&gt;[32]</code>
            </td>
        </tr></table>

### GetString {#Arguments.GetString}

<p>Get the value of a boot argument <code>key</code>.</p>


#### Request {#Arguments.GetString_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response {#Arguments.GetString_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[128]?</code>
            </td>
        </tr></table>

### GetStrings {#Arguments.GetStrings}

<p>Get the values of a list of arguments specified in <code>keys</code>.</p>


#### Request {#Arguments.GetStrings_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>


#### Response {#Arguments.GetStrings_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;string&gt;[193]</code>
            </td>
        </tr></table>

## FactoryItems {#FactoryItems}
*Defined in [fuchsia.boot/factory-items.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/factory-items.fidl;l=11)*

<p>Protocol for retrieving factory boot item payloads.</p>


### Get {#FactoryItems.Get}

<p>Gets a <code>payload</code> for a <code>ZBI_TYPE_STORAGE_BOOTFS_FACTORY</code> boot item with
extra field set to <code>extra</code>.</p>
<p>NOTE: We return the <code>length</code> of the item, as VMOs must be page-aligned.</p>


#### Request {#FactoryItems.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>extra</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#FactoryItems.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## Items {#Items}
*Defined in [fuchsia.boot/items.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/items.fidl;l=13)*

<p>Protocol for retrieving boot item payloads.</p>


### Get {#Items.Get}

<p>Get a <code>payload</code> for a boot item of <code>type</code> and <code>extra</code>.
NOTE: We return the <code>length</code> of the item, as VMOs must be page-aligned.</p>
<p>TODO: Refactor API: fxbug.dev/34597</p>
<p>For a list of <code>type</code>s, refer to &lt;zircon/boot/image.h&gt;.
For a list of <code>extra</code>s, refer to &lt;zircon/boot/driver-config.h&gt;.</p>


#### Request {#Items.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>type</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>extra</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Items.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>length</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetBootloaderFile {#Items.GetBootloaderFile}

<p>Gets the <code>payload</code> for a <code>ZBI_TYPE_BOOTLOADER_FILE</code> boot item.
Note: ZX_PROP_VMO_CONTENT_SIZE will be set to the actual file content size</p>


#### Request {#Items.GetBootloaderFile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filename</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response {#Items.GetBootloaderFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

## ReadOnlyLog {#ReadOnlyLog}
*Defined in [fuchsia.boot/log.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/log.fidl;l=11)*

<p>Protocol for providing the kernel log, readable.</p>


### Get {#ReadOnlyLog.Get}

<p>Get read-only handle to the kernel <code>log</code>.</p>


#### Request {#ReadOnlyLog.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReadOnlyLog.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>handle&lt;debuglog&gt;</code>
            </td>
        </tr></table>

## RootResource {#RootResource}
*Defined in [fuchsia.boot/root-resource.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/root-resource.fidl;l=11)*

<p>Protocol for providing the root resource.</p>


### Get {#RootResource.Get}

<p>Get the root <code>resource</code>.</p>


#### Request {#RootResource.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#RootResource.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resource</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
        </tr></table>

## WriteOnlyLog {#WriteOnlyLog}
*Defined in [fuchsia.boot/log.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/log.fidl;l=21)*

<p>Protocol for providing the kernel log, writable.</p>


### Get {#WriteOnlyLog.Get}

<p>Get write-only handle to the kernel <code>log</code>.</p>


#### Request {#WriteOnlyLog.Get_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#WriteOnlyLog.Get_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>handle&lt;debuglog&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### BoolPair  {#BoolPair data-text="BoolPair"}
*Defined in [fuchsia.boot/arguments.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/arguments.fidl;l=12)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BoolPair.key">
            <td><code>key</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="BoolPair.defaultval">
            <td><code>defaultval</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ARGS_COLLECT_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/arguments.fidl;l=9">MAX_ARGS_COLLECT_LENGTH</a></td>
            <td>
                    <code>193</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_ARGS_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/arguments.fidl;l=6">MAX_ARGS_NAME_LENGTH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_ARGS_VALUE_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/arguments.fidl;l=7">MAX_ARGS_VALUE_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_ARGS_VECTOR_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/arguments.fidl;l=10">MAX_ARGS_VECTOR_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_FILE_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.boot/items.fidl;l=8">MAX_FILE_NAME_LENGTH</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td>
</td>
        </tr>
    
</table>



