# DeviceIdConfig

Configuration options for Bluetooth Device Identification profile (bt-device-id).

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="version">
            <td><code>version</code></td>
            <td><code>uint16</code></td>
            <td>Device release number. Mandatory if `enabled` is true.</td>
            <td>0</td>
        </tr>
        <tr id="vendor_id">
            <td><code>vendor_id</code></td>
            <td><code>uint16</code></td>
            <td>Uniquely identifies the Vendor of the device. Mandatory if `enabled` is true.</td>
            <td>0</td>
        </tr>
        <tr id="service_description">
            <td><code>service_description</code></td>
            <td><code>\[string]</code></td>
            <td>A human-readable description of the service. Optional if `enabled` is true.</td>
            <td></td>
        </tr>
        <tr id="product_id">
            <td><code>product_id</code></td>
            <td><code>uint16</code></td>
            <td>Uniquely identifies the product - typically a value assigned by the Vendor. Mandatory if `enabled` is true.</td>
            <td>0</td>
        </tr>
        <tr id="primary">
            <td><code>primary</code></td>
            <td><code>bool</code></td>
            <td>If `true`, designates this identification as the primary service record for this device. Mandatory if `enabled` is true.</td>
            <td></td>
        </tr>
        <tr id="enabled">
            <td><code>enabled</code></td>
            <td><code>bool</code></td>
            <td>Enable the device identification profile (`bt-device-id`).</td>
            <td></td>
        </tr>
</table>
