[TOC]

# fuchsia.pkg


## **PROTOCOLS**

## FontResolver {#FontResolver}
*Defined in [fuchsia.pkg/font_resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/font_resolver.fidl#19)*

<p>This resolves font packages from a registry.</p>
<p>This is intended to be implemented by package resolver components, and used
exclusively by fuchsia.fonts.Provider.</p>
<p>DEPRECATED. This is an interim solution, and will be revisited when Component Framework v2
becomes available and allows non-component packages and easier directory routing.</p>

### Resolve {#fuchsia.pkg/FontResolver.Resolve}

<p>Populates or updates the cache of a font package, fetching it if it is not present on the
local system.</p>
<ul>
<li>request <code>package_url</code> the package URL of a font package.</li>
<li>request <code>update_policy</code> the freshness and caching policies to be used when the
<code>FontResolver</code> is fetching packages.</li>
<li>request <code>directory_request</code> a request for a directory that will be resolved when the
package has been successfully cached. The directory should contain a single file,
corresponding to the asset filename. The client should retain the directory handle
for as long as needed to prevent the package from being evicted from cache.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_ACCESS_DENIED</code> if the resolver does not have permission to fetch a
package blob.</li>
<li><code>ZX_ERR_IO</code> if there is some other unspecified error during I/O.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the font package or a package blob does not exist, or is
not known to be a font package.</li>
<li><code>ZX_ERR_NO_SPACE</code> if there is no space available to store the package.</li>
<li><code>ZX_ERR_UNAVAILABLE</code> if the resolver is currently unable to fetch a package blob.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>package_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>update_policy</code></td>
            <td>
                <code><a class='link' href='#UpdatePolicy'>UpdatePolicy</a></code>
            </td>
        </tr><tr>
            <td><code>directory_request</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#FontResolver_Resolve_Result'>FontResolver_Resolve_Result</a></code>
            </td>
        </tr></table>

## LocalMirror {#LocalMirror}
*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#11)*

<p>A collection of TUF repositories contained in an attached storage device.</p>

### GetBlob {#fuchsia.pkg/LocalMirror.GetBlob}

<p>Obtains and returns a blob from an attached storage device.</p>
<ul>
<li>request <code>blob_id</code> the id of the blob to return.</li>
<li>request <code>blob</code> a server end for a blob file to be opened
with <code>OPEN_RIGHT_READABLE | OPEN_FLAG_DESCRIBE</code>. If the blobs
directory exists but the requested file does not, the client end
will receive an OnOpen with <code>Status::NOT_FOUND</code>.</li>
</ul>
<ul>
<li>error a <code>GetBlobError</code> value</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>blob_id</code></td>
            <td>
                <code><a class='link' href='#BlobId'>BlobId</a></code>
            </td>
        </tr><tr>
            <td><code>blob</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LocalMirror_GetBlob_Result'>LocalMirror_GetBlob_Result</a></code>
            </td>
        </tr></table>

### GetMetadata {#fuchsia.pkg/LocalMirror.GetMetadata}

<p>Obtains and returns a named TUF metadata file from an attached storage
device.</p>
<ul>
<li>request <code>repo_url</code> the URL of the TUF repository for which to return
metadata.</li>
<li>request <code>path</code> the path of the metadata file, relative to the
repository_metadata directory for the specific TUF repository.</li>
<li>request <code>metadata</code> a server end for a TUF metadata file to be opened
with <code>OPEN_RIGHT_READABLE | OPEN_FLAG_DESCRIBE</code>. If the metadata
directory exists but the requested file does not, the client end
will receive an OnOpen with <code>Status::NOT_FOUND</code>.</li>
</ul>
<ul>
<li>error a <code>GetMetadataError</code> value</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repo_url</code></td>
            <td>
                <code><a class='link' href='#RepositoryUrl'>RepositoryUrl</a></code>
            </td>
        </tr><tr>
            <td><code>path</code></td>
            <td>
                <code>string[4096]</code>
            </td>
        </tr><tr>
            <td><code>metadata</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#LocalMirror_GetMetadata_Result'>LocalMirror_GetMetadata_Result</a></code>
            </td>
        </tr></table>

## NeededBlobs {#NeededBlobs}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#71)*

<p>This is used to fetch blobs that are not present on the local system for a
given package. This is provided by a <a class='link' href='#PackageCache'>PackageCache</a> to the <a class='link' href='#PackageResolver'>PackageResolver</a>.</p>

### GetMissingBlobs {#fuchsia.pkg/NeededBlobs.GetMissingBlobs}

<p>Returns a vector of blobs that are not present on the system that must be downloaded and
written to blobfs with the <code>Open</code> method before a package can be resolved. This method
should continue to be called until it returns an empty vector. This signifies all the
missing blobs have been successfully downloaded.</p>
<ul>
<li>response <code>blobs</code> the vector of missing blobs.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>blobs</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#BlobInfo'>BlobInfo</a>&gt;</code>
            </td>
        </tr></table>

### Open {#fuchsia.pkg/NeededBlobs.Open}

<p>Opens a blob for writing.</p>
<ul>
<li>request <code>blob_id</code> the blob id describing this blob.</li>
<li>request <code>file</code> resolves to an opened writable file must be truncated to the correct size
by the caller.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_ACCESS_DENIED</code> if the package does not contain this blob.</li>
<li><code>ZX_ERR_IO</code> if there is some other unspecified error during I/O.</li>
<li><code>ZX_ERR_NO_SPACE</code> if there is no space available to store the package.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>blob_id</code></td>
            <td>
                <code><a class='link' href='#BlobId'>BlobId</a></code>
            </td>
        </tr><tr>
            <td><code>file</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#File'>File</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#NeededBlobs_Open_Result'>NeededBlobs_Open_Result</a></code>
            </td>
        </tr></table>

## PackageCache {#PackageCache}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#15)*

<p>This manages the system package cache.</p>
<p>This is intended to be implemented by the package manager component and used by
package resolver components.</p>

### BasePackageIndex {#fuchsia.pkg/PackageCache.BasePackageIndex}

<p>Retrieves a chunk iterator to the base package index.</p>
<ul>
<li>request <code>iterator</code> a request for the <code>PackageIndexIterator</code> that will return sets of
<code>PackageIndexEntry</code> objects until all packages in the base index have been iterated.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#PackageIndexIterator'>PackageIndexIterator</a>&gt;</code>
            </td>
        </tr></table>



### Get {#fuchsia.pkg/PackageCache.Get}

<p>Gets the package directory if it is present on the local system. If it is not, the
<code>missing_blobs</code> iterator will provide all the blobs in the package that are missing from
the system, and the ability to write those blobs to blobfs. If all the missing blobs are
downloaded and written to by the client, the <code>dir</code> directory will be resolved. This method
will return successfully when the package has been fully resolved, or return an error if
the client closes <code>needed_blobs</code> or <code>dir</code> handle before the package has been resolved.</p>
<p>This method does not guarantee the missing blobs have been persisted. In order to guarantee
missing blobs are persisted, clients should call ['Sync'].</p>
<ul>
<li>request <code>meta_far_blob</code> the blob info for the package's meta.far.</li>
<li>request <code>selectors</code> the package selectors (TODO: link to docs).</li>
<li>request <code>needed_blobs</code> an iterator over all the blobs in the package that
are not present on the system.</li>
<li>request <code>dir</code> an optional request for a directory that will be resolved when the package
has been successfully cached.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_UNAVAILABLE</code> if the client closed <code>needed_blobs</code> or <code>dir</code> handles before
all the missing blobs were downloaded to the system.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>meta_far_blob</code></td>
            <td>
                <code><a class='link' href='#BlobInfo'>BlobInfo</a></code>
            </td>
        </tr><tr>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr><tr>
            <td><code>needed_blobs</code></td>
            <td>
                <code>request&lt;<a class='link' href='#NeededBlobs'>NeededBlobs</a>&gt;</code>
            </td>
        </tr><tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;?</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PackageCache_Get_Result'>PackageCache_Get_Result</a></code>
            </td>
        </tr></table>

### Open {#fuchsia.pkg/PackageCache.Open}

<p>Opens the package, or errors out if it is not present on the local system.</p>
<ul>
<li>request <code>meta_far_blob_id</code> the blob id for the package's meta.far.</li>
<li>request <code>selectors</code> the package selectors (TODO: link to docs).</li>
<li>request <code>dir</code> a request for a directory that will be resolved when the package has been
successfully cached.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_NOT_FOUND</code> if the package does not exist.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>meta_far_blob_id</code></td>
            <td>
                <code><a class='link' href='#BlobId'>BlobId</a></code>
            </td>
        </tr><tr>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr><tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PackageCache_Open_Result'>PackageCache_Open_Result</a></code>
            </td>
        </tr></table>

### Sync {#fuchsia.pkg/PackageCache.Sync}

<p>Synchronizes updates to the cached packages to the underlying persistent storage.</p>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_INTERNAL</code> if the sync fails.</li>
</ul>
</li>
</ul>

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
                <code><a class='link' href='#PackageCache_Sync_Result'>PackageCache_Sync_Result</a></code>
            </td>
        </tr></table>

## PackageIndexIterator {#PackageIndexIterator}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#96)*

<p>A chunk iterator for the package index. This is required because it is possible for the
package index to be too large to send over in a single request (over 64KiB).</p>

### Next {#fuchsia.pkg/PackageIndexIterator.Next}

<p>Returns the next chunk of package index entries. When the iterator is exhausted,
this returns an empty vector.</p>
<ul>
<li>response <code>entries</code> the next chunk of entries in the package index.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>entries</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PackageIndexEntry'>PackageIndexEntry</a>&gt;[32]</code>
            </td>
        </tr></table>

## PackageResolver {#PackageResolver}
*Defined in [fuchsia.pkg/resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/resolver.fidl#15)*

<p>This resolves packages from a repository.</p>
<p>This is intended to be implemented by package resolver components, and used by
repository administration tools.</p>

### GetHash {#fuchsia.pkg/PackageResolver.GetHash}

<p>Determines the hash of a package.</p>
<ul>
<li>request <code>package_url</code> the package URL for a package.</li>
</ul>
<ul>
<li>response <code>meta_far_blob_id</code> the hash of the package.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_INTERNAL</code> if the resolver encountered an otherwise unspecified error
while handling the request</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the package does not exist.</li>
<li><code>ZX_ERR_ADDRESS_UNREACHABLE</code> if the resolver does not know about the repo.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>package_url</code></td>
            <td>
                <code><a class='link' href='#PackageUrl'>PackageUrl</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PackageResolver_GetHash_Result'>PackageResolver_GetHash_Result</a></code>
            </td>
        </tr></table>

### Resolve {#fuchsia.pkg/PackageResolver.Resolve}

<p>Populates or updates the cache of a package with the given selectors as specified by the
update policy.</p>
<p>Ensures that a package is on the local filesystem.</p>
<ul>
<li>request <code>package_url</code> the package URL for a package (TODO: link to docs).</li>
<li>request <code>selectors</code> the package selectors (TODO: link to docs).</li>
<li>request <code>update_policy</code> the policy to use when fetching packages.</li>
<li>request <code>dir</code> a request for a directory that will be resolved when the package has
been successfully cached.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_ACCESS_DENIED</code> if the resolver does not have permission to fetch a
package blob.</li>
<li><code>ZX_ERR_INTERNAL</code> if the resolver encountered an otherwise unspecified error while
handling the request</li>
<li><code>ZX_ERR_IO</code> if there is some other unspecified error during I/O.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the package or a package blob does not exist.</li>
<li><code>ZX_ERR_ADDRESS_UNREACHABLE</code> if the resolver does not know about the repo.</li>
<li><code>ZX_ERR_NO_SPACE</code> if there is no space available to store the package.</li>
<li><code>ZX_ERR_UNAVAILABLE</code> if the resolver is currently unable to fetch a package blob.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>package_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>selectors</code></td>
            <td>
                <code>vector&lt;string&gt;</code>
            </td>
        </tr><tr>
            <td><code>update_policy</code></td>
            <td>
                <code><a class='link' href='#UpdatePolicy'>UpdatePolicy</a></code>
            </td>
        </tr><tr>
            <td><code>dir</code></td>
            <td>
                <code>request&lt;<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a>&gt;</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#PackageResolver_Resolve_Result'>PackageResolver_Resolve_Result</a></code>
            </td>
        </tr></table>

## PackageResolverAdmin {#PackageResolverAdmin}
*Defined in [fuchsia.pkg/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/admin.fidl#9)*

<p>This configures a package resolver.</p>

### SetExperimentState {#fuchsia.pkg/PackageResolverAdmin.SetExperimentState}

<p>Sets an experiment toggle to a specific state (on or off).</p>
<p>Experiment states are not persisted and apply only while the resolver
is running.</p>
<ul>
<li>request <code>experiment_id</code> the experiment to enable or disable.</li>
<li>request <code>state</code> the state the experiment should be set to.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>experiment_id</code></td>
            <td>
                <code><a class='link' href='#ExperimentToggle'>ExperimentToggle</a></code>
            </td>
        </tr><tr>
            <td><code>state</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## RepositoryIterator {#RepositoryIterator}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#148)*

<p>The iterator over all the repositories defined in a <code>PackageResolver</code>.</p>

### Next {#fuchsia.pkg/RepositoryIterator.Next}

<p>Advances the iterator and returns the next batch of repositories.</p>
<ul>
<li>response <code>repos</code> a vector of <code>RepositoryConfig</code> repositories.
Will return an empty vector when there are no more repositories.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repos</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryConfig'>RepositoryConfig</a>&gt;</code>
            </td>
        </tr></table>

## RepositoryManager {#RepositoryManager}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#14)*

<p>This manages package repositories.</p>
<p>This is intended to be implemented by package resolver components, and used by
repository administration tools.</p>

### Add {#fuchsia.pkg/RepositoryManager.Add}

<p>Adds a repository. This will overwrite the repository if it already exists.</p>
<ul>
<li>request <code>repo</code> a repository to add to the resolver.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_ACCESS_DENIED</code> if editing repositories is permanently disabled.</li>
<li><code>ZX_ERR_ALREADY_EXISTS</code> if the repository already exists.</li>
<li><code>ZX_ERR_INVALID_ARGS</code> if the repository is malformed.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repo</code></td>
            <td>
                <code><a class='link' href='#RepositoryConfig'>RepositoryConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryManager_Add_Result'>RepositoryManager_Add_Result</a></code>
            </td>
        </tr></table>

### AddMirror {#fuchsia.pkg/RepositoryManager.AddMirror}

<p>Adds a mirror to a repository. This will overwrite the mirror if it already exists.</p>
<ul>
<li>request <code>repo_url</code> the URL of the repository to add the mirror to.</li>
<li>request <code>mirror</code> the mirror config used to add the mirror.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_ALREADY_EXISTS</code> if the mirror for this repository already exists.</li>
<li><code>ZX_ERR_INVALID_ARGS</code> if the <code>repo_url</code> or the <code>mirror</code> is malformed.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the repository does not exist.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repo_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>mirror</code></td>
            <td>
                <code><a class='link' href='#MirrorConfig'>MirrorConfig</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#RepositoryManager_AddMirror_Result'>RepositoryManager_AddMirror_Result</a></code>
            </td>
        </tr></table>

### List {#fuchsia.pkg/RepositoryManager.List}

<p>Returns an iterator over all repositories.</p>
<ul>
<li>request <code>iterator</code> a request for an iterator.</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>iterator</code></td>
            <td>
                <code>request&lt;<a class='link' href='#RepositoryIterator'>RepositoryIterator</a>&gt;</code>
            </td>
        </tr></table>



### Remove {#fuchsia.pkg/RepositoryManager.Remove}

<p>Removes a repository.</p>
<p>Removing a repository will prevent future packages from being cached from this repository,
but in-flight downloads may not be interrupted.</p>
<ul>
<li>request <code>repo_url</code> the URL of the repository we want to remove.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_ACCESS_DENIED</code> if editing repositories is permanently disabled or the
<code>repo_url</code> matches a static repository.</li>
<li><code>ZX_ERR_INVALID_ARGS</code> if the <code>repo_url</code> is malformed.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the repository does not exist.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repo_url</code></td>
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
                <code><a class='link' href='#RepositoryManager_Remove_Result'>RepositoryManager_Remove_Result</a></code>
            </td>
        </tr></table>

### RemoveMirror {#fuchsia.pkg/RepositoryManager.RemoveMirror}

<p>Removes a mirror from a repository.</p>
<p>Removing a mirror will prevent future packages from being cached from that mirror, but
in-flight downloads may not be interrupted.</p>
<ul>
<li>request <code>repo_url</code> the URL of the mirror's repository.</li>
<li>request <code>mirror_url</code> the URL of the mirror we want to remove.</li>
</ul>
<ul>
<li>error a zx_status value indicating failure. One of the following:
<ul>
<li><code>ZX_ERR_INVALID_ARGS</code> if the <code>repo_url</code> or the <code>mirror_url</code> is malformed.</li>
<li><code>ZX_ERR_NOT_FOUND</code> if the repository or mirror does not exist.</li>
</ul>
</li>
</ul>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>repo_url</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>mirror_url</code></td>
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
                <code><a class='link' href='#RepositoryManager_RemoveMirror_Result'>RepositoryManager_RemoveMirror_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### BlobId {#BlobId}
*Defined in [fuchsia.pkg/common.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/common.fidl#9)*

<p>A content-addressed merkle root that describes an artifact that is tracked by the
packaging system.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlobId.merkle_root">
            <td><code>merkle_root</code></td>
            <td>
                <code>uint8[32]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### BlobInfo {#BlobInfo}
*Defined in [fuchsia.pkg/common.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/common.fidl#15)*

<p>A tuple of the content-addressed merkle root for an artifact, along with that
artifact's length in bytes.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="BlobInfo.blob_id">
            <td><code>blob_id</code></td>
            <td>
                <code><a class='link' href='#BlobId'>BlobId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="BlobInfo.length">
            <td><code>length</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### FontResolver_Resolve_Response {#FontResolver_Resolve_Response}
*Defined in [fuchsia.pkg/font_resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/font_resolver.fidl#43)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### LocalMirror_GetBlob_Response {#LocalMirror_GetBlob_Response}
*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#41)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### LocalMirror_GetMetadata_Response {#LocalMirror_GetMetadata_Response}
*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### NeededBlobs_Open_Response {#NeededBlobs_Open_Response}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#89)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PackageCache_Get_Response {#PackageCache_Get_Response}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#40)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PackageCache_Open_Response {#PackageCache_Open_Response}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#54)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PackageCache_Sync_Response {#PackageCache_Sync_Response}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#66)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PackageIndexEntry {#PackageIndexEntry}
*Defined in [fuchsia.pkg/common.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/common.fidl#33)*

<p>A single entry in the package index.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PackageIndexEntry.package_url">
            <td><code>package_url</code></td>
            <td>
                <code><a class='link' href='#PackageUrl'>PackageUrl</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="PackageIndexEntry.meta_far_blob_id">
            <td><code>meta_far_blob_id</code></td>
            <td>
                <code><a class='link' href='#BlobId'>BlobId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PackageResolver_GetHash_Response {#PackageResolver_GetHash_Response}
*Defined in [fuchsia.pkg/resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/resolver.fidl#55)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PackageResolver_GetHash_Response.meta_far_blob_id">
            <td><code>meta_far_blob_id</code></td>
            <td>
                <code><a class='link' href='#BlobId'>BlobId</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PackageResolver_Resolve_Response {#PackageResolver_Resolve_Response}
*Defined in [fuchsia.pkg/resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/resolver.fidl#42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### PackageUrl {#PackageUrl}
*Defined in [fuchsia.pkg/common.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/common.fidl#22)*

<p>A fuchsia-pkg:// URL indicating a package.
https://fuchsia.dev/fuchsia-src/concepts/packages/package_url#package_identity</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="PackageUrl.url">
            <td><code>url</code></td>
            <td>
                <code>string[2048]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### RepositoryManager_AddMirror_Response {#RepositoryManager_AddMirror_Response}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#45)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryManager_Add_Response {#RepositoryManager_Add_Response}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryManager_RemoveMirror_Response {#RepositoryManager_RemoveMirror_Response}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#57)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryManager_Remove_Response {#RepositoryManager_Remove_Response}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### RepositoryUrl {#RepositoryUrl}
*Defined in [fuchsia.pkg/common.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/common.fidl#28)*

<p>A fuchsia-pkg:// URL indicating a repository.
https://fuchsia.dev/fuchsia-src/concepts/packages/package_url#repository_identity</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="RepositoryUrl.url">
            <td><code>url</code></td>
            <td>
                <code>string[2048]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### UpdatePolicy {#UpdatePolicy}
*Defined in [fuchsia.pkg/resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/resolver.fidl#59)*

<p>The policy to use when resolving packages.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="UpdatePolicy.fetch_if_absent">
            <td><code>fetch_if_absent</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the resolver should fetch the package if it is not present on the local system.</p>
</td>
            <td>No default</td>
        </tr><tr id="UpdatePolicy.allow_old_versions">
            <td><code>allow_old_versions</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the resolver should allow old versions of the package to be used.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### ExperimentToggle {#ExperimentToggle}
Type: <code>uint64</code>

*Defined in [fuchsia.pkg/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/admin.fidl#21)*

<p>List of known experiment toggles.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ExperimentToggle.LIGHTBULB">
            <td><code>LIGHTBULB</code></td>
            <td><code>0</code></td>
            <td><p>This does nothing, but is visible in inspect.</p>
</td>
        </tr></table>

### GetBlobError {#GetBlobError}
Type: <code>uint32</code>

*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#52)*

<p>Error type for <a class='link' href='#LocalMirror.GetBlob'>LocalMirror.GetBlob</a>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GetBlobError.ERROR_OPENING_BLOB">
            <td><code>ERROR_OPENING_BLOB</code></td>
            <td><code>1</code></td>
            <td><p>An error occurred when opening the requested blob. This may (though
does not necessarily) indicate the blobs directory does not exist.</p>
</td>
        </tr></table>

### GetMetadataError {#GetMetadataError}
Type: <code>uint32</code>

*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#45)*

<p>Error type for <a class='link' href='#LocalMirror.GetMetadata'>LocalMirror.GetMetadata</a>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GetMetadataError.ERROR_OPENING_METADATA">
            <td><code>ERROR_OPENING_METADATA</code></td>
            <td><code>1</code></td>
            <td><p>An error occurred when opening the requested metadata file. This may (though
does not necessarily) indicate the metadata directory does not exist.</p>
</td>
        </tr></table>

### RepositoryStorageType {#RepositoryStorageType}
Type: <code>uint32</code>

*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#122)*

<p>Where the repository storage is written to.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="RepositoryStorageType.EPHEMERAL">
            <td><code>EPHEMERAL</code></td>
            <td><code>1</code></td>
            <td><p>Ephemeral, or in-memory storage. This repository metadata will be lost
when the process or device is restarted. The default type.</p>
</td>
        </tr><tr id="RepositoryStorageType.PERSISTENT">
            <td><code>PERSISTENT</code></td>
            <td><code>2</code></td>
            <td><p>Persistent, where the repository metadata is written to mutable storage
and is available after a reboot.</p>
</td>
        </tr></table>



## **TABLES**

### MirrorConfig {#MirrorConfig}


*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#133)*

<p>The configuration necessary to connect to a mirror.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="MirrorConfig.mirror_url">
            <td>1</td>
            <td><code>mirror_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The base URL of the TUF metadata on this mirror. Required.</p>
</td>
        </tr><tr id="MirrorConfig.subscribe">
            <td>2</td>
            <td><code>subscribe</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether or not to automatically monitor the mirror for updates. Required.</p>
</td>
        </tr><tr id="MirrorConfig.">
            <td>3</td>
            <td><code></code></td>
            <td>
                <code></code>
            </td>
            <td></td>
        </tr><tr id="MirrorConfig.blob_mirror_url">
            <td>4</td>
            <td><code>blob_mirror_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The URL where blobs from this mirror should be fetched.  Optional.
Defaults to <code>mirror_url + &quot;/blobs&quot;</code>.</p>
</td>
        </tr></table>

### RepositoryConfig {#RepositoryConfig}


*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#66)*

<p>The configuration necessary to connect to a repository and its mirrors.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="RepositoryConfig.repo_url">
            <td>1</td>
            <td><code>repo_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>A fuchsia-pkg URL identifying the repository. Required.</p>
<p>Example: fuchsia-pkg://example.com/</p>
</td>
        </tr><tr id="RepositoryConfig.root_keys">
            <td>2</td>
            <td><code>root_keys</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#RepositoryKeyConfig'>RepositoryKeyConfig</a>&gt;</code>
            </td>
            <td><p>A vector of public keys that have signed the initial trusted root
metadata. Required.</p>
<p>These keys must match one of the trusted keys known to the system.</p>
</td>
        </tr><tr id="RepositoryConfig.mirrors">
            <td>3</td>
            <td><code>mirrors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#MirrorConfig'>MirrorConfig</a>&gt;</code>
            </td>
            <td><p>The repository mirrors that serve the package contents. Required.</p>
</td>
        </tr><tr id="RepositoryConfig.update_package_url">
            <td>4</td>
            <td><code>update_package_url</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>The package URL of the system update package. Optional.</p>
<p>Only used for the fuchsia-pkg://fuchsia.com/ repo.</p>
</td>
        </tr><tr id="RepositoryConfig.root_version">
            <td>5</td>
            <td><code>root_version</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The initial trusted root metadata version. Optional, defaulting to 1.</p>
<p>This value describes the initial root metadata version the resolver will
fetch to initialize trust, once it's signatures has been verified by the
<code>root_keys</code>. It will then walk the chain of N+1, N+2, and etc to the
latest version before the resolver fetches any targets.</p>
<p>It is recommended that this <code>root_version</code> number and <code>root_keys </code> are
kept reasonably in sync with the most recent published version of the
root metadata, as that avoids the risk of an old and unused root key
being used to compromise resolvers during the trust initialization.</p>
</td>
        </tr><tr id="RepositoryConfig.root_threshold">
            <td>6</td>
            <td><code>root_threshold</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The number of <code>root_keys</code> that need to have signed the root metadata for it
to be considered trusted. This value must be greater than or equal to 1.
Optional, defaulting to 1.</p>
</td>
        </tr><tr id="RepositoryConfig.use_local_mirror">
            <td>7</td>
            <td><code>use_local_mirror</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Whether the package resolver should check attached storage for blobs and
repository metadata.</p>
</td>
        </tr><tr id="RepositoryConfig.storage_type">
            <td>8</td>
            <td><code>storage_type</code></td>
            <td>
                <code><a class='link' href='#RepositoryStorageType'>RepositoryStorageType</a></code>
            </td>
            <td><p>Controls how repository metadata is persisted across reboots. Default
value is EPHEMERAL.</p>
</td>
        </tr></table>



## **UNIONS**

### FontResolver_Resolve_Result {#FontResolver_Resolve_Result}
*Defined in [fuchsia.pkg/font_resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/font_resolver.fidl#43)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="FontResolver_Resolve_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#FontResolver_Resolve_Response'>FontResolver_Resolve_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="FontResolver_Resolve_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### LocalMirror_GetBlob_Result {#LocalMirror_GetBlob_Result}
*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#41)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LocalMirror_GetBlob_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LocalMirror_GetBlob_Response'>LocalMirror_GetBlob_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="LocalMirror_GetBlob_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetBlobError'>GetBlobError</a></code>
            </td>
            <td></td>
        </tr></table>

### LocalMirror_GetMetadata_Result {#LocalMirror_GetMetadata_Result}
*Defined in [fuchsia.pkg/local_mirror.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/local_mirror.fidl#28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="LocalMirror_GetMetadata_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#LocalMirror_GetMetadata_Response'>LocalMirror_GetMetadata_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="LocalMirror_GetMetadata_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='#GetMetadataError'>GetMetadataError</a></code>
            </td>
            <td></td>
        </tr></table>

### NeededBlobs_Open_Result {#NeededBlobs_Open_Result}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#89)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="NeededBlobs_Open_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#NeededBlobs_Open_Response'>NeededBlobs_Open_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="NeededBlobs_Open_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PackageCache_Get_Result {#PackageCache_Get_Result}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#40)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PackageCache_Get_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PackageCache_Get_Response'>PackageCache_Get_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PackageCache_Get_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PackageCache_Open_Result {#PackageCache_Open_Result}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#54)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PackageCache_Open_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PackageCache_Open_Response'>PackageCache_Open_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PackageCache_Open_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PackageCache_Sync_Result {#PackageCache_Sync_Result}
*Defined in [fuchsia.pkg/cache.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#66)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PackageCache_Sync_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PackageCache_Sync_Response'>PackageCache_Sync_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PackageCache_Sync_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PackageResolver_GetHash_Result {#PackageResolver_GetHash_Result}
*Defined in [fuchsia.pkg/resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/resolver.fidl#55)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PackageResolver_GetHash_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PackageResolver_GetHash_Response'>PackageResolver_GetHash_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PackageResolver_GetHash_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### PackageResolver_Resolve_Result {#PackageResolver_Resolve_Result}
*Defined in [fuchsia.pkg/resolver.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/resolver.fidl#42)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="PackageResolver_Resolve_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PackageResolver_Resolve_Response'>PackageResolver_Resolve_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="PackageResolver_Resolve_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryKeyConfig {#RepositoryKeyConfig}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#116)*

<p>The keys used by the repository to authenticate its packages.</p>
<p>The only supported algorithm at the moment is ed25519.</p>

<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryKeyConfig.ed25519_key">
            <td><code>ed25519_key</code></td>
            <td>
                <code>vector&lt;uint8&gt;</code>
            </td>
            <td><p>The raw ed25519 public key as binary data.</p>
</td>
        </tr></table>

### RepositoryManager_AddMirror_Result {#RepositoryManager_AddMirror_Result}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#45)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryManager_AddMirror_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryManager_AddMirror_Response'>RepositoryManager_AddMirror_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryManager_AddMirror_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryManager_Add_Result {#RepositoryManager_Add_Result}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryManager_Add_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryManager_Add_Response'>RepositoryManager_Add_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryManager_Add_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryManager_RemoveMirror_Result {#RepositoryManager_RemoveMirror_Result}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#57)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryManager_RemoveMirror_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryManager_RemoveMirror_Response'>RepositoryManager_RemoveMirror_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryManager_RemoveMirror_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### RepositoryManager_Remove_Result {#RepositoryManager_Remove_Result}
*Defined in [fuchsia.pkg/repo.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/repo.fidl#35)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="RepositoryManager_Remove_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#RepositoryManager_Remove_Response'>RepositoryManager_Remove_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="RepositoryManager_Remove_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="PACKAGE_INDEX_CHUNK_SIZE">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.pkg/cache.fidl#92">PACKAGE_INDEX_CHUNK_SIZE</a></td>
            <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    
</table>



