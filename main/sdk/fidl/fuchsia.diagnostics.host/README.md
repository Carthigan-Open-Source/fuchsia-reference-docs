<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.diagnostics.host

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 15</span></div>


## **PROTOCOLS**

## ArchiveAccessor {#ArchiveAccessor}
*Defined in [fuchsia.diagnostics.host/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.host/reader.fidl;l=11)*


### StreamDiagnostics {#ArchiveAccessor.StreamDiagnostics}

<p>Creates an iterator over diagnostics data on the system.</p>
<ul>
<li>The iterator may be finite by streaming in SNAPSHOT mode, serving only the
current state of diagnostics data on the system.</li>
<li>The iterator may be infinite by streaming in either SNAPSHOT_THEN_SUBSCRIBE
or SUBSCRIBE mode; the prior first provides iteration over the current state of
the sytem, and then both provide ongoing iteration over newly arriving diagnostics
data.</li>
</ul>
<p><code>stream</code> is a socket that diagnostic records are exposed to the client over.</p>
<p><code>parameters</code> is a [fuchsia.diagnostics/StreamParameter] which
specifies how to configure the stream.</p>
<p>The stream will carry data using the format documented in
[Diagnostics schema][https://fuchsia.dev/fuchsia-src/reference/platform-spec/diagnostics/schema]</p>



#### Request {#ArchiveAccessor.StreamDiagnostics_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>parameters</code></td>
            <td>
                <code><a class='link' href='../fuchsia.diagnostics/'>fuchsia.diagnostics</a>/<a class='link' href='../fuchsia.diagnostics/#StreamParameters'>StreamParameters</a></code>
            </td>
        </tr>
        <tr>
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
        </tr>
</table>


#### Response {#ArchiveAccessor.StreamDiagnostics_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#ArchiveAccessor_StreamDiagnostics_Result'>ArchiveAccessor_StreamDiagnostics_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ArchiveAccessor_StreamDiagnostics_Response  {#ArchiveAccessor_StreamDiagnostics_Response data-text="ArchiveAccessor_StreamDiagnostics_Response"}
*Defined in [fuchsia.diagnostics.host/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.host/reader.fidl;l=33)*

&lt;EMPTY&gt;




## **UNIONS**

### ArchiveAccessor_StreamDiagnostics_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ArchiveAccessor_StreamDiagnostics_Result data-text="ArchiveAccessor_StreamDiagnostics_Result"}
*Defined in [fuchsia.diagnostics.host/reader.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.host/reader.fidl;l=33)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ArchiveAccessor_StreamDiagnostics_Result.response">
<td><h3 id="ArchiveAccessor_StreamDiagnostics_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ArchiveAccessor_StreamDiagnostics_Response'>ArchiveAccessor_StreamDiagnostics_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ArchiveAccessor_StreamDiagnostics_Result.">
<td><h3 id="ArchiveAccessor_StreamDiagnostics_Result." class="add-link hide-from-toc">2</h3></td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr>
        <tr id="ArchiveAccessor_StreamDiagnostics_Result.framework_err">
<td><h3 id="ArchiveAccessor_StreamDiagnostics_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



