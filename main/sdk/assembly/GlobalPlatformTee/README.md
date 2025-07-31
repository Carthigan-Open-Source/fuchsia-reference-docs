# GlobalPlatformTee

Configuration of platform-provided TEE stack.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="clients">
            <td><code>clients</code></td>
            <td><code>vector</code></td>
            <td>Components which depend on trusted applications running in the TEE.

*NOTE*: This configuration parameter replaces `ProductSettings::tee_clients`.</td>
            <td></td>
        </tr>
</table>
