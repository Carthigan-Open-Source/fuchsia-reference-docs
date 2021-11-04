<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.diagnostics.persist



## **PROTOCOLS**

## DataPersistence {#DataPersistence}
*Defined in [fuchsia.diagnostics.persist/persist.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/persistence/fidl/persist.fidl;l=25)*

<p>Stores limited amounts of Inspect-formatted data till the next boot and publishes it in
the &quot;diagnostics-persistence&quot; component's inspect tree.</p>


### Persist {#DataPersistence.Persist}

<p>Schedule the persistence the selected data associated with this
tag in diagnostics-persistence config files.  Fetching the selected
data may be delayed if there is other work in a given service's queue.</p>


#### Request {#DataPersistence.Persist_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>tag</code></td>
            <td>
                <code>string[100]</code>
            </td>
        </tr></table>


#### Response {#DataPersistence.Persist_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PersistResult'>PersistResult</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### PersistResult [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#PersistResult}
Type: <code>uint32</code>

*Defined in [fuchsia.diagnostics.persist/persist.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/persistence/fidl/persist.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PersistResult.QUEUED">
            <td><code>QUEUED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="PersistResult.TOO_BIG">
            <td><code>TOO_BIG</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="PersistResult.BAD_NAME">
            <td><code>BAD_NAME</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="PersistResult.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NAME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/diagnostics/persistence/fidl/persist.fidl;l=6">MAX_NAME_SIZE</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    
</table>



