# imx8mp Secure Boot with CONFIG_BOOTCOUNT_LIMIT

Combining HAB (High Assurance Boot) secure boot with CONFIG_BOOTCOUNT_LIMIT on the i.MX8M Plus requires careful coordination between U-Boot's boot-counter storage backend, environment security, and image signing—because modifying flash or environment variables at boot time can break chain-of-trust guarantees or create rollback vulnerabilities.<br>
[1] (https://rootcommit.com/2026/u-boot-protect-sensitive-environment-variables/),<br>
[2] (https://docs.u-boot.org/en/v2026.04/api/bootcount.html),<br>
[3] (https://docs.zondax.ch/tee-signer/Secure%20Boot/SecureBoot-iMX8M)<br>

## 1. Choosing a Safe Bootcount Backend

When HAB is enabled (CONFIG_IMX_HAB=y), avoid storing the boot counter inside a mutable raw eMMC/SD environment (CONFIG_BOOTCOUNT_ENV) if your threat model restricts unauthenticated environment writes.<br>
Attackers with flash access could alter bootcount, upgrade_available, or altbootcmd to force a downgrade to an older signed image.<br>
[1] (https://community.nxp.com/t5/i-MX-Processors/Secure-boot-on-iMX8MP/m-p/2321386),<br>
[2] (https://community.nxp.com/t5/i-MX-Processors/u-boot-bootcount-functionality/m-p/2035853),<br>
[3] (https://rootcommit.com/2026/u-boot-protect-sensitive-environment-variables/),<br>
[4] (https://docs.u-boot.org/en/v2026.04/api/bootcount.html)<br>

|Backend Option|Config Flag|Security & Practical Trade-offs on i.MX8MP|
|---|---|---|
|SNVS LPGPR (Non-Volatile Register)|CONFIG_BOOTCOUNT_MEM (pointing to SNVS LPGPR)|Best for HAB. Stored in the battery-backed SNVS domain (0x30370000 block) rather than external flash. Requires a coin cell/supercap on VDD_SNVS_IN to survive power loss, and care must be taken so SNVS tamper/security settings do not lock the register.
|Filesystem (FAT/EXT)|CONFIG_BOOTCOUNT_FS|Stores a 4-byte state file on a dedicated boot/data partition. Easy to use with RAUC or SWUpdate, though still stored on external media unless the partition is integrity-protected.
|U-Boot Environment|CONFIG_BOOTCOUNT_ENV|Simplest to set up (upgrade_available=1 triggers increments). However, calling saveenv on every failed boot wears out flash and exposes altbootcmd if environment write-protection is not enforced.

## 2. Hardening U-Boot Environment & Fallback Logic

If you use CONFIG_BOOTCOUNT_ENV or CONFIG_BOOTCOUNT_FS, lock down the environment so an attacker cannot hijack altbootcmd to bypass FIT/kernel signature checks:<br>
[1] (https://docs.u-boot.org/en/v2026.04/api/bootcount.html),<br>
[2] (https://rootcommit.com/2026/u-boot-protect-sensitive-environment-variables/)<br>

* Restrict environment write permissions. Enable CONFIG_ENV_WRITEABLE_LIST=y in U-Boot so only bootcount and upgrade_available can be modified at runtime—keeping bootcmd, altbootcmd, and bootlimit compiled into the signed U-Boot binary as read-only.
* Authenticate both A and B boot paths. Ensure altbootcmd boots the fallback kernel/FIT image using the exact same HAB authentication path (hab_auth_img or signed FIT bootm) as bootcmd.
* Remember the upgrade_available trigger. On i.MX8MP U-Boot builds using BOOTCOUNT_ENV or BOOTCOUNT_FS, bootcount will stay at 1 across reboots unless upgrade_available=1 is explicitly set by your OTA updater before rebooting.<br>
[1] (https://www.ezurio.com/documentation/high-assurance-boot-hab-i-mx8m-edition),<br>
[2] (https://rootcommit.com/2026/u-boot-protect-sensitive-environment-variables/),<br>
[3] (https://docs.u-boot.org/en/v2026.04/api/bootcount.html),<br>
[4] (https://community.nxp.com/t5/i-MX-Processors/u-boot-bootcount-functionality/m-p/2035853)

## 3. Build & Signing Considerations

Enabling CONFIG_BOOTCOUNT_LIMIT changes the size and layout of u-boot-nodtb.bin (and u-boot-spl.bin if CONFIG_SPL_BOOTCOUNT_LIMIT is also active).<br>
[1] (https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/194970/1/i.MX8MP%20Secure%20boot.pdf),<br>
[2] (https://docs.u-boot.org/en/v2026.04/api/bootcount.html)<br>
* Re-extract CSF offsets after every config change. Whenever you enable CONFIG_BOOTCOUNT_LIMIT or change environment size, rebuild flash.bin with imx-mkimage and update the Authenticate Data block addresses and lengths in both spl.csf and fit.csf before signing with NXP's Code Signing Tool (cst).<br>
[1] (https://www.tq-group.com/filedownloads/files/products/embedded/other_downloads/How-to-Secure_Boot-TQMa8MP.0100-eng.pdf),<br>
[2] (https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/194970/1/i.MX8MP%20Secure%20boot.pdf)<br>
* Verify on an open board first. Before blowing the SEC_CONFIG[1] fuse to close the i.MX8MP, boot the signed image and run hab_status in U-Boot to confirm No HAB Events Found!.<br>
Trigger a simulated boot failure up to bootlimit while open to verify altbootcmd executes cleanly without generating HAB events.<br>
[1] (https://www.ezurio.com/documentation/high-assurance-boot-hab-i-mx8m-edition),<br>
[2] (https://docs.u-boot.org/en/v2026.04/api/bootcount.html),<br>
[3] (https://www.tq-group.com/filedownloads/files/products/embedded/other_downloads/How-to-Secure_Boot-TQMa8MP.0100-eng.pdf),<br>
[4] (https://docs.zondax.ch/tee-signer/Secure%20Boot/SecureBoot-iMX8M)<br>

## 4.

With eMMC storage, Mender, and NXP BSP Yocto Wrynose (u-boot-imx 2026.04 / vendor-ported U-Boot), Mender's U-Boot integration requires CONFIG_BOOTCOUNT_ENV and redundant eMMC environment storage (CONFIG_SYS_REDUNDAND_ENVIRONMENT), which creates specific security and layout constraints when HAB (CONFIG_IMX_HAB=y) is enabled.
