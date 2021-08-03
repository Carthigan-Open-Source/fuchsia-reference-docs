<link rel="stylesheet" href="../style.css" />

[TOC]

# fidl.test.llcpp.dirent



## **PROTOCOLS**

## DirEntTestInterface {#DirEntTestInterface}
*Defined in [fidl.test.llcpp.dirent/dirent.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/llcpp_interop_tests/dirent.test.fidl;l=21)*

<p>Test interface implemented by LLCPP, with a manually written server,
since types with more than one level of indirections are not handled by the C binding.</p>


### ConsumeDirectories {#DirEntTestInterface.ConsumeDirectories}

<p>Consume dirents. Empty response. Request may stack-allocate.</p>


#### Request {#DirEntTestInterface.ConsumeDirectories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirEnt'>DirEnt</a>&gt;[3]</code>
            </td>
        </tr></table>


#### Response {#DirEntTestInterface.ConsumeDirectories_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### CountNumDirectories {#DirEntTestInterface.CountNumDirectories}

<p>Iterate over the dirents and return the number of directories within them.</p>


#### Request {#DirEntTestInterface.CountNumDirectories_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirEnt'>DirEnt</a>&gt;[1000]</code>
            </td>
        </tr></table>


#### Response {#DirEntTestInterface.CountNumDirectories_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>num_dir</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr></table>

### OnDirents {#DirEntTestInterface.OnDirents}

<p>Event</p>




#### Response {#DirEntTestInterface.OnDirents_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirEnt'>DirEnt</a>&gt;[1000]</code>
            </td>
        </tr></table>

### OneWayDirents {#DirEntTestInterface.OneWayDirents}

<p>Binding will not wait for response.
But here we send an eventpair which the server will signal upon receipt of message.</p>


#### Request {#DirEntTestInterface.OneWayDirents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirEnt'>DirEnt</a>&gt;[1000]</code>
            </td>
        </tr><tr>
            <td><code>ep</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>



### ReadDir {#DirEntTestInterface.ReadDir}

<p>Return a vector of dirents. Empty request. Response may stack-allocate.</p>


#### Request {#DirEntTestInterface.ReadDir_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#DirEntTestInterface.ReadDir_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dirents</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirEnt'>DirEnt</a>&gt;[3]</code>
            </td>
        </tr></table>



## **STRUCTS**

### DirEnt  {#DirEnt data-text="DirEnt"}
*Defined in [fidl.test.llcpp.dirent/dirent.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/llcpp_interop_tests/dirent.test.fidl;l=11)*

<p>Fake dirent structure to exercise linearization codepaths.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DirEnt.is_dir">
            <td><code>is_dir</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DirEnt.name">
            <td><code>name</code></td>
            <td>
                <code>string[10]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="DirEnt.some_flags">
            <td><code>some_flags</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="SMALL_DIR_VECTOR_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/llcpp_interop_tests/dirent.test.fidl;l=17">SMALL_DIR_VECTOR_SIZE</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="TEST_MAX_PATH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:src/lib/fidl/c/llcpp_interop_tests/dirent.test.fidl;l=8">TEST_MAX_PATH</a></td>
            <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



