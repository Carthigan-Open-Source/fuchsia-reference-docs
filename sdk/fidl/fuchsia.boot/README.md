[TOC]

# fuchsia.boot


## **PROTOCOLS**

## Arguments {#Arguments}
*Defined in [fuchsia.boot/arguments.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/arguments.fidl#20)*

<p>Protocol for retrieving boot arguments.</p>

### Collect {#fuchsia.boot/Arguments.Collect}

<p>Get all boot arguments with keys starting with
<code>prefix</code>. Returns a vector with strings of the form 'key=value'.
TODO(fxbug.dev/33460) - remove Collect once boot arguments have been componentised.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>prefix</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>results</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>

### GetBool {#fuchsia.boot/Arguments.GetBool}

<p>Get the boolean value of a boot argument <code>keys</code>,
or return <code>defaultval</code> if the argument is not present.
A key is considered to be false if its string value is exactly
&quot;off&quot;, &quot;0&quot;, or &quot;false&quot;. Any other value (including empty) is returned
as true.</p>

#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### GetBools {#fuchsia.boot/Arguments.GetBools}

<p>Get the boolean values of a list of boot arguments <code>keys.key</code>,
or return <code>keys.defaultval</code> for each if not present.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BoolPair'>BoolPair</a>&gt;[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;bool&gt;[32]</code>
            </td>
        </tr></table>

### GetString {#fuchsia.boot/Arguments.GetString}

<p>Get the value of a boot argument <code>key</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>key</code></td>
            <td>
                <code>string[64]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string[128]?</code>
            </td>
        </tr></table>

### GetStrings {#fuchsia.boot/Arguments.GetStrings}

<p>Get the values of a list of arguments specified in <code>keys</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>keys</code></td>
            <td>
                <code>vector&lt;string&gt;[32]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;string&gt;[193]</code>
            </td>
        </tr></table>

## FactoryItems {#FactoryItems}
*Defined in [fuchsia.boot/factory-items.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/factory-items.fidl#11)*

<p>Protocol for retrieving factory boot item payloads.</p>

### Get {#fuchsia.boot/FactoryItems.Get}

<p>Gets a <code>payload</code> for a <code>ZBI_TYPE_STORAGE_BOOTFS_FACTORY</code> boot item with
extra field set to <code>extra</code>.</p>
<p>NOTE: We return the <code>length</code> of the item, as VMOs must be page-aligned.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>extra</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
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
*Defined in [fuchsia.boot/items.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/items.fidl#13)*

<p>Protocol for retrieving boot item payloads.</p>

### Get {#fuchsia.boot/Items.Get}

<p>Get a <code>payload</code> for a boot item of <code>type</code> and <code>extra</code>.
NOTE: We return the <code>length</code> of the item, as VMOs must be page-aligned.</p>
<p>TODO: Refactor API: fxbug.dev/34597</p>
<p>For a list of <code>type</code>s, refer to &lt;zircon/boot/image.h&gt;.
For a list of <code>extra</code>s, refer to &lt;zircon/boot/driver-config.h&gt;.</p>

#### Request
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


#### Response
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

### GetBootloaderFile {#fuchsia.boot/Items.GetBootloaderFile}

<p>Gets the <code>payload</code> for a <code>ZBI_TYPE_BOOTLOADER_FILE</code> boot item.
Note: ZX_PROP_VMO_CONTENT_SIZE will be set to the actual file content size</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>filename</code></td>
            <td>
                <code>string[255]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>payload</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>

## ReadOnlyLog {#ReadOnlyLog}
*Defined in [fuchsia.boot/log.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/log.fidl#11)*

<p>Protocol for providing the kernel log, readable.</p>

### Get {#fuchsia.boot/ReadOnlyLog.Get}

<p>Get read-only handle to the kernel <code>log</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>handle&lt;debuglog&gt;</code>
            </td>
        </tr></table>

## RootJob {#RootJob}
*Defined in [fuchsia.boot/root-job.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/root-job.fidl#13)*

<p>Protocol for providing the root job.</p>
<p>TODO(fxbug.dev/33856): Do not use this without first consulting the Zircon team.</p>

### Get {#fuchsia.boot/RootJob.Get}

<p>Get the root <code>job</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
        </tr></table>

## RootJobForInspect {#RootJobForInspect}
*Defined in [fuchsia.boot/root-job.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/root-job.fidl#21)*

<p>Protocol for providing the root job with restricted rights, specifically:
INSPECT | ENUMERATE | DUPLICATE | TRANSFER</p>

### Get {#fuchsia.boot/RootJobForInspect.Get}

<p>Get the root <code>job</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
        </tr></table>

## RootResource {#RootResource}
*Defined in [fuchsia.boot/root-resource.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/root-resource.fidl#11)*

<p>Protocol for providing the root resource.</p>

### Get {#fuchsia.boot/RootResource.Get}

<p>Get the root <code>resource</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>resource</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
        </tr></table>

## WriteOnlyLog {#WriteOnlyLog}
*Defined in [fuchsia.boot/log.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/log.fidl#18)*

<p>Protocol for providing the kernel log, writable.</p>

### Get {#fuchsia.boot/WriteOnlyLog.Get}

<p>Get write-only handle to the kernel <code>log</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>log</code></td>
            <td>
                <code>handle&lt;debuglog&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**

### BoolPair {#BoolPair}
*Defined in [fuchsia.boot/arguments.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/arguments.fidl#13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BoolPair.key">
            <td><code>key</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BoolPair.defaultval">
            <td><code>defaultval</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_ARGS_COLLECT_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/arguments.fidl#10">MAX_ARGS_COLLECT_LENGTH</a></td>
            <td>
                    <code>193</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_ARGS_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/arguments.fidl#7">MAX_ARGS_NAME_LENGTH</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_ARGS_VALUE_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/arguments.fidl#8">MAX_ARGS_VALUE_LENGTH</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_ARGS_VECTOR_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/arguments.fidl#11">MAX_ARGS_VECTOR_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    <tr id="MAX_FILE_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.boot/items.fidl#9">MAX_FILE_NAME_LENGTH</a></td>
            <td>
                    <code>255</code>
                </td>
                <td><code>uint8</code></td>
            <td></td>
        </tr>
    
</table>



