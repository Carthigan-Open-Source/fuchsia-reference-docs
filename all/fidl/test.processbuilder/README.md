<link rel="stylesheet" href="../style.css" />

[TOC]

# test.processbuilder



## **PROTOCOLS**

## Util {#Util}
*Defined in [test.processbuilder/test_util.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/process_builder/test_util.test.fidl;l=12)*



### DumpNamespace {#Util.DumpNamespace}



#### Request {#Util.DumpNamespace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Util.DumpNamespace_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### GetArgumentCount {#Util.GetArgumentCount}



#### Request {#Util.GetArgumentCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Util.GetArgumentCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetArguments {#Util.GetArguments}



#### Request {#Util.GetArguments_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Util.GetArguments_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

### GetEnvironment {#Util.GetEnvironment}



#### Request {#Util.GetEnvironment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Util.GetEnvironment_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EnvVar'>EnvVar</a>&gt;</code>
            </td>
        </tr></table>

### GetEnvironmentCount {#Util.GetEnvironmentCount}



#### Request {#Util.GetEnvironmentCount_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Util.GetEnvironmentCount_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetLifecycleKoid {#Util.GetLifecycleKoid}



#### Request {#Util.GetLifecycleKoid_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Util.GetLifecycleKoid_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ReadFile {#Util.ReadFile}



#### Request {#Util.ReadFile_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Util.ReadFile_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**

### EnvVar  {#EnvVar data-text="EnvVar"}
*Defined in [test.processbuilder/test_util.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/process_builder/test_util.test.fidl;l=6)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnvVar.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EnvVar.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













