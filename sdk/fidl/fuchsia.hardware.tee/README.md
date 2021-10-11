<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.tee



## **PROTOCOLS**

## DeviceConnector {#DeviceConnector}
*Defined in [fuchsia.hardware.tee/device_connector.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tee/device_connector.fidl;l=10)*

<p>Protocol used by the TEE Manager to proxy requests for TEE access to the driver.</p>


### ConnectToApplication {#DeviceConnector.ConnectToApplication}

<p>Requests an <code>Application</code> connection from the TEE driver while the caller provides a client
channel end to a <code>Provider</code> server that supports the driver on any RPCs.</p>
<p>The sole caller of this should be the TEE Manager.</p>


#### Request {#DeviceConnector.ConnectToApplication_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>application_uuid</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#Uuid'>Uuid</a></code>
            </td>
        </tr><tr>
            <td><code>service_provider</code></td>
            <td>
                <code><a class='link' href='../fuchsia.tee.manager/'>fuchsia.tee.manager</a>/<a class='link' href='../fuchsia.tee.manager/#Provider'>Provider</a>?</code>
            </td>
        </tr><tr>
            <td><code>application_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#Application'>Application</a>&gt;</code>
            </td>
        </tr></table>



### ConnectToDeviceInfo {#DeviceConnector.ConnectToDeviceInfo}

<p>Requests a <code>DeviceInfo</code> connection to the TEE driver to enumerate device info.</p>
<p>The sole caller of this should be the TEE Manager.</p>


#### Request {#DeviceConnector.ConnectToDeviceInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>device_info_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#DeviceInfo'>DeviceInfo</a>&gt;</code>
            </td>
        </tr></table>



## Tee {#Tee}
*Defined in [fuchsia.hardware.tee/tee.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.tee/tee.fidl;l=17)*



### ConnectToApplication {#Tee.ConnectToApplication}

<p>Takes the server end of a FIDL connection that'll serve fuchsia.tee.Application for the
given application_uuid.</p>
<p>If the connection fails, |s| will be a failing status and tee_app_request and
service_provider (if valid) will both be closed.</p>
<p>The service_provider can be ZX_HANDLE_INVALID if the connection won't be used for any
requests that'll result in filesystem requests from the TEE.  If not ZX_HANDLE_INVALID, the
service provider will be used in serving filesystem requests from the TEE.</p>


#### Request {#Tee.ConnectToApplication_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>application_uuid</code></td>
            <td>
                <code><a class='link' href='#Uuid'>Uuid</a></code>
            </td>
        </tr><tr>
            <td><code>tee_app_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr><tr>
            <td><code>service_provider</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>


#### Response {#Tee.ConnectToApplication_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Uuid  {#Uuid data-text="Uuid"}
*Defined in [fuchsia.hardware.tee/tee.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.tee/tee.fidl;l=8)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Uuid.time_low">
            <td><code>time_low</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Uuid.time_mid">
            <td><code>time_mid</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Uuid.time_hi_and_version">
            <td><code>time_hi_and_version</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Uuid.clock_seq_and_node">
            <td><code>clock_seq_and_node</code></td>
            <td>
                <code>uint8[8]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>





## **TABLES**

### CustomThreadConfig  {#CustomThreadConfig data-text="CustomThreadConfig"}


*Defined in [fuchsia.hardware.tee/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tee/metadata.fidl;l=12)*

<p>Used to inform TEE driver about thread pool configuration</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="CustomThreadConfig.role">
            <td>1</td>
            <td><code>role</code></td>
            <td>
                <code>string[2048]</code>
            </td>
            <td><p>Role name for custom thread pool.</p>

</td>
        </tr><tr id="CustomThreadConfig.count">
            <td>2</td>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of threads in the thread pool.</p>

</td>
        </tr><tr id="CustomThreadConfig.trusted_apps">
            <td>3</td>
            <td><code>trusted_apps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.tee/'>fuchsia.tee</a>/<a class='link' href='../fuchsia.tee/#Uuid'>Uuid</a>&gt;[64]</code>
            </td>
            <td><p>List of TA UUIDs which should be assigned to this thread pool.</p>

</td>
        </tr></table>

### TeeMetadata  {#TeeMetadata data-text="TeeMetadata"}


*Defined in [fuchsia.hardware.tee/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tee/metadata.fidl;l=22)*

<p>Passed to the TEE driver in metadata as DEVICE_METADATA_TEE_THREAD_CONFIG</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="TeeMetadata.default_thread_count">
            <td>1</td>
            <td><code>default_thread_count</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of threads in the default pool.</p>

</td>
        </tr><tr id="TeeMetadata.custom_threads">
            <td>2</td>
            <td><code>custom_threads</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#CustomThreadConfig'>CustomThreadConfig</a>&gt;[64]</code>
            </td>
            <td><p>List of custom pool configurations.</p>

</td>
        </tr></table>







## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_NUM_OF_THREAD_POOLS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tee/metadata.fidl;l=9">MAX_NUM_OF_THREAD_POOLS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NUM_OF_TRUSTED_APPS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.tee/metadata.fidl;l=8">MAX_NUM_OF_TRUSTED_APPS</a></td>
            <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



