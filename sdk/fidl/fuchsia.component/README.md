[TOC]

# fuchsia.component






## **ENUMS**

### Error {#Error}
Type: <code>uint32</code>

*Defined in [fuchsia.component/error.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/error.fidl#8)*

<p>Standard error codes for component framework protocols.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>INTERNAL</code></td>
            <td><code>1</code></td>
            <td><p>Component manager encountered an otherwise unspecified error while
performing the operation.</p>
</td>
        </tr><tr>
            <td><code>INVALID_ARGUMENTS</code></td>
            <td><code>2</code></td>
            <td><p>At least one argument had an invalid format.</p>
</td>
        </tr><tr>
            <td><code>UNSUPPORTED</code></td>
            <td><code>3</code></td>
            <td><p>The feature is not yet supported.</p>
</td>
        </tr><tr>
            <td><code>INSTANCE_NOT_FOUND</code></td>
            <td><code>4</code></td>
            <td><p>The component instance was not found.</p>
</td>
        </tr><tr>
            <td><code>INSTANCE_ALREADY_EXISTS</code></td>
            <td><code>5</code></td>
            <td><p>The component instance already exists.</p>
</td>
        </tr><tr>
            <td><code>INSTANCE_CANNOT_START</code></td>
            <td><code>6</code></td>
            <td><p>The component instance could not be started.</p>
</td>
        </tr><tr>
            <td><code>INSTANCE_CANNOT_RESOLVE</code></td>
            <td><code>7</code></td>
            <td><p>Failed to resolve the component's declaration.</p>
</td>
        </tr><tr>
            <td><code>COLLECTION_NOT_FOUND</code></td>
            <td><code>8</code></td>
            <td><p>The component collection was not found.</p>
</td>
        </tr><tr>
            <td><code>RESOURCE_UNAVAILABLE</code></td>
            <td><code>9</code></td>
            <td><p>There was insufficient resources to perform the operation.</p>
</td>
        </tr><tr>
            <td><code>INSTANCE_DIED</code></td>
            <td><code>10</code></td>
            <td><p>The component instance died unexpectedly.</p>
</td>
        </tr></table>











## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="MAX_FACET_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#7">MAX_FACET_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_CHILD_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#8">MAX_CHILD_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_COLLECTION_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#9">MAX_COLLECTION_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_RESOLVER_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#10">MAX_RESOLVER_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_RUNNER_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#11">MAX_RUNNER_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_STORAGE_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#12">MAX_STORAGE_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_EVENT_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#13">MAX_EVENT_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_ENVIRONMENT_NAME_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#14">MAX_ENVIRONMENT_NAME_LENGTH</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_PATH_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#15">MAX_PATH_LENGTH</a></td>
            <td>
                    <code>1024</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_MONIKER_LENGTH">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#16">MAX_MONIKER_LENGTH</a></td>
            <td>
                    <code>4096</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_NUM_ENVIRONMENTS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#19">MAX_NUM_ENVIRONMENTS</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of environments a component can declare.</p>
</td>
        </tr>
    <tr id="MAX_NUM_RESOLVERS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/constants.fidl#22">MAX_NUM_RESOLVERS</a></td>
            <td>
                    <code>100</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of resolvers a component can declare.</p>
</td>
        </tr>
    
</table>



## **TYPE ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="child_name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/types.fidl#7">child_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_CHILD_NAME_LENGTH'>MAX_CHILD_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr><tr id="collection_name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/types.fidl#8">collection_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_COLLECTION_NAME_LENGTH'>MAX_COLLECTION_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr><tr id="environment_name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/types.fidl#9">environment_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_ENVIRONMENT_NAME_LENGTH'>MAX_ENVIRONMENT_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr><tr id="resolver_name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/types.fidl#10">resolver_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_RESOLVER_NAME_LENGTH'>MAX_RESOLVER_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr><tr id="runner_name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/types.fidl#11">runner_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_RUNNER_NAME_LENGTH'>MAX_RUNNER_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr><tr id="event_name">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.component/types.fidl#12">event_name</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_EVENT_NAME_LENGTH'>MAX_EVENT_NAME_LENGTH</a></code>]</td>
            <td></td>
        </tr></table>

