[TOC]

# fuchsia.ldsvc


## **PROTOCOLS**

## Loader {#Loader}
*Defined in [fuchsia.ldsvc/ldsvc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.ldsvc/ldsvc.fidl;l=18)*

<p>See ///docs/zircon/program_loading.md for a more complete
description of this and related process bootstrapping protocols, and
for specifics about the default global loader service's
interpretation of names, paths, and configurations.</p>

### Clone {#fuchsia.ldsvc/Loader.Clone}

<p>Obtain a new loader service connection.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>loader</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Loader'>Loader</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rv</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Config {#fuchsia.ldsvc/Loader.Config}

<p>The dynamic linker sends a <code>config</code> identifying its load
configuration.  This is intended to affect how later
<code>LoadObject</code> requests decide what particular implementation
file to supply for a given name.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>config</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rv</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Done {#fuchsia.ldsvc/Loader.Done}

<p>Cleanly shutdown the connection to the Loader service.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### LoadObject {#fuchsia.ldsvc/Loader.LoadObject}

<p>The dynamic linker sends <code>object_name</code> and gets back a VMO
handle containing the file.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>object_name</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>rv</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>object</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr></table>



## **STRUCTS**













