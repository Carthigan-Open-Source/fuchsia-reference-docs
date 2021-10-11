<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.io.test



## **PROTOCOLS**

## Io1Harness {#Io1Harness}
*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=127)*



### GetConfig {#Io1Harness.GetConfig}

<p>Returns the list of properties of the filesystem.</p>


#### Request {#Io1Harness.GetConfig_Request}
&lt;EMPTY&gt;


#### Response {#Io1Harness.GetConfig_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Io1Config'>Io1Config</a></code>
            </td>
        </tr></table>

### GetDirectory {#Io1Harness.GetDirectory}

<p>Serves a directory with the given contents.</p>
<p><code>root</code> describes the initial layout of the filesystem that will be
used for the test case. The root directory that is served (returned via
<code>directory_request</code>) will have the equivalent contents, served with the
given <code>flags</code>.</p>


#### Request {#Io1Harness.GetDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>root</code></td>
            <td>
                <code><a class='link' href='#Directory'>Directory</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### GetDirectoryWithRemoteDirectory {#Io1Harness.GetDirectoryWithRemoteDirectory}

<p>Serves a directory that holds a child <code>remote_directory</code> with name
<code>dir_name</code>. The <code>directory_request</code> connection to the root directory
has rights defined by <code>flags</code>.</p>
<ul>
<li><code>remote_directory</code> the client end of the child remote directory.</li>
<li><code>name</code> the name of the child remote directory in the root directory.</li>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>
<p>TODO(fxbug.dev/33880): Add suppport for remote directories to
GetDirectory and then delete this method.</p>


#### Request {#Io1Harness.GetDirectoryWithRemoteDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>remote_directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr><tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



## Io2Harness {#Io2Harness}
*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=169)*

<p>Stub harness api for the io2.fidl protocol.
TODO(fxbug.dev/46082): Add separate io2 test harness api once we come up with a
good enough set of functions that we have enough flexibility to create
variable directory structures to with explicit permission settings for tests.</p>


### GetEmptyDirectory {#Io2Harness.GetEmptyDirectory}

<p>Prepares a test case with an empty directory. The directory metadata
and directory entires should be read-only.</p>
<ul>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>
<p>This connection should have the following rights:</p>
<pre><code> * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.CONNECT'&gt;Rights.CONNECT&lt;/a&gt;.
 * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.ENUMERATE'&gt;Rights.ENUMERATE&lt;/a&gt;.
 * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.TRAVERSE'&gt;Rights.TRAVERSE&lt;/a&gt;.
 * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.READ_BYTES'&gt;Rights.READ_BYTES&lt;/a&gt;.
 * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.WRITE_BYTES'&gt;Rights.WRITE_BYTES&lt;/a&gt;.
 * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.GET_ATTRIBUTES'&gt;Rights.GET_ATTRIBUTES&lt;/a&gt;.
 * &lt;a class='link' href='../fuchsia.io2/'&gt;fuchsia.io2&lt;/a&gt;/&lt;a class='link' href='../fuchsia.io2/#Rights.UPDATE_ATTRIBUTES'&gt;Rights.UPDATE_ATTRIBUTES&lt;/a&gt;.
</code></pre>


#### Request {#Io2Harness.GetEmptyDirectory_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### Directory [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Directory data-text="Directory"}


*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=80)*

<p>Directory entries should support opening with any combination of read/write/execute rights.
If <code>no_admin</code> is false, the admin right should also be supported.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Directory.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Name not required for root directory.</p>

</td>
        </tr><tr id="Directory.entries">
            <td>2</td>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DirectoryEntry'>DirectoryEntry</a>&gt;</code>
            </td>
            <td><p>Nullable to sidestep recursion rules. Don't actually supply nulls.</p>

</td>
        </tr></table>

### ExecutableFile  {#ExecutableFile data-text="ExecutableFile"}


*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=115)*

<p>Adds an executable file that supports opening as readable + executable. The file has a non-zero
size, but the contents are otherwise unspecified.</p>
<p>Enabled by setting <code>no_execfile</code> to false. If enabled, <code>no_get_buffer</code> should also be false.</p>
<p>As the conformance tests verify W^X enforcement, attempting to open an ExecFile as writable
should fail with ACCESS_DENIED. If writable pseudofiles are required, use File/VmoFile instead.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ExecutableFile.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>

### File  {#File data-text="File"}


*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=92)*

<p>File object which supports reading, and if <code>immutable_file</code> is false, also supports writing.</p>
<p>As the conformance tests verify W^X enforcement, attempting to open a File object as executable
should fail with ACCESS_DENIED. If executable files are required, use ExecFile.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="File.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="File.contents">
            <td>2</td>
            <td><code>contents</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### Io1Config  {#Io1Config data-text="Io1Config"}


*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=38)*

<p>Conformance test harnesses will implement this protocol to setup its
associated filesystem servers with the described directory layout,
allowing their implementation of <code>fuchsia.io</code> and <code>fuchsia.io2</code> protocols
to be verified by a common test suite.</p>
<p>Different test cases will not interact with one another during the
conformance test, and only one test case will be active at a time per
tested filesystem. So it is possible to host all cases as different
sub-directories under a common filesystem instance, to simplify the
lifecycle and implementation.</p>
<p>If a test case has mutable bits, each method call should be implemented
to obtain the directory in its original state. In other words, repeated
test case set up should &quot;as-if&quot; yield new directories.</p>
<p>See <code>src/storage/conformance/README.md</code> for an overview of io conformance
testing.</p>
<p><code>Io1Config</code> lets the test harness modulate the set of expected outcomes and
behaviors validated by the test suite, by declaring specific properties
about the filesystem implementation. For example, setting <a class='link' href='#ImmutableFile'>ImmutableFile</a>
to true informs the test suites that files hosted by this harness do not
support mutation.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Io1Config.immutable_file">
            <td>1</td>
            <td><code>immutable_file</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Files are read-only.</p>

</td>
        </tr><tr id="Io1Config.immutable_dir">
            <td>2</td>
            <td><code>immutable_dir</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Directories are read-only.</p>

</td>
        </tr><tr id="Io1Config.no_execfile">
            <td>3</td>
            <td><code>no_execfile</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>ExecFile objects are not supported.</p>

</td>
        </tr><tr id="Io1Config.no_vmofile">
            <td>4</td>
            <td><code>no_vmofile</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>VmoFile objects are not supported.</p>

</td>
        </tr><tr id="Io1Config.no_remote_dir">
            <td>5</td>
            <td><code>no_remote_dir</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Remote directories are not supported.</p>

</td>
        </tr><tr id="Io1Config.no_admin">
            <td>6</td>
            <td><code>no_admin</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The admin right is not supported.</p>

</td>
        </tr><tr id="Io1Config.no_get_buffer">
            <td>7</td>
            <td><code>no_get_buffer</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The GetBuffer method is not supported.</p>

</td>
        </tr><tr id="Io1Config.no_rename">
            <td>8</td>
            <td><code>no_rename</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The Rename method is not supported.</p>

</td>
        </tr><tr id="Io1Config.no_link">
            <td>9</td>
            <td><code>no_link</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The Link and Unlink methods are not supported.</p>

</td>
        </tr><tr id="Io1Config.no_set_attr">
            <td>10</td>
            <td><code>no_set_attr</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The SetAttr method is not supported.</p>

</td>
        </tr><tr id="Io1Config.no_get_token">
            <td>11</td>
            <td><code>no_get_token</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The GetToken method is not supported.</p>

</td>
        </tr><tr id="Io1Config.non_conformant_path_handling">
            <td>12</td>
            <td><code>non_conformant_path_handling</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Path handling does not conform to in-tree behavior.
TODO(fxbug.dev/82672): Ensure all libraries are conformant and remove this option.
Currently the only non-conformant implementation being tested is the SDK VFS.</p>

</td>
        </tr></table>

### VmoFile [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#VmoFile data-text="VmoFile"}


*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=103)*

<p>Vmo-backed file object which supports opening as readable + writable.</p>
<p>Enabled via the <code>no_vmofile</code> configuration option.</p>
<p>As the conformance tests verify W^X enforcement, attempting to open a VmoFile as executable
should fail with ACCESS_DENIED. If executable pseudofiles are required, use ExecFile.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="VmoFile.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr><tr id="VmoFile.buffer">
            <td>2</td>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### DirectoryEntry [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#DirectoryEntry data-text="DirectoryEntry"}
*Defined in [fuchsia.io.test/io.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.io.test/io.test.fidl;l=119)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="DirectoryEntry.directory">
            <td>1</td>
            <td><code>directory</code></td>
            <td>
                <code><a class='link' href='#Directory'>Directory</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryEntry.file">
            <td>2</td>
            <td><code>file</code></td>
            <td>
                <code><a class='link' href='#File'>File</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryEntry.vmo_file">
            <td>3</td>
            <td><code>vmo_file</code></td>
            <td>
                <code><a class='link' href='#VmoFile'>VmoFile</a></code>
            </td>
            <td>
</td>
        </tr><tr id="DirectoryEntry.exec_file">
            <td>4</td>
            <td><code>exec_file</code></td>
            <td>
                <code><a class='link' href='#ExecutableFile'>ExecutableFile</a></code>
            </td>
            <td>
</td>
        </tr></table>







