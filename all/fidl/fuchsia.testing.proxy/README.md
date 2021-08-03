<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.testing.proxy



## **PROTOCOLS**

## TcpProxy {#TcpProxy}
*Defined in [fuchsia.testing.proxy/tcp_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/sl4f/fidl/tcp_proxy.fidl;l=37)*

<p>An empty protocol which serves as a token for a proxy started with
|TcpProxyControl.OpenProxy|. The proxy stays open as long as at least one
|TcpProxy| channel corresponding to the proxy remains open. Note that the
server may close the channel in the case an error is encountered.</p>


## TcpProxyControl {#TcpProxyControl}
*Defined in [fuchsia.testing.proxy/tcp_proxy.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:src/testing/sl4f/fidl/tcp_proxy.fidl;l=14)*

<p>A protocol that enables creating TCP proxies so that host tests may
access debug services that normally accept only local connections.</p>
<p>For example, if web browser exposes a debug HTTP service listening on
[::1]:9999, TcpProxyControl may listen on [::]:10000 and forward requests
to port 9999. The host test then calls port 10000 to access the web browser's
debug service.</p>


### OpenProxy {#TcpProxyControl.OpenProxy}

<p>Opens a proxy to the given |target_port|. If a proxy is already open
for the specified |target_port|, the existing |open_port| is returned.
The proxy remains open as long as at least a single client keeps their
|proxy_token| handle for the specified |target_port|. Once all the
|proxy_token| handles are closed, the proxy is closed. |proxy_port| is
the source port where the proxy is opened. Except when the test running
on remote host needs to reach a local device, its value is 0. This is
only useful when the user has tunneled these ports to the local device
and specified that port number as |proxy_port|.</p>


#### Request {#TcpProxyControl.OpenProxy_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>target_port</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>proxy_port</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr><tr>
            <td><code>tcp_proxy</code></td>
            <td>
                <code>request&lt;<a class='link' href='#TcpProxy'>TcpProxy</a>&gt;</code>
            </td>
        </tr></table>


#### Response {#TcpProxyControl.OpenProxy_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>open_port</code></td>
            <td>
                <code>uint16</code>
            </td>
        </tr></table>



## **STRUCTS**













