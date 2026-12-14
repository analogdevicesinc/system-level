.. _adsp sc59x-otp:

SC59x OTP programming
=====================

The 32-bit :adi:`ADSP-SC594 <en/products/ADSP-SC594.html>` and the 64-bit
:adi:`ADSP-SC598 <en/products/ADSP-SC598.html>` have a one-time programmable
(OTP) memory that holds the secure boot keys, boot options, an anti-rollback
counter and general purpose data. U-Boot programs it with the
``fuse writebuff`` command: a buffer, built on the host from a JSON
description, lists everything to program and, optionally, locks the part for
secure boot. U-Boot checks the whole buffer against the part before it
programs anything.

The programming itself is done by the OTP library, a binary from Analog
Devices that every buffer carries (see :ref:`adsp sc59x-otp library`).

The procedure on this page is the same for both. What differs between them
is listed in :ref:`adsp sc59x-otp processors`, and in a section of its own
wherever a setting depends on the processor.

.. warning::

   OTP programming and locking are irreversible. A wrong key or boot setting
   can leave a board permanently unable to boot. Always run the buffer as a
   dry run first, and lock a part only after secure boot has been verified
   with the programmed keys.

Limitations
-----------

- OTP bits can only change from 0 to 1. A blank part reads as zeros.
- The OTP is programmed in 16-bit units, each of which can be programmed
  **once**. Data therefore starts at an even offset and has an even length,
  and a unit that holds a value cannot be changed, not even to set more bits.
- A unit of zeros requests nothing. Fields can be left out or partly filled
  and completed later, as long as the part is not locked.
- Once the lock is programmed, U-Boot does not program the OTP any more,
  ``gp1`` included, so program everything the product needs before, or
  together with, the lock. Only the anti-rollback counter still changes: the
  boot ROM advances it when it boots a stream with a higher rollback ID.
- Only ``fuse writebuff`` programs the OTP, because programming needs the
  OTP library. ``fuse prog`` is not supported. Reading needs no library.
- U-Boot does not validate boot settings. Each group of them is refused
  unless the buffer carries the flag of the group, see
  :ref:`adsp sc59x-otp boot-configuration`.
- The boot ROM cannot initialize the DDR controller from the OTP (silicon
  anomaly 20000124).
- Boot streams are authenticated with ECDSA-224 or ECDSA-256 keys. The
  public key in the OTP and the signature of the boot stream must use the
  same curve.
- Two parts of the OTP are never written: the last two words of
  ``boot_info`` (0x2b8 - 0x2bf), a reserved word and ``otpTiming``, the OTP
  read timing override, which the OTP service does not program either, and
  the reserved bytes 0x37a - 0x37b after ``stageID``.

.. _adsp sc59x-otp processors:

Supported processors
--------------------

.. list-table:: ADSP-SC59x processors in U-Boot
   :header-rows: 1
   :widths: 24 52 24

   * - Processor
     - U-Boot configuration
     - OTP driver
   * - ADSP-SC594
     - ``sc594-som-ezkit-spl_defconfig``,
       ``sc594-som-ezlite-spl_defconfig``
     - Enabled
   * - ADSP-SC598
     - ``sc598-som-ezkit-spl_defconfig``,
       ``sc598-som-ezlite-spl_defconfig``
     - Enabled
   * - ADSP-SC598
     - ``sc598-htol-spl_defconfig``
     - Not enabled

.. list-table:: What depends on the processor
   :header-rows: 1
   :widths: 30 35 35

   * - Setting
     - ADSP-SC594
     - ADSP-SC598
   * - ``soc`` in the JSON description
     - ``sc594``
     - ``sc598``
   * - OTP library
     - ``adsp-uboot-otp-lib-sc594.bin``
     - ``adsp-uboot-otp-lib-sc598.bin``
   * - ``${loadaddr}`` of the boards
     - 0xa2000000
     - 0x90000000
   * - Exception level of U-Boot
     - No requirement
     - EL3
   * - ``boot_info``
     - 72 bytes at 0x278
     - 88 bytes at 0x268
   * - Boot modes
     - Five
     - Six, with eMMC
   * - Condition for locking
     - One more, for the flash boot modes
     - None

ADSP-SC594
~~~~~~~~~~

``sc594-som-ezkit-spl_defconfig`` and ``sc594-som-ezlite-spl_defconfig``
enable the driver and the ``fuse`` commands. ``${loadaddr}`` is 0xa2000000
on both boards.

An ADSP-SC594 is only locked if its flash boot modes do not detect
the flash device automatically, see :ref:`adsp sc59x-otp locking-sc594`.

ADSP-SC598
~~~~~~~~~~

``sc598-som-ezkit-spl_defconfig`` and ``sc598-som-ezlite-spl_defconfig``
enable the driver and the ``fuse`` commands; ``sc598-htol-spl_defconfig``
does not. ``${loadaddr}`` is 0x90000000 on these boards, which is the
address in the console output on this page.

U-Boot must run at EL3. This is the case when the SPL starts U-Boot
directly, and not when Trusted Firmware-A starts it.

.. _adsp sc59x-otp enabling:

Enabling the feature in U-Boot
------------------------------

A U-Boot with the ADSP OTP driver (``drivers/misc/adsp-otp*``) from the
:git+u-boot:`ADI U-Boot fork </>` is required. A configuration that does not
enable the driver needs:

.. code-block:: kconfig

   CONFIG_MISC=y
   # CONFIG_SPL_MISC is not set
   CONFIG_ADSP_OTP=y
   CONFIG_CMD_FUSE=y
   CONFIG_CMD_FUSE_WRITEBUFF=y

The driver is only needed in U-Boot proper, not in the SPL. It uses the
``otp`` node of ``arch/arm/dts/sc59x.dtsi``, to which ``sc594-som.dtsi`` and
``sc598-som.dtsi`` add the compatible of their processor. Neither needs
changes:

.. code-block:: dts

   /* sc59x.dtsi */
   otp: otp@31011000 {
           reg = <0x31011000 0x100>;
   };

   /* sc594-som.dtsi; sc598-som.dtsi has "adi,adsp-sc598-otp" */
   &otp {
           compatible = "adi,adsp-sc594-otp";
   };

To check that the driver is present, read the factory serial number at the
U-Boot prompt:

.. code-block:: console

   => fuse read 0 0xe0 4

The buffers are built on the host with ``tools/adsp_otp_buf.py`` from the same
U-Boot source tree (Python 3, no other dependencies).

.. _adsp sc59x-otp library:

OTP library
-----------

The procedure that programs the OTP of these processors is not published.
U-Boot therefore does not contain it: it is in the OTP library, a small
binary that Analog Devices distributes. There is one library for each
processor, ``adsp-uboot-otp-lib-sc594.bin`` and
``adsp-uboot-otp-lib-sc598.bin``.
The libraries are not part of U-Boot.

``adsp_otp_buf.py build`` adds the library of the processor to every buffer
that it builds for these processors. The JSON description does not mention
it. Give the tool the directory that contains the libraries, in the
``ADSP_OTP_LIB_DIR`` environment variable or with ``--library-dir``, or the
file itself with ``--library``. The tool refuses to build a buffer without a
library, and it refuses the library of another family.

.. shell::
   :no-path:

   $export ADSP_OTP_LIB_DIR=otp-lib
   $tools/adsp_otp_buf.py show otp-lib/adsp-uboot-otp-lib-sc598.bin
    OTP library: otp-lib/adsp-uboot-otp-lib-sc598.bin
        0.1.0 for sc598 (arm64), ABI 1.0, 2300 bytes
        ...

The first line of the description is the version of the library, the
family and the instruction set that it is built for, the version of its
interface and its size. The lines that follow are the build information of
the library and its SHA-256, which identifies the binary.

U-Boot takes the library from the buffer and runs it to read, program and
lock the OTP. It refuses a library that is built for another family, and
one that is older than the driver requires.

.. warning::

   The library runs with the privileges of U-Boot, and U-Boot does not
   authenticate it. Only use a library that comes from Analog Devices.

.. _adsp sc59x-otp regions:

OTP regions
-----------

The ``fuse`` commands address the OTP as bank 0, in 32-bit words: the word
number is the byte offset divided by 4. The two processors have the same
regions, except for ``boot_info``.

.. list-table:: ADSP-SC59x OTP regions
   :name: adsp sc59x-otp regions-table
   :header-rows: 1
   :widths: 22 9 8 9 52
   :class: longtable

   * - Field
     - Offset
     - Bytes
     - Word
     - Content
   * - ``huk``
     - 0x05c
     - 32
     - 0x17
     - Hardware unique key.
   * - ``rkek``
     - 0x07c
     - 16
     - 0x1f
     - Root key encryption key.
   * - ``dek``
     - 0x08c
     - 16
     - 0x23
     - Local encryption key.
   * - ``oem_public_key``
     - 0x09c
     - 64
     - 0x27
     - OEM public key.
   * - ``pvt_128key0`` to ``pvt_128key3``
     - 0x0dc, 0x0ec, 0x0fc, 0x10c
     - 16 each
     - 0x37, 0x3b, 0x3f, 0x43
     - AES-128 keys for encrypted boot streams.
   * - ``ek``
     - 0x11c
     - 32
     - 0x47
     - Endorsement key.
   * - ``secure_emu_key0``
     - 0x13c
     - 16
     - 0x4f
     - Debug key: the key a debugger has to present to debug a locked part.
   * - ``secure_emu_key1``
     - 0x14c
     - 16
     - 0x53
     - Second debug key, which is used instead once ``emu_key0_disable`` is
       set.
   * - ``emu_key_disable``
     - 0x1d4
     - 4
     - 0x75
     - ``emu_key0_disable`` (first two bytes) and ``emu_key1_disable`` (last
       two bytes). A value other than 0 disables the key.
   * - ``public_key0``, ``public_key1``
     - 0x1d8, 0x218
     - 64 each
     - 0x76, 0x86
     - ECDSA-224 or ECDSA-256 public keys that boot streams are
       authenticated with. An ECDSA-224 key takes the first 56 bytes of its
       field, an ECDSA-256 key all 64.
   * - ``boot_info`` (ADSP-SC598)
     - 0x268
     - 88
     - 0x9a
     - Boot options: clock settings, boot commands and key invalidation, see
       :ref:`adsp sc59x-otp boot-info`. The last two words are never written.
   * - ``boot_info`` (ADSP-SC594)
     - 0x278
     - 72
     - 0x9e
     - The same for the ADSP-SC594, which has fewer settings.
   * - ``antiroll_nv_cntr``
     - 0x2c0
     - 64
     - 0xb0
     - Anti-rollback counter. It only counts up, to 31, the highest
       rollback ID of a boot stream, or to a lower maximum that the OTP
       library gives. While it is 0, anti-rollback protection is off.
       Otherwise the boot ROM refuses boot streams with a lower rollback ID,
       and advances the counter to the rollback ID of a stream it has
       authenticated.
   * - ``gp1``
     - 0x300
     - 64
     - 0xc0
     - General purpose data, free for the product (board serial number, MAC
       address, ...).
   * - ``bootModeDisable``
     - 0x340
     - 4
     - 0xd0
     - Disables boot modes, one bit per boot mode.
   * - ``preboot_ddr_cfg``
     - 0x344
     - 48
     - 0xd1
     - DDR controller configuration for the boot ROM.
   * - ``stageID``
     - 0x374
     - 8
     - 0xdd
     - Stage ID. The first 6 bytes can be written.
   * - ``fsn``
     - 0x380
     - 16
     - 0xe0
     - Factory serial number. Read-only.

JSON description
----------------

.. code-block:: json

   {
     "soc": "sc598",
     "flags": ["lock"],
     "fields": {
       "gp1": { "offset": 0, "data": ["0x42", "0x4f"] }
     }
   }

``soc``
   ``sc594`` or ``sc598``.

``flags``
   Optional list of the flags below.

``fields``
   The fields to program, by their names in
   :numref:`adsp sc59x-otp regions-table`. Fields that are left out are not
   touched.

``raw``
   Optional list of ``{"offset": N, "data": [bytes]}`` or
   ``{"offset": N, "file": "path"}`` objects, for data at absolute OTP
   offsets instead of in a named field.

Data is always a list of bytes in OTP address order: the first byte goes to
the lowest address. A byte is a number (0 to 255) or a ``"0x.."`` string. A
field takes one of:

- ``[bytes]``: bytes from the start of the field. The list may be shorter
  than the field.
- ``{"offset": N, "data": [bytes]}``: bytes at byte offset N of the field.
- ``{"file": "path"}``, optionally with ``"offset"``: the content of a binary
  file. The path is relative to the JSON file.

Some fields take other values:

.. list-table:: Fields with values of their own
   :header-rows: 1
   :widths: 25 75

   * - Field
     - Value
   * - ``public_key0``, ``public_key1``
     - ``{"file": "pubkey.bin"}``: the public key as ``signtool getkey``
       writes it, as binary (``-type BLKey``, 56 bytes for ECDSA-224 or 64
       bytes for ECDSA-256) or as C header (``-type BLKeyC``). The tool
       refuses files that are not a valid ECDSA-224 or ECDSA-256 public key,
       such as the keypair file.
   * - ``pvt_128key0`` to ``pvt_128key3``
     - ``{"file": "enckey.bin"}``: the 16-byte AES key file that is given to
       ``signtool sign``.
   * - ``secure_emu_key0``, ``secure_emu_key1``
     - ``{"userkey": [w0, w1, w2, w3]}``: the key as the four 32-bit values a
       debugger presents (``USERKEY0`` to ``USERKEY3`` in OpenOCD). The tool
       prints the OpenOCD arguments for the key that the boot ROM loads:
       ``secure_emu_key1`` if the same description sets
       ``emu_key0_disable``, otherwise ``secure_emu_key0``.
   * - ``emu_key_disable``
     - An object with ``emu_key0_disable``, ``emu_key1_disable`` or both,
       for example ``{"emu_key0_disable": 1}``.
   * - ``boot_info``
     - An object of named settings, see :ref:`adsp sc59x-otp boot-info`.
   * - ``bootModeDisable``
     - A list of the boot modes to disable: ``spi-master``, ``spi-slave``,
       ``uart``, ``linkport``, ``ospi-master`` and, for the ADSP-SC598,
       ``emmc``.
   * - ``antiroll_nv_cntr``
     - The count to reach, at most 31.

Flags
~~~~~

.. list-table:: Buffer flags
   :header-rows: 1
   :widths: 25 75

   * - Flag
     - Meaning
   * - ``lock``
     - Lock the part, after everything else has been programmed and verified.
       See :ref:`adsp sc59x-otp locking`.
   * - ``dry-run``
     - Check and report, program nothing. ``adsp_otp_buf.py build --dry-run``
       sets it without a change to the JSON file.
   * - ``emu-key-blank``
     - Lock with a blank debug key.
   * - ``public-key-blank``
     - Lock without a public key.
   * - ``boot-mode-unchecked``, ``cgu-unchecked``, ``dmc-unchecked``
     - Program the boot settings of the group, see
       :ref:`adsp sc59x-otp boot-configuration`.
   * - ``autodetect-unchecked``
     - ADSP-SC594 only: lock although a flash boot mode detects its
       device automatically, see :ref:`adsp sc59x-otp locking-sc594`.

.. _adsp sc59x-otp boot-info:

The ``boot_info`` field
~~~~~~~~~~~~~~~~~~~~~~~

``boot_info`` takes an object with up to five groups. Each setting is a
number, and settings that are left out are not touched. A setting cannot be
cleared again; this is why keys have an *invalidate* setting of their own.
The settings depend on the processor. ``adsp_otp_buf.py fields --soc sc594``
and ``--soc sc598`` list all the names.

.. code-block:: json

   "boot_info": { "bcfg": { "pubkey1Inv": 1 } }

ADSP-SC594
^^^^^^^^^^

.. list-table:: Settings of ``boot_info``, ADSP-SC594
   :header-rows: 1
   :widths: 10 40 25 25
   :class: longtable

   * - Group
     - Setting
     - Meaning
     - Flag that is required
   * - ``cgu``
     - ``ctl_*``, ``div_*``, ``auto_disable``, ``clkoutsel_*``,
       ``oscwctl0_*``, ``oscwctl1_*``
     - Clock settings.
     - ``cgu-unchecked``
   * - ``flash``
     - ``flashStartAddress``
     - Flash start address.
     - ``boot-mode-unchecked``
   * - ``bcmd``
     - ``spiMasterBootCmd``, ``spiSlaveBootCmd``, ``lpBootCmd``,
       ``uartBootCmd``, ``ospiMasterBootCmd``
     - Boot commands, replacing the defaults of the boot ROM.
     - ``boot-mode-unchecked``
   * - ``rdcr``
     - ``readTiming``, ``writeTiming``, ``sampleEdgeSelection``,
       ``loopbackEnable``
     - OSPI read data capture settings.
     - ``boot-mode-unchecked``
   * - ``bcfg``
     - ``lockMonitor``
     - Boot mode setting.
     - ``boot-mode-unchecked``
   * - ``bcfg``
     - ``pubkey0Inv``, ``pubkey1Inv``
     - Invalidate ``public_key0``, ``public_key1``.
     - None
   * - ``bcfg``
     - ``privkey0Inv`` to ``privkey3Inv``
     - Invalidate ``pvt_128key0`` to ``pvt_128key3``.
     - None
   * - ``bcfg``
     - ``dmcEn``, ``dmcInv``
     - DMC settings.
     - ``dmc-unchecked``

``boot_info`` starts at word 0x9e. Its word 12 (0xaa) has ``pubkey0Inv`` and
``pubkey1Inv``.

ADSP-SC598
^^^^^^^^^^

.. list-table:: Settings of ``boot_info``, ADSP-SC598
   :header-rows: 1
   :widths: 10 40 25 25
   :class: longtable

   * - Group
     - Setting
     - Meaning
     - Flag that is required
   * - ``cgu``
     - ``ctl_*``, ``div_*``, ``auto_disable``, ``clkoutsel_*``,
       ``divex_*``, ``oscwctl0_*``, ``oscwctl1_*``
     - Clock settings.
     - ``cgu-unchecked``
   * - ``flash``
     - ``flashStartAddress``
     - Flash start address.
     - ``boot-mode-unchecked``
   * - ``bcmd``
     - ``spiFlashBootCmd``, ``spiHostBootCmd``, ``lpBootCmd``,
       ``uartBootCmd``, ``ospiFlashBootCmd``, ``emmcBootCmd``,
       ``emmcStartAddress``, ``lpddrBootCmd``
     - Boot commands, replacing the defaults of the boot ROM, and the eMMC
       start address.
     - ``boot-mode-unchecked``
   * - ``rdcr``
     - ``readTiming``, ``writeTiming``, ``sampleEdgeSelection``,
       ``loopbackEnable``
     - OSPI read data capture settings.
     - ``boot-mode-unchecked``
   * - ``bcfg``
     - ``lockMonitor``, ``dstCompare``
     - Boot mode settings.
     - ``boot-mode-unchecked``
   * - ``bcfg``
     - ``pubkey0Inv``, ``pubkey1Inv``
     - Invalidate ``public_key0``, ``public_key1``.
     - None
   * - ``bcfg``
     - ``privkey0Inv`` to ``privkey3Inv``
     - Invalidate ``pvt_128key0`` to ``pvt_128key3``.
     - None
   * - ``bcfg``
     - ``dmcEn``, ``dmcInv``, ``dmcDecDis``
     - DMC settings.
     - ``dmc-unchecked``

``boot_info`` starts at word 0x9a. Its word 15 (0xa9) has ``pubkey0Inv`` and
``pubkey1Inv``.

``ospiFlashBootCmd`` and ``emmcBootCmd`` are the names of the CCES header
``cdefSC598_family_rom_otpLayout.h``. The OTP memory layout in the hardware
reference manual calls them ``ospiHostBootCmd`` and ``emmcHostBootCmd``.

.. _adsp sc59x-otp boot-configuration:

Boot configuration
~~~~~~~~~~~~~~~~~~

The boot ROM applies the boot settings in the OTP on every boot, before any
application code runs. A setting that does not work can therefore keep the
part from ever booting again, and U-Boot has no means to validate these
settings. It refuses each group of them unless the buffer carries the flag
of the group. Set a flag only for settings that have been verified in
another way.

.. list-table:: Boot settings and their flags
   :header-rows: 1
   :widths: 28 72

   * - Flag
     - Settings that it allows
   * - ``boot-mode-unchecked``
     - ``bootModeDisable``; in ``boot_info``, the flash start address, the
       boot commands, the OSPI read data capture settings and the boot mode
       settings.
   * - ``cgu-unchecked``
     - The clock settings in ``boot_info``.
   * - ``dmc-unchecked``
     - ``preboot_ddr_cfg``; the DMC settings in ``boot_info``.

The keys, the key invalidation settings, ``emu_key_disable``, the counter,
``gp1`` and ``stageID`` need no flag.

.. _adsp sc59x-otp locking:

Locking
~~~~~~~

A locked part only boots secure boot streams. The lock takes effect at the
next reset.

U-Boot refuses to lock unless:

- the public key that secure boot authenticates with is programmed, in the
  OTP or by the same buffer. This key is ``public_key0``, or ``public_key1``
  if ``pubkey0Inv`` is set. ``public-key-blank`` allows locking without a
  public key, for boot streams that are only decrypted;
- the debug key is programmed, or ``emu-key-blank`` is set. The debug key is
  ``secure_emu_key0``, or ``secure_emu_key1`` if ``emu_key0_disable`` is set.
  A blank key is a key of all zeros, which is what debuggers present by
  default, so anyone could debug the locked part. If both keys are
  disabled, or if both keys are all ones, the boot ROM loads no key, and
  the locked part has no debug access unless the application loads a key
  itself. These rules are those of the section "Secure Debug Key
  Processing" of the hardware reference manual. Its table lists both keys
  as valid if both are disabled, which contradicts the caution in the same
  section; U-Boot follows the caution. Any value other than 0 disables a
  key.

U-Boot cannot check the boot streams. Before locking, make sure that the
boot stream in the boot device, U-Boot included, is signed with the matching
private key and has a rollback ID of at least the value of
``antiroll_nv_cntr``. Rollback IDs range from 1 to 31. The steps that lead
to a locked part are listed in the section "Security Mode Configuration" of
the hardware reference manual of the processor.

.. _adsp sc59x-otp locking-sc594:

ADSP-SC594
^^^^^^^^^^

After a power-on reset, a locked ADSP-SC594 does not authenticate
a boot stream from SPI or OSPI flash if the boot mode detects the flash
device automatically, which is the default. Any secure boot stream then
boots, whatever key it is signed with (silicon anomaly 20000110).

U-Boot therefore refuses to lock an ADSP-SC594 unless each of the
two boot modes, ``spi-master`` and ``ospi-master``, is either disabled in
``bootModeDisable`` or has a boot command in ``boot_info``
(``spiMasterBootCmd``, ``ospiMasterBootCmd``) with ``ROM_BCMD_NOAUTO``
(bit 6) set. Both are boot settings and require ``boot-mode-unchecked``.
The boot commands are described in the section "Boot Command Customization"
of the hardware reference manual.

``autodetect-unchecked`` turns this check off.

Complete example
----------------

This example provisions a blank part of the ADSP-SC598 for secure
boot and locks it. For the ADSP-SC594, set ``soc`` to ``sc594`` and
add what :ref:`adsp sc59x-otp locking-sc594` requires.

Generate the keys with ``signtool`` from CrossCore Embedded Studio: the
keypair that boot streams are signed with, the public key from it for the
OTP, a random AES key for encrypted boot streams and four random 32-bit
values as debug key. The example uses ECDSA-224; ``-algo ecdsa256`` gives an
ECDSA-256 keypair, whose public key is 64 bytes.

.. shell::
   :no-path:

   $signtool genkeypair -algo ecdsa224 -outfile keychain.der
   $signtool getkey -type BLKey -key keychain.der -outfile pubkey.bin
   $head -c 16 /dev/urandom > enckey.bin
   $od -An -N16 -tx4 /dev/urandom

.. warning::

   ``keychain.der`` holds the private key, ``enckey.bin`` and the debug key
   are secrets. Keep them safe: without ``keychain.der`` no new boot stream
   can be signed for a locked part.

``provision.json`` programs the keys, a board serial number in the first 8
bytes of ``gp1`` and the anti-rollback counter. It invalidates the unused
second public key and locks the part:

.. code-block:: json

   {
     "soc": "sc598",
     "flags": ["lock"],
     "fields": {
       "public_key0": { "file": "pubkey.bin" },
       "pvt_128key0": { "file": "enckey.bin" },
       "secure_emu_key0": { "userkey": ["0x1c2d3e4f", "0x5a6b7c8d",
                                        "0x9eafb0c1", "0xd2e3f405"] },
       "gp1": { "offset": 0, "data": ["0x42", "0x4f", "0x41", "0x52",
                                      "0x44", "0x30", "0x30", "0x31"] },
       "boot_info": { "bcfg": { "pubkey1Inv": 1 } },
       "antiroll_nv_cntr": 1
     }
   }

Build the buffer twice, with the OTP libraries in the directory ``otp-lib``.
First as a dry run:

.. shell::
   :no-path:

   $export ADSP_OTP_LIB_DIR=otp-lib
   $tools/adsp_otp_buf.py build provision.json -o check.bin --dry-run
    check.bin: 2604 bytes
    OTP library: otp-lib/adsp-uboot-otp-lib-sc598.bin
        0.1.0 for sc598 (arm64), ABI 1.0, 2300 bytes
        ...
    OpenOCD, to debug the part once locked with secure_emu_key0 (keep it secret): -c "set USERKEY0_Proc0 0x1c2d3e4f; set USERKEY1_Proc0 0x5a6b7c8d; set USERKEY2_Proc0 0x9eafb0c1; set USERKEY3_Proc0 0xd2e3f405"
    dry run: U-Boot will check it and report, but program nothing
    U-Boot: load it to <addr>, then: fuse writebuff <addr>

Then for programming, which prints the same without the dry run line:

.. shell::
   :no-path:

   $tools/adsp_otp_buf.py build provision.json -o provision.bin

The sizes depend on the library. ``adsp_otp_buf.py show`` decodes a buffer:

.. shell::
   :no-path:

   $tools/adsp_otp_buf.py show provision.bin
    SoC sc598 (0x38393553), flags: lock
      [0] LIBRARY 0.1.0 for sc598 (arm64), ABI 1.0, 2300 bytes
            ...
      [1] DATA 0x1d8 public_key0: 56 bytes, 56 non-zero
      [2] DATA 0x0dc pvt_128key0: 16 bytes, 16 non-zero
      [3] DATA 0x13c secure_emu_key0: 16 bytes, 16 non-zero
      [4] DATA 0x300 gp1: 8 bytes, 8 non-zero
      [5] DATA 0x268 boot_info: 88 bytes, 1 non-zero
      [6] COUNTER antiroll_nv_cntr -> 1

Programming
-----------

Load the buffer into memory with any command that loads a file (``tftp``,
``fatload``, ``loady``, ...) and pass its address to ``fuse writebuff``. The
examples use ``${loadaddr}``, the load address of the board (see
:ref:`adsp sc59x-otp processors`).

.. note::

   Write ``${loadaddr}`` with the braces. The ADSP boards do not expand
   ``$loadaddr``, and the command then fails with
   ``not an ADSP OTP buffer (bad magic)``.

First the dry run. ``fuse writebuff`` asks for confirmation before it looks
at the buffer; ``-y`` skips the question and should only be used with a
buffer that is known to be a dry run.

.. code-block:: console

   => tftp ${loadaddr} check.bin
   => fuse writebuff -y ${loadaddr}
   Programming fuses using a structured buffer in memory starting at addr 0x90000000
   ADSP-SC598 OTP: 98 byte(s) to program, in 2-byte units
     pvt_128key0        16 byte(s)
     secure_emu_key0    16 byte(s)
     public_key0        56 byte(s)
     boot_info           2 byte(s)
     gp1                 8 byte(s)
     antiroll_nv_cntr  0 -> 1
     lock the part
   Dry run: nothing programmed

The report lists what would be programmed; data that the part already holds
is not counted. If the buffer is refused, the message names the field and
the reason, and nothing is programmed. Then program:

.. code-block:: console

   => tftp ${loadaddr} provision.bin
   => fuse writebuff ${loadaddr}
   Programming fuses using a structured buffer in memory starting at addr 0x90000000
   Warning: Programming fuses is an irreversible operation!
            This may brick your system.
            Use this command only if you are sure of what you are doing!

   Really perform this fuse programming? <y/N>

After :kbd:`y`, U-Boot prints the same report, programs the fields, reads
the whole OTP back and compares it with what it expects, and only then locks
the part. The command ends with:

.. code-block:: console

   Lock programmed: the part is locked from the next reset on
   OTP programmed and verified

Reset the board afterwards. A buffer can be run again, data that is already
programmed is skipped.

If programming fails, U-Boot prints the cause, followed by
``programming the OTP failed``, ``verifying the OTP failed`` or
``locking the part failed``. What was programmed before the failure stays
programmed: read the OTP back before deciding what to do next. If locking
fails, the lock may already be programmed.

Reading back and verifying
--------------------------

``fuse read 0 <word> [<count>]`` reads words, with the word numbers of
:numref:`adsp sc59x-otp regions-table`. A word is shown as a number, so its
four bytes appear in reverse order: the ``gp1`` bytes ``42 4f 41 52``
("BOAR") read as ``52414f42``. After the example, ``gp1`` holds the board
serial number:

.. code-block:: console

   => fuse read 0 0xc0 2
   Reading bank 0:

   Word 0x000000c0: 52414f42 31303044

Word 15 of ``boot_info`` (0x9a + 15) has ``pubkey1Inv``. On the ADSP-SC594
it is word 12 (0x9e + 12 = 0xaa):

.. code-block:: console

   => fuse read 0 0xa9
   Reading bank 0:

   Word 0x000000a9: 00010000

``antiroll_nv_cntr`` reads in an encoding of its own. The report of a dry
run shows its count (``antiroll_nv_cntr  0 -> 1``).

``fuse read`` prints keys on the console. To verify a key without showing
it, read the field to memory with ``fuse readm`` and compare it with the
key file:

.. code-block:: console

   => tftp ${loadaddr} pubkey.bin
   => setexpr keyaddr ${loadaddr} + 0x1000
   => fuse readm 0 0x76 ${keyaddr} 14
   Reading bank 0 len 14 to 0x90001000
   => cmp.b ${loadaddr} ${keyaddr} 0x38
   Total of 56 byte(s) were the same

``fuse cmp 0 <word> <value>`` compares a single word.

The lock takes effect at the next reset. From then on the two lowest bits of
the ``OTPC_SECU_STATE`` register (``md.l 0x3101102c 1``) read 1, and any
attempt to program is refused:

.. code-block:: console

   => fuse writebuff -y ${loadaddr}
   Programming fuses using a structured buffer in memory starting at addr 0x90000000
   adsp-otp otp@31011000: the OTP cannot be programmed: it is locked
   ERROR

Refused buffers
---------------

U-Boot prints the reason after the name of the OTP device,
``adsp-otp otp@31011000:``, and programs nothing.

.. list-table:: Messages of refused buffers
   :header-rows: 1
   :widths: 50 50
   :class: longtable

   * - Message
     - What to do
   * - ``not an ADSP OTP buffer (bad magic)``
     - Check the address; write ``${loadaddr}`` with braces.
   * - ``the buffer is not aligned to 4 bytes``
     - Load the buffer at an address that is a multiple of 4, such as
       ``${loadaddr}``.
   * - ``the OTP can only be accessed from the secure state: U-Boot must
       run at EL3``
     - ADSP-SC598: use a U-Boot that the SPL starts directly.
   * - ``buffer is for SoC id ..., not ADSP-SC598 ...``
     - Build the buffer for the family of the part.
   * - ``OTP library ... is older than ..., the minimum for the
       ADSP-SC598``
     - Build the buffer with a newer library.
   * - ``0x300 (gp1 byte 0) is already programmed with a different value``
     - The unit holds other data and cannot be changed. Read the field and
       correct the JSON file.
   * - ``0x340-0x343 hold boot mode settings, ...: set the boot mode
       unchecked flag to program them``
     - Leave the setting out, or see
       :ref:`adsp sc59x-otp boot-configuration`.
   * - ``antiroll_nv_cntr: cannot be set to ... (the maximum is ...)``
     - Use a count up to the maximum.
   * - ``refusing to lock: public_key0, the key secure boot would use, is
       blank ...``
     - Program the key that secure boot will use, or see
       :ref:`adsp sc59x-otp locking`.
   * - ``refusing to lock: secure_emu_key0 is blank, ...``
     - Program a debug key, or set ``emu-key-blank``.
   * - ``refusing to lock: SPI flash boot detects its device
       automatically, ...``
     - ADSP-SC594: see :ref:`adsp sc59x-otp locking-sc594`.
   * - ``programming requires the OTP library for the ADSP-SC598, which is
       supplied in a buffer: use fuse writebuff``
     - ``fuse prog`` is not supported; use a buffer.
   * - ``the OTP cannot be programmed: its lock is programmed ...``,
       ``the OTP cannot be programmed: it is locked``
     - The part is locked and cannot be programmed any more.
