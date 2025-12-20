<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.diagnostics.types

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>




## **ENUMS**

### Severity [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Severity data-text="Severity"}
Type: <code>uint8</code>

*Defined in [fuchsia.diagnostics.types/interest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/interest.fidl;l=21)*
<p>The severity of a given record.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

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

### Interest  {#Interest data-text="Interest"}


*Defined in [fuchsia.diagnostics.types/interest.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.diagnostics.types/interest.fidl;l=9)*
<p>Interest expresses the scope of clients' desired diagnostics data,
e.g. for filtering messages or controlling their generation.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>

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




