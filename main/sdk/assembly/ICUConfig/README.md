# ICUConfig

System assembly configuration for the ICU subsystem.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="revision">
            <td><code>revision</code></td>
            <td><code><a class='link' href="../Revision">Revision</code></td>
            <td>The revision (corresponding to either one of the labels, or a git commit ID) of the ICU library to use in system assembly. This revision is constrained to the commit IDs available in the repos at &#x60;//third_party/icu/{default,latest}&#x60;,</td>
            <td>default</td>
        </tr>
        <tr id="legacy_tzdata_packages">
            <td><code>legacy_tzdata_packages</code></td>
            <td><code>vector</code></td>
            <td>A list of packages that should receive ICU tzdata in their config directory. TODO(b/297214394): Remove this option once all components use tzdata_provider.</td>
            <td></td>
        </tr>
</table>
