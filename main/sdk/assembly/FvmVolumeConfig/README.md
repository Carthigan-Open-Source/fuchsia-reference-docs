# FvmVolumeConfig

A FVM volume.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="reserved">
            <td><code>reserved</code></td>
            <td><code><a class='link' href="../ReservedFvmVolumeConfig">ReservedFvmVolumeConfig</code></td>
            <td>If specified, bytes will be reserved in the fvm for this product.</td>
            <td></td>
        </tr>
        <tr id="data">
            <td><code>data</code></td>
            <td><code><a class='link' href="../DataFvmVolumeConfig">DataFvmVolumeConfig</code></td>
            <td>Configures the data filesystem which will be used for this product.</td>
            <td>\[object]</td>
        </tr>
        <tr id="blob">
            <td><code>blob</code></td>
            <td><code><a class='link' href="../BlobFvmVolumeConfig">BlobFvmVolumeConfig</code></td>
            <td>Configures the blob filesystem which is built for this product.</td>
            <td>\[object]</td>
        </tr>
</table>
