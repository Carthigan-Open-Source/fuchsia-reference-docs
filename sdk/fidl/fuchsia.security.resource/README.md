[TOC]

# fuchsia.security.resource


## **PROTOCOLS**

## Vmex {#Vmex}
*Defined in [fuchsia.security.resource/vmex.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-security-resource/vmex.fidl#10)*

<p>Protocol for providing a <code>ZX_RSRC_KIND_VMEX</code> to programs that should be
able to mark VMOs as executable.</p>

### Get {#Get}

<p>Get a VMEX resource handle as |resource|.</p>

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

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.security.resource/vmex.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-security-resource/vmex.fidl#12)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>vmex</code></td>
            <td>
                <code>handle&lt;resource&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>















