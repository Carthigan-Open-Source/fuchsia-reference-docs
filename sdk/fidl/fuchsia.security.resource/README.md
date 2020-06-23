[TOC]

# fuchsia.security.resource


## **PROTOCOLS**

## Vmex {#Vmex}
*Defined in [fuchsia.security.resource/vmex.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.security.resource/vmex.fidl#12)*

<p>Protocol for providing a <code>ZX_RSRC_KIND_VMEX</code> to programs that should be
able to mark VMOs as executable.</p>

### Get {#fuchsia.security.resource/Vmex.Get}

<p>Get a VMEX resource handle as <code>resource</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vmex</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
        </tr></table>



## **STRUCTS**













