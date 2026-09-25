# CprngConfig

Options for cprng behaviors

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="seed_require_jitterentropy">
            <td><code>seed_require_jitterentropy</code></td>
            <td><code>bool</code></td>
            <td>When enabled and if jitterentropy fails at initial seeding, CPRNG panics.</td>
            <td></td>
        </tr>
        <tr id="seed_require_cmdline">
            <td><code>seed_require_cmdline</code></td>
            <td><code>bool</code></td>
            <td>When enabled and if you do not provide entropy input from the kernel
command line, CPRNG panics.</td>
            <td></td>
        </tr>
        <tr id="reseed_require_jitterentropy">
            <td><code>reseed_require_jitterentropy</code></td>
            <td><code>bool</code></td>
            <td>When enabled and if jitterentropy fails at reseeding, CPRNG panics.</td>
            <td></td>
        </tr>
</table>
