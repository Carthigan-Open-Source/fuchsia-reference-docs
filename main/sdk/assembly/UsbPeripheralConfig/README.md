# UsbPeripheralConfig

Configure how the USB peripheral subsystem should work.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="functions">
            <td><code>functions</code></td>
            <td><code>[vector]</code></td>
            <td>Optional list of functions that will be published by the USB peripheral driver. See |UsbPeripheralFunction| for the list of supported functions. If this is &#x60;None&#x60;, |UsbPeripheralFunction::Cdc| shall be set as the default.</td>
            <td></td>
        </tr>
</table>
