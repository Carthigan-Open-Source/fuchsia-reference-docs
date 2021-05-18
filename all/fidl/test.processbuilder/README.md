[TOC]

# test.processbuilder


## **PROTOCOLS**

## Util {#Util}
*Defined in [test.processbuilder/test_util.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/process_builder/test_util.test.fidl;l=13)*


### DumpNamespace {#Util.DumpNamespace}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### GetArgumentCount {#Util.GetArgumentCount}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetArguments {#Util.GetArguments}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

### GetEnvironment {#Util.GetEnvironment}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>vars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EnvVar'>EnvVar</a>&gt;</code>
            </td>
        </tr></table>

### GetEnvironmentCount {#Util.GetEnvironmentCount}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### GetLifecycleKoid {#Util.GetLifecycleKoid}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>koid</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### ReadFile {#Util.ReadFile}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**

### EnvVar {#EnvVar}
*Defined in [test.processbuilder/test_util.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/process_builder/test_util.test.fidl;l=7)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnvVar.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EnvVar.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













