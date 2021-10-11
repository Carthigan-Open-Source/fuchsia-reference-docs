<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.blobfs.internal



## **PROTOCOLS**

## DecompressorCreator {#DecompressorCreator}
*Defined in [fuchsia.blobfs.internal/decompressor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/blobfs/compression/decompressor_sandbox/decompressor.fidl;l=51)*



### Create {#DecompressorCreator.Create}

<p>Takes the server end of a fifo for <code>DecompressRangeRequest</code> objects to
handle requests and put <code>DecopmressRangeResponse</code> responses on. Data
for requests is read from <code>compressed_vmo</code> and results written to
<code>decompressed_vmo</code>.</p>


#### Request {#DecompressorCreator.Create_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>server_end</code></td>
            <td>
                <code>handle&lt;fifo&gt;</code>
            </td>
        </tr><tr>
            <td><code>compressed_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr><tr>
            <td><code>decompressed_vmo</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response {#DecompressorCreator.Create_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### DecompressRequest  {#DecompressRequest data-text="DecompressRequest"}
*Defined in [fuchsia.blobfs.internal/decompressor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/blobfs/compression/decompressor_sandbox/decompressor.fidl;l=29)*

<p>A request sent to the decompressor.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DecompressRequest.decompressed">
            <td><code>decompressed</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>The bytes where the decompressed result will be placed.</p>

</td>
            <td>No default</td>
        </tr><tr id="DecompressRequest.compressed">
            <td><code>compressed</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>The bytes from the compressed input to extract from.</p>

</td>
            <td>No default</td>
        </tr><tr id="DecompressRequest.algorithm">
            <td><code>algorithm</code></td>
            <td>
                <code><a class='link' href='#CompressionAlgorithm'>CompressionAlgorithm</a></code>
            </td>
            <td><p>Algorithm to use for decompression.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### DecompressResponse  {#DecompressResponse data-text="DecompressResponse"}
*Defined in [fuchsia.blobfs.internal/decompressor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/blobfs/compression/decompressor_sandbox/decompressor.fidl;l=40)*

<p>A response from the decompressor after handling a <code>DecompressRangeRequest</code>.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="DecompressResponse.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Decompressed size in bytes.</p>

</td>
            <td>No default</td>
        </tr><tr id="DecompressResponse.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td><p>Operation status.</p>

</td>
            <td>No default</td>
        </tr><tr id="DecompressResponse.reserved">
            <td><code>reserved</code></td>
            <td>
                <code>int8[24]</code>
            </td>
            <td><p>Padding out to the same length as <code>DecompressRangeRequest</code>. Values must be zero.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Range  {#Range data-text="Range"}
*Defined in [fuchsia.blobfs.internal/decompressor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/blobfs/compression/decompressor_sandbox/decompressor.fidl;l=21)*

<p>A range of bytes.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Range.offset">
            <td><code>offset</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Offset in bytes from the start of the VMO.</p>

</td>
            <td>No default</td>
        </tr><tr id="Range.size">
            <td><code>size</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>The number of bytes starting at the offset.</p>

</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### CompressionAlgorithm [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#CompressionAlgorithm}
Type: <code>uint32</code>

*Defined in [fuchsia.blobfs.internal/decompressor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/storage/blobfs/compression/decompressor_sandbox/decompressor.fidl;l=9)*

<p>Used to transport the Blobfs CompressionAlgorithm enum.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="CompressionAlgorithm.UNCOMPRESSED">
            <td><code>UNCOMPRESSED</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="CompressionAlgorithm.LZ4">
            <td><code>LZ4</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="CompressionAlgorithm.ZSTD">
            <td><code>ZSTD</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="CompressionAlgorithm.ZSTD_SEEKABLE">
            <td><code>ZSTD_SEEKABLE</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="CompressionAlgorithm.CHUNKED">
            <td><code>CHUNKED</code></td>
            <td><code>5</code></td>
            <td><p>For decompressing an entire chunked archive from start to finish.</p>

</td>
        </tr><tr id="CompressionAlgorithm.CHUNKED_PARTIAL">
            <td><code>CHUNKED_PARTIAL</code></td>
            <td><code>6</code></td>
            <td><p>Used for decompressing only part of a chunked archive.</p>

</td>
        </tr></table>











