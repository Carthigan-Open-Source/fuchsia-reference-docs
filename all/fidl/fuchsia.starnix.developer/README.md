[TOC]

# fuchsia.starnix.developer


## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.starnix.developer/developer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.starnix.developer/developer.fidl;l=21)*


### Start {#fuchsia.starnix.developer/Manager.Start}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartShell {#fuchsia.starnix.developer/Manager.StartShell}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#ShellParams'>ShellParams</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ShellController'>ShellController</a>&gt;</code>
            </td>
        </tr></table>



## ShellController {#ShellController}
*Defined in [fuchsia.starnix.developer/developer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.starnix.developer/developer.fidl;l=16)*


### OnTerminated {#fuchsia.starnix.developer/ShellController.OnTerminated}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>return_code</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## **STRUCTS**





## **TABLES**

### ShellParams {#ShellParams}


*Defined in [fuchsia.starnix.developer/developer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.starnix.developer/developer.fidl;l=10)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ShellParams.stdin">
            <td>1</td>
            <td><code>stdin</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr><tr id="ShellParams.stdout">
            <td>2</td>
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr><tr id="ShellParams.stderr">
            <td>3</td>
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td></td>
        </tr></table>









