# ProductPackagesConfig

Packages provided by the product, to add to the assembled images.

This also includes configuration for those packages:

<code>json5
  packages: &#123;
    base: &#123;
      package_a: &#123;
        manifest: "path/to/package_a/package_manifest.json",
      &#125;,
      package_b: &#123;
        manifest: "path/to/package_b/package_manifest.json",
        config_data: &#123;
          "foo.cfg": "path/to/some/source/file/foo.cfg",
          "bar/more/data.json": "path/to/some.json",
        &#125;,
      &#125;,
    ],
    cache: \[]
  &#125;
</code>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="cache">
            <td><code>cache</code></td>
            <td><code>object</code></td>
            <td>Paths to package manifests, or more detailed json entries for packages
to add to the 'cache' package set, which are keyed by package name.</td>
            <td></td>
        </tr>
        <tr id="bootfs">
            <td><code>bootfs</code></td>
            <td><code>object</code></td>
            <td>Paths to package manifests, or more detailed json entries for packages
to add to the 'bootfs' package set, which are keyed by package name.</td>
            <td></td>
        </tr>
        <tr id="base">
            <td><code>base</code></td>
            <td><code>object</code></td>
            <td>Paths to package manifests, or more detailed json entries for packages
to add to the 'base' package set, which are keyed by package name.</td>
            <td></td>
        </tr>
</table>
