[TOC]

# fuchsia.io.test


## **PROTOCOLS**

## TestCases {#TestCases}
*Defined in [fuchsia.io.test/io.test.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io-test/io.test.fidl#32)*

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





## **STRUCTS**















