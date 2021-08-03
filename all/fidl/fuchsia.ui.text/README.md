<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.ui.text



## **PROTOCOLS**

## EditableTextField {#EditableTextField}
*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=44)*

<p>Editing capabilities of the <code>TextField</code>.
This protocol should not be used directly by clients, <code>TextField</code> should be used instead.
Assumptions:</p>
<ul>
<li>no support for conflict resolution</li>
</ul>


### Replace {#EditableTextField.Replace}

<p>Replaces text in the range with <code>new_text</code>.
Can be used to replace, insert, or delete text.
It's the caller's responsibility to make sure <code>new_text</code> isn't too long for a FIDL
message; if it is, the client should break up the string into separate <code>Replace</code> calls.
As a result of calling this method text field content is updated as well as
<code>TextFieldState.revision</code>, which in turn will notify listeners via response to
<code>ReadableTextField.WatchState()</code></p>


#### Request {#EditableTextField.Replace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>new_text</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



## ReadableTextField {#ReadableTextField}
*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=60)*

<p>Text retrieving and state monitoring capabilities of the <code>TextField</code>.
This protocol should not be used directly by clients, <code>TextField</code> should be used instead.</p>


### GetContents {#ReadableTextField.GetContents}

<p>Returns a string of unicode code points between two positions.
It's the caller's responsibility to make sure that text isn't too long for a FIDL
message; if it is, the client should break up the string into separate <code>GetContents</code>
calls.</p>


#### Request {#ReadableTextField.GetContents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr></table>


#### Response {#ReadableTextField.GetContents_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ReadableTextField_GetContents_Result'>ReadableTextField_GetContents_Result</a></code>
            </td>
        </tr></table>

### WatchState {#ReadableTextField.WatchState}

<p>Returns current state of the <code>TextField</code>. First call to this method will be
responded immediately. Responses to subsequent requests are responded as <code>revision</code>
number of <code>TextInputState</code> changes.</p>


#### Request {#ReadableTextField.WatchState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#ReadableTextField.WatchState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TextFieldState'>TextFieldState</a></code>
            </td>
        </tr></table>

## TextField {#TextField}
*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=83)*

<p>Represents a text field or other kind of editing interface that can receive and present
text input.
Clients should be only using <code>TextField</code>.</p>


### GetContents {#TextField.GetContents}

<p>Returns a string of unicode code points between two positions.
It's the caller's responsibility to make sure that text isn't too long for a FIDL
message; if it is, the client should break up the string into separate <code>GetContents</code>
calls.</p>


#### Request {#TextField.GetContents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr></table>


#### Response {#TextField.GetContents_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#ReadableTextField_GetContents_Result'>ReadableTextField_GetContents_Result</a></code>
            </td>
        </tr></table>

### Replace {#TextField.Replace}

<p>Replaces text in the range with <code>new_text</code>.
Can be used to replace, insert, or delete text.
It's the caller's responsibility to make sure <code>new_text</code> isn't too long for a FIDL
message; if it is, the client should break up the string into separate <code>Replace</code> calls.
As a result of calling this method text field content is updated as well as
<code>TextFieldState.revision</code>, which in turn will notify listeners via response to
<code>ReadableTextField.WatchState()</code></p>


#### Request {#TextField.Replace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>new_text</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### WatchState {#TextField.WatchState}

<p>Returns current state of the <code>TextField</code>. First call to this method will be
responded immediately. Responses to subsequent requests are responded as <code>revision</code>
number of <code>TextInputState</code> changes.</p>


#### Request {#TextField.WatchState_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TextField.WatchState_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TextFieldState'>TextFieldState</a></code>
            </td>
        </tr></table>

## TextFieldLegacy {#TextFieldLegacy}
*Defined in [fuchsia.ui.text/text_field_legacy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field_legacy.fidl;l=79)*

<p>Represents a text field or other kind of editing interface that wants to receive text input
from the operating system. This interface is also what is passed to a keyboard to allow it
to read state and make changes to text fields.</p>
<p>All editing methods must happen within an edit transaction. The edits aren't
applied until CommitEdit is called. <strong>This isn't a lock!</strong> The TextFieldLegacy
can still apply edits on its side, which would increase the current revision
number. When CommitEdit is called, the edits are only run if the revision
number passed to BeginEdit is still valid. TextFieldLegacy implementations can
assume that there will only be one client at a time; they don't need to
keep track of a separate transaction list for each client.</p>
<p><b>DEPRECATED </b></p>

### AbortEdit {#TextFieldLegacy.AbortEdit}

<p>Discards the current transaction.</p>


#### Request {#TextFieldLegacy.AbortEdit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### BeginEdit {#TextFieldLegacy.BeginEdit}

<p>Starts a transaction. If it's called a second time with no CommitEdit()
call, the changes from the first uncommitted transaction are discarded as
though AbortEdit() was called.</p>


#### Request {#TextFieldLegacy.BeginEdit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### ClearComposition {#TextFieldLegacy.ClearComposition}

<p>Clears both the composition range, and the composition highlight range.</p>


#### Request {#TextFieldLegacy.ClearComposition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### ClearDeadKeyHighlight {#TextFieldLegacy.ClearDeadKeyHighlight}

<p>Clears the dead key highlight range.</p>


#### Request {#TextFieldLegacy.ClearDeadKeyHighlight_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### CommitEdit {#TextFieldLegacy.CommitEdit}

<p>If the transaction's revision number (from BeginEdit) is still current,
runs all edit commands queued in this transaction. If not, returns
<code>BAD_REVISION</code>.</p>


#### Request {#TextFieldLegacy.CommitEdit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TextFieldLegacy.CommitEdit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ErrorLegacy'>ErrorLegacy</a></code>
            </td>
        </tr></table>

### Contents {#TextFieldLegacy.Contents}

<p>Returns string of unicode code points between two positions</p>


#### Request {#TextFieldLegacy.Contents_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TextFieldLegacy.Contents_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>start</code></td>
            <td>
                <code><a class='link' href='#Position'>Position</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ErrorLegacy'>ErrorLegacy</a></code>
            </td>
        </tr></table>

### Distance {#TextFieldLegacy.Distance}

<p>Returns number of unicode code points between two positions. If the position range.start is after
range.end, then the range is considered <code>inverted</code> and distance will be negative.
For all positions A and B, PositionOffset(A, Distance(A, B)) == B</p>


#### Request {#TextFieldLegacy.Distance_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TextFieldLegacy.Distance_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>distance</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ErrorLegacy'>ErrorLegacy</a></code>
            </td>
        </tr></table>

### OnUpdate {#TextFieldLegacy.OnUpdate}

<p>Any time the revision number increments, this event fires, with the latest version of
the state. It also fires when a new client connects to the service, so it can get an
initial state without waiting for an edit.</p>




#### Response {#TextFieldLegacy.OnUpdate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#TextFieldStateLegacy'>TextFieldStateLegacy</a></code>
            </td>
        </tr></table>

### PositionOffset {#TextFieldLegacy.PositionOffset}

<p>Returns a new position that is <code>offset</code> unicode code points away from <code>old_position</code></p>


#### Request {#TextFieldLegacy.PositionOffset_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>old_position</code></td>
            <td>
                <code><a class='link' href='#Position'>Position</a></code>
            </td>
        </tr><tr>
            <td><code>offset</code></td>
            <td>
                <code>int64</code>
            </td>
        </tr><tr>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#TextFieldLegacy.PositionOffset_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>new_position</code></td>
            <td>
                <code><a class='link' href='#Position'>Position</a></code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#ErrorLegacy'>ErrorLegacy</a></code>
            </td>
        </tr></table>

### Replace {#TextFieldLegacy.Replace}

<p>Replaces text in the range with new_text. It's the client's
responsibility to make sure new_text isn't too long for a FIDL message;
if it is, the client should break up the string into separate replace
calls.</p>


#### Request {#TextFieldLegacy.Replace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>new_text</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetComposition {#TextFieldLegacy.SetComposition}

<p>Sets the composition range and the composition highlight range. For more info,
see TextState's comments.</p>


#### Request {#TextFieldLegacy.SetComposition_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>composition_range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr><tr>
            <td><code>highlight_range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a>?</code>
            </td>
        </tr></table>



### SetDeadKeyHighlight {#TextFieldLegacy.SetDeadKeyHighlight}

<p>Sets the dead key highlight range. For more info, see TextState's comments.</p>


#### Request {#TextFieldLegacy.SetDeadKeyHighlight_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
        </tr></table>



### SetSelection {#TextFieldLegacy.SetSelection}

<p>Sets the selection range.</p>


#### Request {#TextFieldLegacy.SetSelection_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>selection</code></td>
            <td>
                <code><a class='link' href='#Selection'>Selection</a></code>
            </td>
        </tr></table>



## TextInputContext {#TextInputContext}
*Defined in [fuchsia.ui.text/text_input_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_input_context.fidl;l=9)*

<p>Allows clients to receive a <code>TextField</code> interface for the currently focused text field.</p>


### WatchFocusedTextField {#TextInputContext.WatchFocusedTextField}

<p>Get current focused text field.
Server will not respond until a text field is focused. Server also responds when
a new text field is focused. It also responds to newly connected clients, if
there is a focused text field.
When the text field loses focus, the <code>TextField</code> handle will be closed.</p>


#### Request {#TextInputContext.WatchFocusedTextField_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#TextInputContext.WatchFocusedTextField_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>text_field</code></td>
            <td>
                <code><a class='link' href='#TextField'>TextField</a></code>
            </td>
        </tr></table>

## TextInputContextLegacy {#TextInputContextLegacy}
*Defined in [fuchsia.ui.text/text_manager_legacy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_manager_legacy.fidl;l=15)*

<p>A service provided to keyboard apps that allows them to access a TextField
interface for the currently focused text field. Requests to this TextField
interface are proxied through the TextManager to batch edits together,
and to ensure requests aren't sent to unfocused TextFields.</p>
<p><b>DEPRECATED </b></p>

### HideKeyboard {#TextInputContextLegacy.HideKeyboard}

<p>Tells anyone listening to ImeVisibilityService (usually a shell) to hide
the onscreen keyboard.</p>


#### Request {#TextInputContextLegacy.HideKeyboard_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnFocus {#TextInputContextLegacy.OnFocus}

<p>This event fires any time a new text field is focused. It also is sent to
newly connected keyboards when they connect, if there is a focused text
field. If focus is lost, the TextField handle will be closed.</p>




#### Response {#TextInputContextLegacy.OnFocus_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>text_field</code></td>
            <td>
                <code><a class='link' href='#TextFieldLegacy'>TextFieldLegacy</a></code>
            </td>
        </tr></table>

### OnInputEvent {#TextInputContextLegacy.OnInputEvent}

<p>This event fires any time a physical keyboard event is sent to the
TextManager. The keyboard may translate it into an edit on the focused
text field if it so desires. It's expected that this interface will change
as the routing for keyboard events and keymaps evolves.
Deprecated: <code>OnKey3Event</code> should be used instead.</p>




#### Response {#TextInputContextLegacy.OnInputEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input/'>fuchsia.ui.input</a>/<a class='link' href='../fuchsia.ui.input/#InputEvent'>InputEvent</a></code>
            </td>
        </tr></table>

### OnKey3Event {#TextInputContextLegacy.OnKey3Event}

<p>This event fires any time a physical keyboard event is sent to the
TextManager. The keyboard may translate it into an edit on the focused
text field if it so desires. It's expected that this interface will change
as the routing for keyboard events and keymaps evolves.</p>




#### Response {#TextInputContextLegacy.OnKey3Event_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.input3/'>fuchsia.ui.input3</a>/<a class='link' href='../fuchsia.ui.input3/#KeyEvent'>KeyEvent</a></code>
            </td>
        </tr></table>

## TextInputContextManager {#TextInputContextManager}
*Defined in [fuchsia.ui.text/text_input_context.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_input_context.fidl;l=23)*

<p>Allows clients to manage currently focused <code>TextField</code> interface.
When the focused text field changes, <code>TextInputContext</code> clients receive a notification.</p>


### CreateNewFocusedTextField {#TextInputContextManager.CreateNewFocusedTextField}

<p>Create a new focused <code>TextField</code> handle and binds the <code>TextField</code> to the channel
provided, following the recommended pattern for request pipelining.
After that, a handle to the same <code>TextField</code> will be dispatched as a response to
other callers of <code>TextInputContext.WatchFocusedTextField</code>. Any previously focused
fields are disconnected.
Client must call <code>SetView</code> in order to receive responses on this method.
Server will not respond until the client is focused.</p>


#### Request {#TextInputContextManager.CreateNewFocusedTextField_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>text_field</code></td>
            <td>
                <code>request&lt;<a class='link' href='#TextField'>TextField</a>&gt;</code>
            </td>
        </tr></table>



### SetView {#TextInputContextManager.SetView}

<p>Reports client's <code>ViewRef</code> to the protocol provider.
Server ensures the client is focused prior to handling other methods defined in
this protocol.</p>


#### Request {#TextInputContextManager.SetView_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>view_ref</code></td>
            <td>
                <code><a class='link' href='../fuchsia.ui.views/'>fuchsia.ui.views</a>/<a class='link' href='../fuchsia.ui.views/#ViewRef'>ViewRef</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### Position  {#Position data-text="Position"}
*Defined in [fuchsia.ui.text/primitives.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/primitives.fidl;l=18)*

<p>Indicates a character position in a text field, either between two unicode code points
or at the very edge of the document. This is an opaque identifier generated and
maintained by the TextField.</p>
<p>Any valid Position is a place a typing caret could appear, and vice-versa.
Instead of using absolute character indexes, each Position has a
TextField-assigned ID; it's the TextField's responsibility to keep a mapping
of position IDs to its internal representation of position.</p>
<p>When the TextField's revision number increments, all existing Positions
become invalid. TextField should take care never reuse position IDs, even across
revisions.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Position.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Range  {#Range data-text="Range"}
*Defined in [fuchsia.ui.text/primitives.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/primitives.fidl;l=26)*

<p>A range is the unicode code points between <code>start</code> and <code>end</code>. When sending
ranges to clients, TextField must ensure <code>start</code> is always upstream of
<code>end</code>. However, when receiving ranges from clients, it should accept
<code>start</code> and <code>end</code> in any order.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Range.start">
            <td><code>start</code></td>
            <td>
                <code><a class='link' href='#Position'>Position</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Range.end">
            <td><code>end</code></td>
            <td>
                <code><a class='link' href='#Position'>Position</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ReadableTextField_GetContents_Response  {#ReadableTextField_GetContents_Response data-text="ReadableTextField_GetContents_Response"}
*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=68)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ReadableTextField_GetContents_Response.contents">
            <td><code>contents</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Selection  {#Selection data-text="Selection"}
*Defined in [fuchsia.ui.text/primitives.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/primitives.fidl;l=60)*

<p>A selection is the current range of the text that is selected by the user,
or the current position of the input caret.</p>
<p>A zero-length selection is a caret. Affinity only has an effect on carets.</p>
<p>Even in mixed RTL and LTR text situations, a selection is still just the
string-wise slice between <code>focus</code> and <code>anchor</code> — graphical representations
of selections flip directions when crossing the RTL/LTR boundary, but no
special code is needed to handle crossing the boundary in the model.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Selection.range">
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Selection.anchor">
            <td><code>anchor</code></td>
            <td>
                <code><a class='link' href='#SelectionAnchor'>SelectionAnchor</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Selection.affinity">
            <td><code>affinity</code></td>
            <td>
                <code><a class='link' href='#Affinity'>Affinity</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Affinity [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Affinity}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.text/primitives.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/primitives.fidl;l=46)*

<p>Whether a Position is visually upstream or downstream when ambiguous.</p>
<p>For example, when a position exists at a soft line break, a single offset has
two visual positions, UPSTREAM (at the end of the first line) and DOWNSTREAM
(at the start of the second line). A text affinity disambiguates between those
cases. (Something similar happens with between runs of bidirectional text.)</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Affinity.UPSTREAM">
            <td><code>UPSTREAM</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Affinity.DOWNSTREAM">
            <td><code>DOWNSTREAM</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### Error [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=32)*

<p>Indicates errors that can occur with various TextField methods.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Error.BAD_REVISION">
            <td><code>BAD_REVISION</code></td>
            <td><code>1</code></td>
            <td><p>Indicates the revision number used is no longer valid.</p>

</td>
        </tr><tr id="Error.INVALID_RANGE">
            <td><code>INVALID_RANGE</code></td>
            <td><code>2</code></td>
            <td><p>Indicates the range is not valid.</p>

</td>
        </tr></table>

### ErrorLegacy [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ErrorLegacy}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.text/text_field_legacy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field_legacy.fidl;l=45)*

<p>Indicates errors that can occur with various TextFieldLegacy methods. Until FIDL supports
result return types, if Error has any value except OK, the client must ignore
all other return data from that method.</p>
<p><b>DEPRECATED </b></p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ErrorLegacy.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ErrorLegacy.BAD_REVISION">
            <td><code>BAD_REVISION</code></td>
            <td><code>1</code></td>
            <td><p>Indicates the revision number passed to the method is no longer valid.</p>

</td>
        </tr><tr id="ErrorLegacy.INVALID_EDIT">
            <td><code>INVALID_EDIT</code></td>
            <td><code>2</code></td>
            <td><p>Indicates an edit would be valid, but custom text field code does not allow that change
to be made, like inserting number into a text field.</p>

</td>
        </tr><tr id="ErrorLegacy.BAD_REQUEST">
            <td><code>BAD_REQUEST</code></td>
            <td><code>3</code></td>
            <td><p>Bad request entirely, like an unknown position that doesn't match the edits revision.
Indicates a bug with client code.</p>

</td>
        </tr><tr id="ErrorLegacy.UNKNOWABLE">
            <td><code>UNKNOWABLE</code></td>
            <td><code>4</code></td>
            <td><p>For a contents() request, indicates there is no text between the two position that is known.
(If only a substring is known, it should be returned, with the <code>start</code> Position set
appropriately). For a distance() request, indicates the number of characters between the
two position is unknowably large.</p>

</td>
        </tr></table>

### SelectionAnchor [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#SelectionAnchor}
Type: <code>uint32</code>

*Defined in [fuchsia.ui.text/primitives.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/primitives.fidl;l=35)*

<p>Selection anchor states which edge of the selection is the anchor, and which
is the focus. While holding down shift and using the arrow keys, or while
dragging across some text to select it, the anchor is the edge that stays in
place, and the focus is the edge that moves around.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="SelectionAnchor.ANCHORED_AT_START">
            <td><code>ANCHORED_AT_START</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="SelectionAnchor.ANCHORED_AT_END">
            <td><code>ANCHORED_AT_END</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### TextFieldState  {#TextFieldState data-text="TextFieldState"}


*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=15)*

<p>Current state of the <code>TextField</code>.
Lists current revision number for the content. Any time the revision number is
incremented, all these Positions become invalid, and a new <code>TextFieldState</code>
should be obtained using <code>TextField.WatchState</code>.</p>
<p>Assumptions:</p>
<ul>
<li>No cursor support</li>
<li>No selection support</li>
<li>No composition/dead key support</li>
</ul>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TextFieldState.revision">
            <td>1</td>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>Revision is an opaque identifier of the state. It should not be a subject of assumptions
or manipulations for the client. Client's responsibility is to ensure the revision is
up to date using <code>ReadableTextField.WatchState()</code> prior to modifying text contents in
the field.
Revision is incremented any time anything about the state is changed.
Examples:</p>
<ul>
<li>content in the text field is changed
Required.</li>
</ul>

</td>
        </tr><tr id="TextFieldState.document">
            <td>2</td>
            <td><code>document</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>The start and end of the entire text field.
Required.</p>

</td>
        </tr></table>

### TextFieldStateLegacy  {#TextFieldStateLegacy data-text="TextFieldStateLegacy"}


*Defined in [fuchsia.ui.text/text_field_legacy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field_legacy.fidl;l=10)*

<p>Lists the Positions for selection and other related ranges, at a particular
revision number. Any time the revision number is incremented, all these Positions
become invalid, and a new TextFieldStateLegacy is sent through OnUpdate.</p>
<p><b>DEPRECATED </b></p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TextFieldStateLegacy.document">
            <td>1</td>
            <td><code>document</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>(required) The start and end of the entire text field.</p>

</td>
        </tr><tr id="TextFieldStateLegacy.selection">
            <td>2</td>
            <td><code>selection</code></td>
            <td>
                <code><a class='link' href='#Selection'>Selection</a></code>
            </td>
            <td><p>(required) The currently selected range of text.</p>

</td>
        </tr><tr id="TextFieldStateLegacy.composition">
            <td>3</td>
            <td><code>composition</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>The range that indicates the text that is being composed, or currently
receiving suggestions from the keyboard. It should be displayed in some
distinct way, such as underlined.</p>

</td>
        </tr><tr id="TextFieldStateLegacy.composition_highlight">
            <td>4</td>
            <td><code>composition_highlight</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>Some keyboards, notably Japanese, give the user buttons to highlight just a
subset of the composition string for suggestions. It must be equal to or a subset
of the composition range. If the composition range changes, the TextFieldLegacy may
discard this and require the keyboard to create a new one.</p>

</td>
        </tr><tr id="TextFieldStateLegacy.dead_key_highlight">
            <td>5</td>
            <td><code>dead_key_highlight</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td><p>A dead key is a key combination you press before another key to add diacritical
marks, accents, or other changes to the second key. After the first key, a
highlighted character indicates that the next character will be different. This
range is that highlighted character. If the selection moves away from this
highlight range, or if the contents of the highlight range change, the TextFieldLegacy
may discard this and require the keyboard to create a new one.</p>

</td>
        </tr><tr id="TextFieldStateLegacy.revision">
            <td>6</td>
            <td><code>revision</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>(required) This number is increased any time content in the text field is changed,
if the selection is changed, or if anything else about the state is changed.</p>

</td>
        </tr></table>



## **UNIONS**

### ReadableTextField_GetContents_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#ReadableTextField_GetContents_Result data-text="ReadableTextField_GetContents_Result"}
*Defined in [fuchsia.ui.text/text_field.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.ui.text/text_field.fidl;l=68)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="ReadableTextField_GetContents_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ReadableTextField_GetContents_Response'>ReadableTextField_GetContents_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="ReadableTextField_GetContents_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td>
</td>
        </tr></table>







