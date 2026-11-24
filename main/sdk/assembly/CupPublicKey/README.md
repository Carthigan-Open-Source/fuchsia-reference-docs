# CupPublicKey

An Omaha CUP ECDSA P-256 public key paired with its numeric key ID.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="key">
            <td><code>key</code></td>
            <td><code>string</code></td>
            <td>PEM-encoded ECDSA P-256 public key.</td>
            <td></td>
        </tr>
        <tr id="id">
            <td><code>id</code></td>
            <td><code>uint64</code></td>
            <td>Numeric key ID identifying this public key to the Omaha server.</td>
            <td></td>
        </tr>
</table>
