---
layout: default
title: Lenovo T420 Maximized
permalink: /T420-maximized-flashing/
nav_order: 1
parent: Step 2 - Flashing Guides
grand_parent: Installing and configuring
---

Lenovo T420 (Maximized)
===

[T420 Hardware Maintenance Manual](https://download.lenovo.com/pccbbs/mobiles_pdf/t420_and_t420i_ug_en.pdf)  

 The thinkpad T420 has only one SPI flash chip that hold the BIOS, ME, etc. It is  located under the palm rest. Similarly to the T430, to access this chip complete disassembly is required. It is a straightforward process and takes approximately 30 minutes. For this follow the T430/x230 guide. 

[Here](https://www.coreboot.org/Board:lenovo/t420) is the location of the chip. At some models the location of the dot where the red wire from programmer should go may be misleading. The dot you need is just black.

![T420 SPI flash chip]({{ site.baseurl }}/images/T420_SPI_chip.jpg)

## TPM GPIO Reset Vulnerability (upstream coreboot bug)

Heads relies on [coreboot](https://coreboot.org/) for low-level platform initialization, including GPIO pad configuration. This platform (Sandy Bridge / Intel 2nd Gen) is affected by a coreboot bug where the PCH GPIO lock bits are not set before booting the OS, allowing an attacker with code execution to reset the discrete TPM and forge PCR measurements. Details: [TPM GPIO fail (mkukri.xyz)](https://mkukri.xyz/2024/06/01/tpm-gpio-fail.html).

The fix must come from coreboot. Legacy platforms (Sandy/Ivy/Haswell/Broadwell) use the southbridge GPIO driver which has no pad config lock mechanism. GPIO locking is functional upstream only from Alder Lake onwards. Tracked at [coreboot ticket #576](https://ticket.coreboot.org/issues/576) and [coreboot patch series](https://review.coreboot.org/q/topic:%22intel_gpio_lock%22).

**Impact on Heads:**

- **TPM Disk Unlock Key (DUK) with passphrase**: Not affected. Heads requires a passphrase to unseal the disk key, which this attack cannot bypass.
- **TPMTOTP remote attestation**: Affected. An attacker can reset the TPM and forge PCR measurements, making the TOTP code appear valid when firmware has been tampered with.
- **HOTP sealed secrets without a passphrase**: Affected.

See the [Heads threat model]({{ site.baseurl }}/Heads-threat-model/) for more context. The board configuration file (`boards/EOL_t420-*/EOL_t420-*.config`) contains additional notes.

You should then follow through with [configuring keys]({{ site.baseurl }}/Configuring-Keys/).
