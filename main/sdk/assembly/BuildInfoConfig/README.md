# BuildInfoConfig

Configuration options for build info.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="version">
            <td><code>version</code></td>
            <td><code><a class='link' href="../FileRelativePathBuf">FileRelativePathBuf</code></td>
            <td>Path to the version file.</td>
            <td></td>
        </tr>
        <tr id="name">
            <td><code>name</code></td>
            <td><code>string</code></td>
            <td>Name of the product build target.</td>
            <td></td>
        </tr>
        <tr id="minimum_utc_stamp">
            <td><code>minimum_utc_stamp</code></td>
            <td><code><a class='link' href="../FileRelativePathBuf">FileRelativePathBuf</code></td>
            <td>Path to the minimum UTC stamp. TODO(https://fxbug.dev/356621614): Deprecated. This should be removed once all products stop using.</td>
            <td></td>
        </tr>
        <tr id="latest_commit_date">
            <td><code>latest_commit_date</code></td>
            <td><code><a class='link' href="../FileRelativePathBuf">FileRelativePathBuf</code></td>
            <td>Path to the latest commit date.</td>
            <td></td>
        </tr>
        <tr id="jiri_snapshot">
            <td><code>jiri_snapshot</code></td>
            <td><code><a class='link' href="../FileRelativePathBuf">FileRelativePathBuf</code></td>
            <td>Path to the jiri snapshot.</td>
            <td></td>
        </tr>
</table>
