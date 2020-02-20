[TOC]

# fuchsia.io.test


## **PROTOCOLS**

## TestCases {#TestCases}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#36)*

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
testing.
TODO(tianruichen): Remove these TestCases in favor of separate io1 and
io2 harnesses such as Io1TestHarness listed below. This old model should not
be used.</p>

### GetEmptyDirectory {#GetEmptyDirectory}

<p>Prepares a test case with an empty directory. The directory metadata
and directory entires should be read-only.</p>
<ul>
<li>
<p><code>directory_request</code> the server end of the root directory connection.</p>
<p>In io v1 mode, this connection should have the following rights:</p>
<ul>
<li><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OPEN_RIGHT_READABLE'>OPEN_RIGHT_READABLE</a>.</li>
<li><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OPEN_RIGHT_WRITABLE'>OPEN_RIGHT_WRITABLE</a>.</li>
</ul>
<p>In io v2 mode, this connection should have the following rights:</p>
<ul>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.CONNECT'>Rights.CONNECT</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.ENUMERATE'>Rights.ENUMERATE</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.TRAVERSE'>Rights.TRAVERSE</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.READ_BYTES'>Rights.READ_BYTES</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a>.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



### GetDirectoryWithVmoFile {#GetDirectoryWithVmoFile}

<p>Prepares a test case with a directory containing a single vmo file.
The directory metadata and directory entires should be read-only.
The directory layout is:</p>
<pre><code>/           --&gt; root
/vmo_file   --&gt; a read-only VMO file backed by the `buffer` parameter.
</code></pre>
<ul>
<li>
<p><code>buffer</code> the buffer object backing the <code>vmo_file</code> node.</p>
</li>
<li>
<p><code>directory_request</code> the server end of the root directory connection.</p>
<p>In io v1 mode, this connection should have the following rights:</p>
<ul>
<li><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OPEN_RIGHT_READABLE'>OPEN_RIGHT_READABLE</a>.</li>
<li><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OPEN_RIGHT_WRITABLE'>OPEN_RIGHT_WRITABLE</a>.</li>
</ul>
<p>In io v2 mode, this connection should have the following rights:</p>
<ul>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.CONNECT'>Rights.CONNECT</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.ENUMERATE'>Rights.ENUMERATE</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.TRAVERSE'>Rights.TRAVERSE</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.READ_BYTES'>Rights.READ_BYTES</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.WRITE_BYTES'>Rights.WRITE_BYTES</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.GET_ATTRIBUTES'>Rights.GET_ATTRIBUTES</a>.</li>
<li><a class='link' href='../fuchsia.io2/'>fuchsia.io2</a>/<a class='link' href='../fuchsia.io2/#Rights.UPDATE_ATTRIBUTES'>Rights.UPDATE_ATTRIBUTES</a>.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr></table>



## HarnessReceiver {#HarnessReceiver}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#106)*

<p>Temporary protocol for child components of test component to expose their
harness protocol to prevent race conditions by just having the child
component expose their protocol.
TODO(fxb/45684): Change this to use ComponentManager events for connections
once available.</p>

### SendIo1Harness {#SendIo1Harness}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>harness</code></td>
            <td>
                <code><a class='link' href='#Io1TestHarness'>Io1TestHarness</a></code>
            </td>
        </tr></table>



## Io1TestHarness {#Io1TestHarness}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.io.test/io.test.fidl#117)*

<p>Copy of TestCases to allow testing adding additional protocols without
affecting existing users of TestCases
TODO(fxb/45610): Merge this and the above test cases once we come up with a
good enough set of functions that we have enough flexibility to create
variable directory structures to test.</p>

### GetEmptyDirectory {#GetEmptyDirectory}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>directory_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### GetDirectoryWithVmoFile {#GetDirectoryWithVmoFile}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>



### GetDirectoryWithRemoteDirectory {#GetDirectoryWithRemoteDirectory}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>remote_directory</code></td>
            <td>
                <code><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>





## **STRUCTS**















