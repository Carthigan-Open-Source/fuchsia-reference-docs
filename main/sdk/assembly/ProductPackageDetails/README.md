# ProductPackageDetails

Describes in more detail a package to add to the assembly.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="manifest">
            <td><code>manifest</code></td>
            <td><code><a class='link' href="../FileRelativePathBuf">FileRelativePathBuf</code></td>
            <td>Path to the package manifest for this package.</td>
            <td></td>
        </tr>
        <tr id="config_data">
            <td><code>config_data</code></td>
            <td><code>vector</code></td>
            <td>Map of config_data entries for this package, from the destination path within the package, to the path where the source file is to be found.</td>
            <td></td>
        </tr>
</table>
