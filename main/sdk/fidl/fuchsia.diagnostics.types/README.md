<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.diagnostics.types

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>




## **ENUMS**

### Severity [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Severity data-text="Severity"}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics.types/interest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/interest.fidl;l=21)*
<p>The severity of a given record.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Severity.TRACE">
<td><h3 id="Severity.TRACE" class="add-link hide-from-toc">TRACE</h3></td>
            <td><code>16</code></td>
            <td><p>Trace records include detailed information about program execution.</p>
</td>
        </tr>
        <tr id="Severity.DEBUG">
<td><h3 id="Severity.DEBUG" class="add-link hide-from-toc">DEBUG</h3></td>
            <td><code>32</code></td>
            <td><p>Debug records include development-facing information about program execution.</p>
</td>
        </tr>
        <tr id="Severity.INFO">
<td><h3 id="Severity.INFO" class="add-link hide-from-toc">INFO</h3></td>
            <td><code>48</code></td>
            <td><p>Info records include general information about program execution. (default)</p>
</td>
        </tr>
        <tr id="Severity.WARN">
<td><h3 id="Severity.WARN" class="add-link hide-from-toc">WARN</h3></td>
            <td><code>64</code></td>
            <td><p>Warning records include information about potentially problematic operations.</p>
</td>
        </tr>
        <tr id="Severity.ERROR">
<td><h3 id="Severity.ERROR" class="add-link hide-from-toc">ERROR</h3></td>
            <td><code>80</code></td>
            <td><p>Error records include information about failed operations.</p>
</td>
        </tr>
        <tr id="Severity.FATAL">
<td><h3 id="Severity.FATAL" class="add-link hide-from-toc">FATAL</h3></td>
            <td><code>96</code></td>
            <td><p>Fatal records convey information about operations which cause a program's termination.</p>
</td>
        </tr>
</table>


## **TABLES**

### ComponentDiagnostics [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentDiagnostics data-text="ComponentDiagnostics"}


*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=41)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentDiagnostics.tasks">
<td><h3 id="ComponentDiagnostics.tasks" class="add-link hide-from-toc">1</h3></td>
            <td><code>tasks</code></td>
            <td>
                <code><a class='link' href='#ComponentTasks'>ComponentTasks</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ComponentTasks [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ComponentTasks data-text="ComponentTasks"}


*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=21)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="ComponentTasks.component_task">
<td><h3 id="ComponentTasks.component_task" class="add-link hide-from-toc">1</h3></td>
            <td><code>component_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="ComponentTasks.parent_task">
<td><h3 id="ComponentTasks.parent_task" class="add-link hide-from-toc">2</h3></td>
            <td><code>parent_task</code></td>
            <td>
                <code><a class='link' href='#Task'>Task</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Interest  {#Interest data-text="Interest"}


*Defined in [fuchsia.diagnostics.types/interest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/interest.fidl;l=9)*
<p>Interest expresses the scope of clients' desired diagnostics data,
e.g. for filtering messages or controlling their generation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Interest.min_severity">
<td><h3 id="Interest.min_severity" class="add-link hide-from-toc">1</h3></td>
            <td><code>min_severity</code></td>
            <td>
                <code><a class='link' href='#Severity'>Severity</a></code>
            </td>
            <td><p>Minimum desired severity. Components should include records at or
above this severity.</p>
<p>If not present, interpreted as Severity.INFO.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Task [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Task data-text="Task"}
*Defined in [fuchsia.diagnostics.types/component.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/component.fidl;l=11)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: NEXT</span></div>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Task.job">
<td><h3 id="Task.job" class="add-link hide-from-toc">1</h3></td>
            <td><code>job</code></td>
            <td>
                <code>handle&lt;job&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Task.process">
<td><h3 id="Task.process" class="add-link hide-from-toc">2</h3></td>
            <td><code>process</code></td>
            <td>
                <code>handle&lt;process&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Task.thread">
<td><h3 id="Task.thread" class="add-link hide-from-toc">3</h3></td>
            <td><code>thread</code></td>
            <td>
                <code>handle&lt;thread&gt;</code>
            </td>
            <td></td>
        </tr>
</table>



