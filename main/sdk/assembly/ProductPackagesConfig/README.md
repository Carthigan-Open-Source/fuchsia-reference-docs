# ProductPackagesConfig

Packages provided by the product, to add to the assembled images.

This also includes configuration for those packages:

&#x60;&#x60;&#x60;json5 packages: { base: [ { manifest: &quot;path/to/package_a/package_manifest.json&quot;, }, { manifest: &quot;path/to/package_b/package_manifest.json&quot;, config_data: { &quot;foo.cfg&quot;: &quot;path/to/some/source/file/foo.cfg&quot;, &quot;bar/more/data.json&quot;: &quot;path/to/some.json&quot;, }, }, ], cache: [] } &#x60;&#x60;&#x60;

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="cache">
            <td><code>cache</code></td>
            <td><code>vector</code></td>
            <td>Paths to package manifests, or more detailed json entries for packages to add to the &#x27;cache&#x27; package set.</td>
            <td></td>
        </tr>
        <tr id="base">
            <td><code>base</code></td>
            <td><code>vector</code></td>
            <td>Paths to package manifests, or more detailed json entries for packages to add to the &#x27;base&#x27; package set.</td>
            <td></td>
        </tr>
</table>
