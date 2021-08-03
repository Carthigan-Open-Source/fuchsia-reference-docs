<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.starnix.developer



## **PROTOCOLS**

## Manager {#Manager}
*Defined in [fuchsia.starnix.developer/developer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.developer/developer.fidl;l=22)*



### Start {#Manager.Start}



#### Request {#Manager.Start_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code><a class='link' href='../fuchsia.url/'>fuchsia.url</a>/<a class='link' href='../fuchsia.url/#Url'>Url</a></code>
            </td>
        </tr></table>


#### Response {#Manager.Start_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### StartShell {#Manager.StartShell}



#### Request {#Manager.StartShell_Request}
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
*Defined in [fuchsia.starnix.developer/developer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.developer/developer.fidl;l=15)*



### OnTerminated {#ShellController.OnTerminated}





#### Response {#ShellController.OnTerminated_Response}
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

### ShellParams [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ShellParams data-text="ShellParams"}


*Defined in [fuchsia.starnix.developer/developer.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.starnix.developer/developer.fidl;l=9)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ShellParams.stdin">
            <td>1</td>
            <td><code>stdin</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="ShellParams.stdout">
            <td>2</td>
            <td><code>stdout</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="ShellParams.stderr">
            <td>3</td>
            <td><code>stderr</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td>
</td>
        </tr></table>









