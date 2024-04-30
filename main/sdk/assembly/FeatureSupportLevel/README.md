# FeatureSupportLevel

The platform&#x27;s base service level.

This is the basis for the contract with the product as to what the minimal set of services that are available in the platform will be.  Features can be enabled on top of this most-basic level, but some features will require a higher basic level of support.

These were initially based on the product definitions that are used to provide the basis for all other products:

bringup.gni  (Bootstrap) +--&gt; minimal.gni  (Minimal) +--&gt; core.gni +--&gt; (everything else)

The &#x60;Utility&#x60; level is between &#x60;Bootstrap&#x60; and &#x60;Minimal&#x60;, adding the &#x60;/core&#x60; realm and those children of &#x60;/core&#x60; needed by all systems that include &#x60;/core&#x60;.

The standard (default) level is &#x60;Minimal&#x60;. It is the level that should be used by products&#x27; main system.

<table>
    <tr><th>Variant</th></tr>
        <tr id="&quot;bootstrap&quot;">
            <td><code>&quot;bootstrap&quot;</code></td>
        </tr>
        <tr id="&quot;embeddable&quot;">
            <td><code>&quot;embeddable&quot;</code></td>
        </tr>
        <tr id="&quot;empty&quot;">
            <td><code>&quot;empty&quot;</code></td>
        </tr>
        <tr id="&quot;standard&quot;">
            <td><code>&quot;standard&quot;</code></td>
        </tr>
        <tr id="&quot;utility&quot;">
            <td><code>&quot;utility&quot;</code></td>
        </tr>
</table>
