# TrustedApp

A configuration for a component which depends on TEE-based protocols. Examples include components which implement DRM, or authentication services.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="guids">
            <td><code>guids</code></td>
            <td><code>vector</code></td>
            <td>GUIDs which of the form fuchsia.tee.Application.{GUID} will match a protocol provided by the TEE.</td>
            <td></td>
        </tr>
        <tr id="component_url">
            <td><code>component_url</code></td>
            <td><code>string</code></td>
            <td>The URL of the component.</td>
            <td></td>
        </tr>
        <tr id="capabilities">
            <td><code>capabilities</code></td>
            <td><code>vector</code></td>
            <td>Capabilities provided by this component which should be routed to the rest of the system.</td>
            <td></td>
        </tr>
        <tr id="additional_required_protocols">
            <td><code>additional_required_protocols</code></td>
            <td><code>vector</code></td>
            <td>Additional protocols which are required for this component to work, and which will be routed from &#x27;parent&#x27;</td>
            <td></td>
        </tr>
</table>
