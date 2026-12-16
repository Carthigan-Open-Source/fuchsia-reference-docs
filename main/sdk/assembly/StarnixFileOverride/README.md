# StarnixFileOverride

no description

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="uid">
            <td><code>uid</code></td>
            <td><code>uint16</code></td>
            <td>UID for the file (optional)</td>
            <td></td>
        </tr>
        <tr id="seclabel">
            <td><code>seclabel</code></td>
            <td><code>\[string]</code></td>
            <td>Security label (SELinux context) for the file (optional)</td>
            <td></td>
        </tr>
        <tr id="operation">
            <td><code>operation</code></td>
            <td><code><a class='link' href="../StarnixFileOperation">StarnixFileOperation</code></td>
            <td>Operation to perform</td>
            <td></td>
        </tr>
        <tr id="mode">
            <td><code>mode</code></td>
            <td><code>uint16</code></td>
            <td>Mode for the file (optional)</td>
            <td></td>
        </tr>
        <tr id="image_name">
            <td><code>image_name</code></td>
            <td><code>string</code></td>
            <td>Name of the image to override files in (e.g. system, vendor, odm)</td>
            <td></td>
        </tr>
        <tr id="gid">
            <td><code>gid</code></td>
            <td><code>uint16</code></td>
            <td>GID for the file (optional)</td>
            <td></td>
        </tr>
        <tr id="file_path">
            <td><code>file_path</code></td>
            <td><code>string</code></td>
            <td>Path to the file in the image (e.g. system/bin/sh)</td>
            <td></td>
        </tr>
</table>
