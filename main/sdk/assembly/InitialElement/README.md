# InitialElement

Platform configuration options for the window manager.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="view_id_annotation">
            <td><code>view_id_annotation</code></td>
            <td><code>string</code></td>
            <td>Specifies the annotation value by which the window manager can identify a view presented by the element it launched on startup, if one is given by `url`.</td>
            <td></td>
        </tr>
        <tr id="url">
            <td><code>url</code></td>
            <td><code>string</code></td>
            <td>Specifies the Fuchsia package URL of the element the window manager should launch on startup, if one is given.</td>
            <td></td>
        </tr>
        <tr id="collection">
            <td><code>collection</code></td>
            <td><code>string</code></td>
            <td>Specifies the collection in which the window manager should launch the initial element, if one is given by `url`. Defaults to "elements".</td>
            <td>elements</td>
        </tr>
</table>
