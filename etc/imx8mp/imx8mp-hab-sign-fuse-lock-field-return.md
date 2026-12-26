# i.MX8MP HABv4: signing, fuse provisioning, locking and Field Return

Prepared: 26 December 2026. Scope: NXP i.MX8M Plus, including CompuLab
i.MX8MP modules, with an OEM-controlled HABv4 signing identity.

This is an operator procedure for authorized provisioning and service. It
describes commands to execute on a host and at the U-Boot console; preparing
this document does not program a device. Commands that program fuses are
deliberately separate from image generation and retain U-Boot's confirmation
prompt.

The intended sequence is:

```text
Create or recover the OEM signing identity
  -> build and sign the complete boot container
  -> validate on an OPEN development device
  -> provision and verify SRK_HASH
  -> validate authenticated boot and the service image
  -> lock SRK writes and close HAB
  -> apply the product's additional debug/boot locks
  -> operate the product
  -> boot an authenticated, device-specific Field Return service image
  -> verify FIELD_RETURN_LOCK is clear
  -> program the i.MX8MP Field Return pattern
  -> remove power and verify Field Return after POR
```

**Closing, fuse locks and Field Return are irreversible operations.** Field
Return is a terminal service state, not a temporary unlock followed by a
return to production security. It restores service/debug capabilities while
blocking access to protected device keys. Existing encrypted storage or
CAAM-protected material may consequently become inaccessible. It does not
erase ordinary eMMC, SD or other user data; handle that data separately.

## 1. Understand the three different meanings of “lock”

| Operation | Purpose | Effect on Field Return |
|---|---|---|
| Close HAB: program `SEC_CONFIG[1]` | Require authenticated boot | The Field Return service image must authenticate under the provisioned, non-revoked SRK identity. |
| Permanently lock fuse fields, for example `SRK_LOCK` | Prevent later changes to the covered OTP fields | Apply only the locks required by the validated product fuse plan. Locking the SRK hash does not itself authorize Field Return. |
| HAB sets `FIELD_RETURN_LOCK` at boot | Prevent software from programming the Field Return word in an ordinary boot | This is a sticky controller lock. An authenticated, UID-specific CSF command must leave it clear during the service boot. POR resets the sticky register; an ordinary boot locks it again. |

The i.MX8MP uses **HABv4**, not the AHAB container procedure used on other
i.MX families. `CONFIG_FIT_SIGNATURE` is also a separate mechanism: enabling
that option alone does not create a HAB signature or close the processor.

Closing HAB authenticates the boot stages covered by the image layout. A
complete product must also enforce authentication of the OS, device tree,
overlays and boot configuration through its chosen verified-boot design.
An unrestricted production U-Boot console can undermine that design even
when ROM authenticated U-Boot correctly.

## 2. Inputs and records required before provisioning

Prepare these items before any OTP write:

1. Exact board/module, i.MX8MP silicon revision, boot medium, BSP release,
   U-Boot commit and final `.config`.
2. NXP CST with HABv4 support, its matching user guide, the exact processor
   Security Reference Manual, and the board's approved flashing procedure.
3. The OEM identity: SRK certificates/table, CSF and image certificates,
   corresponding private keys, and their passphrase access. Never create a
   replacement identity for an already provisioned device.
4. Working signed production and recovery images using the same trust root,
   with recorded SHA-256 checksums. A closed device's recovery path must
   itself accept and authenticate the recovery image.
5. An expendable development unit for testing the entire lifecycle,
   including the additional locks and Field Return. This is essential
   before applying the same provisioning plan to production units.
6. Stable board power and serial-console capture from power-on. Do not
   interrupt power while a fuse command is executing.

Record device identity and initial state at the U-Boot console:

```text
version
help fuse
fuse read 0 2 2
fuse read 0 0 1
fuse read 1 3 1
fuse read 2 0 1
fuse read 6 0 4
fuse read 7 0 4
fuse read 8 3 1
fuse read 9 3 1
hab_status
```

Use `fuse sense` with the same bank/word/count to read physical OTP where
supported. `fuse read` normally reads the shadow registers; `fuse override`
changes shadow state and is not permanent provisioning. Do not use overrides
as evidence that the physical fuse plan has been completed.

Store the logs with the image manifests and programming records. Keep
private keys and passphrases outside those diagnostic records.

## 3. i.MX8MP fuse and register reference

These are **i.MX8MP U-Boot logical bank/word numbers**. They are not Linux
NVMEM byte offsets, AHAB fuse indices, or addresses to pass directly to
`fuse prog`.

| Item | U-Boot bank / word or address | Relevant value |
|---|---|---|
| Lock word | bank `0`, word `0` | Includes `SRK_LOCK` and `BOOT_CFG_LOCK`. Preserve unrelated bits. |
| UID low / high | bank `0`, words `2` and `3` | Two 32-bit words used for the eight-byte HAB Field Return UID in this procedure. |
| `SRK_HASH[127:0]` | bank `6`, words `0..3` | First four little-endian words of the CST fuse hash file. |
| `SRK_HASH[255:128]` | bank `7`, words `0..3` | Remaining four words. |
| `SRK_LOCK` | bank `0`, word `0`, bit `9` | Program mask `0x00000200`. |
| `SEC_CONFIG[1]` | bank `1`, word `3`, bit `25` | Program mask `0x02000000`; closes HAB. |
| `BOOT_CFG_LOCK[1:0]` | bank `0`, word `0`, bits `3:2` | Mask `0x0000000c` locks both programming and shadow override of the covered boot fields. |
| Field Return word | bank `8`, word `3` | i.MX8MP programming pattern `0x28001401`; normal factory bit 2 yields post-program value `0x28001405`. |
| `SRK_REVOKE[3:0]` | bank `9`, word `3`, bits `3:0` | Check that the SRK selected by each CSF is not revoked. |
| `OCOTP_CTRL` | `0x30350000` | Controller status; an access-protection failure is not a signing success. |
| `OCOTP_SW_STICKY` | `0x30350050` | `FIELD_RETURN_LOCK` is bit `2`, mask `0x00000004`. |

NXP's i.MX8MP software uses the full Field Return pattern above. Do not
substitute the single-bit `0x1` command used in examples for other processors.
The supplied Rev. 0 Security Reference Manual has simplified/conflicting
descriptions of this word in its fuse tables; confirm the full pattern
against the NXP-supported procedure for the actual silicon revision before
programming. Do not program additional reserved bits or try alternative
patterns when a command fails.

## 4. Prepare the signing identity on the host

### 4.1 Existing devices or existing OEM identity

Use the existing identity and its original SRK table/order. Regenerating
certificates with similar filenames does not reproduce the fused identity.
The Field Return image must use a signing key authorized by that same
identity and an SRK index that has not been revoked.

The examples below use these host variables; replace paths with absolute
paths on the signing host:

```bash
export CST_DIR=/absolute/path/to/cst-4.0.1
export HAB_IDENTITY=/absolute/path/to/oem-hab-identity
export PATH="$CST_DIR/linux64/bin:$PATH"
export REAL_CST="$CST_DIR/linux64/bin/cst"
```

`HAB_IDENTITY` is a separate directory containing `crts/` and `keys/`.
Preserve the structure expected by CST, including `keys/key_pass.txt`.

### 4.2 New identity for previously unprovisioned devices only

Use the NXP package's PKI generator. In a **new, empty identity location**:

```bash
umask 077
test ! -e "$HAB_IDENTITY" || exit 1
mkdir -p "$HAB_IDENTITY/keys" "$HAB_IDENTITY/crts"
cp -a "$CST_DIR/ca" "$HAB_IDENTITY/ca"
cp "$CST_DIR/keys/hab4_pki_tree.sh" "$HAB_IDENTITY/keys/"

openssl rand -hex 32 | awk '{ print; print }' \
    > "$HAB_IDENTITY/keys/key_pass.txt"
openssl rand -hex 4 > "$HAB_IDENTITY/keys/serial"

(
    cd "$HAB_IDENTITY/keys"
    sh ./hab4_pki_tree.sh -existing-ca n -kt rsa -kl 4096 \
        -duration 10 -num-srk 4 -srk-ca y
)
```

These arguments match the CST 4.0.1 generator used by the inspected CompuLab
integration. If using another package, check its script's supported options.
The example chooses four RSA-4096 SRK CA certificates; an existing supported
RSA-2048 identity must retain its own keys and corresponding filenames.

Generate the SRK table and fuse hash from the four SRK certificates in the
intended permanent order:

```bash
(
    cd "$HAB_IDENTITY/crts"
    "$CST_DIR/linux64/bin/srktool" -h 4 -d sha256 \
        -t SRK_1_2_3_4_table.bin \
        -e SRK_1_2_3_4_fuse.bin \
        -c SRK1_sha256_4096_65537_v3_ca_crt.pem,SRK2_sha256_4096_65537_v3_ca_crt.pem,SRK3_sha256_4096_65537_v3_ca_crt.pem,SRK4_sha256_4096_65537_v3_ca_crt.pem
)
test "$(stat -c %s "$HAB_IDENTITY/crts/SRK_1_2_3_4_fuse.bin")" -eq 32
```

The **table** is signing input. The separate **32-byte fuse file** supplies
the OTP hash words; it is not a private key. Back up the complete signing
identity securely and verify that the backup can produce an authenticating
image before relying on it for production or service.

## 5. Build and sign the complete boot container

Choose the workflow implemented by the exact BSP. Do not mix offsets,
configuration fragments or CSFs between the two layouts below.

### 5.1 CompuLab 2026.04: binman with embedded FIT

This section uses the standalone Bash tools in
[`compulab-yokneam/cst-tools`, branch `cst-4.0.1-2026.04`](https://github.com/compulab-yokneam/cst-tools/tree/cst-4.0.1-2026.04).
It requires no Yocto environment or BitBake commands. Use an x86-64 Linux
host with Bash, OpenSSL, GNU coreutils, awk, grep, tar, flock and curl, plus
the normal U-Boot cross compiler, build dependencies and binman Python
dependencies. DTC/`fdtget` is also needed when using the tool's Linux FIT
signing command.

This layout has two HAB signing stages:

| Stage | Authentication performed by | Signed content |
|---|---|---|
| SPL | Boot ROM | SPL, its boot header and included DDR firmware. |
| Embedded FIT | SPL calling HAB | FIT metadata and included U-Boot, U-Boot DTB, ATF and optional TEE payloads. |

#### 5.1.1 Prepare the CompuLab U-Boot build environment

Follow CompuLab's [IMX Boot Image 2026.04 build manual](https://github.com/compulab-yokneam/u-boot-compulab/wiki/IMX-Boot-Image-2026.04)
and its [Cross Compiler instructions](https://github.com/compulab-yokneam/u-boot-compulab/wiki/Cross-Compiler).
The commands here connect that environment to the signing steps below.

On a Debian/Ubuntu host, install the additional build packages listed by
the boot-image manual:

```bash
sudo apt-get update
sudo apt-get install -y swig python3-dev libssl-dev uuid-dev libgnutls28-dev
```

Retain the base development utilities and signing dependencies listed at
the beginning of this section. Prepare a working directory:

```bash
export HAB_WORK=/absolute/path/to/compulab-bootloader
mkdir -p "$HAB_WORK/downloads"
```

For the compiler recommended by CompuLab, download the kernel.org x86-64
host / AArch64 GCC 15.2.0 archive and extract it under `/opt`:

```bash
toolchain_archive="$HAB_WORK/downloads/x86_64-gcc-15.2.0-nolibc-aarch64-linux.tar.xz"
curl --fail --location --output "$toolchain_archive" \
    https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/15.2.0/x86_64-gcc-15.2.0-nolibc-aarch64-linux.tar.xz
sudo tar -xf "$toolchain_archive" -C /opt
export ARCH=arm64
export CROSS_COMPILE=/opt/gcc-15.2.0-nolibc/aarch64-linux/bin/aarch64-linux-
"${CROSS_COMPILE}gcc" --version
```

If that toolchain is already installed, set the two environment variables
and check the compiler without downloading it again. Keep `CROSS_COMPILE`
set in the shell used for the build.

Clone the CompuLab source branch and choose a fresh output directory:

```bash
git clone --branch u-boot-compulab_v2026.04-imx8mp \
    https://github.com/compulab-yokneam/u-boot-compulab.git \
    "$HAB_WORK/u-boot-compulab"
export UBOOT_SRC="$HAB_WORK/u-boot-compulab"
export UBOOT_BUILD="$HAB_WORK/build-hab"
git -C "$UBOOT_SRC" rev-parse HEAD
```

For an existing checkout, select and record the intended source revision
instead of cloning over it. Continue with the integration check below,
then prepare CST before building this HAB-enabled configuration.

**Required source prerequisite:** the CompuLab SPL hooks must authenticate
binman's embedded FIT at its signed staging address **before extracting its
payloads**. This integration is implemented by CompuLab commit
[`324bb27b701c75bba4eed6506910b0e5704ab2a4`](https://github.com/compulab-yokneam/u-boot-compulab/commit/324bb27b701c75bba4eed6506910b0e5704ab2a4),
“imx: compulab: authenticate binman embedded FIT before loading,” dated
24 December 2026. For CompuLab i.MX8MP targets with `CONFIG_IMX_HAB=y`, it:

- Uses `CONFIG_SPL_LOAD_FIT_ADDRESS` as the signed FIT staging address.
- Accounts for one appended IVT/CSF area in the loaded image size.
- Checks the IVT magic, staging address, IVT self pointer and CSF pointer.
- Calls HAB to authenticate the embedded FIT before extracting payloads.
- Skips the later legacy authentication call for that already authenticated
  CompuLab FIT.

**A source tree containing this commit already meets this integration
prerequisite.** To check a checkout whose Git history contains the commit:

```bash
git -C "$UBOOT_SRC" merge-base --is-ancestor \
    324bb27b701c75bba4eed6506910b0e5704ab2a4 HEAD
```

Exit status zero confirms the commit is an ancestor of `HEAD`. A nonzero
status requires inspection: it can mean the commit is absent, the object is
unavailable in a shallow/older clone, or equivalent changes were carried
under another commit ID. Also check for later changes that alter or revert
the integration.

Use a CompuLab U-Boot revision containing this integration.

The diagnostic string `invalid binman FIT IVT` is a useful source marker,
but is not a substitute for reviewing the authentication path. Older
warnings in `binman_hab.md` about a missing integration do not apply to a
tree containing this fix. Meeting this source prerequisite does not replace
the signed-boot and enforcement tests required before closing a device.

#### 5.1.2 Obtain the standalone tools and prepare the identity

```bash
export CST_TOOLS=/absolute/path/to/cst-tools
export SIGNING_DIR=/absolute/path/to/signing
export HAB_RELEASE=/absolute/path/to/hab-release

git clone --branch cst-4.0.1-2026.04 --single-branch \
    https://github.com/compulab-yokneam/cst-tools.git "$CST_TOOLS"
git -C "$CST_TOOLS" rev-parse HEAD
mkdir -p "$HAB_RELEASE"
```

Record that tools commit in the release record. If reusing a checkout,
confirm its selected branch and revision rather than cloning over it.
Use absolute paths without whitespace or shell metacharacters for this
workflow.

For an existing identity from section 4, validate and reuse it:

```bash
"$CST_TOOLS/compulab-hab" setup --directory "$SIGNING_DIR" \
    --identity "$HAB_IDENTITY"
```

For previously unprovisioned devices **without an existing identity**, use
this alternative instead:

```bash
"$CST_TOOLS/compulab-hab" setup --directory "$SIGNING_DIR" --key-bits 4096
export HAB_IDENTITY="$SIGNING_DIR/hab-identity"
```

The explicit `4096` matches section 4's new-identity example. Without that
option, this tools branch defaults to RSA 2048. Existing supported key sizes
are detected; do not generate a new identity to replace one already fused
into a device. Setup verifies the CST archive, installs the binaries under
`$SIGNING_DIR/cst-4.0.1`, and validates/reuses the selected identity.

Prepare the environment file and a separate CST executable-wrapper
directory for binman, then load that environment into the current Bash
shell:

```bash
"$CST_TOOLS/compulab-hab" --identity "$HAB_IDENTITY" prepare \
    "$SIGNING_DIR/hab.env" "$SIGNING_DIR/hab-bin"
source "$SIGNING_DIR/hab.env"
export CST_DIR="$SIGNING_DIR/cst-4.0.1"
export REAL_CST="$CST_DIR/linux64/bin/cst"
```

`prepare` selects the SRK table and matching CSF/image certificates, writes
their environment settings, and makes binman find CST through the wrapper.
It does not copy private keys. Its wrapper directory must be distinct from
CST's own executable directory. Use the environment matching this identity;
do not carry certificate-path overrides from another signing identity.

#### 5.1.3 Select the machine and DRAM, then build the HAB container

Select `MACHINE` from the [wiki's machine table](https://github.com/compulab-yokneam/u-boot-compulab/wiki/IMX-Boot-Image-2026.04#setup-u-boot-environment).
Example:

```bash
export MACHINE=mcm-imx8pv2
DRAM_CONF=(d1.config d2.config d4.config d8.config)

make -C "$UBOOT_SRC" O="$UBOOT_BUILD" \
    compulab-imx8mp_defconfig "${MACHINE}.config" \
    d0.config lpddr_mrr_probe.config "${DRAM_CONF[@]}" hab.config
make -C "$UBOOT_SRC" O="$UBOOT_BUILD" olddefconfig
```

For a single DRAM variant, replace the array with, for example,
`DRAM_CONF=(d4.config)`. This manual uses `DRAM_CONF` consistently as a Bash
array, so each selected fragment becomes a separate `make` argument.
`hab.config` extends the wiki's normal build configuration for signing.

For the inspected 2026.04 layout, the resolved configuration must include
`CONFIG_IMX_HAB=y`, `CONFIG_BINMAN=y`, `CONFIG_SPL_LOAD_FIT=y` and
`CONFIG_CSF_SIZE=0x2000`, with the legacy
`CONFIG_IMX_SPL_FIT_FDT_SIGNATURE` option disabled. That option belongs to a
different FIT layout; do not copy the older 2023.04 HAB fragment unchanged.

Supply the board's matching `bl31.bin`, DDR training firmware and, when
enabled, `tee.bin`, using the normal BSP procedure. The environment loaded
from `hab.env` already selects the actual certificate filenames, including
the identity's RSA key size. `CSF_KEY` and `IMG_KEY` refer to certificates,
not private-key files.

```bash
set -o pipefail
nice make -C "$UBOOT_SRC" O="$UBOOT_BUILD" \
    BINMAN_TOOLPATHS="$SIGNING_DIR/hab-bin" -j"$(nproc)" flash.bin \
    2>&1 | tee "$HAB_RELEASE/build-hab.log"
"$CST_TOOLS/compulab-hab" check-bootloader "$UBOOT_BUILD"
make -C "$UBOOT_SRC" O="$UBOOT_BUILD" u-boot-initial-env
ls -lh "$UBOOT_BUILD/flash.bin" "$UBOOT_BUILD/u-boot-initial-env"
```

Keep `u-boot-initial-env` with the build records and install it according to
the BSP's environment procedure. It is a separate text artifact, not a CSF
or an additional signature for `flash.bin`.

Binman signs SPL/DDR and the embedded U-Boot FIT during this initial build.
`check-bootloader` checks HAB enablement, the container and the presence/size
of both signature outputs; it does not perform ROM authentication. Use a
fresh output directory or otherwise verify that signing actually ran.
Inspect the generated inputs and nonempty outputs for **both** stages:

```text
nxp.csf-config-txt.section.nxp-imx8mcst@0
nxp.cst-input-data.section.nxp-imx8mcst@0
nxp.csf-output-blob.section.nxp-imx8mcst@0

nxp.csf-config-txt.section.nxp-imx8mcst@1
nxp.cst-input-data.section.nxp-imx8mcst@1
nxp.csf-output-blob.section.nxp-imx8mcst@1

u-boot-spl-mkimage.signed.bin
u-boot-fit.signed.bin
flash.bin
```

Node names can change between BSP versions. Verify which stage each file
signs rather than relying on its suffix alone. In the inspected binman
implementation each CSF blob must fit within `0x2000 - 0x20 = 8160` bytes.

#### 5.1.4 Export the exact build layout

```bash
"$CST_TOOLS/compulab-hab" export-layout "$UBOOT_BUILD" \
    "$HAB_RELEASE/flash-layout"
install -m 0644 "$UBOOT_BUILD/flash.bin" "$HAB_RELEASE/flash.bin"
```

The layout directory contains:

```text
flash-layout/layout.tsv
flash-layout/stage0.data
flash-layout/stage1.data
```

`export-layout` uses the producer's `image.map`, effective signing-block
descriptions and exact stage data to export container positions, signed
addresses, lengths and reserved CSF sizes. These files must match the
copied container byte-for-byte. Keep the directory with that container;
do not reuse a layout after rebuilding SPL, FIT metadata or any payload.

This layout does not need a separate `csf_fit_fdt.txt` or manual CSF insertion.
`binman ls -i flash.bin` can report that there is no FDT map when that image
does not embed one. This is not a HAB verdict; use build-time artifacts and
the target's authentication results.

#### 5.1.5 Sign or re-sign flash.bin outside the build tree

```bash
set -o pipefail
"$CST_TOOLS/compulab-hab" --identity "$HAB_IDENTITY" flash \
    "$HAB_RELEASE/flash.bin" "$HAB_RELEASE/flash.bin.signed" \
    "$HAB_RELEASE/flash-layout" \
    2>&1 | tee "$HAB_RELEASE/sign-flash.log"
```

The input already has the HAB layout and initial binman signatures. This
command creates a separate final signed container, regenerating the two
CSFs with the selected identity. It verifies the producer-supplied stage
bytes, bounds and IVT pointers, then replaces only the reserved CSF areas.
It does not change SPL/FIT payloads or infer their offsets.

The command also writes these public signing sidecars:

```text
flash.bin.signed.stage0.data
flash.bin.signed.stage0.csf.txt
flash.bin.signed.stage0.csf.bin
flash.bin.signed.stage1.data
flash.bin.signed.stage1.csf.txt
flash.bin.signed.stage1.csf.bin
```

Input and output paths must differ. The command can run on a separate
signing host after copying the container and complete matching layout
directory, provided the authorized signing identity and CST are available
there. On provisioned devices, the final signing identity must match the
fused root and use a non-revoked SRK.

**Deploy `flash.bin.signed` from this step.** Do not accidentally deploy the
initial `flash.bin` when a different final signing identity or a service
CSF was intended. The command rejects nonmatching stage data, invalid IVT
pointers and empty/oversized CST results. A plain non-HAB container, an
external-data FIT layout or an older imx-mkimage layout must be rebuilt
with the supported producer flow; appending a signature cannot convert it.

This tools branch selects SRK source index `0`. Confirm it is not revoked
on the target. Normal `flash` signing regenerates production CSFs and does
not automatically preserve a Field Return command added to an earlier
container. Use the service-specific procedure in Appendix A when that
authorization is required.

### 5.2 Older 2023.04 / imx-mkimage workflow

Use the exact BSP's assembly and signing wrapper. Depending on the selected
FIT authentication method it has two or three CSFs:

| Conventional name | Purpose |
|---|---|
| `csf_spl.txt` | ROM-authenticated SPL and DDR firmware. |
| `csf_fit.txt` | Subsequent FIT payload authentication. |
| `csf_fit_fdt.txt`, if enabled | Separate authentication of FIT metadata. |

The customer case files name these `csf_image0.txt`, `csf_image1.txt` and
`csf_image2.txt`. Their **contents and signing blocks**, not the numbering,
identify their roles. `CONFIG_IMX_SPL_FIT_FDT_SIGNATURE=y` requires the
corresponding third signature in this older layout.

Generate the CSF `Blocks` and insertion offsets from this build's
`imx-mkimage` log and FIT HAB output. Each block specifies a load address,
input-file offset, length and input filename. None of these values is a
generic constant to copy from another board or release.

After filling the generated templates:

```bash
set -o pipefail
"$REAL_CST" -i csf_spl.txt -o csf_spl.bin 2>&1 | tee cst-spl.log
"$REAL_CST" -i csf_fit.txt -o csf_fit.bin 2>&1 | tee cst-fit.log
# Only when the selected layout requires this stage:
"$REAL_CST" -i csf_fit_fdt.txt -o csf_fit_fdt.bin \
    2>&1 | tee cst-fit-fdt.log
```

The existing BSP assembler must place the resulting binary CSFs into the
reserved locations in the final container. Editing CSF text or generating
a CSF binary alone does not change the booted image. Do not append a CSF to
an arbitrary `flash.bin` or reuse the binman placement rules for this layout.

### 5.3 Deploy and verify the selected container

Record the final container's checksum and its signing inputs. Install it
using the board's approved bootloader update procedure, including its exact
boot device, hardware partition and bootloader offset. A generic `dd` offset
is intentionally not supplied: SD user area, eMMC user area and eMMC boot
partitions are different installation targets.

For the binman example, generate a manifest on the host:

```bash
sha256sum "$HAB_RELEASE/flash.bin.signed" "$SRK_TABLE" \
    "$HAB_RELEASE/flash-layout/layout.tsv" \
    "$HAB_RELEASE/flash-layout/stage0.data" \
    "$HAB_RELEASE/flash-layout/stage1.data" \
    > "$HAB_RELEASE/hab-image-manifest.sha256"
```

Also record the effective CSF inputs and public signing-certificate
fingerprints. Verify the installed image bytes using the board's read-back
procedure, excluding unrelated partition padding from the comparison.

If using UUU, preserve the actual command/script and its log. A command such
as `uuu signed-flash.bin` can load a recovery/manufacturing image; do not
assume that it also permanently installs that image. Check the script's
behavior and the device's subsequent boot source. If the product disables
SDP, the later service image must be delivered through another validated
authenticated update or boot path.

Perform a full power-off/power-on boot and capture ROM/SPL/U-Boot output.
Record `version`, the loaded image identity, `hab_status` and all events.
An OPEN device reaching a prompt does not establish that its image
authenticated: OPEN mode permits authentication failures to continue.

## 6. Provision the SRK hash

### 6.1 Generate device-specific programming commands

On the host, convert **your own** 32-byte SRK fuse file to eight
little-endian 32-bit words. The following Bash command uses GNU `od` and
only generates a text file; it does not access a device:

```bash
fuse_file="$HAB_IDENTITY/crts/SRK_1_2_3_4_fuse.bin"
test "$(stat -c %s "$fuse_file")" -eq 32 || exit 1
index=0
while read -r value; do
    printf 'fuse prog %d %d 0x%s\n' \
        "$((6 + index / 4))" "$((index % 4))" "$value"
    index=$((index + 1))
done < <(od --endian=little -An -v -tx4 -w4 "$fuse_file" | tr -d ' ') \
    > srk-program-REVIEW.txt
test "$index" -eq 8 || exit 1
cat srk-program-REVIEW.txt
```

Independently compare those values with the original file and SRK table.
Do not use the example hashes in NXP guides or another customer's logs.

### 6.2 Program and read back

At the target, first inspect physical SRK OTP:

```text
fuse sense 6 0 4
fuse sense 7 0 4
```

For a virgin hash region, execute the eight reviewed commands one at a
time. If the hash is already programmed and exactly matches the approved
identity, skip programming. If any existing bits differ, stop: OTP cannot
be erased or replaced with another identity.

Read the physical words again, compare all eight, then perform POR and
compare the shadow values:

```text
fuse read 6 0 4
fuse read 7 0 4
hab_status
```

Do not close the device until the complete signed boot path is validated
against the programmed hash and there are no unexplained HAB events.
Test the device-specific service image's unlock behavior while the test
unit is still recoverable, then repeat the service validation on a closed
test unit before approving the production fuse plan.

## 7. Lock the identity and close the device

### 7.1 Lock the verified SRK hash

Once the physical SRK hash and signed boot are verified:

```text
fuse prog 0 0 0x00000200
fuse sense 0 0 1
```

This programs only the `SRK_LOCK` mask into the shared lock word. Other
existing lock bits remain set. Expected check: `(LOCK & 0x200) == 0x200`.
Do not treat `0x200` as an expected full-word value.

### 7.2 Close HAB

With the approved signed production image installed and the signed recovery
path tested:

```text
fuse prog 1 3 0x02000000
fuse sense 1 3 1
```

Expected check: `(word & 0x02000000) != 0`. Existing unrelated fuse bits are
normal. Do not program the entire observed word from another device.

Remove power, restore power, and boot the signed image from the intended
medium. Record:

```text
fuse read 1 3 1
hab_status
```

HAB configuration `0xcc` means CLOSED. Record the state and every event;
state depends on the software/security environment and is not inferred
solely from a successful console prompt.

On the designated test unit, verify enforcement using a deliberately
tampered copy of a covered boot image through the approved recovery/test
method. Authentication must reject it before its modified code executes.
Keep the valid signed recovery image available. Do not overwrite the only
working recovery route for this test. Test SPL and later-stage coverage;
ROM verification of SPL alone does not establish FIT or OS enforcement.

### 7.3 Apply additional product locks last

Choose these settings from the product's approved fuse plan. They are not
all mandatory for a minimal HAB demonstration, and their effect extends
beyond image signing.

| Field | Bank / word | Program mask or choice | Consequence to validate |
|---|---|---|---|
| `JTAG_SMODE=11` | `1 / 3` | `0x00c00000` | No-debug JTAG mode in normal operation. |
| `SJC_DISABLE` | `1 / 3` | `0x00200000` | Disable SJC in normal operation. |
| `KTE` | `1 / 3` | `0x00100000` | Restrict trace according to the JTAG security state. |
| `JTAG_HEO` | `1 / 3` | `0x04000000` | Prevent the ordinary HAB JTAG unlock mechanism. This is distinct from Field Return. |
| `BT_FUSE_SEL` | `1 / 3` | `0x10000000` | Use provisioned boot configuration; first program and validate the board-specific boot fields. |
| `FORCE_BT_FROM_FUSE` | `2 / 0` | `0x00100000` | Force the fused boot-source policy; validate recovery with that policy. |
| `SDP_DISABLE` | `2 / 0` | `0x00200000` | Disable ROM serial download; removes an important recovery/service route. |
| `ROM_NO_LOG` | `2 / 0` | `0x00400000` | Suppress ROM logging; defer until diagnostic validation is complete. |
| `BOOT_CFG_LOCK` | `0 / 0` | `0x0000000c` | Permanently protect the covered boot/configuration words against programming and shadow override. |

Apply only approved individual masks with `fuse prog BANK WORD MASK`,
verify them with `fuse sense`, and validate after POR. Do not combine this
table into a universal “lock everything” value. In particular, boot source
and media settings must match the actual module/carrier board.

If the selected profile requires both boot-config lock bits, the **last**
lock operation after all covered fields are finalized is:

```text
fuse prog 0 0 0x0000000c
fuse sense 0 0 1
```

Then POR and test production boot, signed updates, the intended service
delivery route, and debug restrictions. Validate Field Return on a sample
with **these same final locks**, not only on an otherwise unlocked board.
The processor's documented Field Return lifecycle overrides normal HAB
closure/JTAG restrictions, but it does not make an unreachable service
image reachable or recover lost signing credentials.

## 8. Prepare a device-specific Field Return image

### 8.1 Obtain the UID from the actual target

Read the target UID before generating the service image:

```text
fuse read 0 2 2
```

For this procedure, serialize word 2 first, then word 3, each least
significant byte first. Do not reverse a Linux serial-number string as a
whole: that string may contain additional identity words.

For example only, the earlier case supplied:

```text
Word 2 = 09cda242
Word 3 = 0e1a7800
```

The corresponding eight UID bytes are:

```ini
UID = 0x42, 0xa2, 0xcd, 0x09, 0x00, 0x78, 0x1a, 0x0e
```

**These are another device's example values. Replace them with the returned
unit's values.** This Bash helper prints the bytes from your two hexadecimal
words without reading private material:

```bash
uid_bytes() {
    local word byte result=''
    for word in "$@"; do
        word=${word#0x}
        [[ $word =~ ^[[:xdigit:]]{8}$ ]] || return 1
        for byte in 0 8 16 24; do
            printf -v result '%s%s0x%02x' "$result" "${result:+, }" \
                "$(( (16#$word >> byte) & 255 ))"
        done
    done
    printf '%s\n' "$result"
}

# Replace both words before using this output in a service image:
uid_bytes 09cda242 0e1a7800
```

### 8.2 Add the authenticated OCOTP unlock

Start from the working production CSFs for the same trust root. Preserve
their SRK source index, certificate paths, CAAM settings, authentication
blocks and verification indices. After `[Authenticate CSF]`, add a separate
unlock command:

```ini
[Unlock]
Engine = OCOTP
Features = FIELD RETURN
UID = <the eight comma-separated bytes for this target>
```

The angle-bracket text is a placeholder and must be replaced before CST.
Retain any existing CAAM MID unlock as its own command:

```ini
[Authenticate CSF]

[Unlock]
Engine = OCOTP
Features = FIELD RETURN
UID = <the target's eight UID bytes>

[Unlock]
Engine = CAAM
Features = MID
```

The OCOTP command authorizes this lifecycle operation; CAAM MID serves a
different initialization purpose. Removing the CAAM command simply because
a signing wrapper supports only one `[Unlock]` section can change the boot
environment. Use a tool path that preserves both when the BSP requires them.

The **ROM-authenticated SPL CSF must carry the UID-specific OCOTP command**.
Also include it in subsequent boot CSFs that invoke HAB before reaching the
programming console, so a later authentication stage does not defeat the
intended service state. Identify those stages from the actual boot flow.
For the older three-CSF layout, inspect all three generated CSFs. For the
two-stage binman layout, inspect both stage CSFs. A final sticky-register
check remains mandatory; correct-looking text alone is not proof of unlock.

Do not put this command in general production images. Keep the per-unit
service artifact and its delivery restricted to authorized service use.

### 8.3 Regenerate the final container

For the 2023.04 workflow, update the **final text passed to CST**, regenerate
every changed binary CSF and use the established assembler to incorporate
them. A wrapper configuration setting is insufficient unless it produces
the required commands in those final inputs.

For the inspected 2026.04 binman implementation, `nxp,unlock` controls the
existing **CAAM MID** unlock. It is not a Field Return UID option. Its Python
configuration generator also does not provide a native mechanism for two
same-named `[Unlock]` sections. Editing a generated CSF before rerunning
binman is ineffective because binman regenerates it.

In the standalone workflow in section 5.1, `compulab-hab flash` regenerates
both CSFs from the exported layout. It does not offer a native Field Return
UID option. Thus a normal re-signing command will not preserve an OCOTP
command previously added to an image or generated CSF.

Appendix A provides a host-side CST wrapper for **service signing**. Select
it with `compulab-hab --cst` at the final `flash` step. It adds the
UID-specific OCOTP command after CSF generation, preserves existing
commands, invokes real CST, and lets the repository tool assemble the
container using the exported layout. No signed-region offsets are changed.

Use a separate output filename and a separate effective-CSF archive for
each returned device, with the same approved OEM trust root. Archive the
effective CSFs, binary CSFs, signing log and final container checksum. The
wrapper is a preparation aid; authentication and the final sticky state
still need device validation. A service filename alone does not establish
that the UID-specific command was included.

## 9. Boot the service image and verify authorization

Deliver the service image through the validated path available with the
device's final locks. Perform a real POR boot of that image. A warm reset
is insufficient for reasoning about a POR-reset sticky lock.

Interrupt autoboot or use a dedicated service console that does not
automatically authenticate unrelated images. Capture the earliest available
OCOTP state **before manual HAB commands**:

```text
md.l 0x30350050 1
md.l 0x30350000 1
version
fuse read 0 2 2
fuse read 1 3 1
fuse read 8 3 1
```

Then record HAB status and the sticky register again:

```text
hab_status
md.l 0x30350050 1
md.l 0x30350000 1
```

The i.MX OCOTP clock must be enabled for meaningful register access and
programming. Use a service U-Boot with the supported OCOTP driver/clock
setup; that driver's fuse accesses enable the controller clock. If an early
raw register read faults or cannot be trusted, correct the service build's
clock setup rather than treating an invalid read as an unlocked controller.

**Proceed only when all of these hold:**

- The service image has passed authentication under the device's approved,
  non-revoked trust root.
- The image's eight UID bytes match this target.
- The final programming-stage sticky register satisfies
  `(OCOTP_SW_STICKY & 0x4) == 0`.
- There are no unresolved HAB/controller errors, and the fuse clock/power
  conditions are valid.
- The consequences of permanent Field Return have been accepted and any
  required data handling is complete.

There is no general U-Boot command that clears this sticky bit after an
ordinary production boot. Do not try to clear it through memory writes,
shadow overrides, key revocation or repeated fuse programming. Correct the
authenticated service boot and start again with POR.

### 9.1 Interpretation of the earlier case in this folder

The captured service boot showed:

```text
OCOTP_SW_STICKY = 0x00007dbe
HAB Configuration = 0xcc
No HAB Events Found
FIELD_RETURN word = 0x00000004
```

`0x7dbe & 0x4` equals `0x4`: **Field Return programming was locked** at the
console. Therefore this is a **stop condition**, even though HAB reported
no events. The subsequent `Access protect error` does not demonstrate that
the Field Return pattern was wrong; the recorded sticky lock already
explains why programming could not proceed. The log does not establish
which authentication stage set the lock.

Those files already contain OCOTP unlock text in all three CSFs. Do not
describe them as a successful Field Return example. To resolve such a
case, compare the exact booted container with the intended effective CSFs
and instrument the sticky state at the available ROM/SPL/FIT handoffs to
locate where the service authorization fails or is lost. Preserve the
original logs; do not continue with irreversible writes until the final
lock is clear.

## 10. Program Field Return

This section is for the authorized, correctly signed service boot validated
above. It is not an alternative recovery path when the OEM keys are lost.

Read the physical Field Return word and capture the final sticky state:

```text
fuse sense 8 3 1
md.l 0x30350050 1
```

For the normal initial i.MX8MP value `0x00000004`, and only after confirming
the NXP pattern for this silicon and a clear sticky lock, program:

```text
fuse prog 8 3 0x28001401
```

Review the console's bank, word and value, then answer its confirmation
prompt. The command programs additional one-bits; it does not erase the
factory bit 2. Thus the expected complete word after the next POR is:

```text
0x00000004 | 0x28001401 = 0x28001405
```

If the initial physical word is already `0x28001405`, do not program it
again; continue with POR and verification. If it has another unexpected
value, or the programming command reports an error, stop and consult NXP
with the silicon revision, physical fuse reading and service-boot log.
Do not try to repair an unexplained or partially programmed lifecycle word
by guessing additional fuse bits.

Record the programming result and available physical sense reading. The
Field Return shadow word has special reload behavior: a software reload
does not provide the same update as reset. Do not conclude that programming
failed solely from an unchanged pre-POR `fuse read`, and do not repeatedly
program it to make the shadow value change.

**Remove power completely, then power on again.** A shell reboot or U-Boot
`reset` is not a substitute for the POR required by this procedure.

## 11. Verify Field Return after POR

Capture boot output and run:

```text
fuse read 8 3 1
fuse sense 8 3 1
fuse read 1 3 1
hab_status
```

Check the following:

1. The Field Return word is the expected complete i.MX8MP value,
   `0x28001405`, for the initial state described above.
2. HAB reports Field Return configuration (`0x33`) when the ROM API/status
   path exposes it. Preserve actual state/events rather than inventing an
   expected complete status transcript.
3. `SEC_CONFIG[1]` is still physically programmed. Field Return changes
   lifecycle behavior; it does not erase the closure fuse.
4. The approved NXP/service debug access is available as required. Keep
   accounting for board-level reset, power, JTAG wiring and software setup.
5. Treat protected device-key access as permanently unavailable. The unit
   is not a production-secure device that can be reclosed and shipped again
   under the original security assumptions.

Use a bootloader that recognizes the i.MX8MP full Field Return pattern.
Some older U-Boot versions determine HAB enablement only from `SEC_CONFIG`;
they can continue enforcing software authentication after ROM has entered
Field Return. The inspected 2026.04 `hab.c` also checks bank 8 word 3 against
`0x28001405`. Confirm equivalent behavior in a 2023.04 service/diagnostic
build before interpreting a later boot rejection as a failed fuse change.

## 12. Troubleshooting and stop conditions

| Observation | Interpretation / next action |
|---|---|
| CST succeeds but a closed device stops in SPL | Check image-layout/authentication-hook compatibility, signed staging addresses, certificate/SRK selection and the complete CSF/image assembly. Do not change lifecycle fuses to diagnose a packaging error. |
| `Cannot find FDT map in image` from binman | The container may not contain a binman map. Inspect generated artifacts; this does not establish HAB success or failure. |
| OPEN boot succeeds | Authentication may still have failed. Inspect HAB events and validate all stages against the provisioned root before closure. |
| No HAB events, but sticky bit 2 is set | Field Return is not unlocked at the console. Verify actual service image, UID and every intervening HAB stage; POR with the corrected image. |
| `Access protect error` during Field Return programming | Stop. Capture sticky/controller state, physical word, effective CSFs and boot identity. Do not use repeated writes as an unlock method. |
| CSF wrapper permits only one `[Unlock]` | Preserve required CAAM behavior and add the OCOTP command using a service-only signer that supports the actual command sequence. Inspect the effective CST input. |
| Only a long Linux serial number is available | Obtain the processor's relevant UID words through the approved read path. Do not guess the eight HAB UID bytes from the displayed serial string. |
| `fuse read` remains unchanged before POR | Compare physical sense if supported; Field Return shadow reload is special. Verify after POR before drawing conclusions. |
| ROM enters Field Return, old U-Boot still rejects unsigned later stages | Check U-Boot's lifecycle detection and the approved diagnostic image's policy. Preserve the ROM/fuse evidence. |
| No matching OEM signing key is available for a closed part | This procedure cannot authorize the required service boot. Escalate to the OEM/NXP service process; no fuse-write workaround is provided. |

## Appendix A. Service-only CST wrapper for standalone flash signing

This wrapper operates on host files only. It adds the authenticated OCOTP
command to each boot-stage CSF generated by `compulab-hab flash` and invokes
NXP CST. It does not program fuses or modify the OTP controller. Its output
is authorized only for the specific device UID supplied by the OEM operator.

Save the following as an executable named `cst` in a dedicated directory,
for example `/absolute/path/to/field-return-tools/cst`:

```bash
#!/bin/bash
set -euo pipefail

fail() { printf 'field-return-cst: %s\n' "$*" >&2; exit 1; }
: "${REAL_CST:?Set REAL_CST to the absolute NXP CST executable}"
[[ $REAL_CST = /* && -x $REAL_CST ]] || fail 'Invalid REAL_CST'
[[ $(readlink -f "$REAL_CST") != $(readlink -f "$0") ]] || fail 'Recursive CST path'

args=("$@")
input=''
input_index=-1
for ((i=0; i<${#args[@]}; i++)); do
    if [[ ${args[i]} == -i ]]; then
        ((i + 1 < ${#args[@]})) || fail 'Missing -i argument'
        input_index=$((i + 1))
        input=${args[input_index]}
        break
    fi
done
# Leave tool version/help queries intact.
[[ -n $input ]] || exec "$REAL_CST" "${args[@]}"

case ${input##*/} in
    stage0.csf.txt|stage1.csf.txt) ;;
    *) fail 'This wrapper is restricted to compulab-hab flash boot-stage CSFs' ;;
esac
: "${FIELD_RETURN_UID:?Set exactly eight comma-separated 0xNN UID bytes}"
[[ $FIELD_RETURN_UID =~ ^0x[[:xdigit:]]{2}(,[[:space:]]*0x[[:xdigit:]]{2}){7}$ ]] \
    || fail 'Invalid UID format'
[[ -s $input ]] || fail 'Missing input CSF'
if grep -Eiq 'Features[[:space:]]*=[[:space:]]*FIELD[[:space:]]+RETURN' "$input"; then
    fail 'Input already contains Field Return; review it instead of duplicating commands'
fi

: "${FR_CSF_DIR:?Set a fresh absolute directory for the effective service CSFs}"
[[ $FR_CSF_DIR = /* && -d $FR_CSF_DIR ]] || fail 'Invalid FR_CSF_DIR'
effective="$FR_CSF_DIR/${input##*/}"
[[ ! -e $effective ]] || fail 'Effective CSF already exists; use a fresh service directory'
awk -v uid="$FIELD_RETURN_UID" '
    { print }
    /^[[:space:]]*\[Authenticate CSF\][[:space:]]*$/ {
        print "\n[Unlock]"
        print "Engine = OCOTP"
        print "Features = FIELD RETURN"
        print "UID = " uid
        count++
    }
    END { if (count != 1) exit 1 }
' "$input" > "$effective" || fail 'Expected exactly one Authenticate CSF section'

args[input_index]=$effective
printf 'field-return-cst: signing with effective CSF %s\n' "$effective" >&2
exec "$REAL_CST" "${args[@]}"
```

Use the wrapper only for the final service signing step, with the exact
container and layout already prepared in section 5.1:

```bash
export REAL_CST="$CST_DIR/linux64/bin/cst"
export FR_TOOL_DIR=/absolute/path/to/field-return-tools
chmod 700 "$FR_TOOL_DIR/cst"
export FR_CSF_DIR="$HAB_RELEASE/field-return-effective-csfs"
mkdir -m 700 "$FR_CSF_DIR"

# EXAMPLE ONLY: replace with the bytes from the actual returned unit.
export FIELD_RETURN_UID='0x42, 0xa2, 0xcd, 0x09, 0x00, 0x78, 0x1a, 0x0e'

set -o pipefail
"$CST_TOOLS/compulab-hab" --identity "$HAB_IDENTITY" \
    --cst "$FR_TOOL_DIR/cst" flash \
    "$HAB_RELEASE/flash.bin" "$HAB_RELEASE/flash.field-return.bin" \
    "$HAB_RELEASE/flash-layout" \
    2>&1 | tee "$HAB_RELEASE/sign-field-return.log"
```

Every `flash` invocation signs both stages again. Use a fresh `FR_CSF_DIR`
for each attempt; the wrapper refuses to overwrite an existing effective
CSF. Inspect `stage0.csf.txt` and `stage1.csf.txt` in that directory: these
are the **effective inputs actually passed to CST**. The normal
`flash.field-return.bin.stage*.csf.txt` sidecars contain the tool's original
templates and do not include the command inserted by the wrapper. Keep
both sets with the resulting `flash.field-return.bin.stage*.csf.bin` files.

The signing log must identify the wrapper's effective CSFs for both stages.
Check nonempty binary CSFs and their reserved-size limit. Deploy
`flash.field-return.bin`, record its checksum, then follow sections 9–11.
Do not pass this service artifact through a later ordinary `flash` signing
invocation: that would regenerate CSFs without the Field Return command.

## Appendix B. Records for each device

Retain one provisioning/service record containing:

- Device model, silicon revision, UID words and final eight UID bytes.
- U-Boot/BSP/CST revisions, final build configuration and firmware inputs.
- SRK table/hash checksum, selected SRK index, and relevant revocation state.
- Final production, recovery and per-unit service image checksums.
- Original and effective CSFs, binary CSFs and image-assembly/signing logs.
- Physical fuse readings before and after each programming step.
- Exact programming commands/results and the approved additional-lock plan.
- Power-on logs before closure, after closure and after Field Return POR.
- Sticky/controller snapshots proving Field Return authorization before
  programming, and the resulting lifecycle verification.

Do not include private keys, `key_pass.txt` or HSM credentials in a customer
support package.

## Sources and applicability

Primary processor source supplied in this workspace:

- [i.MX8MP Security Reference Manual, Rev. 0, April 2021](IMX8M_Plus_Security_RM.pdf):
  section 3.6.1 / pages 96–98 for the authorized Field Return lifecycle;
  chapter 5 / pages 187–190 for security fuses; section 6.5.7 / pages 205–206
  for the sticky lock; section 6.5.33 / pages 233–234 for the special Field
  Return shadow behavior. Observe the document's distribution restrictions;
  obtain the appropriate current revision through NXP for production use.
- [Earlier customer response and failed service case](compulab_field_return/response_compulab_fieldreturn.md),
  with its generated CSFs and `field-return/u-boot-bootup-field-return-checks.log`.
  These establish the failed sticky-lock example, not a validated service image.

Canonical public implementation/documentation references:

- [NXP i.MX8M Plus documentation portal](https://www.nxp.com/products/i.MX8MPLUS?tab=Documentation_Tab)
  for the processor manuals and supported security information.
- [NXP U-Boot 2026.04 HAB SPL guide](https://github.com/nxp-imx/uboot-imx/blob/lf_v2026.04/doc/imx/habv4/guides/mx8m_spl_secure_boot.txt)
  and [older multi-stage layout guide](https://github.com/nxp-imx/uboot-imx/blob/lf_v2026.04/doc/imx/habv4/guides/mx8m_secure_boot.txt).
- [NXP U-Boot HAB implementation](https://github.com/nxp-imx/uboot-imx/blob/lf_v2026.04/arch/arm/mach-imx/hab.c)
  for the full i.MX8MP Field Return pattern and lifecycle detection.
- [CompuLab embedded-FIT authentication commit `324bb27`](https://github.com/compulab-yokneam/u-boot-compulab/commit/324bb27b701c75bba4eed6506910b0e5704ab2a4)
  for the source integration described in section 5.1; reviewed directly
  when correcting the earlier local-checkout description.
- [CompuLab standalone CST tools, `cst-4.0.1-2026.04`](https://github.com/compulab-yokneam/cst-tools/tree/cst-4.0.1-2026.04)
  and its `imx8/tools/compulab-hab` implementation for `setup`, `prepare`,
  `check-bootloader`, `export-layout` and `flash` in section 5.1 and Appendix A.
- [CompuLab IMX Boot Image 2026.04 build manual](https://github.com/compulab-yokneam/u-boot-compulab/wiki/IMX-Boot-Image-2026.04)
  and [Cross Compiler setup](https://github.com/compulab-yokneam/u-boot-compulab/wiki/Cross-Compiler)
  for the host environment, source branch, target/DRAM configuration and
  initial-environment artifact used in section 5.1.
- [U-Boot fuse command documentation](https://docs.u-boot.org/en/latest/usage/cmd/fuse.html)
  for `read`, `sense`, `prog` and `override` semantics.

The CompuLab-specific commands were checked against the local 2026.04
U-Boot tree and `meta-compulab-hab` integration, and section 5.1 was updated
after reviewing published commit `324bb27` and the requested standalone
`cst-tools` branch. This document does not
claim successful hardware provisioning or Field Return validation. Do not
promote it to a production work instruction until the full sequence has
passed on the exact board, silicon revision, image layout and fuse profile.

Host-side validation of this manual: all Bash examples passed syntax
checks; UID serialization and SRK fuse-word export passed checks with known
test data. The requested `cst-tools` branch's Bash fixture tests passed.
The service CST wrapper was also exercised through that branch's actual
`flash` command using a mock signer: both stages retained their signed
payload bytes and container size, stage-0 CAAM MID was preserved, and the
effective UID-specific CSFs were archived separately from the generated
templates. Wrapper input/error handling was checked with mock inputs.
These checks do not validate a real CST signature, ROM unlock behavior or
fuse programming on hardware.
