[TOC]

# fuchsia.examples.docs

<p>Library containing example FIDL used throughout the Fuchsia documentation.</p>

## **PROTOCOLS**

## A {#A}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=10)*


### B {#fuchsia.examples.docs/A.B}


#### Request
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=78)*


### GetBar {#fuchsia.examples.docs/BadFoo.GetBar}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bar</code></td>
            <td>
                <code><a class='link' href='#Bar'>Bar</a></code>
            </td>
        </tr></table>

## Bar {#Bar}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=285)*


## BarIterator {#BarIterator}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=202)*


### GetNext {#fuchsia.examples.docs/BarIterator.GetNext}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>

## BarTransaction {#BarTransaction}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=183)*


### Add {#fuchsia.examples.docs/BarTransaction.Add}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



### Commit {#fuchsia.examples.docs/BarTransaction.Commit}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## Baz {#Baz}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=288)*


## Calculator {#Calculator}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=293)*


### Add {#fuchsia.examples.docs/Calculator.Add}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>sum</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>

### Clear {#fuchsia.examples.docs/Calculator.Clear}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### Divide {#fuchsia.examples.docs/Calculator.Divide}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Calculator_Divide_Result'>Calculator_Divide_Result</a></code>
            </td>
        </tr></table>

### OnError {#fuchsia.examples.docs/Calculator.OnError}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>status_code</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

## Canvas {#Canvas}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=147)*


### Clear {#fuchsia.examples.docs/Canvas.Clear}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### DiscardImage {#fuchsia.examples.docs/Canvas.DiscardImage}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>image_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>



### Flush {#fuchsia.examples.docs/Canvas.Flush}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>code</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### PaintImage {#fuchsia.examples.docs/Canvas.PaintImage}


#### Request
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



### PaintMoustache {#fuchsia.examples.docs/Canvas.PaintMoustache}


#### Request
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



### PaintSmileyFace {#fuchsia.examples.docs/Canvas.PaintSmileyFace}


#### Request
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



### UploadImage {#fuchsia.examples.docs/Canvas.UploadImage}


#### Request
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=206)*


### GetBars {#fuchsia.examples.docs/ChannelBasedGetter.GetBars}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BarIterator'>BarIterator</a>&gt;</code>
            </td>
        </tr></table>



## Clock {#Clock}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=249)*


### CurrentTimeZone {#fuchsia.examples.docs/Clock.CurrentTimeZone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### Now {#fuchsia.examples.docs/Clock.Now}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>

## Codec {#Codec}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=84)*


## Codec2 {#Codec2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=92)*


### OnReady {#fuchsia.examples.docs/Codec2.OnReady}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## CodecProvider {#CodecProvider}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=86)*


### TryToCreateCodec {#fuchsia.examples.docs/CodecProvider.TryToCreateCodec}


#### Request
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


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>succeed</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

## CodecProvider2 {#CodecProvider2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=96)*


### TryToCreateCodec {#fuchsia.examples.docs/CodecProvider2.TryToCreateCodec}


#### Request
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=115)*


### OnFatalError {#fuchsia.examples.docs/DeathWish.OnFatalError}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>error_code</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Drawer {#Drawer}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=222)*


### Circle {#fuchsia.examples.docs/Drawer.Circle}


#### Request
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



### SetBackground {#fuchsia.examples.docs/Drawer.SetBackground}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### SetForeground {#fuchsia.examples.docs/Drawer.SetForeground}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### Square {#fuchsia.examples.docs/Drawer.Square}


#### Request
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=194)*


### GetBars {#fuchsia.examples.docs/EventBasedGetter.GetBars}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnBars {#fuchsia.examples.docs/EventBasedGetter.OnBars}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>

### OnBarsDone {#fuchsia.examples.docs/EventBasedGetter.OnBarsDone}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## Exporter {#Exporter}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=226)*


### ExportThing {#fuchsia.examples.docs/Exporter.ExportThing}


#### Request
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
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=34)*

<p>An abstract representation of a <a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Node'>Node</a> whose layout is flat.</p>

### GetBuffer {#fuchsia.examples.docs/File.GetBuffer}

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

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#File_GetBuffer_Result'>File_GetBuffer_Result</a></code>
            </td>
        </tr></table>

## FontController {#FontController}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=235)*


### Bold {#fuchsia.examples.docs/FontController.Bold}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### Italic {#fuchsia.examples.docs/FontController.Italic}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### SetFontName {#fuchsia.examples.docs/FontController.SetFontName}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>fontname</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetPointSize {#fuchsia.examples.docs/FontController.SetPointSize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>points</code></td>
            <td>
                <code>int32</code>
            </td>
        </tr></table>



### Strikethrough {#fuchsia.examples.docs/FontController.Strikethrough}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### Underscore {#fuchsia.examples.docs/FontController.Underscore}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>onoff</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



## Foo {#Foo}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=282)*


## Foo1 {#Foo1}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=176)*


### AddBars {#fuchsia.examples.docs/Foo1.AddBars}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bars</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



### UseTheBars {#fuchsia.examples.docs/Foo1.UseTheBars}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## Foo2 {#Foo2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=188)*


### StartBarTransaction {#fuchsia.examples.docs/Foo2.StartBarTransaction}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>transaction</code></td>
            <td>
                <code>request&lt;<a class='link' href='#BarTransaction'>BarTransaction</a>&gt;</code>
            </td>
        </tr></table>



## FooController {#FooController}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=236)*


## FooProvider {#FooProvider}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=103)*


### WatchFoo {#fuchsia.examples.docs/FooProvider.WatchFoo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code><a class='link' href='#Foo'>Foo</a></code>
            </td>
        </tr></table>

## Frobinator {#Frobinator}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=30)*


### Frobinate {#fuchsia.examples.docs/Frobinator.Frobinate}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Frobinate_Result'>Frobinator_Frobinate_Result</a></code>
            </td>
        </tr></table>

## Frobinator2 {#Frobinator2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=42)*


### Frobinate {#fuchsia.examples.docs/Frobinator2.Frobinate}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=73)*


### GetBar {#fuchsia.examples.docs/GoodFoo.GetBar}


#### Request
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
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=74)*


### Hash {#fuchsia.examples.docs/Hasher.Hash}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>uint8[10]</code>
            </td>
        </tr></table>

## HighVolumeSink {#HighVolumeSink}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=169)*


### Commit {#fuchsia.examples.docs/HighVolumeSink.Commit}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#MyStatus'>MyStatus</a></code>
            </td>
        </tr></table>

### Enqueue {#fuchsia.examples.docs/HighVolumeSink.Enqueue}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>commands</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MyCommand'>MyCommand</a>&gt;</code>
            </td>
        </tr></table>



## Horologist {#Horologist}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=256)*


### SetCurrentTimeZone {#fuchsia.examples.docs/Horologist.SetCurrentTimeZone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetTime {#fuchsia.examples.docs/Horologist.SetTime}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>



## Importer {#Importer}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=230)*


### ImportThing {#fuchsia.examples.docs/Importer.ImportThing}


#### Request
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=109)*


### OnBar {#fuchsia.examples.docs/Listener.OnBar}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## MyProtocol {#MyProtocol}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=16)*


## NetworkScanner {#NetworkScanner}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=121)*


### OnNetworkDiscovered {#fuchsia.examples.docs/NetworkScanner.OnNetworkDiscovered}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>network</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### OnScanFinished {#fuchsia.examples.docs/NetworkScanner.OnScanFinished}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### ScanForNetworks {#fuchsia.examples.docs/NetworkScanner.ScanForNetworks}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Node {#Node}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=31)*


## Org {#Org}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=44)*


### Productionize {#fuchsia.examples.docs/Org.Productionize}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Qux {#Qux}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=291)*


## RealCalculator {#RealCalculator}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=196)*


## SceneryController {#SceneryController}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=215)*


### SetBackground {#fuchsia.examples.docs/SceneryController.SetBackground}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### SetForeground {#fuchsia.examples.docs/SceneryController.SetForeground}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



## Science {#Science}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=38)*


### Experiment {#fuchsia.examples.docs/Science.Experiment}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## Sender {#Sender}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=50)*


### Emit {#fuchsia.examples.docs/Sender.Emit}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>batch</code></td>
            <td>
                <code>vector&lt;uint8&gt;[128]</code>
            </td>
        </tr></table>



## ServiceHub {#ServiceHub}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=272)*


### GetBar {#fuchsia.examples.docs/ServiceHub.GetBar}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>bar</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Bar'>Bar</a>&gt;</code>
            </td>
        </tr></table>



### GetBaz {#fuchsia.examples.docs/ServiceHub.GetBaz}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>baz</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Baz'>Baz</a>&gt;</code>
            </td>
        </tr></table>



### GetFoo {#fuchsia.examples.docs/ServiceHub.GetFoo}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>foo</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Foo'>Foo</a>&gt;</code>
            </td>
        </tr></table>



### GetQux {#fuchsia.examples.docs/ServiceHub.GetQux}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>qux</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Qux'>Qux</a>&gt;</code>
            </td>
        </tr></table>



## SimpleProtocol {#SimpleProtocol}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=32)*


### DynamicCountOfFixedArguments {#fuchsia.examples.docs/SimpleProtocol.DynamicCountOfFixedArguments}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>inputs</code></td>
            <td>
                <code>vector&lt;uint8&gt;[1024]</code>
            </td>
        </tr></table>



## SystemClock {#SystemClock}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=263)*


### CurrentTimeZone {#fuchsia.examples.docs/SystemClock.CurrentTimeZone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>

### Now {#fuchsia.examples.docs/SystemClock.Now}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>

### SetCurrentTimeZone {#fuchsia.examples.docs/SystemClock.SetCurrentTimeZone}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>timezone</code></td>
            <td>
                <code>string</code>
            </td>
        </tr></table>



### SetTime {#fuchsia.examples.docs/SystemClock.SetTime}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>time</code></td>
            <td>
                <code><a class='link' href='#Time'>Time</a></code>
            </td>
        </tr></table>



## TheManagerOfOtherSorts {#TheManagerOfOtherSorts}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=261)*


### Replace {#fuchsia.examples.docs/TheManagerOfOtherSorts.Replace}

<p>Description how the override modifies the behavior.</p>
<p>This replaces the setting.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#Settings'>Settings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## TheManagerOfSomeSorts {#TheManagerOfSomeSorts}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=252)*


### Update {#fuchsia.examples.docs/TheManagerOfSomeSorts.Update}

<p>Description how the update modifies the behavior.</p>
<p>Only fields present in the settings value will be changed.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>settings</code></td>
            <td>
                <code><a class='link' href='#Settings'>Settings</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>args</code></td>
            <td>
                <code><a class='link' href='#Args'>Args</a></code>
            </td>
        </tr></table>

## TokenBasedGetter {#TokenBasedGetter}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=217)*


### GetEntries {#fuchsia.examples.docs/TokenBasedGetter.GetEntries}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>token</code></td>
            <td>
                <code><a class='link' href='#Token'>Token</a>?</code>
            </td>
        </tr></table>


#### Response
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
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=130)*


### NotifyInputEventHandled {#fuchsia.examples.docs/View1.NotifyInputEventHandled}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### OnInputEvent {#fuchsia.examples.docs/View1.OnInputEvent}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>event</code></td>
            <td>
                <code><a class='link' href='#InputEvent'>InputEvent</a></code>
            </td>
        </tr></table>

## View2 {#View2}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=138)*


### NotifyEventsHandled {#fuchsia.examples.docs/View2.NotifyEventsHandled}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>last_seq</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>



### OnFocusChangedEvent {#fuchsia.examples.docs/View2.OnFocusChangedEvent}




#### Response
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

### OnInputEvent {#fuchsia.examples.docs/View2.OnInputEvent}




#### Response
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
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=228)*


### SetBackground {#fuchsia.examples.docs/Writer.SetBackground}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### SetForeground {#fuchsia.examples.docs/Writer.SetForeground}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a></code>
            </td>
        </tr></table>



### Text {#fuchsia.examples.docs/Writer.Text}


#### Request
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

### Args {#Args}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=101)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Arrays {#Arrays}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=117)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Arrays.matrix">
            <td><code>matrix</code></td>
            <td>
                <code>float32[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Arrays.form">
            <td><code>form</code></td>
            <td>
                <code>[10]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Calculator_Divide_Response {#Calculator_Divide_Response}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=296)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Calculator_Divide_Response.quotient">
            <td><code>quotient</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Calculator_Divide_Response.remainder">
            <td><code>remainder</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Cart {#Cart}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=8)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Cart.items">
            <td><code>items</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Item'>Item</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Circle {#Circle}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=23)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Circle.filled">
            <td><code>filled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Circle.center">
            <td><code>center</code></td>
            <td>
                <code><a class='link' href='#CirclePoint'>CirclePoint</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Circle.radius">
            <td><code>radius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Circle.color">
            <td><code>color</code></td>
            <td>
                <code><a class='link' href='#Color'>Color</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Circle.dashed">
            <td><code>dashed</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CirclePoint {#CirclePoint}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="CirclePoint.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="CirclePoint.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### CodecParams {#CodecParams}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Color {#Color}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=15)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Color.r">
            <td><code>r</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Color.g">
            <td><code>g</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Color.b">
            <td><code>b</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ColorCorrection {#ColorCorrection}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=239)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### CreateResource {#CreateResource}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Document {#Document}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=128)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Document.title">
            <td><code>title</code></td>
            <td>
                <code>string[40]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Document.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Entry {#Entry}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=211)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### File_GetBuffer_Response {#File_GetBuffer_Response}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="File_GetBuffer_Response.buffer">
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FocusChangedEvent {#FocusChangedEvent}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=136)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Frobinator_Frobinate_Response {#Frobinator_Frobinate_Response}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=31)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Frobinator_Frobinate_Response.value">
            <td><code>value</code></td>
            <td>
                <code><a class='link' href='#SuccessValue'>SuccessValue</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Handles {#Handles}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=159)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Handles.h">
            <td><code>h</code></td>
            <td>
                <code>handle&lt;handle&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Handles.c">
            <td><code>c</code></td>
            <td>
                <code>handle&lt;channel&gt;?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Image {#Image}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=145)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### InlineObject {#InlineObject}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=303)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="InlineObject.content_a">
            <td><code>content_a</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="InlineObject.vector">
            <td><code>vector</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#OutOfLineStructAtLevel1'>OutOfLineStructAtLevel1</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="InlineObject.table">
            <td><code>table</code></td>
            <td>
                <code><a class='link' href='#TableInlineAtLevel0'>TableInlineAtLevel0</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### InputEvent {#InputEvent}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=128)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Ipv4Address {#Ipv4Address}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Ipv4Address.octets">
            <td><code>octets</code></td>
            <td>
                <code>uint8[4]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Item {#Item}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=12)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Item.product">
            <td><code>product</code></td>
            <td>
                <code><a class='link' href='#Product'>Product</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Item.quantity">
            <td><code>quantity</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Left {#Left}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=176)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Message {#Message}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=275)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Message.baseline">
            <td><code>baseline</code></td>
            <td>
                <code><a class='link' href='#StoryID'>StoryID</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Message.chapters">
            <td><code>chapters</code></td>
            <td>
                <code><a class='link' href='#Chapters'>Chapters</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyRequest {#MyRequest}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=80)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MyRequest.serial">
            <td><code>serial</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MyRequest.key">
            <td><code>key</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="MyRequest.options">
            <td><code>options</code></td>
            <td>
                <code>vector&lt;uint32&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyStatus {#MyStatus}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=158)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### MyStruct {#MyStruct}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=35)*

<p>and this one is too, but it also ends up in the generated code</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="MyStruct.f">
            <td><code>f</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### MyType {#MyType}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=9)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Order {#Order}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=109)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Order.beverage">
            <td><code>beverage</code></td>
            <td>
                <code><a class='link' href='#Beverage'>Beverage</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Order.vessel">
            <td><code>vessel</code></td>
            <td>
                <code><a class='link' href='#Vessel'>Vessel</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### OutOfLineStructAtLevel1 {#OutOfLineStructAtLevel1}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=309)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="OutOfLineStructAtLevel1.content_b">
            <td><code>content_b</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Point {#Point}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Point.x">
            <td><code>x</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Point.y">
            <td><code>y</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PokeCmd {#PokeCmd}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=160)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PokeCmd.x">
            <td><code>x</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PokeCmd.y">
            <td><code>y</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ProdCmd {#ProdCmd}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=162)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="ProdCmd.message">
            <td><code>message</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Product {#Product}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=17)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Product.sku">
            <td><code>sku</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Product.name">
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Product.description">
            <td><code>description</code></td>
            <td>
                <code>string?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Product.price">
            <td><code>price</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RawBytes {#RawBytes}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=282)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RawBytes.head">
            <td><code>head</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="RawBytes.rest">
            <td><code>rest</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Record {#Record}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=201)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Record.c">
            <td><code>c</code></td>
            <td>
                <code><a class='link' href='#Calculator'>Calculator</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Record.s">
            <td><code>s</code></td>
            <td>
                <code>request&lt;<a class='link' href='#Science'>Science</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Record.r">
            <td><code>r</code></td>
            <td>
                <code><a class='link' href='#RealCalculator'>RealCalculator</a>?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Rect {#Rect}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=30)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Rect.top_left">
            <td><code>top_left</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Rect.bottom_right">
            <td><code>bottom_right</code></td>
            <td>
                <code><a class='link' href='#Point'>Point</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Region {#Region}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=26)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Region.rects">
            <td><code>rects</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Rect'>Rect</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ReleaseResource {#ReleaseResource}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=58)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Right {#Right}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=179)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Scene {#Scene}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Scene.background_rgb">
            <td><code>background_rgb</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>16742399</td>
        </tr><tr id="Scene.foreground_rgb">
            <td><code>foreground_rgb</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Sprite {#Sprite}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=63)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Sprite.x">
            <td><code>x</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Sprite.y">
            <td><code>y</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Sprite.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Sprite.color">
            <td><code>color</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Sprite.visible">
            <td><code>visible</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SuccessValue {#SuccessValue}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Time {#Time}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=245)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Token {#Token}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=213)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Token.opaque">
            <td><code>opaque</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vectors {#Vectors}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=139)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Vectors.params">
            <td><code>params</code></td>
            <td>
                <code>vector&lt;int32&gt;[10]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Vectors.blob">
            <td><code>blob</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Vectors.nullable_vector_of_strings">
            <td><code>nullable_vector_of_strings</code></td>
            <td>
                <code>vector&lt;string&gt;[24]?</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Vectors.vector_of_nullable_strings">
            <td><code>vector_of_nullable_strings</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="Vectors.complex">
            <td><code>complex</code></td>
            <td>
                <code>vector&lt;vector&lt;array&gt;&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### ViolinWidget {#ViolinWidget}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=65)*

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

### Widget {#Widget}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=23)*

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

### WithAttribute {#WithAttribute}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=26)*

<p>Foo</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### WithThreeSlashes {#WithThreeSlashes}
*Defined in [fuchsia.examples.docs/attributes.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/attributes.test.fidl;l=20)*

<p>Foo</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### Beverage {#Beverage}
Type: <code>uint8</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=91)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Beverage.WATER">
            <td><code>WATER</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Beverage.COFFEE">
            <td><code>COFFEE</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Beverage.TEA">
            <td><code>TEA</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Beverage.WHISKEY">
            <td><code>WHISKEY</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>

### DivisionError {#DivisionError}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=289)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="DivisionError.DIVIDE_BY_ZERO">
            <td><code>DIVIDE_BY_ZERO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### FileType {#FileType}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=295)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="FileType.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="FileType.GIF">
            <td><code>GIF</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr></table>

### MyErrorCode {#MyErrorCode}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=25)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyErrorCode.MISSING_FOO">
            <td><code>MISSING_FOO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MyErrorCode.NO_BAR">
            <td><code>NO_BAR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### MyStatusCode {#MyStatusCode}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=36)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="MyStatusCode.OK">
            <td><code>OK</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="MyStatusCode.MISSING_FOO">
            <td><code>MISSING_FOO</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="MyStatusCode.NO_BAR">
            <td><code>NO_BAR</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>

### Vessel {#Vessel}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=99)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Vessel.CUP">
            <td><code>CUP</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="Vessel.BOWL">
            <td><code>BOWL</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="Vessel.TUREEN">
            <td><code>TUREEN</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="Vessel.JUG">
            <td><code>JUG</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### Profile {#Profile}


*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=169)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Profile.locales">
            <td>1</td>
            <td><code>locales</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Profile.calendars">
            <td>2</td>
            <td><code>calendars</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
        </tr><tr id="Profile.time_zones">
            <td>3</td>
            <td><code>time_zones</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
            <td></td>
        </tr></table>

### Settings {#Settings}


*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=241)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Settings.magnification_enabled">
            <td>1</td>
            <td><code>magnification_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="Settings.magnification_zoom_factor">
            <td>2</td>
            <td><code>magnification_zoom_factor</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
        </tr><tr id="Settings.screen_reader_enabled">
            <td>3</td>
            <td><code>screen_reader_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="Settings.color_inversion_enabled">
            <td>4</td>
            <td><code>color_inversion_enabled</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr><tr id="Settings.color_correction">
            <td>5</td>
            <td><code>color_correction</code></td>
            <td>
                <code><a class='link' href='#ColorCorrection'>ColorCorrection</a></code>
            </td>
            <td></td>
        </tr><tr id="Settings.color_adjustment_matrix">
            <td>6</td>
            <td><code>color_adjustment_matrix</code></td>
            <td>
                <code>float32[9]</code>
            </td>
            <td></td>
        </tr></table>

### TableInlineAtLevel0 {#TableInlineAtLevel0}


*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=313)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="TableInlineAtLevel0.content_c">
            <td>1</td>
            <td><code>content_c</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
        </tr></table>

### Value {#Value}


*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=42)*



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Value.command">
            <td>1</td>
            <td><code>command</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="Value.data">
            <td>2</td>
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Circle'>Circle</a></code>
            </td>
            <td></td>
        </tr><tr id="Value.offset">
            <td>3</td>
            <td><code>offset</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Calculator_Divide_Result {#Calculator_Divide_Result}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=296)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Calculator_Divide_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Calculator_Divide_Response'>Calculator_Divide_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Calculator_Divide_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#DivisionError'>DivisionError</a></code>
            </td>
            <td></td>
        </tr></table>

### Command {#Command}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=60)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Command.create_resource">
            <td><code>create_resource</code></td>
            <td>
                <code><a class='link' href='#CreateResource'>CreateResource</a></code>
            </td>
            <td></td>
        </tr><tr id="Command.release_resource">
            <td><code>release_resource</code></td>
            <td>
                <code><a class='link' href='#ReleaseResource'>ReleaseResource</a></code>
            </td>
            <td></td>
        </tr></table>

### Either {#Either}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=183)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Either.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#Left'>Left</a></code>
            </td>
            <td></td>
        </tr><tr id="Either.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#Right'>Right</a></code>
            </td>
            <td></td>
        </tr></table>

### File_GetBuffer_Result {#File_GetBuffer_Result}
*Defined in [fuchsia.examples.docs/style.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=58)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="File_GetBuffer_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#File_GetBuffer_Response'>File_GetBuffer_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="File_GetBuffer_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### FlexibleEither {#FlexibleEither}
*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=190)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FlexibleEither.left">
            <td><code>left</code></td>
            <td>
                <code><a class='link' href='#Left'>Left</a></code>
            </td>
            <td></td>
        </tr><tr id="FlexibleEither.right">
            <td><code>right</code></td>
            <td>
                <code><a class='link' href='#Right'>Right</a></code>
            </td>
            <td></td>
        </tr></table>

### Frobinator_Frobinate_Result {#Frobinator_Frobinate_Result}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=31)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Frobinator_Frobinate_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Frobinator_Frobinate_Response'>Frobinator_Frobinate_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Frobinator_Frobinate_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#MyErrorCode'>MyErrorCode</a></code>
            </td>
            <td></td>
        </tr></table>

### MyCommand {#MyCommand}
*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=164)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="MyCommand.poke">
            <td><code>poke</code></td>
            <td>
                <code><a class='link' href='#PokeCmd'>PokeCmd</a></code>
            </td>
            <td></td>
        </tr><tr id="MyCommand.prod">
            <td><code>prod</code></td>
            <td>
                <code><a class='link' href='#ProdCmd'>ProdCmd</a></code>
            </td>
            <td></td>
        </tr></table>

### UnionValue {#UnionValue}
*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=50)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="UnionValue.command">
            <td><code>command</code></td>
            <td>
                <code>int16</code>
            </td>
            <td></td>
        </tr><tr id="UnionValue.data">
            <td><code>data</code></td>
            <td>
                <code><a class='link' href='#Circle'>Circle</a></code>
            </td>
            <td></td>
        </tr><tr id="UnionValue.offset">
            <td><code>offset</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
        </tr></table>



## **BITS**

### AllowableSegments {#AllowableSegments}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=83)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="AllowableSegments.TOLL_ROADS">
            <td>TOLL_ROADS</td>
            <td>1</td>
            <td></td>
        </tr><tr id="AllowableSegments.HIGHWAYS">
            <td>HIGHWAYS</td>
            <td>2</td>
            <td></td>
        </tr><tr id="AllowableSegments.BIKE_PATHS">
            <td>BIKE_PATHS</td>
            <td>4</td>
            <td></td>
        </tr></table>

### InfoFeatures {#InfoFeatures}
Type: <code>uint8</code>

*Defined in [fuchsia.examples.docs/language_reference.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=73)*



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

### InfoFeaturesBits {#InfoFeaturesBits}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=64)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InfoFeaturesBits.WLAN">
            <td>WLAN</td>
            <td>1</td>
            <td></td>
        </tr><tr id="InfoFeaturesBits.SYNTH">
            <td>SYNTH</td>
            <td>2</td>
            <td></td>
        </tr><tr id="InfoFeaturesBits.LOOPBACK">
            <td>LOOPBACK</td>
            <td>4</td>
            <td></td>
        </tr></table>

### InfoFeaturesHex {#InfoFeaturesHex}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/api_rubric.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=56)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="InfoFeaturesHex.WLAN">
            <td>WLAN</td>
            <td>1</td>
            <td></td>
        </tr><tr id="InfoFeaturesHex.SYNTH">
            <td>SYNTH</td>
            <td>2</td>
            <td></td>
        </tr><tr id="InfoFeaturesHex.LOOPBACK">
            <td>LOOPBACK</td>
            <td>4</td>
            <td></td>
        </tr></table>

### Mode {#Mode}
Type: <code>uint32</code>

*Defined in [fuchsia.examples.docs/misc.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/misc.test.fidl;l=67)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Mode.READ">
            <td>READ</td>
            <td>1</td>
            <td></td>
        </tr><tr id="Mode.WRITE">
            <td>WRITE</td>
            <td>2</td>
            <td></td>
        </tr></table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="ANSWER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=43">ANSWER</a></td>
            <td>
                    <code>42</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="ANSWER_IN_BINARY">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=44">ANSWER_IN_BINARY</a></td>
            <td>
                    <code>42</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
    <tr id="CONVERSION_FACTOR">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=50">CONVERSION_FACTOR</a></td>
            <td>
                    <code>1.41421</code>
                </td>
                <td><code>float64</code></td>
            <td></td>
        </tr>
    <tr id="DIAMOND">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=46">DIAMOND</a></td>
            <td>
                    <code>1746410393481133080</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="ENABLED_FLAG">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=41">ENABLED_FLAG</a></td>
            <td>
                    <code>true</code>
                </td>
                <td><code>bool</code></td>
            <td></td>
        </tr>
    <tr id="FUCHSIA">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=47">FUCHSIA</a></td>
            <td>
                    <code>4054509061583223046</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MAX_BATCH_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/api_rubric.test.fidl;l=48">MAX_BATCH_SIZE</a></td>
            <td>
                    <code>128</code>
                </td>
                <td><code>int32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NAMES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=18">MAX_NAMES</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint64</code></td>
            <td></td>
        </tr>
    <tr id="MIN_TEMP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=49">MIN_TEMP</a></td>
            <td>
                    <code>-273.15</code>
                </td>
                <td><code>float32</code></td>
            <td></td>
        </tr>
    <tr id="MY_DRINK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=51">MY_DRINK</a></td>
            
            <td></td>
        </tr>
    <tr id="OFFSET">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=42">OFFSET</a></td>
            <td>
                    <code>-33</code>
                </td>
                <td><code>int8</code></td>
            <td></td>
        </tr>
    <tr id="POPULATION_USA_2018">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=45">POPULATION_USA_2018</a></td>
            <td>
                    <code>330000000</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="USERNAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=48">USERNAME</a></td>
            <td><code>squeenze</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Chapters">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=271">Chapters</a></td>
            <td>
                <code>vector</code>[<code>5</code>]</td>
            <td></td>
        </tr><tr id="StoryID">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/language_reference.test.fidl;l=270">StoryID</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX'>MAX</a></code>]</td>
            <td></td>
        </tr><tr id="vaddr">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/fidl/fuchsia.examples.docs/style.test.fidl;l=14">vaddr</a></td>
            <td>
                <code>uint64</code></td>
            <td></td>
        </tr></table>

