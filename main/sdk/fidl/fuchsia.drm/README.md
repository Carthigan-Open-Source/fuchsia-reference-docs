<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.drm

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>



## **STRUCTS**

### EncryptionPattern  {#EncryptionPattern data-text="EncryptionPattern"}
*Defined in [fuchsia.drm/encryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=37)*
<p>Pattern encryption utilizes a pattern of encrypted and clear 16 byte blocks
over the protected range of a subsample (the encrypted_bytes of a
<code>SubsampleEntry</code>). This structure specifies the number of encrypted data
blocks followed by the number of clear data blocks.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="EncryptionPattern.clear_blocks">
            <td><code>clear_blocks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="EncryptionPattern.encrypted_blocks">
            <td><code>encrypted_blocks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### EncryptionSubsampleEntry  {#EncryptionSubsampleEntry data-text="EncryptionSubsampleEntry"}
*Defined in [fuchsia.drm/encryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=28)*
<p>A byte range within a sample consisting of a clear byte range
followed by an encrypted byte range. This structure specifies the size of
each range in the subsample.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="EncryptionSubsampleEntry.clear_bytes">
            <td><code>clear_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="EncryptionSubsampleEntry.encrypted_bytes">
            <td><code>encrypted_bytes</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### Encryption  {#Encryption data-text="Encryption"}


*Defined in [fuchsia.drm/encryption.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=47)*
<p>The stream format details payload of a decrypting stream processor. This is
a sparsely populated table to specify parameters necessary for decryption
other than the data stream. It is only necessary to update fields if they
changed, but not an error if the same value is repeated.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Encryption.scheme">
<td><h3 id="Encryption.scheme" class="add-link hide-from-toc">1</h3></td>
            <td><code>scheme</code></td>
            <td>
                <code><a class='link' href='#EncryptionScheme'>EncryptionScheme</a></code>
            </td>
            <td><p>Specifies which encryption scheme to use, such as <code>ENCRYPTION_SCHEME_CENC</code>.
Usage:</p>
<ul>
<li>It is required to be set prior to delivery of input packets.</li>
<li>Changing the scheme mid-stream is only permitted in some scenarios.
Once an encrypted scheme is selected for a stream, the scheme may
only be set to <code>ENCRYPTION_SCHEME_UNENCRYPTED</code> or that
same initial encrypted scheme. The scheme may be set to
<code>ENCRYPTION_SCHEME_UNENCRYPTED</code> at any point.</li>
</ul>
</td>
        </tr>
        <tr id="Encryption.default_key_id">
<td><h3 id="Encryption.default_key_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>default_key_id</code></td>
            <td>
                <code><a class='link' href='#EncryptionKeyId'>EncryptionKeyId</a></code>
            </td>
            <td><p>Identifies the key that should be used for decrypting subsequent data.
Usage:</p>
<ul>
<li>It is required to be set prior to delivery of input packets to a
decryptor.</li>
<li>This may be changed multiple times during a data stream.</li>
</ul>
</td>
        </tr>
        <tr id="Encryption.default_init_vector">
<td><h3 id="Encryption.default_init_vector" class="add-link hide-from-toc">3</h3></td>
            <td><code>default_init_vector</code></td>
            <td>
                <code><a class='link' href='#EncryptionInitVector'>EncryptionInitVector</a></code>
            </td>
            <td><p>Used in combination with a key and a block of content
to create the first cipher block in a chain and derive subsequent cipher
blocks in a cipher block chain.
Usage:</p>
<ul>
<li>It is required to be set prior to the delivery of input packets to a
decryptor.</li>
<li>This may be changed multiple times during a data stream.</li>
</ul>
</td>
        </tr>
        <tr id="Encryption.default_pattern">
<td><h3 id="Encryption.default_pattern" class="add-link hide-from-toc">4</h3></td>
            <td><code>default_pattern</code></td>
            <td>
                <code><a class='link' href='#EncryptionPattern'>EncryptionPattern</a></code>
            </td>
            <td><p>Used to identify the clear and encrypted blocks for pattern based encryption.
Usage:</p>
<ul>
<li>This is not allowed for CENC and CBC1 and required for CENS and CBCS.</li>
<li>If required, it must be set prior to the delivery of input packets to
a decryptor.</li>
<li>This may be changed multiple times during a data stream.</li>
</ul>
</td>
        </tr>
</table>

### PacketEncryptionProperties  {#PacketEncryptionProperties data-text="PacketEncryptionProperties"}


*Defined in [fuchsia.drm/packet_encryption_properties.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/packet_encryption_properties.fidl;l=10)*
<p>Properties accompanying a packet in an encrypted stream.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PacketEncryptionProperties.is_encrypted">
<td><h3 id="PacketEncryptionProperties.is_encrypted" class="add-link hide-from-toc">1</h3></td>
            <td><code>is_encrypted</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Indicates whether the packet is encrypted.</p>
</td>
        </tr>
        <tr id="PacketEncryptionProperties.key_id">
<td><h3 id="PacketEncryptionProperties.key_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>key_id</code></td>
            <td>
                <code><a class='link' href='#EncryptionKeyId'>EncryptionKeyId</a></code>
            </td>
            <td><p>If specified, overrides the previous key id.</p>
</td>
        </tr>
        <tr id="PacketEncryptionProperties.init_vector">
<td><h3 id="PacketEncryptionProperties.init_vector" class="add-link hide-from-toc">3</h3></td>
            <td><code>init_vector</code></td>
            <td>
                <code><a class='link' href='#EncryptionInitVector'>EncryptionInitVector</a></code>
            </td>
            <td><p>If specified, overrides the previous initialization vector.</p>
</td>
        </tr>
        <tr id="PacketEncryptionProperties.pattern">
<td><h3 id="PacketEncryptionProperties.pattern" class="add-link hide-from-toc">4</h3></td>
            <td><code>pattern</code></td>
            <td>
                <code><a class='link' href='#EncryptionPattern'>EncryptionPattern</a></code>
            </td>
            <td><p>If specified, overrides the previous encryption pattern.</p>
</td>
        </tr>
        <tr id="PacketEncryptionProperties.subsamples">
<td><h3 id="PacketEncryptionProperties.subsamples" class="add-link hide-from-toc">5</h3></td>
            <td><code>subsamples</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#EncryptionSubsampleEntry'>EncryptionSubsampleEntry</a>&gt;[16]</code>
            </td>
            <td><p>Subsamples to decrypt. An absent or empty list indicates whole sample
decryption.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="ENCRYPTION_SCHEME_CBC1">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=19">ENCRYPTION_SCHEME_CBC1</a></td>
                    <td><code>cbc1</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
        <tr id="ENCRYPTION_SCHEME_CBCS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=21">ENCRYPTION_SCHEME_CBCS</a></td>
                    <td><code>cbcs</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
        <tr id="ENCRYPTION_SCHEME_CENC">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=18">ENCRYPTION_SCHEME_CENC</a></td>
                    <td><code>cenc</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
        <tr id="ENCRYPTION_SCHEME_CENS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=20">ENCRYPTION_SCHEME_CENS</a></td>
                    <td><code>cens</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
        <tr id="MAX_ENCRYPTION_SCHEME_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=7">MAX_ENCRYPTION_SCHEME_SIZE</a></td>
                <td>
                    <code>4</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of an <code>EncryptionScheme</code> string.</p>
</td>
        </tr>
        <tr id="MAX_INIT_VECTOR_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=13">MAX_INIT_VECTOR_SIZE</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of a <code>EncryptionInitVector</code> blob.</p>
</td>
        </tr>
        <tr id="MAX_KEY_ID_SIZE">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=10">MAX_KEY_ID_SIZE</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum size of a <code>EncryptionKeyId</code> blob.</p>
</td>
        </tr>
        <tr id="MAX_SUBSAMPLE_ENTRIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/packet_encryption_properties.fidl;l=7">MAX_SUBSAMPLE_ENTRIES</a></td>
                <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of <code>EncryptionSubsampleEntry</code>s allowed.</p>
</td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="EncryptionInitVector">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=23">EncryptionInitVector</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_INIT_VECTOR_SIZE'>MAX_INIT_VECTOR_SIZE</a></code>]</td>
            <td></td>
        </tr>
        <tr id="EncryptionKeyId">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=22">EncryptionKeyId</a></td>
            <td>
                <code>vector</code>[<code><a class='link' href='#MAX_KEY_ID_SIZE'>MAX_KEY_ID_SIZE</a></code>]</td>
            <td></td>
        </tr>
        <tr id="EncryptionScheme">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.drm/encryption.fidl;l=17">EncryptionScheme</a></td>
            <td>
                <code>string</code>[<code><a class='link' href='#MAX_ENCRYPTION_SCHEME_SIZE'>MAX_ENCRYPTION_SCHEME_SIZE</a></code>]</td>
            <td><p>Identifies an encryption scheme.</p>
</td>
        </tr>
</table>
