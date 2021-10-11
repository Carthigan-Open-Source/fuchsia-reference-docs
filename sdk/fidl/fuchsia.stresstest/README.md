<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.stresstest



## **PROTOCOLS**

## ActionIterator {#ActionIterator}
*Defined in [fuchsia.stresstest/actor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stresstest/actor.fidl;l=23)*

<p>Iterator for listing available actions.</p>


### GetNext {#ActionIterator.GetNext}

<p>Returns the next batch of actions. When all actions have been read, an empty
vector will be returned.</p>


#### Request {#ActionIterator.GetNext_Request}
&lt;EMPTY&gt;


#### Response {#ActionIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>actions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Action'>Action</a>&gt;</code>
            </td>
        </tr></table>

## Actor {#Actor}
*Defined in [fuchsia.stresstest/actor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stresstest/actor.fidl;l=35)*

<p>This protocol is implemented by an actor and exposes ways to query and
run actions. Actors expect exactly one connection to the Actor protocol from
the test runner during the actor's lifetime.</p>


### GetActions {#Actor.GetActions}

<p>Enumerate the actions available in this actor.</p>


#### Request {#Actor.GetActions_Request}
&lt;EMPTY&gt;


#### Response {#Actor.GetActions_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code><a class='link' href='#ActionIterator'>ActionIterator</a></code>
            </td>
        </tr></table>

### Run {#Actor.Run}

<p>Runs a single action with a given seed. Returns when the action has completed.
If the action failed, the corresponding error message is returned.</p>


#### Request {#Actor.Run_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>action_name</code></td>
            <td>
                <code><a class='link' href='#ActionName'>ActionName</a></code>
            </td>
        </tr><tr>
            <td><code>seed</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Actor.Run_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a>?</code>
            </td>
        </tr></table>



## **STRUCTS**





## **TABLES**

### Action  {#Action data-text="Action"}


*Defined in [fuchsia.stresstest/actor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stresstest/actor.fidl;l=10)*

<p>Describes a single action performed by an actor.</p>



<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
    <tr id="Action.name">
            <td>1</td>
            <td><code>name</code></td>
            <td>
                <code><a class='link' href='#ActionName'>ActionName</a></code>
            </td>
            <td><p>Uniquely identifies an action within a stress test.
This member is required.</p>

</td>
        </tr></table>



## **UNIONS**

### Error [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Error data-text="Error"}
*Defined in [fuchsia.stresstest/actor.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stresstest/actor.fidl;l=17)*

<p>Describes the types of errors that can be returned by an actor.</p>


<table>
    <tr><th>Ordinal</th><tr><th>Variant</th><th>Type</th><th>Description</th></tr><tr id="Error.error_string">
            <td>1</td>
            <td><code>error_string</code></td>
            <td>
                <code>string[512]</code>
            </td>
            <td><p>This is an unstructured error returned by the actor</p>

</td>
        </tr></table>







## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ActionName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.stresstest/actor.fidl;l=7">ActionName</a></td>
            <td>
                <code>string</code>[<code>512</code>]</td>
            <td><p>Human-readable name for an action.</p>

</td>
        </tr></table>

