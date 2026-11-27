Yes. In this 2026.04 branch, **binman generates the CST input files, invokes CST and assembles the signed `flash.bin` automatically**.

There is also a compatibility issue in the current SPL authentication code, explained below. Generating a signed image and validating its boot are separate steps.

1. **Obtain CST and prepare the signing keys**

Download the HABv4-capable CST package from [NXP’s Code Signing Tools section](https://www.nxp.com/design/design-center/software/embedded-software/i-mx-software:IMX-SW).

For an existing signing identity, reuse its certificates, private keys and SRK table. Otherwise, run the package’s key-generation script:

```sh
cd /path/to/cst/keys
./hab4_pki_tree.sh
```

For filenames matching this branch’s defaults, select RSA, 4096-bit keys, four SRKs and enable the SRK certificates’ CA flag.

Generate the SRK table and hash:

```sh
cd ../crts

../linux64/bin/srktool \
    -h 4 \
    -t SRK_1_2_3_4_table.bin \
    -e SRK_1_2_3_4_fuse.bin \
    -d sha256 \
    -c SRK1_sha256_4096_65537_v3_ca_crt.pem,SRK2_sha256_4096_65537_v3_ca_crt.pem,SRK3_sha256_4096_65537_v3_ca_crt.pem,SRK4_sha256_4096_65537_v3_ca_crt.pem
```

The fuse file is for subsequent device provisioning; CST uses the **table** file when signing.

2. **Enable HAB in a separate output directory**

From `u-boot-compulab-nxp-lf_v2026.04`, using your normal cross-compilation environment:

```sh
make O=Debug-hab compulab-imx8mp_defconfig mcm-imx8pv2.config

scripts/config --file Debug-hab/.config \
    --enable IMX_HAB \
    --disable IMX_SPL_FIT_FDT_SIGNATURE

make O=Debug-hab olddefconfig
```

Replace `mcm-imx8pv2.config` with your target.

**Do not use the existing `configs/hab.config` unchanged:** it enables `CONFIG_IMX_SPL_FIT_FDT_SIGNATURE`, which expects an additional, separate FIT-header signature. The inherited binman layout produces an embedded FIT with one appended IVT/CSF instead.

3. **Make CST and its key material available**

Your existing CST signing identity uses **2048-bit RSA** certificates. Point binman at those actual files instead of relying on its default 4096-bit certificate names:

```sh
export CST_DIR=/home/val/devel/yocto/wrynose-6.18.20-2.0.0/compulab-imx8mp-bsp/build-ucm-imx8m-plus-sbev/development/cst-4.0.1

export PATH="$CST_DIR/linux64/bin:$PATH"
export SRK_TABLE="$CST_DIR/crts/SRK_1_2_3_4_table.bin"
export CSF_KEY="$CST_DIR/crts/CSF1_1_sha256_2048_65537_v3_usr_crt.pem"
export IMG_KEY="$CST_DIR/crts/IMG1_1_sha256_2048_65537_v3_usr_crt.pem"

make O=Debug-hab -j16 flash.bin
```

For your existing `hab` output directory, use:

```sh
make -j16 O=hab
```

Despite their names, `CSF_KEY` and `IMG_KEY` point to **certificates**, not private keys. CST also requires their corresponding private keys under `$CST_DIR/keys/` and the matching `key_pass.txt`. Keep the CST `crts/` and `keys/` directory structure intact. These environment variables override binman's default certificate and SRK-table paths; no certificate symlinks in the build directory are needed for this approach.

The failed build reported:

```text
Public key certificate is invalid in file CSF1_1_sha256_4096_65537_v3_usr_crt.pem
```

In that build, the 4096-bit certificate and private-key symlinks pointed to nonexistent files because the generated signing identity was 2048-bit. The existing 2048-bit CSF certificate parsed correctly, and both corresponding private-key files were present. Selecting the real certificate paths fixes this filename mismatch without regenerating the signing identity or changing U-Boot source code.

The 4096-bit PKI-generation example above remains applicable when creating a new identity. For the existing 2048-bit identity, reuse its matching SRK table, certificates and keys.

4. **Locate the CST inputs and results**

For the current DTS node names, binman generates:

| Stage | CST configuration | Data passed to CST |
|---|---|---|
| SPL and DDR firmware | `nxp.csf-config-txt.section.nxp-imx8mcst@0` | `nxp.cst-input-data.section.nxp-imx8mcst@0` |
| FIT: U-Boot, DTB, ATF and included TEE | `nxp.csf-config-txt.section.nxp-imx8mcst@1` | `nxp.cst-input-data.section.nxp-imx8mcst@1` |

These files reside in `Debug-hab/`. The corresponding signatures are named `nxp.csf-output-blob.*`.

Final outputs include:

```text
Debug-hab/u-boot-spl-mkimage.signed.bin
Debug-hab/u-boot-fit.signed.bin
Debug-hab/flash.bin
```

There is **no separate `csf_fit_fdt.txt`** in this layout: the FIT metadata and its embedded payloads are signed together. No manual `dd` insertion is required.

**Remaining branch issue:** disabling the legacy FIT-header option alone is insufficient for authenticated boot. In `arch/arm/mach-imx/spl.c`, `spl_load_simple_fit_fix_load()` then falls back to `spl_verify_fit_hash()`, which expects a hash supplied through the older image workflow. That authentication path needs adapting to the embedded FIT layout before this can be considered working secure-boot support.

The local procedure is documented in `doc/imx/habv4/guides/mx8m_spl_secure_boot.txt`.
