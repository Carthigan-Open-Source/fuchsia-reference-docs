[TOC]

# fuchsia.testing.sl4f


## **PROTOCOLS**

## FacadeIterator {#FacadeIterator}
*Defined in [fuchsia.testing.sl4f/sl4f.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.testing.sl4f/sl4f.fidl;l=11)*

<p>Implemented by a backend component hosting one or more facades. Used to acquire the list of
facades hosted by a <code>FacadeProvider</code> instance.</p>

### GetNext {#fuchsia.testing.sl4f/FacadeIterator.GetNext}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>facades</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr></table>

## FacadeProvider {#FacadeProvider}
*Defined in [fuchsia.testing.sl4f/sl4f.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.testing.sl4f/sl4f.fidl;l=20)*

<p>Implemented by a backend component hosting one or more facades. A facade must only be hosted by
a signel <code>FacadeProvider</code> instance.
NOTE: The current implementation uses ComponentsV1 and only supports a single <code>FacadeProvider</code>
instance. This is intended to change and may result in changes to the protocol.</p>

### Cleanup {#fuchsia.testing.sl4f/FacadeProvider.Cleanup}

<p>Cleans up any resources and transient state associated with SL4F facades hosted by this
<code>FacadeProvider</code>. Returns on completion.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Execute {#fuchsia.testing.sl4f/FacadeProvider.Execute}

<p>Executes 'command' on 'facade'. Returns an optional result JSON blob and error string.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>facade</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>command</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>params_blob</code></td>
            <td>
                <code>handle&lt;vmo&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result_blob</code></td>
            <td>
                <code>handle&lt;vmo&gt;?</code>
            </td>
        </tr><tr>
            <td><code>error</code></td>
            <td>
                <code>string?</code>
            </td>
        </tr></table>

### GetFacades {#fuchsia.testing.sl4f/FacadeProvider.GetFacades}

<p>Connect to a <code>FacadeIterator</code> to obtain the list of facades hosted by this <code>FacadeProvider</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#FacadeIterator'>FacadeIterator</a>&gt;</code>
            </td>
        </tr></table>



### Print {#fuchsia.testing.sl4f/FacadeProvider.Print}

<p>Prints the state of all facades hosted by this <code>FacadeProvider</code>. Returns on completion.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**













