<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.storage.ext4



## **PROTOCOLS**

## Server {#Server}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=194)*



### MountVmo {#Server.MountVmo}

<p>Read the VMO content as an Ext4 image and return a channel to the
root of the mounted file system.</p>
<ul>
<li>request <code>source</code> is an Ext4 image to be served over the <code>root</code>
connection.</li>
<li>request <code>flags</code> is the same flags you can pass to
<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory.Open'>Directory.Open</a> call.  In particular
<a class='link' href='#OPEN_FLAG_DESCRIBE'>OPEN_FLAG_DESCRIBE</a> can be used to report mount errors.
Note that <a class='link' href='#MountVmoError'>MountVmoError</a> will contain a better
description of any error that may occur at the mount
time.</li>
<li>request <code>root</code> is the server end of a connection that will be
serving the root of the mounted image.</li>
</ul>
<ul>
<li>result <code>result</code> In case we could parse the image far enough to
read the root directory <a class='link' href='#MountVmoResult.success'>MountVmoResult.success</a> will be
returned.  Note that you may pipeline requests to the
<code>root</code> connection even before received a response.  In
case of an error one of the other values will be returned
and the <code>root</code> connection will be closed.</li>
</ul>


#### Request {#Server.MountVmo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>source</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>root</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#Server.MountVmo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MountVmoResult'>MountVmoResult</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BadDirectory  {#BadDirectory data-text="BadDirectory"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=117)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BadDirectory.path">
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path of directory.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BadEntryType  {#BadEntryType data-text="BadEntryType"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=90)*

<p>Directory entry has bad type value.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BadEntryType.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Type value.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BadFile  {#BadFile data-text="BadFile"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=112)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BadFile.path">
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path of file.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BannedFeatureIncompat  {#BannedFeatureIncompat data-text="BannedFeatureIncompat"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=96)*

<p>Feature Incompatible flag has banned flags.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BannedFeatureIncompat.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Bitwise flags that are banned.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BlockNumberOutOfBounds  {#BlockNumberOutOfBounds data-text="BlockNumberOutOfBounds"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=27)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockNumberOutOfBounds.block_number">
            <td><code>block_number</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Block number.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### BlockSizeInvalid  {#BlockSizeInvalid data-text="BlockSizeInvalid"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=32)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlockSizeInvalid.block_size">
            <td><code>block_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Block size.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DirEntry2NonUtf8  {#DirEntry2NonUtf8 data-text="DirEntry2NonUtf8"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=73)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DirEntry2NonUtf8.data">
            <td><code>data</code></td>
            <td>
                <code>vector&lt;uint8&gt;[255]</code>
            </td>
            <td><p>Data that was unable to be converted into UTF-8.
Limiting to 255 to match with the max filename length.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ExtentUnexpectedLength  {#ExtentUnexpectedLength data-text="ExtentUnexpectedLength"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=61)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ExtentUnexpectedLength.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size received.</p>

</td>
            <td>No default</td>
        </tr><tr id="ExtentUnexpectedLength.expected">
            <td><code>expected</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size expected.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Incompatible  {#Incompatible data-text="Incompatible"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=107)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Incompatible.msg">
            <td><code>msg</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Message stating what is wrong.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidAddress  {#InvalidAddress data-text="InvalidAddress"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=136)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidAddress.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr><tr id="InvalidAddress.direction">
            <td><code>direction</code></td>
            <td>
                <code><a class='link' href='#OutOfBoundsDirection'>OutOfBoundsDirection</a></code>
            </td>
            <td><p>Direction of out of bounds.</p>

</td>
            <td>No default</td>
        </tr><tr id="InvalidAddress.bound">
            <td><code>bound</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Boundary that was exceeded.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidBlockGroupDesc  {#InvalidBlockGroupDesc data-text="InvalidBlockGroupDesc"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=37)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidBlockGroupDesc.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidDirEntry2  {#InvalidDirEntry2 data-text="InvalidDirEntry2"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=68)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidDirEntry2.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidExtent  {#InvalidExtent data-text="InvalidExtent"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=56)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidExtent.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidExtentHeader  {#InvalidExtentHeader data-text="InvalidExtentHeader"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=47)*




&lt;EMPTY&gt;

### InvalidExtentHeaderMagic  {#InvalidExtentHeaderMagic data-text="InvalidExtentHeaderMagic"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=51)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidExtentHeaderMagic.value">
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Magic number.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidINode  {#InvalidINode data-text="InvalidINode"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=42)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidINode.inode_number">
            <td><code>inode_number</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>INode number.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidInputPath  {#InvalidInputPath data-text="InvalidInputPath"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=79)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidInputPath.path">
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Not implemented. Will be empty string.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidSuperBlock  {#InvalidSuperBlock data-text="InvalidSuperBlock"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=17)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidSuperBlock.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### InvalidSuperBlockMagic  {#InvalidSuperBlockMagic data-text="InvalidSuperBlockMagic"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=22)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InvalidSuperBlockMagic.value">
            <td><code>value</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Magic number.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### PathNotFound  {#PathNotFound data-text="PathNotFound"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=84)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PathNotFound.path">
            <td><code>path</code></td>
            <td>
                <code>string[1024]</code>
            </td>
            <td><p>Path given.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ReaderOutOfBounds  {#ReaderOutOfBounds data-text="ReaderOutOfBounds"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=129)*

<p>Use <code>InvalidAddress</code> instead.</p>
<p><b>DEPRECATED </b></p>


<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReaderOutOfBounds.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr><tr id="ReaderOutOfBounds.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Size of image.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### ReaderReadError  {#ReaderReadError data-text="ReaderReadError"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=122)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReaderReadError.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Byte position in filesystem image.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### RequiredFeatureIncompat  {#RequiredFeatureIncompat data-text="RequiredFeatureIncompat"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=102)*

<p>Feature Incompatible flag has missing flags.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RequiredFeatureIncompat.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Bitwise flags that are missing.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Success  {#Success data-text="Success"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=15)*




&lt;EMPTY&gt;



## **ENUMS**

### OutOfBoundsDirection [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#OutOfBoundsDirection}
Type: <code>uint32</code>

*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=10)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="OutOfBoundsDirection.BELOW">
            <td><code>BELOW</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="OutOfBoundsDirection.ABOVE">
            <td><code>ABOVE</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### MountVmoResult [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MountVmoResult data-text="MountVmoResult"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=177)*

<p>Result of an <a class='link' href='#Ext4Server.MountVmo'>Ext4Server.MountVmo</a> call.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="MountVmoResult.success">
            <td>1</td>
            <td><code>success</code></td>
            <td>
                <code><a class='link' href='#Success'>Success</a></code>
            </td>
            <td><p>The server has managed to read the image far enough to load the
root directory and none of the early validation checks have failed.</p>

</td>
        </tr><tr id="MountVmoResult.vmo_read_failure">
            <td>2</td>
            <td><code>vmo_read_failure</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Error reading the VMO.</p>

</td>
        </tr><tr id="MountVmoResult.parse_error">
            <td>3</td>
            <td><code>parse_error</code></td>
            <td>
                <code><a class='link' href='#ParseError'>ParseError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ParseError [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ParseError data-text="ParseError"}
*Defined in [fuchsia.storage.ext4/ext4_readonly.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/ext4/server/fidl/ext4_readonly.fidl;l=147)*

<p>Sub-result of an <a class='link' href='#Ext4Server.MountVmo'>Ext4Server.MountVmo</a> call denoting the actual error
that occurred in the reader.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="ParseError.invalid_super_block">
            <td>1</td>
            <td><code>invalid_super_block</code></td>
            <td>
                <code><a class='link' href='#InvalidSuperBlock'>InvalidSuperBlock</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_super_block_magic">
            <td>2</td>
            <td><code>invalid_super_block_magic</code></td>
            <td>
                <code><a class='link' href='#InvalidSuperBlockMagic'>InvalidSuperBlockMagic</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.block_number_out_of_bounds">
            <td>3</td>
            <td><code>block_number_out_of_bounds</code></td>
            <td>
                <code><a class='link' href='#BlockNumberOutOfBounds'>BlockNumberOutOfBounds</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.block_size_invalid">
            <td>4</td>
            <td><code>block_size_invalid</code></td>
            <td>
                <code><a class='link' href='#BlockSizeInvalid'>BlockSizeInvalid</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_block_group_desc">
            <td>5</td>
            <td><code>invalid_block_group_desc</code></td>
            <td>
                <code><a class='link' href='#InvalidBlockGroupDesc'>InvalidBlockGroupDesc</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_inode">
            <td>6</td>
            <td><code>invalid_inode</code></td>
            <td>
                <code><a class='link' href='#InvalidINode'>InvalidINode</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_extent_header">
            <td>7</td>
            <td><code>invalid_extent_header</code></td>
            <td>
                <code><a class='link' href='#InvalidExtentHeader'>InvalidExtentHeader</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_extent_header_magic">
            <td>8</td>
            <td><code>invalid_extent_header_magic</code></td>
            <td>
                <code><a class='link' href='#InvalidExtentHeaderMagic'>InvalidExtentHeaderMagic</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_extent">
            <td>9</td>
            <td><code>invalid_extent</code></td>
            <td>
                <code><a class='link' href='#InvalidExtent'>InvalidExtent</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.extent_unexpected_length">
            <td>10</td>
            <td><code>extent_unexpected_length</code></td>
            <td>
                <code><a class='link' href='#ExtentUnexpectedLength'>ExtentUnexpectedLength</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_dir_entry_2">
            <td>11</td>
            <td><code>invalid_dir_entry_2</code></td>
            <td>
                <code><a class='link' href='#InvalidDirEntry2'>InvalidDirEntry2</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.dir_entry_2_non_utf8">
            <td>12</td>
            <td><code>dir_entry_2_non_utf8</code></td>
            <td>
                <code><a class='link' href='#DirEntry2NonUtf8'>DirEntry2NonUtf8</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_input_path">
            <td>13</td>
            <td><code>invalid_input_path</code></td>
            <td>
                <code><a class='link' href='#InvalidInputPath'>InvalidInputPath</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.path_not_found">
            <td>14</td>
            <td><code>path_not_found</code></td>
            <td>
                <code><a class='link' href='#PathNotFound'>PathNotFound</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.bad_entry_type">
            <td>15</td>
            <td><code>bad_entry_type</code></td>
            <td>
                <code><a class='link' href='#BadEntryType'>BadEntryType</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.incompatible">
            <td>16</td>
            <td><code>incompatible</code></td>
            <td>
                <code><a class='link' href='#Incompatible'>Incompatible</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.bad_file">
            <td>17</td>
            <td><code>bad_file</code></td>
            <td>
                <code><a class='link' href='#BadFile'>BadFile</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.bad_directory">
            <td>18</td>
            <td><code>bad_directory</code></td>
            <td>
                <code><a class='link' href='#BadDirectory'>BadDirectory</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.reader_read_error">
            <td>19</td>
            <td><code>reader_read_error</code></td>
            <td>
                <code><a class='link' href='#ReaderReadError'>ReaderReadError</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.reader_out_of_bounds">
            <td>20</td>
            <td><code>reader_out_of_bounds</code></td>
            <td>
                <code><a class='link' href='#ReaderOutOfBounds'>ReaderOutOfBounds</a></code>
            </td>
            <td><p><b>DEPRECATED </b></p>
</td>
        </tr><tr id="ParseError.required_feature_incompat">
            <td>21</td>
            <td><code>required_feature_incompat</code></td>
            <td>
                <code><a class='link' href='#RequiredFeatureIncompat'>RequiredFeatureIncompat</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.banned_feature_incompat">
            <td>22</td>
            <td><code>banned_feature_incompat</code></td>
            <td>
                <code><a class='link' href='#BannedFeatureIncompat'>BannedFeatureIncompat</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ParseError.invalid_address">
            <td>23</td>
            <td><code>invalid_address</code></td>
            <td>
                <code><a class='link' href='#InvalidAddress'>InvalidAddress</a></code>
            </td>
            <td>
</td>
        </tr></table>







