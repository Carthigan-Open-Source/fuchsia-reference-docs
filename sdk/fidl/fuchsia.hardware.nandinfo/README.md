<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.nandinfo





## **STRUCTS**

### NandInfo  {#NandInfo data-text="NandInfo"}
*Defined in [fuchsia.hardware.nandinfo/nand_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nandinfo/nand_info.fidl;l=19)*




<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="NandInfo.page_size">
            <td><code>page_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NandInfo.pages_per_block">
            <td><code>pages_per_block</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NandInfo.num_blocks">
            <td><code>num_blocks</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NandInfo.ecc_bits">
            <td><code>ecc_bits</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NandInfo.oob_size">
            <td><code>oob_size</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NandInfo.nand_class">
            <td><code>nand_class</code></td>
            <td>
                <code><a class='link' href='#NandClass'>NandClass</a></code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="NandInfo.partition_guid">
            <td><code>partition_guid</code></td>
            <td>
                <code>uint8[16]</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>



## **ENUMS**

### NandClass [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#NandClass}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.nandinfo/nand_info.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nandinfo/nand_info.fidl;l=9)*




<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="NandClass.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="NandClass.PARTMAP">
            <td><code>PARTMAP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="NandClass.FTL">
            <td><code>FTL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="NandClass.BBS">
            <td><code>BBS</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="NandClass.TEST">
            <td><code>TEST</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="NandClass.INTEL_FLASH_DESCRIPTOR">
            <td><code>INTEL_FLASH_DESCRIPTOR</code></td>
            <td><code>5</code></td>
            <td><p>NAND device contains an Intel flash descriptor.</p>

</td>
        </tr></table>









## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="NAND_GUID_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.nandinfo/nand_info.fidl;l=7">NAND_GUID_LEN</a></td>
            <td>
                    <code>16</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



