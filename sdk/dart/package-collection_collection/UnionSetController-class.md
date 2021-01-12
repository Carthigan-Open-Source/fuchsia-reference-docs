
# UnionSetController&lt;E> class

    *<Null safety>*

<p>A controller that exposes a view of the union of a collection of sets.</p>
<p>This is a convenience class for creating a <a href="../package-collection_collection/UnionSet-class.md">UnionSet</a> whose contents change
over the lifetime of a class. For example:</p>
<pre class="language-dart"><code class="language-dart">class Engine {
  Set&lt;Test&gt; get activeTests =&gt; _activeTestsGroup.set;
  final _activeTestsGroup = UnionSetController&lt;Test&gt;();

  void addSuite(Suite suite) {
    _activeTestsGroup.add(suite.tests);
    _runSuite(suite);
    _activeTestsGroup.remove(suite.tests);
  }
}
</code></pre>


## Constructors

[UnionSetController](../package-collection_collection/UnionSetController/UnionSetController.md) ({bool disjoint: false})

Creates a set of sets that provides a view of the union of those sets. [...](../package-collection_collection/UnionSetController/UnionSetController.md)  
 


## Properties

##### [hashCode](../package-collection_collection/UnionSetController/hashCode.md) &#8594; int

The hash code for this object. [...](../package-collection_collection/UnionSetController/hashCode.md)  
_read-only, inherited_

##### [runtimeType](../package-collection_collection/UnionSetController/runtimeType.md) &#8594; Type

A representation of the runtime type of the object.   
_read-only, inherited_

##### [set](../package-collection_collection/UnionSetController/set.md) &#8594; [UnionSet](../package-collection_collection/UnionSet-class.md)&lt;E>

The <a href="../package-collection_collection/UnionSet-class.md">UnionSet</a> that provides a view of the union of sets in <a href="../package-collection_collection/UnionSetController-class.md">this</a>.   
_final_


## Methods

##### [add](../package-collection_collection/UnionSetController/add.md)(Set&lt;E> component) void

Adds the contents of <code>component</code> to <a href="../package-collection_collection/UnionSetController/set.md">set</a>. [...](../package-collection_collection/UnionSetController/add.md)  


##### [noSuchMethod](../package-collection_collection/UnionSetController/noSuchMethod.md)(Invocation invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](../package-collection_collection/UnionSetController/noSuchMethod.md)  
_inherited_

##### [remove](../package-collection_collection/UnionSetController/remove.md)(Set&lt;E> component) bool

Removes the contents of <code>component</code> to <a href="../package-collection_collection/UnionSetController/set.md">set</a>. [...](../package-collection_collection/UnionSetController/remove.md)  


##### [toString](../package-collection_collection/UnionSetController/toString.md)() String

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](../package-collection_collection/UnionSetController/operator_equals.md)(Object other) bool

The equality operator. [...](../package-collection_collection/UnionSetController/operator_equals.md)  
_inherited_





