# LocalizedTextImages

Pre-rendered AOSP recovery text-image PNG strips for Android recovery UI.

Each field accepts an 8-bit grayscale, non-interlaced PNG strip produced by
AOSP's `RecoveryImageGenerator`, containing vertically stacked locale blocks
with inline pixel-row headers. Omitted, missing, or unmatched status strips
fall back to built-in English text at runtime; localized menus fall back to
English as a whole if any strip is missing, overflows, or mixes languages.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="wipe_data_menu_header">
            <td><code>wipe_data_menu_header</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the boot-failure wipe-data menu header.</td>
            <td></td>
        </tr>
        <tr id="wipe_data_confirmation">
            <td><code>wipe_data_confirmation</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the wipe-data confirmation header.</td>
            <td></td>
        </tr>
        <tr id="try_again">
            <td><code>try_again</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the "Try again" menu item.</td>
            <td></td>
        </tr>
        <tr id="factory_data_reset">
            <td><code>factory_data_reset</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the "Factory data reset" menu item.</td>
            <td></td>
        </tr>
        <tr id="error">
            <td><code>error</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the "Error!" status message.</td>
            <td></td>
        </tr>
        <tr id="erasing">
            <td><code>erasing</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the "Erasing" status message.</td>
            <td></td>
        </tr>
        <tr id="cancel_wipe_data">
            <td><code>cancel_wipe_data</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Localized strip for the "Cancel" wipe-data menu item.</td>
            <td></td>
        </tr>
</table>
