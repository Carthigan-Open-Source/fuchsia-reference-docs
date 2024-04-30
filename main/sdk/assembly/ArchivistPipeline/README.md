# ArchivistPipeline

A single archivist pipeline config.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="name">
            <td><code>name</code></td>
            <td><code><a class='link' href="../PipelineType">PipelineType</code></td>
            <td>The name of the pipeline.</td>
            <td></td>
        </tr>
        <tr id="files">
            <td><code>files</code></td>
            <td><code>Vec&lt;Utf8PathBuf&gt;</code></td>
            <td>The files to add to the pipeline. Zero files is not valid.</td>
            <td></td>
        </tr>
</table>
