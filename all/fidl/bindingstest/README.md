[TOC]

# bindingstest


## **PROTOCOLS**

## EthernetDevice {#EthernetDevice}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#308)*


## Test1 {#Test1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#215)*


### Echo {#bindingstest/Test1.Echo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>in</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>out</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### EchoHandleRights {#bindingstest/Test1.EchoHandleRights}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;port&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rights</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### EmptyResponse {#bindingstest/Test1.EmptyResponse}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NoResponse {#bindingstest/Test1.NoResponse}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Surprise {#bindingstest/Test1.Surprise}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## **STRUCTS**

### EmptyStruct {#EmptyStruct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#116)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### HandleRightsSubtypeTestStruct {#HandleRightsSubtypeTestStruct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#349)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>vector&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Int64Struct {#Int64Struct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#283)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InterfaceConfig {#InterfaceConfig}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#311)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>ip_address_config</code></td>
            <td>
                <code><a class='link' href='#IpAddressConfig'>IpAddressConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PlainHandleTestStruct {#PlainHandleTestStruct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#355)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### StrictXUnion1Struct {#StrictXUnion1Struct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#189)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#StrictXUnion1'>StrictXUnion1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestAddEthernetDeviceRequest {#TestAddEthernetDeviceRequest}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#321)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>topological_path</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#InterfaceConfig'>InterfaceConfig</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#EthernetDevice'>EthernetDevice</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestAlignment1 {#TestAlignment1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>z</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestAlignment2 {#TestAlignment2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>e</code></td>
            <td>
                <code>int8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>f</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>g</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>h</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>i</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestArray1 {#TestArray1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8[5]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestArray2 {#TestArray2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>float32[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestArray3 {#TestArray3}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>uint16[3]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestArray4 {#TestArray4}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#65)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>bool[9]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFloat1 {#TestFloat1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFloat2 {#TestFloat2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#39)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFloat3 {#TestFloat3}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFuchsiaIoReadAtResponse {#TestFuchsiaIoReadAtResponse}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#291)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFuchsiaIoWriteAtRequest {#TestFuchsiaIoWriteAtRequest}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#296)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[8192]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestFuchsiaPosixSocketSendMsgRequest {#TestFuchsiaPosixSocketSendMsgRequest}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#301)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>sockaddr</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>data</code></td>
            <td>
                <code>vector&lt;vector&lt;uint8&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>control</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestHandle1 {#TestHandle1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#203)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>handle&lt;handle&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestHandle2 {#TestHandle2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#210)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>vector&lt;handle&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>vector&lt;vmo&gt;[1]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestInterface1 {#TestInterface1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#225)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Test1'>Test1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#Test1'>Test1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Test1'>Test1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Test1'>Test1</a>&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestNewerSimpleTable {#TestNewerSimpleTable}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#267)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#NewerSimpleTable'>NewerSimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestOlderSimpleTable {#TestOlderSimpleTable}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#251)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#OlderSimpleTable'>OlderSimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestOptStringWithBound {#TestOptStringWithBound}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#87)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>string[8]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestPackageResolverResolveRequest {#TestPackageResolverResolveRequest}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#327)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>package_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>update_policy</code></td>
            <td>
                <code><a class='link' href='#UpdatePolicy'>UpdatePolicy</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='#EthernetDevice'>EthernetDevice</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestSimple {#TestSimple}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestSimpleBool {#TestSimpleBool}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>x</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestSimpleTable {#TestSimpleTable}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#240)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStrictXUnion1 {#TestStrictXUnion1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#193)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#StrictXUnion1'>StrictXUnion1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#StrictXUnion1'>StrictXUnion1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStrictXUnion2 {#TestStrictXUnion2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#198)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StrictXUnion1'>StrictXUnion1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#StrictXUnion1'>StrictXUnion1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestString1 {#TestString1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#69)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestString2 {#TestString2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#74)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestString3 {#TestString3}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#78)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStringWithBound {#TestStringWithBound}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>string[8]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStruct1 {#TestStruct1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#104)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#TestSimple'>TestSimple</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#TestSimple'>TestSimple</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestStruct2 {#TestStruct2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#TestArray1'>TestArray1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#TestFloat1'>TestFloat1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code><a class='link' href='#TestVector1'>TestVector1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code><a class='link' href='#TestString1'>TestString1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestUcharEnumVec {#TestUcharEnumVec}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#345)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>values</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TestUcharEnum'>TestUcharEnum</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestUnion1 {#TestUnion1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#125)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#Union1'>Union1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#Union1'>Union1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestUnion2 {#TestUnion2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#130)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Union1'>Union1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Union1'>Union1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestVector1 {#TestVector1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#91)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>vector&lt;int8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>vector&lt;int16&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>vector&lt;int32&gt;[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>vector&lt;int64&gt;[2]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestVector2 {#TestVector2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#98)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>vector&lt;vector&lt;int8&gt;&gt;[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>c</code></td>
            <td>
                <code>vector&lt;vector&lt;string&gt;&gt;[2]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestWithTableAndInt {#TestWithTableAndInt}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#271)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#SimpleTable'>SimpleTable</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>foo</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestXUnion1 {#TestXUnion1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#173)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code><a class='link' href='#XUnion1'>XUnion1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#XUnion1'>XUnion1</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TestXUnion2 {#TestXUnion2}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#178)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#XUnion1'>XUnion1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#XUnion1'>XUnion1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UnionInsideUnionStruct {#UnionInsideUnionStruct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#160)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#UnionInsideUnion'>UnionInsideUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UpdatePolicy {#UpdatePolicy}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#334)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>fetch_if_absent</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>allow_old_versions</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### XUnion1AsUnionStruct {#XUnion1AsUnionStruct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#151)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xuau</code></td>
            <td>
                <code><a class='link' href='#XUnion1AsUnion'>XUnion1AsUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### XUnion1Struct {#XUnion1Struct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#141)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>xu</code></td>
            <td>
                <code><a class='link' href='#XUnion1'>XUnion1</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### XUnionInsideXUnionStruct {#XUnionInsideXUnionStruct}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#169)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>u</code></td>
            <td>
                <code><a class='link' href='#XUnionInsideXUnion'>XUnionInsideXUnion</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### TestUcharEnum {#TestUcharEnum}
Type: <code>uint8</code>

*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#339)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>UcharEnum1</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>UcharEnum2</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### NewerSimpleTable {#NewerSimpleTable}


*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#257)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>6</td>
            <td><code>z</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>7</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### OlderSimpleTable {#OlderSimpleTable}


*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#246)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr></table>

### SimpleTable {#SimpleTable}


*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#232)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>x</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>4</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr>
            <td>5</td>
            <td><code>y</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### IpAddressConfig {#IpAddressConfig}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#316)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>padding_size_24_align_4</code></td>
            <td>
                <code>uint32[6]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>dhcp</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr></table>

### SimpleUnion {#SimpleUnion}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#276)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>i32</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>i64</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='#Int64Struct'>Int64Struct</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>str</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### StrictXUnion1 {#StrictXUnion1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#183)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#TestSimple'>TestSimple</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr></table>

### Union1 {#Union1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#119)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#TestSimple'>TestSimple</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr></table>

### UnionInsideUnion {#UnionInsideUnion}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#155)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#XUnion1AsUnion'>XUnion1AsUnion</a></code>
            </td>
            <td></td>
        </tr></table>

### XUnion1 {#XUnion1}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#135)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#TestSimple'>TestSimple</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr></table>

### XUnion1AsUnion {#XUnion1AsUnion}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#145)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>int8[3]</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#TestSimple'>TestSimple</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>d</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr></table>

### XUnionInsideXUnion {#XUnionInsideXUnion}
*Defined in [bindingstest/test.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#164)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>a</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code><a class='link' href='#XUnion1'>XUnion1</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="kMaxBuf">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/third_party/go/src/syscall/zx/fidl/bindingstest/test.test.fidl#289">kMaxBuf</a></td>
            <td>
                    <code>8192</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    
</table>



