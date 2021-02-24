[TOC]

# fuchsia.examples.inspect


## **PROTOCOLS**

## FizzBuzz {#FizzBuzz}
*Defined in [fuchsia.examples.inspect/fizzbuzz.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/diagnostics/inspect/codelab/fidl/fizzbuzz.test.fidl;l=9)*


### Execute {#fuchsia.examples.inspect/FizzBuzz.Execute}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>count</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>

## Reverser {#Reverser}
*Defined in [fuchsia.examples.inspect/reverser.test.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:examples/diagnostics/inspect/codelab/fidl/reverser.test.fidl;l=10)*


### Reverse {#fuchsia.examples.inspect/Reverser.Reverse}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>input</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code>string[1024]</code>
            </td>
        </tr></table>



## **STRUCTS**













