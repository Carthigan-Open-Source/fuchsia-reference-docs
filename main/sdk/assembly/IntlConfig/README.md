# IntlConfig

Platform configuration options for the input area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="include_zoneinfo_files">
            <td><code>include_zoneinfo_files</code></td>
            <td><code>bool</code></td>
            <td>Should assembly include the zoneinfo files, in addition to the &quot;regular&quot; ICU time zone data.</td>
            <td></td>
        </tr>
        <tr id="config_type">
            <td><code>config_type</code></td>
            <td><code><a class='link' href="../Type">Type</code></td>
            <td>The intl configuration type in use.  If unspecified, the Type::Default will be used on Standard systems, and Type::None on Utility and Bootstrp systems.</td>
            <td></td>
        </tr>
</table>
