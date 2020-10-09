
# Intent class


<p>An <a href="../package-fuchsia_modular_module/Intent-class.md">Intent</a> is a fundamental building block of module development.
Modules will either be started with an intent or will receive an
intent after they have been launched. It is up to the module author
to decide how to respond to the intents that they receive.</p>
<p>A module will only receive intents which have been registered in their
module manifest file. A special case is when they are launched by the
system launcher in which case the action will be an empty string.</p>
<p>An example manifest which handles multiple intents would look like:</p>
<pre class="language-dart"><code>{
  "@version": 2,
  "binary": "my_binary",
  "suggestion_headline": "My Suggesting Headline",
  "intent_filters": [
    {
      "action": "com.my-pets-app.show_cats",
      "parameters": [
        {
          "name": "cat",
          "type": "cat-type"
        }
      ]
    },
    {
      "action": "com.my-pets-app.show_dogs",
      "parameters": [
        {
          "name": "dog",
          "type": "dog-type"
        },
        {
          "name": "owner",
          "type": "person-type"
        }
      ]
    }
  ]
}
</code></pre>


## Constructors

[Intent](../package-fuchsia_modular_module/Intent/Intent.md) ({@required [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) action, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) handler})

Creates an <a href="../package-fuchsia_modular_module/Intent-class.md">Intent</a> that is used to start
a module which can handle the specified action.
If an explicit handler is not set the modular framework
will search for an appropriate handler for the given action.   
 


## Properties

##### [hashCode](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html) &#8594; [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)

The hash code for this object. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/hashCode.html)  
_read-only, inherited_

##### [runtimeType](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/runtimeType.html) &#8594; [Type](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Type-class.html)

A representation of the runtime type of the object.   
_read-only, inherited_


## Methods

##### [noSuchMethod](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)([Invocation](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Invocation-class.html) invocation) dynamic

Invoked when a non-existent method or property is accessed. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/noSuchMethod.html)  
_inherited_

##### [toString](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/toString.html)() [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html)

Returns a string representation of this object.   
_inherited_


## Operators

##### [operator ==](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)([Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) other) [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html)

The equality operator. [...](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object/operator_equals.html)  
_inherited_





