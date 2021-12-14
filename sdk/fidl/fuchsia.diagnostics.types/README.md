<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.diagnostics.types









## **TABLES**

### ComponentDiagnostics [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentDiagnostics data-text="ComponentDiagnostics"}


*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=37)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentDiagnostics.tasks">
            <td>1</td>
            <td><code>tasks</code></td>
            <td>
                <code><a class='link' href='#ComponentTasks'>ComponentTasks</a></code>
            </td>
            <td>
</td>
        </tr></table>

### ComponentTasks [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentTasks data-text="ComponentTasks"}


*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=18)*




<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentTasks.component_task">
            <td>1</td>
            <td><code>component_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ComponentTasks.parent_task">
            <td>2</td>
            <td><code>parent_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Task [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Task data-text="Task"}
*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=9)*



<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Task.job">
            <td>1</td>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Task.process">
            <td>2</td>
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Task.thread">
            <td>3</td>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td>
</td>
        </tr></table>







