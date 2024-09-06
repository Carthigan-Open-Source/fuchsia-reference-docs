# ComponentIdIndexConfig

Platform configuration options for the component id index

Platform configuration options for the component id index which describes consistent storage IDs to use for component monikers. If the monikers change, the IDs can stay consistent, ensuring that the storage does not need to be migrated to a new location.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="product_index">
            <td><code>product_index</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>An optional index to use for product-provided components.</td>
            <td></td>
        </tr>
</table>
