


# ArchiveReader&lt;METADATA> class






    *[<Null safety>](https://dart.dev/null-safety)*



<p>Wrapper for the <a href="https://fuchsia.dev/reference/fidl/fuchsia.diagnostics#ArchiveAccessor">ArchiveAccessor</a>
service.</p>
<p>Basic use of this class is as follows:</p>
<pre class="language-dart"><code class="language-dart">final reader =
    ArchiveReader.forInspect();
final snapshot = reader.snapshot;
</code></pre>
<p>TODO(fxbug.dev/71014): Implement lifecycle and log reading.</p>




## Properties

##### [diagnosticsConfiguration](../package-fuchsia_inspect_reader/ArchiveReader/diagnosticsConfiguration.md) &#8596; [DiagnosticsConfiguration](../package-fuchsia_inspect_reader/DiagnosticsConfiguration-class.md)&lt;METADATA>



   
_read / write_



##### [hashCode](../package-fuchsia_inspect_reader/ArchiveReader/hashCode.md) &#8594; int



The hash code for this object. [...](../package-fuchsia_inspect_reader/ArchiveReader/hashCode.md)  
_read-only, inherited_



##### [runtimeType](../package-fuchsia_inspect_reader/ArchiveReader/runtimeType.md) &#8594; Type



A representation of the runtime type of the object.   
_read-only, inherited_



##### [selectors](../package-fuchsia_inspect_reader/ArchiveReader/selectors.md) &#8596; List&lt;[Selector](../package-fuchsia_inspect_reader/Selector-class.md)>?



   
_read / write_




## Methods

##### [noSuchMethod](../package-fuchsia_inspect_reader/ArchiveReader/noSuchMethod.md)(Invocation invocation) dynamic



Invoked when a non-existent method or property is accessed. [...](../package-fuchsia_inspect_reader/ArchiveReader/noSuchMethod.md)  
_inherited_



##### [snapshot](../package-fuchsia_inspect_reader/ArchiveReader/snapshot.md)({bool acceptSnapshot(List&lt;[DiagnosticsData](../package-fuchsia_inspect_reader/DiagnosticsData-class.md)&lt;METADATA>> snapshot)?, Duration attemptDelay = const Duration(milliseconds: 100), int? maxAttempts = 200}) Future&lt;List&lt;[DiagnosticsData](../package-fuchsia_inspect_reader/DiagnosticsData-class.md)&lt;METADATA>>>



Obtain a snapshot of the current inspect data as constrained by
<code>selector</code>. [...](../package-fuchsia_inspect_reader/ArchiveReader/snapshot.md)  




##### [toString](../package-fuchsia_inspect_reader/ArchiveReader/toString.md)() String



A string representation of this object. [...](../package-fuchsia_inspect_reader/ArchiveReader/toString.md)  
_inherited_




## Operators

##### [operator ==](../package-fuchsia_inspect_reader/ArchiveReader/operator_equals.md)(Object other) bool



The equality operator. [...](../package-fuchsia_inspect_reader/ArchiveReader/operator_equals.md)  
_inherited_





## Static Methods

##### [forInspect](../package-fuchsia_inspect_reader/ArchiveReader/forInspect.md)({List&lt;[Selector](../package-fuchsia_inspect_reader/Selector-class.md)>? selectors}) [ArchiveReader](../package-fuchsia_inspect_reader/ArchiveReader-class.md)&lt;[InspectMetadata](../package-fuchsia_inspect_reader/InspectMetadata-class.md)>



Create an <a href="../package-fuchsia_inspect_reader/ArchiveReader-class.md">ArchiveReader</a> for reading the data specified by
a <a href="../package-fuchsia_inspect_reader/InspectConfiguration-class.md">InspectConfiguration</a>, using the given <code>selectors</code>. [...](../package-fuchsia_inspect_reader/ArchiveReader/forInspect.md)  










