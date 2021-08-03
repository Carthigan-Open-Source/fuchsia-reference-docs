<link rel="stylesheet" href="../style.css" />

[TOC]

# test.fidlcodec.sys



## **PROTOCOLS**

## ComponentController {#ComponentController}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=56)*



### Detach {#ComponentController.Detach}



#### Request {#ComponentController.Detach_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Kill {#ComponentController.Kill}



#### Request {#ComponentController.Kill_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnDirectoryReady {#ComponentController.OnDirectoryReady}





#### Response {#ComponentController.OnDirectoryReady_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnTerminated {#ComponentController.OnTerminated}





#### Response {#ComponentController.OnTerminated_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>return_code</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>termination_reason</code></td>
            <td>
                <code><a class='link' href='#TerminationReason'>TerminationReason</a></code>
            </td>
        </tr></table>

## Environment {#Environment}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=141)*



### CreateNestedEnvironment {#Environment.CreateNestedEnvironment}



#### Request {#Environment.CreateNestedEnvironment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>environment</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Environment'>Environment</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EnvironmentController'>EnvironmentController</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>label</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='#ServiceList'>ServiceList</a>?</code>
            </td>
        </tr><tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#EnvironmentOptions'>EnvironmentOptions</a></code>
            </td>
        </tr></table>



### GetDirectory {#Environment.GetDirectory}



#### Request {#Environment.GetDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### GetLauncher {#Environment.GetLauncher}



#### Request {#Environment.GetLauncher_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>launcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Launcher'>Launcher</a>&gt;</code>
            </td>
        </tr></table>



### GetServices {#Environment.GetServices}



#### Request {#Environment.GetServices_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>services</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Provider'>Provider</a>&gt;</code>
            </td>
        </tr></table>



## EnvironmentController {#EnvironmentController}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=98)*



### Detach {#EnvironmentController.Detach}



#### Request {#EnvironmentController.Detach_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Kill {#EnvironmentController.Kill}



#### Request {#EnvironmentController.Kill_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#EnvironmentController.Kill_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnCreated {#EnvironmentController.OnCreated}





#### Response {#EnvironmentController.OnCreated_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## JobProvider {#JobProvider}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=210)*



### GetJob {#JobProvider.GetJob}



#### Request {#JobProvider.GetJob_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#JobProvider.GetJob_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
        </tr></table>

## Launcher {#Launcher}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=288)*



### CreateComponent {#Launcher.CreateComponent}



#### Request {#Launcher.CreateComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>launch_info</code></td>
            <td>
                <code><a class='link' href='#LaunchInfo'>LaunchInfo</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ComponentController'>ComponentController</a>&gt;?</code>
            </td>
        </tr></table>



## Loader {#Loader}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=307)*



### LoadUrl {#Loader.LoadUrl}



#### Request {#Loader.LoadUrl_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Loader.LoadUrl_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>package</code></td>
            <td>
                <code><a class='link' href='#Package'>Package</a>?</code>
            </td>
        </tr></table>

## Provider {#Provider}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=397)*



### ConnectToService {#Provider.ConnectToService}



#### Request {#Provider.ConnectToService_Request}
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



## Runner {#Runner}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=372)*



### StartComponent {#Runner.StartComponent}



#### Request {#Runner.StartComponent_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>package</code></td>
            <td>
                <code><a class='link' href='#Package'>Package</a></code>
            </td>
        </tr><tr>
            <td><code>startup_info</code></td>
            <td>
                <code><a class='link' href='#StartupInfo'>StartupInfo</a></code>
            </td>
        </tr><tr>
            <td><code>controller</code></td>
            <td>
                <code>request&lt;<a class='link' href='#ComponentController'>ComponentController</a>&gt;?</code>
            </td>
        </tr></table>





## **STRUCTS**

### Buffer [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Buffer data-text="Buffer"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=18)*

<p>A Buffer for data whose size is not necessarily a multiple of the page
size.</p>
<p>VMO objects have a physical size that is always a multiple of the page
size. As such, VMO alone cannot serve as a buffer for arbitrarly sized
data. <code>fuchsia.mem.Buffer</code> is a standard struct that aggregate the VMO
and its size.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Buffer.vmo">
            <td><code>vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td><p>The vmo.</p>

</td>
            <td>No default</td>
        </tr><tr id="Buffer.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The size of the data in the vmo in bytes. This size must be smaller
than the physical size of the vmo.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### EnvironmentOptions  {#EnvironmentOptions data-text="EnvironmentOptions"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=119)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnvironmentOptions.inherit_parent_services">
            <td><code>inherit_parent_services</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EnvironmentOptions.allow_parent_runners">
            <td><code>allow_parent_runners</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EnvironmentOptions.kill_on_oom">
            <td><code>kill_on_oom</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="EnvironmentOptions.delete_storage_on_death">
            <td><code>delete_storage_on_death</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FileDescriptor [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FileDescriptor data-text="FileDescriptor"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=219)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FileDescriptor.type0">
            <td><code>type0</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.type1">
            <td><code>type1</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.type2">
            <td><code>type2</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.handle0">
            <td><code>handle0</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.handle1">
            <td><code>handle1</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.handle2">
            <td><code>handle2</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FlatNamespace [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#FlatNamespace data-text="FlatNamespace"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=196)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FlatNamespace.paths">
            <td><code>paths</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="FlatNamespace.directories">
            <td><code>directories</code></td>
            <td>
                <code>vector&lt;channel&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### LaunchInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#LaunchInfo data-text="LaunchInfo"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=233)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LaunchInfo.url">
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.arguments">
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.out">
            <td><code>out</code></td>
            <td>
                <code><a class='link' href='#FileDescriptor'>FileDescriptor</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FileDescriptor'>FileDescriptor</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.directory_request">
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.flat_namespace">
            <td><code>flat_namespace</code></td>
            <td>
                <code><a class='link' href='#FlatNamespace'>FlatNamespace</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.additional_services">
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='#ServiceList'>ServiceList</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Package [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Package data-text="Package"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=350)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Package.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Buffer'>Buffer</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Package.directory">
            <td><code>directory</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Package.resolved_url">
            <td><code>resolved_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ProgramMetadata  {#ProgramMetadata data-text="ProgramMetadata"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=336)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProgramMetadata.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ProgramMetadata.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ServiceList [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ServiceList data-text="ServiceList"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=271)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ServiceList.names">
            <td><code>names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServiceList.provider">
            <td><code>provider</code></td>
            <td>
                <code><a class='link' href='#Provider'>Provider</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="ServiceList.host_directory">
            <td><code>host_directory</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### StartupInfo [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#StartupInfo data-text="StartupInfo"}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=320)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartupInfo.launch_info">
            <td><code>launch_info</code></td>
            <td>
                <code><a class='link' href='#LaunchInfo'>LaunchInfo</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartupInfo.flat_namespace">
            <td><code>flat_namespace</code></td>
            <td>
                <code><a class='link' href='#FlatNamespace'>FlatNamespace</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="StartupInfo.program_metadata">
            <td><code>program_metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProgramMetadata'>ProgramMetadata</a>&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### TerminationReason [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#TerminationReason}
Type: <code>uint32</code>

*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=27)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TerminationReason.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.EXITED">
            <td><code>EXITED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.URL_INVALID">
            <td><code>URL_INVALID</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.PACKAGE_NOT_FOUND">
            <td><code>PACKAGE_NOT_FOUND</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.PROCESS_CREATION_ERROR">
            <td><code>PROCESS_CREATION_ERROR</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.RUNNER_FAILED">
            <td><code>RUNNER_FAILED</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.RUNNER_TERMINATED">
            <td><code>RUNNER_TERMINATED</code></td>
            <td><code>7</code></td>
            <td>
</td>
        </tr><tr id="TerminationReason.UNSUPPORTED">
            <td><code>UNSUPPORTED</code></td>
            <td><code>8</code></td>
            <td>
</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LABEL_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl_codec/testdata/sys.test.fidl;l=117">LABEL_MAX_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



