[TOC]

# fuchsia.memorypressure


## **PROTOCOLS**

## Provider {#Provider}
*Defined in [fuchsia.memorypressure/memorypressure.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.memorypressure/memorypressure.fidl#46)*


### RegisterWatcher {#RegisterWatcher}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#Watcher'>Watcher</a></code>
            </td>
        </tr></table>



## Watcher {#Watcher}
*Defined in [fuchsia.memorypressure/memorypressure.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.memorypressure/memorypressure.fidl#65)*


### OnLevelChanged {#OnLevelChanged}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level</code></td>
            <td>
                <code><a class='link' href='#Level'>Level</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**



## **ENUMS**

### Level {#Level}
Type: <code>uint32</code>

*Defined in [fuchsia.memorypressure/memorypressure.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.memorypressure/memorypressure.fidl#7)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>NORMAL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>WARNING</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>CRITICAL</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>













