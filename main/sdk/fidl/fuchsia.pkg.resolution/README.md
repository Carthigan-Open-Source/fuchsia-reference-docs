<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.pkg.resolution

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## PackageResolver {#PackageResolver}
*Defined in [fuchsia.pkg.resolution/resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.resolution/resolver.fidl;l=53)*
<p>An abstract representation of a package resolver.</p>
<p>This is exposed to off-target SDK tooling, including ffx. Changes are subject to the
compatibility requirements set forth by those tools.</p>


### Resolve {#PackageResolver.Resolve}

<p>If this method succeeds, and package garbage collection is not triggered in the interim,
then subsequent resolves of the same package will not need to download any files. This is
useful for pre-fetching large packages.</p>
<ul>
<li>request <code>package_url</code> the absolute package URL for a package.  The
following link describes the format:
https://fuchsia.dev/fuchsia-src/concepts/packages/package_url.
URLs with fragments (aka resource paths) are used to indicate files within packages
(such as component manifests), not just packages, and so will be rejected.</li>
</ul>
<ul>
<li>error indicates failure. See <a class='link' href='#ResolveError'>ResolveError</a> for values and error
scenarios.</li>
</ul>



#### Request {#PackageResolver.Resolve_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PackageResolverResolveRequest'>PackageResolverResolveRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#PackageResolver.Resolve_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PackageResolver_Resolve_Result'>PackageResolver_Resolve_Result</a></code>
            </td>
        </tr>
</table>



## **ENUMS**

### ResolveError [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ResolveError data-text="ResolveError"}
Type: <code>int32</code>

*Defined in [fuchsia.pkg.resolution/resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.resolution/resolver.fidl;l=10)*
<p>Error codes for <a class='link' href='#PackageResolver'>PackageResolver</a> operations.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ResolveError.INTERNAL">
<td><h3 id="ResolveError.INTERNAL" class="add-link hide-from-toc">INTERNAL</h3></td>
            <td><code>1</code></td>
            <td><p>The resolver encountered an otherwise unspecified error while handling the request.</p>
</td>
        </tr>
        <tr id="ResolveError.ACCESS_DENIED">
<td><h3 id="ResolveError.ACCESS_DENIED" class="add-link hide-from-toc">ACCESS_DENIED</h3></td>
            <td><code>2</code></td>
            <td><p>The resolver does not have permission to fetch a package blob.</p>
</td>
        </tr>
        <tr id="ResolveError.IO">
<td><h3 id="ResolveError.IO" class="add-link hide-from-toc">IO</h3></td>
            <td><code>3</code></td>
            <td><p>Some unspecified error during I/O.</p>
</td>
        </tr>
        <tr id="ResolveError.BLOB_NOT_FOUND">
<td><h3 id="ResolveError.BLOB_NOT_FOUND" class="add-link hide-from-toc">BLOB_NOT_FOUND</h3></td>
            <td><code>4</code></td>
            <td><p>The package blob does not exist.</p>
</td>
        </tr>
        <tr id="ResolveError.PACKAGE_NOT_FOUND">
<td><h3 id="ResolveError.PACKAGE_NOT_FOUND" class="add-link hide-from-toc">PACKAGE_NOT_FOUND</h3></td>
            <td><code>5</code></td>
            <td><p>The package does not exist.</p>
</td>
        </tr>
        <tr id="ResolveError.REPO_NOT_FOUND">
<td><h3 id="ResolveError.REPO_NOT_FOUND" class="add-link hide-from-toc">REPO_NOT_FOUND</h3></td>
            <td><code>6</code></td>
            <td><p>The resolver does not know about the repo.</p>
</td>
        </tr>
        <tr id="ResolveError.NO_SPACE">
<td><h3 id="ResolveError.NO_SPACE" class="add-link hide-from-toc">NO_SPACE</h3></td>
            <td><code>7</code></td>
            <td><p>There is no space available to store the package or metadata.</p>
</td>
        </tr>
        <tr id="ResolveError.UNAVAILABLE_BLOB">
<td><h3 id="ResolveError.UNAVAILABLE_BLOB" class="add-link hide-from-toc">UNAVAILABLE_BLOB</h3></td>
            <td><code>8</code></td>
            <td><p>The resolver is currently unable to fetch a package blob.</p>
</td>
        </tr>
        <tr id="ResolveError.UNAVAILABLE_REPO_METADATA">
<td><h3 id="ResolveError.UNAVAILABLE_REPO_METADATA" class="add-link hide-from-toc">UNAVAILABLE_REPO_METADATA</h3></td>
            <td><code>9</code></td>
            <td><p>The resolver is currently unable to fetch a repository's metadata.</p>
</td>
        </tr>
        <tr id="ResolveError.INVALID_URL">
<td><h3 id="ResolveError.INVALID_URL" class="add-link hide-from-toc">INVALID_URL</h3></td>
            <td><code>10</code></td>
            <td><p>The <code>package_url</code> provided to resolver is invalid.</p>
</td>
        </tr>
        <tr id="ResolveError.INVALID_CONTEXT">
<td><h3 id="ResolveError.INVALID_CONTEXT" class="add-link hide-from-toc">INVALID_CONTEXT</h3></td>
            <td><code>11</code></td>
            <td><p>The <code>context</code> provided to resolver is invalid.</p>
</td>
        </tr>
</table>


## **TABLES**

### PackageResolverResolveRequest [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PackageResolverResolveRequest data-text="PackageResolverResolveRequest"}


*Defined in [fuchsia.pkg.resolution/resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.resolution/resolver.fidl;l=65)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PackageResolverResolveRequest.package_url">
<td><h3 id="PackageResolverResolveRequest.package_url" class="add-link hide-from-toc">1</h3></td>
            <td><code>package_url</code></td>
            <td>
                <code>string:4096</code>
            </td>
            <td></td>
        </tr>
</table>

### ResolveResult [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#ResolveResult data-text="ResolveResult"}


*Defined in [fuchsia.pkg.resolution/resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.resolution/resolver.fidl;l=46)*
<p>A ResolveResult encapsulates the result of <a class='link' href='#PackageResolver'>PackageResolver</a> operations.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>


## **UNIONS**

### PackageResolver_Resolve_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PackageResolver_Resolve_Result data-text="PackageResolver_Resolve_Result"}
*Defined in [fuchsia.pkg.resolution/resolver.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.pkg.resolution/resolver.fidl;l=67)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PackageResolver_Resolve_Result.response">
<td><h3 id="PackageResolver_Resolve_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#ResolveResult'>ResolveResult</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PackageResolver_Resolve_Result.err">
<td><h3 id="PackageResolver_Resolve_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#ResolveError'>ResolveError</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PackageResolver_Resolve_Result.framework_err">
<td><h3 id="PackageResolver_Resolve_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



