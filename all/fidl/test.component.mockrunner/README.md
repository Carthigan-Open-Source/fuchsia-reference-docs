<link rel="stylesheet" href="../style.css" />

[TOC]

# test.component.mockrunner



## **PROTOCOLS**

## MockComponent {#MockComponent}
*Defined in [test.component.mockrunner/runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/appmgr/integration_tests/fidl/runner.fidl;l=15)*



### ConnectToService {#MockComponent.ConnectToService}



#### Request {#MockComponent.ConnectToService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### GetProgramMetadata {#MockComponent.GetProgramMetadata}



#### Request {#MockComponent.GetProgramMetadata_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#MockComponent.GetProgramMetadata_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.sys/'>fuchsia.sys</a>/<a class='link' href='../fuchsia.sys/#ProgramMetadata'>ProgramMetadata</a>&gt;[20]</code>
            </td>
        </tr></table>

### Kill {#MockComponent.Kill}



#### Request {#MockComponent.Kill_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>errorcode</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### PublishService {#MockComponent.PublishService}



#### Request {#MockComponent.PublishService_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>service_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#MockComponent.PublishService_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### SetServiceDirectory {#MockComponent.SetServiceDirectory}



#### Request {#MockComponent.SetServiceDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>channel</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## MockRunner {#MockRunner}
*Defined in [test.component.mockrunner/runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/appmgr/integration_tests/fidl/runner.fidl;l=42)*



### ConnectToComponent {#MockRunner.ConnectToComponent}



#### Request {#MockRunner.ConnectToComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>req</code></td>
            <td>
                <code>request&lt;<a class='link' href='#MockComponent'>MockComponent</a>&gt;</code>
            </td>
        </tr></table>



### Crash {#MockRunner.Crash}



#### Request {#MockRunner.Crash_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnComponentCreated {#MockRunner.OnComponentCreated}





#### Response {#MockRunner.OnComponentCreated_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#ComponentInfo'>ComponentInfo</a></code>
            </td>
        </tr></table>

### OnComponentKilled {#MockRunner.OnComponentKilled}





#### Response {#MockRunner.OnComponentKilled_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## MockRunnerRegistry {#MockRunnerRegistry}
*Defined in [test.component.mockrunner/runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/appmgr/integration_tests/fidl/runner.fidl;l=62)*



### Register {#MockRunnerRegistry.Register}



#### Request {#MockRunnerRegistry.Register_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>runner</code></td>
            <td>
                <code><a class='link' href='#MockRunner'>MockRunner</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### ComponentInfo  {#ComponentInfo data-text="ComponentInfo"}
*Defined in [test.component.mockrunner/runner.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/sys/appmgr/integration_tests/fidl/runner.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ComponentInfo.unique_id">
            <td><code>unique_id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ComponentInfo.url">
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













