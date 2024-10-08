<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.wm

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Controls {#Controls}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=20)*


### Cycle {#Controls.Cycle}

<p>Shifts all views forward by one position, view at position 0 is moved to the end.</p>



#### Request {#Controls.Cycle_Request}

&lt;EMPTY&gt;


#### Response {#Controls.Cycle_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controls_Cycle_Result'>Controls_Cycle_Result</a></code>
            </td>
        </tr>
</table>

### Focus {#Controls.Focus}

<p>Sets keyboard focus to the view at <code>position</code> and makes that view visible.</p>



#### Request {#Controls.Focus_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Controls.Focus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controls_Focus_Result'>Controls_Focus_Result</a></code>
            </td>
        </tr>
</table>

### List {#Controls.List}

<p>List ids of all views in the order they are being presented.</p>



#### Request {#Controls.List_Request}

&lt;EMPTY&gt;


#### Response {#Controls.List_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controls_List_Result'>Controls_List_Result</a></code>
            </td>
        </tr>
</table>

### SetOrder {#Controls.SetOrder}

<p>Moves the view at the given <code>old_position</code> to the given <code>new_position</code>.
Items in between are shifted and all other views keep their same relative order.
Window Manager expects both positions to be within the range of the length of
views currently presented. If invalid args are provided, the command will not
execute and an error message will be logged.</p>



#### Request {#Controls.SetOrder_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>old_position</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
        <tr>
            <td><code>new_position</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#Controls.SetOrder_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Controls_SetOrder_Result'>Controls_SetOrder_Result</a></code>
            </td>
        </tr>
</table>

## Screensaver {#Screensaver}
*Defined in [fuchsia.wm/screensaver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/screensaver.fidl;l=20)*
<p>The Screensaver protocol is used to control the screensaver.</p>
<p>The client can use this protocol to check if the screensaver is
supported and to turn the screensaver on or off.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### Set {#Screensaver.Set}

<p>Changes Screensaver state.</p>



#### Request {#Screensaver.Set_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>screensaver_on</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr>
</table>


#### Response {#Screensaver.Set_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Screensaver_Set_Result'>Screensaver_Set_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Controls_Cycle_Response  {#Controls_Cycle_Response data-text="Controls_Cycle_Response"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=37)*

&lt;EMPTY&gt;

### Controls_Focus_Response  {#Controls_Focus_Response data-text="Controls_Focus_Response"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=42)*

&lt;EMPTY&gt;

### Controls_List_Response  {#Controls_List_Response data-text="Controls_List_Response"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=22)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Controls_List_Response.views">
            <td><code>views</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#ListedView'>ListedView</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Controls_SetOrder_Response  {#Controls_SetOrder_Response data-text="Controls_SetOrder_Response"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=34)*

&lt;EMPTY&gt;

### ListedView  {#ListedView data-text="ListedView"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=14)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ListedView.position">
            <td><code>position</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="ListedView.id">
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#ViewId'>ViewId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Screensaver_Set_Response  {#Screensaver_Set_Response data-text="Screensaver_Set_Response"}
*Defined in [fuchsia.wm/screensaver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/screensaver.fidl;l=25)*

&lt;EMPTY&gt;


## **ENUMS**

### ScreensaverError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ScreensaverError data-text="ScreensaverError"}
Type: <code>uint32</code>

*Defined in [fuchsia.wm/screensaver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/screensaver.fidl;l=7)*
<p>The possible errors from the Screensaver protocol.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ScreensaverError.NOT_SUPPORTED">
<td><h3 id="ScreensaverError.NOT_SUPPORTED" class="add-link hide-from-toc">NOT_SUPPORTED</h3></td>
            <td><code>1</code></td>
            <td><p>Current product doesn't support screensaver.</p>
</td>
        </tr>
        <tr id="ScreensaverError.BAD_OPERATION">
<td><h3 id="ScreensaverError.BAD_OPERATION" class="add-link hide-from-toc">BAD_OPERATION</h3></td>
            <td><code>2</code></td>
            <td><p>A general error occurred during the method call.</p>
</td>
        </tr>
</table>



## **UNIONS**

### Controls_Cycle_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controls_Cycle_Result data-text="Controls_Cycle_Result"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controls_Cycle_Result.response">
<td><h3 id="Controls_Cycle_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controls_Cycle_Response'>Controls_Cycle_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controls_Cycle_Result.framework_err">
<td><h3 id="Controls_Cycle_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controls_Focus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controls_Focus_Result data-text="Controls_Focus_Result"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=42)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controls_Focus_Result.response">
<td><h3 id="Controls_Focus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controls_Focus_Response'>Controls_Focus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controls_Focus_Result.framework_err">
<td><h3 id="Controls_Focus_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controls_List_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controls_List_Result data-text="Controls_List_Result"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=22)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controls_List_Result.response">
<td><h3 id="Controls_List_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controls_List_Response'>Controls_List_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controls_List_Result.framework_err">
<td><h3 id="Controls_List_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Controls_SetOrder_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Controls_SetOrder_Result data-text="Controls_SetOrder_Result"}
*Defined in [fuchsia.wm/controls.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=34)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Controls_SetOrder_Result.response">
<td><h3 id="Controls_SetOrder_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Controls_SetOrder_Response'>Controls_SetOrder_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Controls_SetOrder_Result.framework_err">
<td><h3 id="Controls_SetOrder_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### Screensaver_Set_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Screensaver_Set_Result data-text="Screensaver_Set_Result"}
*Defined in [fuchsia.wm/screensaver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/screensaver.fidl;l=25)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Screensaver_Set_Result.response">
<td><h3 id="Screensaver_Set_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Screensaver_Set_Response'>Screensaver_Set_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Screensaver_Set_Result.err">
<td><h3 id="Screensaver_Set_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ScreensaverError'>ScreensaverError</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ViewId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.wm/controls.fidl;l=12">ViewId</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='../fuchsia.element/'>fuchsia.element</a>/<a class='link' href='../fuchsia.element/#MAX_ANNOTATION_KEY_VALUE_SIZE'>MAX_ANNOTATION_KEY_VALUE_SIZE</a></code>]</td>
            <td></td>
        </tr>
</table>
