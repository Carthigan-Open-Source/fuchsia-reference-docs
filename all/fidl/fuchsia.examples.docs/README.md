<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.examples.docs

<p>Library containing example FIDL used throughout the Fuchsia documentation.</p>


## **PROTOCOLS**

## A {#A}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=9)*



### B {#A.B}



#### Request {#A.B_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## BadFoo {#BadFoo}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=91)*



### GetBar {#BadFoo.GetBar}



#### Request {#BadFoo.GetBar_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#BadFoo.GetBar_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Bar'>Bar</a></code>
            </td>
        </tr></table>

## Bar {#Bar}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=408)*



## BarIterator {#BarIterator}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=292)*



### GetNext {#BarIterator.GetNext}



#### Request {#BarIterator.GetNext_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BarIterator.GetNext_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>

## BarTransaction {#BarTransaction}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=265)*



### Add {#BarTransaction.Add}



#### Request {#BarTransaction.Add_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



### Commit {#BarTransaction.Commit}



#### Request {#BarTransaction.Commit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BarTransaction.Commit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## Baz {#Baz}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=411)*



## Calculator {#Calculator}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=326)*



### Add {#Calculator.Add}



#### Request {#Calculator.Add_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>a</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>b</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#Calculator.Add_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sum</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### Clear {#Calculator.Clear}



#### Request {#Calculator.Clear_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Divide {#Calculator.Divide}



#### Request {#Calculator.Divide_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>dividend</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>divisor</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>


#### Response {#Calculator.Divide_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Calculator_Divide_Result'>Calculator_Divide_Result</a></code>
            </td>
        </tr></table>

### OnError {#Calculator.OnError}





#### Response {#Calculator.OnError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## Canvas {#Canvas}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=198)*



### Clear {#Canvas.Clear}



#### Request {#Canvas.Clear_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### DiscardImage {#Canvas.DiscardImage}



#### Request {#Canvas.DiscardImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Flush {#Canvas.Flush}



#### Request {#Canvas.Flush_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Canvas.Flush_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### PaintImage {#Canvas.PaintImage}



#### Request {#Canvas.PaintImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### PaintMoustache {#Canvas.PaintMoustache}



#### Request {#Canvas.PaintMoustache_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### PaintSmileyFace {#Canvas.PaintSmileyFace}



#### Request {#Canvas.PaintSmileyFace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### UploadImage {#Canvas.UploadImage}



#### Request {#Canvas.UploadImage_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>image</code></td>
            <td>
                <code><a class='link' href='#Image'>Image</a></code>
            </td>
        </tr></table>



## ChannelBasedGetter {#ChannelBasedGetter}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=298)*



### GetBars {#ChannelBasedGetter.GetBars}



#### Request {#ChannelBasedGetter.GetBars_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BarIterator'>BarIterator</a>&gt;</code>
            </td>
        </tr></table>



## Clock {#Clock}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=274)*



### CurrentTimeZone {#Clock.CurrentTimeZone}



#### Request {#Clock.CurrentTimeZone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.CurrentTimeZone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### Now {#Clock.Now}



#### Request {#Clock.Now_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Clock.Now_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>

## Codec {#Codec}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=102)*



## Codec2 {#Codec2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=116)*



### OnReady {#Codec2.OnReady}





#### Response {#Codec2.OnReady_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## CodecProvider {#CodecProvider}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=105)*



### TryToCreateCodec {#CodecProvider.TryToCreateCodec}



#### Request {#CodecProvider.TryToCreateCodec_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#CodecParams'>CodecParams</a></code>
            </td>
        </tr><tr>
            <td><code>codec</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Codec'>Codec</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#CodecProvider.TryToCreateCodec_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>succeed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## CodecProvider2 {#CodecProvider2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=120)*



### TryToCreateCodec {#CodecProvider2.TryToCreateCodec}



#### Request {#CodecProvider2.TryToCreateCodec_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#CodecParams'>CodecParams</a></code>
            </td>
        </tr><tr>
            <td><code>codec</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Codec2'>Codec2</a>&gt;</code>
            </td>
        </tr></table>



## DeathWish {#DeathWish}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=149)*



### OnFatalError {#DeathWish.OnFatalError}





#### Response {#DeathWish.OnFatalError_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error_code</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Drawer {#Drawer}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=224)*



### Circle {#Drawer.Circle}



#### Request {#Drawer.Circle_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>radius</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### SetBackground {#Drawer.SetBackground}



#### Request {#Drawer.SetBackground_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### SetForeground {#Drawer.SetForeground}



#### Request {#Drawer.SetForeground_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### Square {#Drawer.Square}



#### Request {#Drawer.Square_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>diagonal</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



## EventBasedGetter {#EventBasedGetter}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=282)*



### GetBars {#EventBasedGetter.GetBars}



#### Request {#EventBasedGetter.GetBars_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnBars {#EventBasedGetter.OnBars}





#### Response {#EventBasedGetter.OnBars_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>

### OnBarsDone {#EventBasedGetter.OnBarsDone}





#### Response {#EventBasedGetter.OnBarsDone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Exporter {#Exporter}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=326)*



### ExportThing {#Exporter.ExportThing}



#### Request {#Exporter.ExportThing_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>client_assigned_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>export_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>



## File {#File}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=34)*

<p>An abstract representation of a <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a> whose layout is flat.</p>


### GetBuffer {#File.GetBuffer}

<p>Acquires a <a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a> representing this file, if
there is one, with the requested access rights.</p>
<h2>Rights</h2>
<p>This method requires the following rights:</p>
<ul>
<li><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OPEN_RIGHT_WRITABLE'>OPEN_RIGHT_WRITABLE</a> if <code>flags</code> includes
<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#VMO_FLAG_WRITE'>VMO_FLAG_WRITE</a>.</li>
<li><a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#OPEN_RIGHT_READABLE'>OPEN_RIGHT_READABLE</a> if <code>flags</code> includes
<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#VMO_FLAG_READ'>VMO_FLAG_READ</a> or <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#VMO_FLAG_EXEC'>VMO_FLAG_EXEC</a>.</li>
</ul>
<ul>
<li>request <code>flags</code> a bit field composing any of
<code>VMO_FLAG_READ</code>, <code>VMO_FLAG_WRITE</code>, or <code>VMO_FLAG_EXEC</code>.</li>
</ul>
<ul>
<li>response <code>buffer</code> the requested <code>fuchsia.mem/Buffer</code>, or
null if there was an error, or the buffer does not exist.</li>
</ul>
<ul>
<li>error a zx_status value indicating success or failure.</li>
<li>see <a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a>
<a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a>:
https://fuchsia.googlesource.com/fuchsia/+/9853fad50ca70256f0e86201c0e20424f1c25ab5/zircon/system/fidl/fuchsia-io/io.fidl</li>
</ul>


#### Request {#File.GetBuffer_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#File.GetBuffer_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File_GetBuffer_Result'>File_GetBuffer_Result</a></code>
            </td>
        </tr></table>

## FontController {#FontController}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=249)*



### Bold {#FontController.Bold}



#### Request {#FontController.Bold_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### Italic {#FontController.Italic}



#### Request {#FontController.Italic_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetFontName {#FontController.SetFontName}



#### Request {#FontController.SetFontName_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fontname</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetPointSize {#FontController.SetPointSize}



#### Request {#FontController.SetPointSize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>points</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### Strikethrough {#FontController.Strikethrough}



#### Request {#FontController.Strikethrough_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### Underscore {#FontController.Underscore}



#### Request {#FontController.Underscore_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## Foo {#Foo}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=405)*



## Foo1 {#Foo1}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=254)*



### AddBars {#Foo1.AddBars}



#### Request {#Foo1.AddBars_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



### UseTheBars {#Foo1.UseTheBars}



#### Request {#Foo1.UseTheBars_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Foo1.UseTheBars_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## Foo2 {#Foo2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=274)*



### StartBarTransaction {#Foo2.StartBarTransaction}



#### Request {#Foo2.StartBarTransaction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transaction</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BarTransaction'>BarTransaction</a>&gt;</code>
            </td>
        </tr></table>



## FooController {#FooController}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=342)*



## FooProvider {#FooProvider}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=131)*



### WatchFoo {#FooProvider.WatchFoo}



#### Request {#FooProvider.WatchFoo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>


#### Response {#FooProvider.WatchFoo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code><a class='link' href='#Foo'>Foo</a></code>
            </td>
        </tr></table>

## Frobinator {#Frobinator}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=33)*



### Frobinate {#Frobinator.Frobinate}



#### Request {#Frobinator.Frobinate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Frobinator.Frobinate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Frobinate_Result'>Frobinator_Frobinate_Result</a></code>
            </td>
        </tr></table>

## Frobinator2 {#Frobinator2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=47)*



### Frobinate {#Frobinator2.Frobinate}



#### Request {#Frobinator2.Frobinate_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Frobinator2.Frobinate_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#SuccessValue'>SuccessValue</a>?</code>
            </td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#MyStatusCode'>MyStatusCode</a></code>
            </td>
        </tr></table>

## GoodFoo {#GoodFoo}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=83)*



### GetBar {#GoodFoo.GetBar}



#### Request {#GoodFoo.GetBar_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>bar</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



## Hasher {#Hasher}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=75)*



### Hash {#Hasher.Hash}



#### Request {#Hasher.Hash_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response {#Hasher.Hash_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>uint8[10]</code>
            </td>
        </tr></table>

## HighVolumeSink {#HighVolumeSink}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=243)*



### Commit {#HighVolumeSink.Commit}



#### Request {#HighVolumeSink.Commit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#HighVolumeSink.Commit_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MyStatus'>MyStatus</a></code>
            </td>
        </tr></table>

### Enqueue {#HighVolumeSink.Enqueue}



#### Request {#HighVolumeSink.Enqueue_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>commands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MyCommand'>MyCommand</a>&gt;</code>
            </td>
        </tr></table>



## Horologist {#Horologist}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=285)*



### SetCurrentTimeZone {#Horologist.SetCurrentTimeZone}



#### Request {#Horologist.SetCurrentTimeZone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetTime {#Horologist.SetTime}



#### Request {#Horologist.SetTime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>



## Importer {#Importer}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=333)*



### ImportThing {#Importer.ImportThing}



#### Request {#Importer.ImportThing_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>some_other_client_assigned_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>import_token</code></td>
            <td>
                <code>handle&lt;eventpair&gt;</code>
            </td>
        </tr></table>



## Listener {#Listener}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=141)*



### OnBar {#Listener.OnBar}



#### Request {#Listener.OnBar_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>


#### Response {#Listener.OnBar_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## MyProtocol {#MyProtocol}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=16)*



## NetworkScanner {#NetworkScanner}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=157)*



### OnNetworkDiscovered {#NetworkScanner.OnNetworkDiscovered}





#### Response {#NetworkScanner.OnNetworkDiscovered_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>network</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OnScanFinished {#NetworkScanner.OnScanFinished}





#### Response {#NetworkScanner.OnScanFinished_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ScanForNetworks {#NetworkScanner.ScanForNetworks}



#### Request {#NetworkScanner.ScanForNetworks_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Node {#Node}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=30)*



## Org {#Org}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=47)*



### Productionize {#Org.Productionize}



#### Request {#Org.Productionize_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Qux {#Qux}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=414)*



## RealCalculator {#RealCalculator}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=195)*



## SceneryController {#SceneryController}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=213)*



### SetBackground {#SceneryController.SetBackground}



#### Request {#SceneryController.SetBackground_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### SetForeground {#SceneryController.SetForeground}



#### Request {#SceneryController.SetForeground_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



## Science {#Science}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=40)*



### Experiment {#Science.Experiment}



#### Request {#Science.Experiment_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Sender {#Sender}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=58)*



### Emit {#Sender.Emit}



#### Request {#Sender.Emit_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
        </tr></table>



## ServiceHub {#ServiceHub}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=387)*



### GetBar {#ServiceHub.GetBar}



#### Request {#ServiceHub.GetBar_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bar</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



### GetBaz {#ServiceHub.GetBaz}



#### Request {#ServiceHub.GetBaz_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>baz</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Baz'>Baz</a>&gt;</code>
            </td>
        </tr></table>



### GetFoo {#ServiceHub.GetFoo}



#### Request {#ServiceHub.GetFoo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Foo'>Foo</a>&gt;</code>
            </td>
        </tr></table>



### GetQux {#ServiceHub.GetQux}



#### Request {#ServiceHub.GetQux_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>qux</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Qux'>Qux</a>&gt;</code>
            </td>
        </tr></table>



## SimpleProtocol {#SimpleProtocol}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=32)*



### DynamicCountOfFixedArguments {#SimpleProtocol.DynamicCountOfFixedArguments}



#### Request {#SimpleProtocol.DynamicCountOfFixedArguments_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>inputs</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1024]</code>
            </td>
        </tr></table>



## SystemClock {#SystemClock}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=296)*



### CurrentTimeZone {#SystemClock.CurrentTimeZone}



#### Request {#SystemClock.CurrentTimeZone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SystemClock.CurrentTimeZone_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### Now {#SystemClock.Now}



#### Request {#SystemClock.Now_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#SystemClock.Now_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>

### SetCurrentTimeZone {#SystemClock.SetCurrentTimeZone}



#### Request {#SystemClock.SetCurrentTimeZone_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetTime {#SystemClock.SetTime}



#### Request {#SystemClock.SetTime_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>



## TheManagerOfOtherSorts {#TheManagerOfOtherSorts}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=372)*



### Replace {#TheManagerOfOtherSorts.Replace}

<p>Description how the override modifies the behavior.</p>
<p>This replaces the setting.</p>


#### Request {#TheManagerOfOtherSorts.Replace_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#Settings'>Settings</a></code>
            </td>
        </tr></table>


#### Response {#TheManagerOfOtherSorts.Replace_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## TheManagerOfSomeSorts {#TheManagerOfSomeSorts}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=359)*



### Update {#TheManagerOfSomeSorts.Update}

<p>Description how the update modifies the behavior.</p>
<p>Only fields present in the settings value will be changed.</p>


#### Request {#TheManagerOfSomeSorts.Update_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#Settings'>Settings</a></code>
            </td>
        </tr></table>


#### Response {#TheManagerOfSomeSorts.Update_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## TokenBasedGetter {#TokenBasedGetter}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=312)*



### GetEntries {#TokenBasedGetter.GetEntries}



#### Request {#TokenBasedGetter.GetEntries_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a>?</code>
            </td>
        </tr></table>


#### Response {#TokenBasedGetter.GetEntries_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Entry'>Entry</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>next_token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a>?</code>
            </td>
        </tr></table>

## View1 {#View1}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=169)*



### NotifyInputEventHandled {#View1.NotifyInputEventHandled}



#### Request {#View1.NotifyInputEventHandled_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnInputEvent {#View1.OnInputEvent}





#### Response {#View1.OnInputEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#InputEvent'>InputEvent</a></code>
            </td>
        </tr></table>

## View2 {#View2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=180)*



### NotifyEventsHandled {#View2.NotifyEventsHandled}



#### Request {#View2.NotifyEventsHandled_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>last_seq</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### OnFocusChangedEvent {#View2.OnFocusChangedEvent}





#### Response {#View2.OnFocusChangedEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#FocusChangedEvent'>FocusChangedEvent</a></code>
            </td>
        </tr><tr>
            <td><code>seq</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### OnInputEvent {#View2.OnInputEvent}





#### Response {#View2.OnInputEvent_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#InputEvent'>InputEvent</a></code>
            </td>
        </tr><tr>
            <td><code>seq</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

## Writer {#Writer}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=238)*



### SetBackground {#Writer.SetBackground}



#### Request {#Writer.SetBackground_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### SetForeground {#Writer.SetForeground}



#### Request {#Writer.SetForeground_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### Text {#Writer.Text}



#### Request {#Writer.Text_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr><tr>
            <td><code>message</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>





## **STRUCTS**

### Args  {#Args data-text="Args"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=128)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Arrays  {#Arrays data-text="Arrays"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=118)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Arrays.matrix">
            <td><code>matrix</code></td>
            <td>
                <code>float32[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Arrays.form">
            <td><code>form</code></td>
            <td>
                <code>[10]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Calculator_Divide_Response  {#Calculator_Divide_Response data-text="Calculator_Divide_Response"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=336)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Calculator_Divide_Response.quotient">
            <td><code>quotient</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Calculator_Divide_Response.remainder">
            <td><code>remainder</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Cart  {#Cart data-text="Cart"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=7)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cart.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Item'>Item</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Circle  {#Circle data-text="Circle"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=22)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Circle.filled">
            <td><code>filled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Circle.center">
            <td><code>center</code></td>
            <td>
                <code><a class='link' href='#CirclePoint'>CirclePoint</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Circle.radius">
            <td><code>radius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Circle.color">
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Circle.dashed">
            <td><code>dashed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CirclePoint  {#CirclePoint data-text="CirclePoint"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CirclePoint.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="CirclePoint.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### CodecParams  {#CodecParams data-text="CodecParams"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=100)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Color  {#Color data-text="Color"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=14)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Color.r">
            <td><code>r</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Color.g">
            <td><code>g</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Color.b">
            <td><code>b</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ColorCorrection  {#ColorCorrection data-text="ColorCorrection"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=345)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### CreateResource  {#CreateResource data-text="CreateResource"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=56)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Document  {#Document data-text="Document"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=129)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Document.title">
            <td><code>title</code></td>
            <td>
                <code>string[40]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Document.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Entry  {#Entry data-text="Entry"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=305)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### File_GetBuffer_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#File_GetBuffer_Response data-text="File_GetBuffer_Response"}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=59)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File_GetBuffer_Response.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### FocusChangedEvent  {#FocusChangedEvent data-text="FocusChangedEvent"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=177)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Frobinator_Frobinate_Response  {#Frobinator_Frobinate_Response data-text="Frobinator_Frobinate_Response"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=34)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frobinator_Frobinate_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#SuccessValue'>SuccessValue</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Handles [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Handles data-text="Handles"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=160)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Handles.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Handles.c">
            <td><code>c</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Image  {#Image data-text="Image"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=195)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### InlineObject  {#InlineObject data-text="InlineObject"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=348)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InlineObject.content_a">
            <td><code>content_a</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InlineObject.vector">
            <td><code>vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OutOfLineStructAtLevel1'>OutOfLineStructAtLevel1</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="InlineObject.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#TableInlineAtLevel0'>TableInlineAtLevel0</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### InputEvent  {#InputEvent data-text="InputEvent"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=166)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Ipv4Address  {#Ipv4Address data-text="Ipv4Address"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=19)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv4Address.octets">
            <td><code>octets</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Item  {#Item data-text="Item"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=11)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Item.product">
            <td><code>product</code></td>
            <td>
                <code><a class='link' href='#Product'>Product</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Item.quantity">
            <td><code>quantity</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Left  {#Left data-text="Left"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=177)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Message  {#Message data-text="Message"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=308)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Message.baseline">
            <td><code>baseline</code></td>
            <td>
                <code><a class='link' href='#StoryID'>StoryID</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Message.chapters">
            <td><code>chapters</code></td>
            <td>
                <code><a class='link' href='#Chapters'>Chapters</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MyRequest  {#MyRequest data-text="MyRequest"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=85)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MyRequest.serial">
            <td><code>serial</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MyRequest.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="MyRequest.options">
            <td><code>options</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MyStatus  {#MyStatus data-text="MyStatus"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=226)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### MyStruct  {#MyStruct data-text="MyStruct"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=34)*

<p>and this one is too, but it also ends up in the generated code</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MyStruct.f">
            <td><code>f</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### MyType  {#MyType data-text="MyType"}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=8)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Order  {#Order data-text="Order"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=110)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Order.beverage">
            <td><code>beverage</code></td>
            <td>
                <code><a class='link' href='#Beverage'>Beverage</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Order.vessel">
            <td><code>vessel</code></td>
            <td>
                <code><a class='link' href='#Vessel'>Vessel</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### OutOfLineStructAtLevel1  {#OutOfLineStructAtLevel1 data-text="OutOfLineStructAtLevel1"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=354)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLineStructAtLevel1.content_b">
            <td><code>content_b</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Point  {#Point data-text="Point"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=34)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Point.x">
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Point.y">
            <td><code>y</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### PokeCmd  {#PokeCmd data-text="PokeCmd"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=229)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PokeCmd.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="PokeCmd.y">
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ProdCmd  {#ProdCmd data-text="ProdCmd"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=234)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProdCmd.message">
            <td><code>message</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Product  {#Product data-text="Product"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=16)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Product.sku">
            <td><code>sku</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Product.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Product.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Product.price">
            <td><code>price</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### RawBytes  {#RawBytes data-text="RawBytes"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=315)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RawBytes.head">
            <td><code>head</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="RawBytes.rest">
            <td><code>rest</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Record [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Record data-text="Record"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=199)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Record.c">
            <td><code>c</code></td>
            <td>
                <code><a class='link' href='#Calculator'>Calculator</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Record.s">
            <td><code>s</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Science'>Science</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Record.r">
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RealCalculator'>RealCalculator</a>?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Rect  {#Rect data-text="Rect"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=29)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rect.top_left">
            <td><code>top_left</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Rect.bottom_right">
            <td><code>bottom_right</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Region  {#Region data-text="Region"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Region.rects">
            <td><code>rects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rect'>Rect</a>&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ReleaseResource  {#ReleaseResource data-text="ReleaseResource"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=58)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Right  {#Right data-text="Right"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=179)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Scene  {#Scene data-text="Scene"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=54)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Scene.background_rgb">
            <td><code>background_rgb</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>16742399</td>
        </tr><tr id="Scene.foreground_rgb">
            <td><code>foreground_rgb</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Sprite  {#Sprite data-text="Sprite"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=62)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Sprite.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Sprite.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Sprite.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Sprite.color">
            <td><code>color</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Sprite.visible">
            <td><code>visible</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### SuccessValue  {#SuccessValue data-text="SuccessValue"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=24)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Time  {#Time data-text="Time"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=271)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Token  {#Token data-text="Token"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=308)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Token.opaque">
            <td><code>opaque</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Vectors  {#Vectors data-text="Vectors"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=140)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Vectors.params">
            <td><code>params</code></td>
            <td>
                <code>vector&lt;int32&gt;[10]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Vectors.blob">
            <td><code>blob</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Vectors.nullable_vector_of_strings">
            <td><code>nullable_vector_of_strings</code></td>
            <td>
                <code>vector&lt;string&gt;[24]?</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Vectors.vector_of_nullable_strings">
            <td><code>vector_of_nullable_strings</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="Vectors.complex">
            <td><code>complex</code></td>
            <td>
                <code>vector&lt;vector&lt;array&gt;&gt;</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### ViolinWidget  {#ViolinWidget data-text="ViolinWidget"}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=68)*

<p>A widget displaying violins on the screen.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ViolinWidget.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A monotonically increasing id, uniquely identifying the widget.</p>

</td>
            <td>No default</td>
        </tr><tr id="ViolinWidget.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
            <td><p>Location of the top left corner of the widget.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### Widget  {#Widget data-text="Widget"}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=22)*

<p>A representation of violins displayed on the screen.</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Widget.id">
            <td><code>id</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>A monotonically increasing id, uniquely identifying the widget.</p>

</td>
            <td>No default</td>
        </tr><tr id="Widget.location">
            <td><code>location</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
            <td><p>Location of the top left corner of the widget.</p>

</td>
            <td>No default</td>
        </tr>
</table>

### WithAttribute  {#WithAttribute data-text="WithAttribute"}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=26)*

<p>Foo</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### WithThreeSlashes  {#WithThreeSlashes data-text="WithThreeSlashes"}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=20)*

<p>Foo</p>



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Beverage [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Beverage}
Type: <code>uint8</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=92)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Beverage.WATER">
            <td><code>WATER</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Beverage.COFFEE">
            <td><code>COFFEE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Beverage.TEA">
            <td><code>TEA</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Beverage.WHISKEY">
            <td><code>WHISKEY</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### DivisionError [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#DivisionError}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=322)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DivisionError.DIVIDE_BY_ZERO">
            <td><code>DIVIDE_BY_ZERO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### FileType [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#FileType}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=418)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FileType.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="FileType.GIF">
            <td><code>GIF</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>

### MyErrorCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MyErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyErrorCode.MISSING_FOO">
            <td><code>MISSING_FOO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="MyErrorCode.NO_BAR">
            <td><code>NO_BAR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### MyStatusCode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#MyStatusCode}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=41)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyStatusCode.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="MyStatusCode.MISSING_FOO">
            <td><code>MISSING_FOO</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="MyStatusCode.NO_BAR">
            <td><code>NO_BAR</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr></table>

### Vessel [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Vessel}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=100)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Vessel.CUP">
            <td><code>CUP</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="Vessel.BOWL">
            <td><code>BOWL</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="Vessel.TUREEN">
            <td><code>TUREEN</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="Vessel.JUG">
            <td><code>JUG</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### Profile  {#Profile data-text="Profile"}


*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=170)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Profile.locales">
            <td>1</td>
            <td><code>locales</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Profile.calendars">
            <td>2</td>
            <td><code>calendars</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
        </tr><tr id="Profile.time_zones">
            <td>3</td>
            <td><code>time_zones</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td>
</td>
        </tr></table>

### Settings  {#Settings data-text="Settings"}


*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=348)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Settings.magnification_enabled">
            <td>1</td>
            <td><code>magnification_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="Settings.magnification_zoom_factor">
            <td>2</td>
            <td><code>magnification_zoom_factor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td>
</td>
        </tr><tr id="Settings.screen_reader_enabled">
            <td>3</td>
            <td><code>screen_reader_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="Settings.color_inversion_enabled">
            <td>4</td>
            <td><code>color_inversion_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td>
</td>
        </tr><tr id="Settings.color_correction">
            <td>5</td>
            <td><code>color_correction</code></td>
            <td>
                <code><a class='link' href='#ColorCorrection'>ColorCorrection</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Settings.color_adjustment_matrix">
            <td>6</td>
            <td><code>color_adjustment_matrix</code></td>
            <td>
                <code>float32[9]</code>
            </td>
            <td>
</td>
        </tr></table>

### TableInlineAtLevel0  {#TableInlineAtLevel0 data-text="TableInlineAtLevel0"}


*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=358)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TableInlineAtLevel0.content_c">
            <td>1</td>
            <td><code>content_c</code></td>
            <td>
                <code>string</code>
            </td>
            <td>
</td>
        </tr></table>

### Value  {#Value data-text="Value"}


*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=41)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Value.command">
            <td>1</td>
            <td><code>command</code></td>
            <td>
                <code>int16</code>
            </td>
            <td>
</td>
        </tr><tr id="Value.data">
            <td>2</td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Circle'>Circle</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Value.offset">
            <td>3</td>
            <td><code>offset</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr></table>



## **UNIONS**

### Calculator_Divide_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Calculator_Divide_Result data-text="Calculator_Divide_Result"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=336)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Calculator_Divide_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Calculator_Divide_Response'>Calculator_Divide_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Calculator_Divide_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DivisionError'>DivisionError</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Command [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Command data-text="Command"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=61)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Command.create_resource">
            <td><code>create_resource</code></td>
            <td>
                <code><a class='link' href='#CreateResource'>CreateResource</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Command.release_resource">
            <td><code>release_resource</code></td>
            <td>
                <code><a class='link' href='#ReleaseResource'>ReleaseResource</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Either [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Either data-text="Either"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=182)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Either.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#Left'>Left</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Either.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#Right'>Right</a></code>
            </td>
            <td>
</td>
        </tr></table>

### File_GetBuffer_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#File_GetBuffer_Result data-text="File_GetBuffer_Result"}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=59)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="File_GetBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File_GetBuffer_Response'>File_GetBuffer_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="File_GetBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### FlexibleEither [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#FlexibleEither data-text="FlexibleEither"}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=189)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleEither.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#Left'>Left</a></code>
            </td>
            <td>
</td>
        </tr><tr id="FlexibleEither.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#Right'>Right</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Frobinator_Frobinate_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Frobinator_Frobinate_Result data-text="Frobinator_Frobinate_Result"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=34)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_Frobinate_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Frobinate_Response'>Frobinator_Frobinate_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Frobinator_Frobinate_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#MyErrorCode'>MyErrorCode</a></code>
            </td>
            <td>
</td>
        </tr></table>

### MyCommand [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#MyCommand data-text="MyCommand"}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=238)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MyCommand.poke">
            <td><code>poke</code></td>
            <td>
                <code><a class='link' href='#PokeCmd'>PokeCmd</a></code>
            </td>
            <td>
</td>
        </tr><tr id="MyCommand.prod">
            <td><code>prod</code></td>
            <td>
                <code><a class='link' href='#ProdCmd'>ProdCmd</a></code>
            </td>
            <td>
</td>
        </tr></table>

### UnionValue [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#UnionValue data-text="UnionValue"}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=49)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="UnionValue.command">
            <td><code>command</code></td>
            <td>
                <code>int16</code>
            </td>
            <td>
</td>
        </tr><tr id="UnionValue.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Circle'>Circle</a></code>
            </td>
            <td>
</td>
        </tr><tr id="UnionValue.offset">
            <td><code>offset</code></td>
            <td>
                <code>float64</code>
            </td>
            <td>
</td>
        </tr></table>



## **BITS**

### AllowableSegments [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#AllowableSegments}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=82)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AllowableSegments.TOLL_ROADS">
            <td>TOLL_ROADS</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="AllowableSegments.HIGHWAYS">
            <td>HIGHWAYS</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="AllowableSegments.BIKE_PATHS">
            <td>BIKE_PATHS</td>
            <td>4</td>
            <td>
</td>
        </tr></table>

### InfoFeatures [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#InfoFeatures}
Type: <code>uint8</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=72)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InfoFeatures.WLAN">
            <td>WLAN</td>
            <td>1</td>
            <td><p>If present, this device represents WLAN hardware</p>

</td>
        </tr><tr id="InfoFeatures.SYNTH">
            <td>SYNTH</td>
            <td>2</td>
            <td><p>If present, this device is synthetic (not backed by h/w)</p>

</td>
        </tr><tr id="InfoFeatures.LOOPBACK">
            <td>LOOPBACK</td>
            <td>4</td>
            <td><p>If present, this device receives all messages it sends</p>

</td>
        </tr></table>

### InfoFeaturesBits [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#InfoFeaturesBits}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=74)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InfoFeaturesBits.WLAN">
            <td>WLAN</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="InfoFeaturesBits.SYNTH">
            <td>SYNTH</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="InfoFeaturesBits.LOOPBACK">
            <td>LOOPBACK</td>
            <td>4</td>
            <td>
</td>
        </tr></table>

### InfoFeaturesHex [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#InfoFeaturesHex}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=66)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InfoFeaturesHex.WLAN">
            <td>WLAN</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="InfoFeaturesHex.SYNTH">
            <td>SYNTH</td>
            <td>2</td>
            <td>
</td>
        </tr><tr id="InfoFeaturesHex.LOOPBACK">
            <td>LOOPBACK</td>
            <td>4</td>
            <td>
</td>
        </tr></table>

### Mode [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#Mode}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=68)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Mode.READ">
            <td>READ</td>
            <td>1</td>
            <td>
</td>
        </tr><tr id="Mode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td>
</td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ANSWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=42">ANSWER</a></td>
            <td>
                    <code>42</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="ANSWER_IN_BINARY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=43">ANSWER_IN_BINARY</a></td>
            <td>
                    <code>42</code>
                </td>
                <td><code>uint16</code></td>
            <td>
</td>
        </tr>
    <tr id="CONVERSION_FACTOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=49">CONVERSION_FACTOR</a></td>
            <td>
                    <code>1.41421</code>
                </td>
                <td><code>float64</code></td>
            <td>
</td>
        </tr>
    <tr id="DIAMOND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=45">DIAMOND</a></td>
            <td>
                    <code>1746410393481133080</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="ENABLED_FLAG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=40">ENABLED_FLAG</a></td>
            <td>
                    <code>true</code>
                </td>
                <td><code>bool</code></td>
            <td>
</td>
        </tr>
    <tr id="FUCHSIA">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=46">FUCHSIA</a></td>
            <td>
                    <code>4054509061583223046</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_BATCH_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=56">MAX_BATCH_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>int32</code></td>
            <td>
</td>
        </tr>
    <tr id="MAX_NAMES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=17">MAX_NAMES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td>
</td>
        </tr>
    <tr id="MIN_TEMP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=48">MIN_TEMP</a></td>
            <td>
                    <code>-273.15</code>
                </td>
                <td><code>float32</code></td>
            <td>
</td>
        </tr>
    <tr id="MY_DRINK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=50">MY_DRINK</a></td>
            
            <td>
</td>
        </tr>
    <tr id="OFFSET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=41">OFFSET</a></td>
            <td>
                    <code>-33</code>
                </td>
                <td><code>int8</code></td>
            <td>
</td>
        </tr>
    <tr id="POPULATION_USA_2018">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=44">POPULATION_USA_2018</a></td>
            <td>
                    <code>330000000</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="ROADS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=88">ROADS</a></td>
            
            <td>
</td>
        </tr>
    <tr id="USERNAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=47">USERNAME</a></td>
            <td><code>squeenze</code></td>
                    <td><code>String</code></td>
            <td>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Chapters">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=304">Chapters</a></td>
            <td>
                <code>vector</code>[<code>5</code>]</td>
            <td>
</td>
        </tr><tr id="StoryID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=303">StoryID</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX'>MAX</a></code>]</td>
            <td>
</td>
        </tr><tr id="vaddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=13">vaddr</a></td>
            <td>
                <code>uint64</code></td>
            <td>
</td>
        </tr></table>

