[TOC]

# fuchsia.io.test


## **PROTOCOLS**

## Io1Harness {#Io1Harness}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#76)*


### GetConfig {#fuchsia.io.test/Io1Harness.GetConfig}

<p>Returns the list of properties of the filesystem.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#Io1Config'>Io1Config</a></code>
            </td>
        </tr></table>

### GetDirectoryWithDirectory {#fuchsia.io.test/Io1Harness.GetDirectoryWithDirectory}

<p>Serves a directory with a single directory inside.</p>
<ul>
<li><code>name</code> the name of the child directory in the root directory.</li>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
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



### GetDirectoryWithEmptyFile {#fuchsia.io.test/Io1Harness.GetDirectoryWithEmptyFile}

<p>Serves a directory with a single file inside.</p>
<ul>
<li><code>name</code> the name of the file in the root directory.</li>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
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



### GetDirectoryWithNestedDirectory {#fuchsia.io.test/Io1Harness.GetDirectoryWithNestedDirectory}

<p>Serves a directory with the following structure:</p>
<p>/                                           &lt;--root directory
/<code>name</code>                                     &lt;--child directory
/<code>name</code>/<code>nested_name</code>                       &lt;--nested child directory</p>
<ul>
<li><code>dirname</code> the name of the child directory in the root directory.</li>
<li><code>nested_dirname</code> the name of the nested child directory in the child
directory.</li>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>nested_name</code></td>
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



### GetDirectoryWithRemoteDirectory {#fuchsia.io.test/Io1Harness.GetDirectoryWithRemoteDirectory}

<p>Serves a directory that holds a child <code>remote_directory</code> with name
<code>dir_name</code>. The <code>directory_request</code> connection to the root directory
has rights defined by <code>flags</code>.
Note: This might not actually be needed for the defined io1 tests, but
still might be useful for future testing if a fs forwards the correct
request to the remote.</p>
<ul>
<li><code>remote_directory</code> the client end of the child remote directory.</li>
<li><code>name</code> the name of the child remote directory in the root directory.</li>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>

#### Request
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



### GetDirectoryWithVmoFile {#fuchsia.io.test/Io1Harness.GetDirectoryWithVmoFile}

<p>Serves a directory with a single vmofile inside.</p>
<ul>
<li><code>name</code> the name of the vmofile in the root directory.</li>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>file</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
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



### GetEmptyDirectory {#fuchsia.io.test/Io1Harness.GetEmptyDirectory}

<p>Serves an empty directory.</p>
<ul>
<li><code>flags</code> the flags the served directory connection has.</li>
<li><code>directory_request</code> the server end of the root directory connection.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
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



## Io1HarnessReceiver {#Io1HarnessReceiver}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#40)*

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
<p>Temporary protocol for child components of the test suite component to
expose their io1 harness protocol to prevent race conditions by just having
the child component expose their protocol.
TODO(fxb/45684): Change this to use ComponentManager events for connections
once available.</p>

### SendIo1Harness {#fuchsia.io.test/Io1HarnessReceiver.SendIo1Harness}

<p>Send Io1Harness to for the test suite to connect to.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>harness</code></td>
            <td>
                <code><a class='link' href='#Io1Harness'>Io1Harness</a></code>
            </td>
        </tr></table>



## Io2Harness {#Io2Harness}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#153)*

<p>Stub harness api for the io2.fidl protocol.
TODO(fxb/46082): Add separate io2 test harness api once we come up with a
good enough set of functions that we have enough flexibility to create
variable directory structures to with explicit permission settings for tests.</p>

### GetEmptyDirectory {#fuchsia.io.test/Io2Harness.GetEmptyDirectory}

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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## Io2HarnessReceiver {#Io2HarnessReceiver}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#51)*

<p>Temporary protocol for child components of the test suite component to
expose their io2 harness protocol to prevent race conditions by just having
the child component expose their protocol.
TODO(fxb/45684): Change this to use ComponentManager events for connections
once available.</p>

### SendIo2Harness {#fuchsia.io.test/Io2HarnessReceiver.SendIo2Harness}

<p>Send Io2Harness to the test suite to connect to.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>harness</code></td>
            <td>
                <code><a class='link' href='#Io2Harness'>Io2Harness</a></code>
            </td>
        </tr></table>





## **STRUCTS**





## **TABLES**

### Io1Config {#Io1Config}


*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#61)*

<p><code>Io1Config</code> lets the test harness modulate the set of expected outcomes and
behaviors validated by the test suite, by declaring specific properties
about the filesystem implementation. For example, setting <a class='link' href='#ImmutableFile'>ImmutableFile</a>
to true informs the test suites that files hosted by this harness do not
support mutation.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>immutable_file</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Files are read-only.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>immutable_dir</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Directories are read-only.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>no_exec</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>The exec rights is not supported.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>no_vmofile</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Vmofiles are not supported.</p>
</td>
        </tr></table>









