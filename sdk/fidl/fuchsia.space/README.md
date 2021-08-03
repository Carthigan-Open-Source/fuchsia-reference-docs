<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.space



## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.space/space.fidl;l=16)*



### Gc {#Manager.Gc}

<p>Trigger a garbage collection.</p>


#### Request {#Manager.Gc_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Manager.Gc_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Manager_Gc_Result'>Manager_Gc_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Manager_Gc_Response  {#Manager_Gc_Response data-text="Manager_Gc_Response"}
*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.space/space.fidl;l=18)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### ErrorCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.space/space.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorCode.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ErrorCode.PENDING_COMMIT">
            <td><code>PENDING_COMMIT</code></td>
            <td><code>2</code></td>
            <td><p>The system is in the process of being updated, and the current system version has not yet
been committed. GC is blocked to protect the blobs required by the previous system version.
Consumers may use <a class='link' href='../fuchsia.update/'>fuchsia.update</a>/<a class='link' href='../fuchsia.update/#CommitStatusProvider.IsCurrentSystemCommitted'>CommitStatusProvider.IsCurrentSystemCommitted</a> to track
when the commit completes.</p>

</td>
        </tr></table>





## **UNIONS**

### Manager_Gc_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Manager_Gc_Result data-text="Manager_Gc_Result"}
*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.space/space.fidl;l=18)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Manager_Gc_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_Gc_Response'>Manager_Gc_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Manager_Gc_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td>
</td>
        </tr></table>







