# FontsConfig

Assembly platform configuratio schema for the Fonts subsystem.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="font_collection">
            <td><code>font_collection</code></td>
            <td><code>\[string]</code></td>
            <td>If defined, represents the name of the font collection domain
config package to be included in the product.
It is only valid if `enabled==true`.

When unset, software assembly uses the (deprecated) fonts configuration
that reads the fonts from `config-data`.  When set,
software assembly uses the product configuration instead.</td>
            <td></td>
        </tr>
        <tr id="enabled">
            <td><code>enabled</code></td>
            <td><code>bool</code></td>
            <td>If true, use assembly to configure fonts.

Otherwise, assembly configuration is skipped, and we assume that
the configuration is done some other way.
Prod configurations will want to set this to false.</td>
            <td>true</td>
        </tr>
</table>
