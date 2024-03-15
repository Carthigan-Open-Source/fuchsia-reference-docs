<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.sys.test

<h1>Deprecation</h1>
<p>The Components v1 framework, which serves uses these protocols, has been
removed from the Fuchsia platform in https://fxrev.dev/874963 and
https://fxrev.dev/874960.</p>
<p>Use Component Framework v2 and its APIs in fuchsia.component.* instead.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Removed: 14</span>  <span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## CacheControl {#CacheControl}
*Defined in [fuchsia.sys.test/cache.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.sys.test/cache.fidl;l=18)*
<p>An interface for interacting with the isolated system cache. Typically only
accessed from tests.</p>


### Clear {#CacheControl.Clear}

<p>Causes all isolated caches for the system to be cleared.</p>



#### Request {#CacheControl.Clear_Request}

&lt;EMPTY&gt;


#### Response {#CacheControl.Clear_Response}

&lt;EMPTY&gt;







