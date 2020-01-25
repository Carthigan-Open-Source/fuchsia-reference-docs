[TOC]

# fuchsia.net.http


## **PROTOCOLS**

## Loader {#Loader}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#106)*

<p>An HTTP loader.</p>
<p>The loader can service many HTTP requests concurrently. The loader tracks
all the outstanding requests and will cancel them all if the client closes
the loader interface.</p>

### Fetch {#Fetch}

<p>Initiate the given HTTP request, follow redirects, and return the final
response.</p>
<p>The loader will follow redirects (up to an implementation-defined limit)
and return the final response as a reply to this message. To cancel the
request, either close the loader interface or close the peer to the
<code>event</code> included in the <code>request</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#Request'>Request</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Response'>Response</a></code>
            </td>
        </tr></table>

### Start {#Start}

<p>Initiate the given HTTP request and return all intermediate responses to
the given client.</p>
<p>Unlike <code>Fetch</code>, <code>Start</code> does not automatically follow all redirects.
Instead, each individual response along the redirect chain is delivered
to the <code>LoaderClient</code>.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#Request'>Request</a></code>
            </td>
        </tr><tr>
            <td><code>client</code></td>
            <td>
                <code><a class='link' href='#LoaderClient'>LoaderClient</a></code>
            </td>
        </tr></table>



## LoaderClient {#LoaderClient}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#128)*

<p>A client interface used with <code>Loader.Start</code>.</p>
<p>Closing the underlying channel will cancel the associated HTTP transaction.</p>

### OnResponse {#OnResponse}

<p>Called by the loader when the loader receives an HTTP response.</p>
<p>If the server has requested a redirect, then <code>redirect</code> in <code>response</code>
table will describe the target the server requested. To follow the
redirect, reply to this message. To not follow the redirect, close the
underlying channel.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Response'>Response</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### SomeLongAnonymousPrefix0 {#SomeLongAnonymousPrefix0}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#114)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#Request'>Request</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix1 {#SomeLongAnonymousPrefix1}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#114)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Response'>Response</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix2 {#SomeLongAnonymousPrefix2}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#122)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#Request'>Request</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr>
            <td><code>client</code></td>
            <td>
                <code><a class='link' href='#LoaderClient'>LoaderClient</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### SomeLongAnonymousPrefix3 {#SomeLongAnonymousPrefix3}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#135)*

*anonymous struct*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Response'>Response</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Header {#Header}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#21)*



<p>An HTTP header field.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr>
            <td><code>name</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The name of the header field.</p>
</td>
            <td>No default</td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The value of the header field.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#12)*

<p>An error occurred during the HTTP transaction.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>Some other problem occurred that cannot be classified using one of the
more specific statuses. Retry is optional.</p>
</td>
        </tr></table>



## **TABLES**

### Request {#Request}


*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#39)*

<p>An HTTP request.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>method</code></td>
            <td>
                <code><a class='link' href='#Method'>Method</a></code>
            </td>
            <td><p>The HTTP method if applicable.</p>
<p>Defaults to &quot;GET&quot;.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>url</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The URL to load.</p>
<p>Required.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>headers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Header'>Header</a>&gt;</code>
            </td>
            <td><p>Additional HTTP request headers.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>body</code></td>
            <td>
                <code><a class='link' href='#Body'>Body</a></code>
            </td>
            <td><p>The payload for the request body. For HTTP requests, the method must be
set to &quot;POST&quot; or &quot;PUT&quot;. If a buffer is used for the body, a
Content-Length header will automatically be added.</p>
</td>
        </tr></table>

### RedirectTarget {#RedirectTarget}


*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#64)*

<p>A description of the redirect the server requested.</p>
<p>The semantics of an HTTP redirect vary according to the status code use to
generate the redirect. This structure ensures that the loader and its client
agree on the interpretation of the redirect response from the server.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>method</code></td>
            <td>
                <code><a class='link' href='#Method'>Method</a></code>
            </td>
            <td><p>The HTTP method the server suggested for the redirect.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>url</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The URL the server suggested for the redirect.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>referrer</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The referrer the server suggested for the redirect.</p>
</td>
        </tr></table>

### Response {#Response}


*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#76)*

<p>A response to an HTTP request.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>error</code></td>
            <td>
                <code><a class='link' href='#Error'>Error</a></code>
            </td>
            <td><p>If the response resulted in a network level error, this field will be
set.</p>
</td>
        </tr><tr>
            <td>2</td>
            <td><code>body</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>The response body.</p>
</td>
        </tr><tr>
            <td>3</td>
            <td><code>final_url</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The final URL of the response, after redirects have been followed.</p>
</td>
        </tr><tr>
            <td>4</td>
            <td><code>status_code</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The HTTP status code.</p>
</td>
        </tr><tr>
            <td>5</td>
            <td><code>status_line</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The HTTP status line.</p>
</td>
        </tr><tr>
            <td>6</td>
            <td><code>headers</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Header'>Header</a>&gt;</code>
            </td>
            <td><p>The HTTP response headers.</p>
</td>
        </tr><tr>
            <td>7</td>
            <td><code>redirect</code></td>
            <td>
                <code><a class='link' href='#RedirectTarget'>RedirectTarget</a></code>
            </td>
            <td><p>A description of the redirect the server requested, if any.</p>
</td>
        </tr></table>



## **UNIONS**

### Body {#Body}
*Defined in [fuchsia.net.http/client.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#30)*

<p>The body of an HTTP request.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>buffer</code></td>
            <td>
                <code><a class='link' href='../fuchsia.mem/'>fuchsia.mem</a>/<a class='link' href='../fuchsia.mem/#Buffer'>Buffer</a></code>
            </td>
            <td><p>A buffer that will contain the complete request or response body.</p>
</td>
        </tr><tr>
            <td><code>stream</code></td>
            <td>
                <code>handle&lt;socket&gt;</code>
            </td>
            <td><p>A socket that will contain the streaming request or response body.</p>
</td>
        </tr></table>









## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Method">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.net.http/client.fidl#9">Method</a></td>
            <td>
                <code>string</code></td>
            <td></td>
        </tr></table>

