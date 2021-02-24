[TOC]

# fuchsia.castwindow


## **PROTOCOLS**

## InteractionHandler {#InteractionHandler}
*Defined in [fuchsia.castwindow/window.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.castwindow/window.fidl;l=14)*

<p>Routes interaction requests to the application instance identified
by |session_id|.</p>

### SendInteraction {#fuchsia.castwindow/InteractionHandler.SendInteraction}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>session_id</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>interaction</code></td>
            <td>
                <code><a class='link' href='#Interaction'>Interaction</a></code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### Interaction {#Interaction}
Type: <code>uint32</code>

*Defined in [fuchsia.castwindow/window.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.castwindow/window.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Interaction.GO_BACK">
            <td><code>GO_BACK</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>











