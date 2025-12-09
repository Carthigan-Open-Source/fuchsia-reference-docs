<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.pkg.garbagecollector

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.pkg.garbagecollector/garbagecollector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.garbagecollector/garbagecollector.fidl;l=20)*
<p>An abstract representation of the packaging system's garbage collector.</p>


### Gc {#Manager.Gc}

<p>Trigger garbage collection. The package management system will make a best-effort attempt
to free up storage space by deleting unnecessary blobs.</p>



#### Request {#Manager.Gc_Request}

&lt;EMPTY&gt;


#### Response {#Manager.Gc_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Manager_Gc_Result'>Manager_Gc_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Manager_Gc_Response  {#Manager_Gc_Response data-text="Manager_Gc_Response"}
*Defined in [fuchsia.pkg.garbagecollector/garbagecollector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.garbagecollector/garbagecollector.fidl;l=23)*

&lt;EMPTY&gt;


## **ENUMS**

### GcError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GcError data-text="GcError"}
Type: <code>uint32</code>

*Defined in [fuchsia.pkg.garbagecollector/garbagecollector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.garbagecollector/garbagecollector.fidl;l=8)*
<p>The error type for <a class='link' href='#Manager.Gc'>Manager.Gc</a>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GcError.INTERNAL">
<td><h3 id="GcError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="GcError.PENDING_COMMIT">
<td><h3 id="GcError.PENDING_COMMIT" class="add-link hide-from-toc">PENDING_COMMIT</h3></td>
            <td><code>2</code></td>
            <td><p>The system is in the process of being updated, and the current system version has not yet
been committed. Garbage collection is blocked to protect the blobs required by the previous
system version. Consumers may use
<a class='link' href='../fuchsia.update/'>fuchsia.update</a>/<a class='link' href='../fuchsia.update/#CommitStatusProvider.IsCurrentSystemCommitted'>CommitStatusProvider.IsCurrentSystemCommitted</a> to be notified if and when
the current system is committed.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Manager_Gc_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Manager_Gc_Result data-text="Manager_Gc_Result"}
*Defined in [fuchsia.pkg.garbagecollector/garbagecollector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.garbagecollector/garbagecollector.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Manager_Gc_Result.response">
<td><h3 id="Manager_Gc_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Manager_Gc_Response'>Manager_Gc_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_Gc_Result.err">
<td><h3 id="Manager_Gc_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GcError'>GcError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Manager_Gc_Result.framework_err">
<td><h3 id="Manager_Gc_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



