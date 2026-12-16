# GlobalPlatformTeeClient

A configuration for a component which depends on TEE-based protocols.
Examples include components which implement DRM, or authentication services.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="sibling_capabilities">
            <td><code>sibling_capabilities</code></td>
            <td><code>vector</code></td>
            <td>Capabilities provided by this component that are ONLY routed to sibling TEE
clients in the tee-clients realm, and NEVER exposed to parent or the
tee-client-capabilities dictionary.</td>
            <td></td>
        </tr>
        <tr id="guids">
            <td><code>guids</code></td>
            <td><code>vector</code></td>
            <td>GUIDs which of the form fuchsia.tee.Application.&#123;GUID&#125; will match a
protocol provided by the TEE.</td>
            <td></td>
        </tr>
        <tr id="config_data">
            <td><code>config_data</code></td>
            <td><code><a class='link' href="../TeeClientConfigData">TeeClientConfigData</code></td>
            <td>Config data files required for this component to work, and which will be inserted into
config data for this package (with a package name based on the component URL)</td>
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
            <td>Capabilities provided by this component which should be routed to the
rest of the system.</td>
            <td></td>
        </tr>
        <tr id="additional_required_protocols">
            <td><code>additional_required_protocols</code></td>
            <td><code>vector</code></td>
            <td>Additional protocols which are required for this component to work, and
which will be routed from 'parent' or a sibling TEE client providing it.</td>
            <td></td>
        </tr>
        <tr id="additional_required_features">
            <td><code>additional_required_features</code></td>
            <td><code><a class='link' href="../TeeClientFeatures">TeeClientFeatures</code></td>
            <td>Additional features required for the component to function.</td>
            <td></td>
        </tr>
</table>
