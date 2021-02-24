[TOC]

# test.fidlcodec.sys


## **PROTOCOLS**

## ComponentController {#ComponentController}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=57)*


### Detach {#test.fidlcodec.sys/ComponentController.Detach}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Kill {#test.fidlcodec.sys/ComponentController.Kill}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnDirectoryReady {#test.fidlcodec.sys/ComponentController.OnDirectoryReady}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnTerminated {#test.fidlcodec.sys/ComponentController.OnTerminated}




#### Response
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
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=139)*


### CreateNestedEnvironment {#test.fidlcodec.sys/Environment.CreateNestedEnvironment}


#### Request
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



### GetDirectory {#test.fidlcodec.sys/Environment.GetDirectory}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### GetLauncher {#test.fidlcodec.sys/Environment.GetLauncher}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>launcher</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Launcher'>Launcher</a>&gt;</code>
            </td>
        </tr></table>



### GetServices {#test.fidlcodec.sys/Environment.GetServices}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>services</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Provider'>Provider</a>&gt;</code>
            </td>
        </tr></table>



## EnvironmentController {#EnvironmentController}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=96)*


### Detach {#test.fidlcodec.sys/EnvironmentController.Detach}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Kill {#test.fidlcodec.sys/EnvironmentController.Kill}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### OnCreated {#test.fidlcodec.sys/EnvironmentController.OnCreated}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## JobProvider {#JobProvider}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=200)*


### GetJob {#test.fidlcodec.sys/JobProvider.GetJob}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
        </tr></table>

## Launcher {#Launcher}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=276)*


### CreateComponent {#test.fidlcodec.sys/Launcher.CreateComponent}


#### Request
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
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=293)*


### LoadUrl {#test.fidlcodec.sys/Loader.LoadUrl}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>package</code></td>
            <td>
                <code><a class='link' href='#Package'>Package</a>?</code>
            </td>
        </tr></table>

## Provider {#Provider}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=377)*


### ConnectToService {#test.fidlcodec.sys/Provider.ConnectToService}


#### Request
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
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=354)*


### StartComponent {#test.fidlcodec.sys/Runner.StartComponent}


#### Request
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

### Buffer {#Buffer}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=19)*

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

### EnvironmentOptions {#EnvironmentOptions}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="EnvironmentOptions.inherit_parent_services">
            <td><code>inherit_parent_services</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EnvironmentOptions.allow_parent_runners">
            <td><code>allow_parent_runners</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EnvironmentOptions.kill_on_oom">
            <td><code>kill_on_oom</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="EnvironmentOptions.delete_storage_on_death">
            <td><code>delete_storage_on_death</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FileDescriptor {#FileDescriptor}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=207)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FileDescriptor.type0">
            <td><code>type0</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.type1">
            <td><code>type1</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.type2">
            <td><code>type2</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.handle0">
            <td><code>handle0</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.handle1">
            <td><code>handle1</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FileDescriptor.handle2">
            <td><code>handle2</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FlatNamespace {#FlatNamespace}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=186)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="FlatNamespace.paths">
            <td><code>paths</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="FlatNamespace.directories">
            <td><code>directories</code></td>
            <td>
                <code>vector&lt;channel&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### LaunchInfo {#LaunchInfo}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=221)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="LaunchInfo.url">
            <td><code>url</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.arguments">
            <td><code>arguments</code></td>
            <td>
                <code>vector&lt;string&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.out">
            <td><code>out</code></td>
            <td>
                <code><a class='link' href='#FileDescriptor'>FileDescriptor</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#FileDescriptor'>FileDescriptor</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.directory_request">
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.flat_namespace">
            <td><code>flat_namespace</code></td>
            <td>
                <code><a class='link' href='#FlatNamespace'>FlatNamespace</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="LaunchInfo.additional_services">
            <td><code>additional_services</code></td>
            <td>
                <code><a class='link' href='#ServiceList'>ServiceList</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Package {#Package}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=332)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Package.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Buffer'>Buffer</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Package.directory">
            <td><code>directory</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Package.resolved_url">
            <td><code>resolved_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProgramMetadata {#ProgramMetadata}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=318)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProgramMetadata.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ProgramMetadata.value">
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ServiceList {#ServiceList}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=259)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ServiceList.names">
            <td><code>names</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ServiceList.provider">
            <td><code>provider</code></td>
            <td>
                <code><a class='link' href='#Provider'>Provider</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="ServiceList.host_directory">
            <td><code>host_directory</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StartupInfo {#StartupInfo}
*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=302)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="StartupInfo.launch_info">
            <td><code>launch_info</code></td>
            <td>
                <code><a class='link' href='#LaunchInfo'>LaunchInfo</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartupInfo.flat_namespace">
            <td><code>flat_namespace</code></td>
            <td>
                <code><a class='link' href='#FlatNamespace'>FlatNamespace</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="StartupInfo.program_metadata">
            <td><code>program_metadata</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ProgramMetadata'>ProgramMetadata</a>&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### TerminationReason {#TerminationReason}
Type: <code>uint32</code>

*Defined in [test.fidlcodec.sys/sys.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="TerminationReason.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="TerminationReason.EXITED">
            <td><code>EXITED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="TerminationReason.URL_INVALID">
            <td><code>URL_INVALID</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="TerminationReason.PACKAGE_NOT_FOUND">
            <td><code>PACKAGE_NOT_FOUND</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr id="TerminationReason.INTERNAL_ERROR">
            <td><code>INTERNAL_ERROR</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr id="TerminationReason.PROCESS_CREATION_ERROR">
            <td><code>PROCESS_CREATION_ERROR</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr id="TerminationReason.RUNNER_FAILED">
            <td><code>RUNNER_FAILED</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr id="TerminationReason.RUNNER_TERMINATED">
            <td><code>RUNNER_TERMINATED</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr><tr id="TerminationReason.UNSUPPORTED">
            <td><code>UNSUPPORTED</code></td>
            <td><code>8</code></td>
            <td></td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="LABEL_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:src/lib/fidl_codec/testdata/sys.test.fidl;l=115">LABEL_MAX_LENGTH</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



