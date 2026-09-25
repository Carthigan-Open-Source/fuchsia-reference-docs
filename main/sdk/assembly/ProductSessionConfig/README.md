# ProductSessionConfig

Product configuration options for the session:

<code>json5
  session: &#123;
    url: "fuchsia-pkg://fuchsia.com/my_session#meta/my_session.cm",
    initial_element: &#123;
        collection: "elements",
        url: "fuchsia-pkg://fuchsia.com/my_component#meta/my_component.cm"
        view_id_annotation: "my_component"
    &#125;
  &#125;
</code>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="url">
            <td><code>url</code></td>
            <td><code>string</code></td>
            <td>Start URL to pass to `session_manager`.</td>
            <td></td>
        </tr>
        <tr id="initial_element">
            <td><code>initial_element</code></td>
            <td><code><a class='link' href="../InitialElement">InitialElement</code></td>
            <td>Specifies initial element properties for the window manager.</td>
            <td></td>
        </tr>
</table>
