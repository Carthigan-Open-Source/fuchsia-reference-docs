# FeatureSetLevel

The platform's base service level.

This is the basis for the contract with the product as to what the minimal set of services that are available in the platform will be.  Features can be enabled on top of this most-basic level, but some features will require a higher basic level of support.

These were initially based on the product definitions that are used to provide the basis for all other products:

bringup.gni  (Bootstrap) +--> minimal.gni  (Minimal) +--> core.gni +--> (everything else)

The `Utility` level is between `Bootstrap` and `Minimal`, adding the `/core` realm and those children of `/core` needed by all systems that include `/core`.

The standard (default) level is `Minimal`. It is the level that should be used by products' main system.

<table>
    <tr><th>Variant</th></tr>
        <tr id="&quot;bootstrap&quot;">
            <td><code>&quot;bootstrap&quot;</code></td>
        </tr>
        <tr id="&quot;embeddable&quot;">
            <td><code>&quot;embeddable&quot;</code></td>
        </tr>
        <tr id="&quot;standard&quot;">
            <td><code>&quot;standard&quot;</code></td>
        </tr>
        <tr id="&quot;test_kernel_only&quot;">
            <td><code>&quot;test_kernel_only&quot;</code></td>
        </tr>
        <tr id="&quot;test_no_platform&quot;">
            <td><code>&quot;test_no_platform&quot;</code></td>
        </tr>
        <tr id="&quot;utility&quot;">
            <td><code>&quot;utility&quot;</code></td>
        </tr>
</table>
