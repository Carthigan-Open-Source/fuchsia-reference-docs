[TOC]

# fuchsia.diagnostics.types








## **TABLES**

### ComponentDiagnostics {#ComponentDiagnostics}


*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=38)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentDiagnostics.tasks">
            <td>1</td>
            <td><code>tasks</code></td>
            <td>
                <code><a class='link' href='#ComponentTasks'>ComponentTasks</a></code>
            </td>
            <td></td>
        </tr></table>

### ComponentTasks {#ComponentTasks}


*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=19)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="ComponentTasks.component_task">
            <td>1</td>
            <td><code>component_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td></td>
        </tr><tr id="ComponentTasks.parent_task">
            <td>2</td>
            <td><code>parent_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Task {#Task}
*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=10)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Task.job">
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Task.process">
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Task.thread">
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td></td>
        </tr></table>







