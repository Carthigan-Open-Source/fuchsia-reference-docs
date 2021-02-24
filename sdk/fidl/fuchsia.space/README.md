[TOC]

# fuchsia.space


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.space/space.fidl;l=17)*


### Gc {#fuchsia.space/Manager.Gc}

<p>Trigger a garbage collection.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Manager_Gc_Result'>Manager_Gc_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Manager_Gc_Response {#Manager_Gc_Response}
*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.space/space.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### ErrorCode {#ErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.space/space.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorCode.INTERNAL">
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td></td>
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

### Manager_Gc_Result {#Manager_Gc_Result}
*Defined in [fuchsia.space/space.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.space/space.fidl;l=19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Manager_Gc_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_Gc_Response'>Manager_Gc_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Manager_Gc_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ErrorCode'>ErrorCode</a></code>
            </td>
            <td></td>
        </tr></table>







