.. _adsp sc58x-otp:

SC58x OTP programming
=====================

The :adi:`ADSP-SC584 <en/products/ADSP-SC584.html>` and the
:adi:`ADSP-SC589 <en/products/ADSP-SC589.html>` have a one-time
programmable (OTP) memory that holds the secure boot keys, boot options, an
anti-rollback counter and general purpose data. U-Boot programs it with the
``fuse writebuff`` command: a buffer, built on the host from a JSON
description, lists everything to program and, optionally, locks the part for
secure boot. U-Boot checks the whole buffer against the part before it
programs anything.

The OTP layout and the procedure on this page are the same for both. What
differs between them is listed in :ref:`adsp sc58x-otp processors`.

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
- Only ECDSA-224 keys are supported for boot stream authentication.
- Two parts of the OTP are never written, because a wrong value makes the
  part unusable: the last word of ``boot_info`` (0x2bc - 0x2bf) and the bytes
  0x37a - 0x37b after ``stageID``.
- Simultaneous OTP accesses by several cores can hang a core (silicon anomaly
  20000084). U-Boot therefore holds the SHARC+ cores in reset before it
  accesses the OTP, also to read it or to run a dry run. The cores stay in
  reset until the next reset of the board, so a SHARC+ application stops at
  the first ``fuse`` command that accesses the OTP.

.. _adsp sc58x-otp processors:

Supported processors
--------------------

.. list-table:: ADSP-SC58x processors in U-Boot
   :header-rows: 1
   :widths: 22 54 24

   * - Processor
     - U-Boot configuration
     - OTP driver
   * - ADSP-SC589
     - ``sc589-mini_defconfig``, ``sc589-ezkit_defconfig``
     - Enabled
   * - ADSP-SC584
     - ``sc584-ezkit_defconfig``
     - Not enabled

ADSP-SC589
~~~~~~~~~~

``sc589-mini_defconfig`` and ``sc589-ezkit_defconfig`` enable the driver and
the ``fuse`` commands. ``${loadaddr}`` is 0xc3000000 on both boards, which
is the address in the console output on this page.

ADSP-SC584
~~~~~~~~~~

``sc584-ezkit_defconfig`` does not enable the driver: add the options of
:ref:`adsp sc58x-otp enabling` to it. ``${loadaddr}`` is 0x89300000, which
is the address that U-Boot prints where this page shows 0xc3000000.

.. _adsp sc58x-otp enabling:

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
``otp`` node of ``arch/arm/dts/sc58x.dtsi``, which the device trees of all
ADSP-SC58x boards include and which needs no changes:

.. code-block:: dts

   otp: otp@31011000 {
           compatible = "adi,adsp-sc589-otp";
           reg = <0x31011000 0x100>;
           adi,rcu = <&rcu>;
   };

To check that the driver is present, read the factory serial number at the
U-Boot prompt:

.. code-block:: console

   => fuse read 0 0xe0 4

The first command that accesses the OTP prints a line such as
``Holding SHARC+ core 1 in reset (RCU_SVECT1 = ...)`` for each SHARC+ core,
with the address at which that core starts, from its software vector
register.

The buffers are built on the host with ``tools/adsp_otp_buf.py`` from the same
U-Boot source tree (Python 3, no other dependencies).

.. _adsp sc58x-otp regions:

OTP regions
-----------

The ``fuse`` commands address the OTP as bank 0, in 32-bit words: the word
number is the byte offset divided by 4.

.. list-table:: ADSP-SC58x OTP regions
   :name: adsp sc58x-otp regions-table
   :header-rows: 1
   :widths: 22 9 8 9 52
   :class: longtable

   * - Field
     - Offset
     - Bytes
     - Word
     - Content
   * - ``huk``
     - 0x000
     - 32
     - 0x00
     - Hardware unique key.
   * - ``DTCP_key_ecc``
     - 0x020
     - 160
     - 0x08
     - DTCP key, ECC parameters.
   * - ``DTCP_key_cont``
     - 0x0c0
     - 40
     - 0x30
     - DTCP key, constant for the content key.
   * - ``DTCP_key_dev``
     - 0x0e8
     - 128
     - 0x3a
     - DTCP key, device specific keys.
   * - ``pvt_128key0`` to ``pvt_128key3``
     - 0x168, 0x178, 0x188, 0x198
     - 16 each
     - 0x5a, 0x5e, 0x62, 0x66
     - AES-128 keys for encrypted boot streams: the key that decrypts the
       stream (``BLx``) or that unwraps the key in its header (``BLw``).
   * - ``ek``
     - 0x1a8
     - 32
     - 0x6a
     - Endorsement key.
   * - ``secure_emu_key``
     - 0x1c8
     - 16
     - 0x72
     - Debug key: the key a debugger has to present to debug a locked part.
   * - ``public_key0``, ``public_key1``
     - 0x200, 0x240
     - 64 each
     - 0x80, 0x90
     - ECDSA-224 public keys that boot streams are authenticated with. A key
       takes the first 56 bytes of its field.
   * - ``boot_info``
     - 0x280
     - 64
     - 0xa0
     - Boot options: clock settings and boot commands for the boot ROM, key
       invalidation, see :ref:`adsp sc58x-otp boot-info`. The last word is
       never written.
   * - ``antiroll_nv_cntr``
     - 0x2c0
     - 64
     - 0xb0
     - Anti-rollback counter, 0 to 31. It only counts up. While it is 0,
       anti-rollback protection is off. Otherwise the boot ROM refuses boot
       streams with a lower rollback ID, and advances the counter to the
       rollback ID of a stream it has authenticated. 31 is the highest
       rollback ID of a boot stream: with a higher count, no boot stream
       would boot.
   * - ``gp1``
     - 0x300
     - 64
     - 0xc0
     - General purpose data, free for the product (board serial number, MAC
       address, ...). Also takes the copy of the factory serial number.
   * - ``bootModeDisable``
     - 0x340
     - 4
     - 0xd0
     - Disables boot modes, one bit per boot mode.
   * - ``preboot_ddr_cfg``
     - 0x344
     - 48
     - 0xd1
     - DDR controller configuration for the boot ROM. Only used once
       ``dmcEn`` is set in ``boot_info``.
   * - ``stageID``
     - 0x374
     - 8
     - 0xdd
     - Stage ID. The first 6 bytes can be written.
   * - ``fsn``
     - 0x380
     - 16
     - 0xe0
     - Factory serial number. Read-only, and not readable on a locked part.

JSON description
----------------

.. code-block:: json

   {
     "soc": "sc58x",
     "flags": ["lock", "fsn-copy"],
     "fields": {
       "gp1": { "offset": 0, "data": ["0x42", "0x4f"] }
     }
   }

``soc``
   ``sc58x``. ``sc584`` and ``sc589`` are accepted as well and build the
   same buffer.

``flags``
   Optional list of the flags below.

``fields``
   The fields to program, by their names in
   :numref:`adsp sc58x-otp regions-table`. Fields that are left out are not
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
       writes it, as binary (``-type BLKey``, 56 bytes) or as C header
       (``-type BLKeyC``). The tool refuses files that are not a valid
       ECDSA-224 public key, such as the keypair file.
   * - ``pvt_128key0`` to ``pvt_128key3``
     - ``{"file": "enckey.bin"}``: the 16-byte AES key file that is given to
       ``signtool sign``.
   * - ``secure_emu_key``
     - ``{"userkey": [w0, w1, w2, w3]}``: the key as the four 32-bit values a
       debugger presents (``USERKEY0`` to ``USERKEY3`` in OpenOCD).
   * - ``boot_info``
     - An object of named settings, see :ref:`adsp sc58x-otp boot-info`.
   * - ``bootModeDisable``
     - A list of the boot modes to disable: ``spi-master``, ``spi-slave``,
       ``linkport``, ``uart``.
   * - ``antiroll_nv_cntr``
     - The count to reach, a number from 0 to 31.

Flags
~~~~~

.. list-table:: Buffer flags
   :header-rows: 1
   :widths: 25 75

   * - Flag
     - Meaning
   * - ``lock``
     - Lock the part, after everything else has been programmed and verified.
       See :ref:`adsp sc58x-otp locking`.
   * - ``dry-run``
     - Check and report, program nothing. ``adsp_otp_buf.py build --dry-run``
       sets it without a change to the JSON file.
   * - ``fsn-copy``
     - Copy the factory serial number to the first blank 16-byte slot of
       ``gp1`` (0x300, 0x310, 0x320, 0x330), unless ``gp1`` already holds it.
   * - ``fsn-ignore``
     - Lock without the factory serial number in ``gp1``. Excludes
       ``fsn-copy``.
   * - ``emu-key-blank``
     - Lock with a blank ``secure_emu_key``.
   * - ``boot-mode-unchecked``
     - Write ``bootModeDisable`` and the boot commands without the boot mode
       check.
   * - ``cgu-unchecked``
     - Write clock settings that differ from the ones the board runs with.
   * - ``dmc-unchecked``
     - Write ``dmcEn``, and ``preboot_ddr_cfg`` while it is enabled.

The three ``-unchecked`` flags turn off checks that keep a part bootable, see
:ref:`adsp sc58x-otp boot-safety`.

.. _adsp sc58x-otp boot-info:

The ``boot_info`` field
~~~~~~~~~~~~~~~~~~~~~~~

``boot_info`` takes an object with up to four groups. Each setting is a
number, and settings that are left out are not touched. A setting cannot be
cleared again; this is why keys and options have an *invalidate* setting of
their own.

.. list-table:: Settings of ``boot_info``
   :header-rows: 1
   :widths: 12 30 58
   :class: longtable

   * - Group
     - Setting
     - Meaning
   * - ``cgu``
     - ``ctl_*``, ``div_*``, ``auto_disable``, ``clkoutsel_*``,
       ``oscwctl0_*``, ``oscwctl1_*``
     - Clock settings (CGU0 control, dividers, CLKOUT selection, oscillator
       watchdogs) that the boot ROM applies before it loads the boot stream.
       ``adsp_otp_buf.py fields`` lists the names.
   * - ``bcmd``
     - ``spiMasterBootCmd``, ``spiSlaveBootCmd``, ``lpBootCmd``,
       ``uartBootCmd``
     - Boot command of each boot mode, replacing the boot ROM's default.
   * - ``bcfg``
     - ``cacheDis``, ``cacheDisInv``
     - Disable the cache during boot; invalidate that setting.
   * - ``bcfg``
     - ``decryptOnlyEn``, ``decryptOnlyInv``
     - Boot streams are decrypted with a private key and not authenticated;
       invalidate that setting.
   * - ``bcfg``
     - ``pubkey0Inv``, ``pubkey1Inv``
     - Invalidate ``public_key0``, ``public_key1``.
   * - ``bcfg``
     - ``privkey0Inv`` to ``privkey3Inv``
     - Invalidate ``pvt_128key0`` to ``pvt_128key3``.
   * - ``bcfg``
     - ``dmcEn``, ``dmcInv``
     - Let the boot ROM configure the DDR controller from
       ``preboot_ddr_cfg``; invalidate that configuration.
   * - ``val14``
     - ``val14``
     - Word 14 of the field, as a 32-bit value.

.. code-block:: json

   "boot_info": { "bcfg": { "pubkey1Inv": 1 } }

.. _adsp sc58x-otp boot-safety:

Boot safety
~~~~~~~~~~~

U-Boot refuses a buffer that could leave the part unable to boot:

- ``bootModeDisable`` may not disable the boot mode the board booted in, and
  the boot command of that mode may not be written. If the board runs
  without a boot mode (for example loaded over JTAG), neither is written.
  ``boot-mode-unchecked`` turns this off.
- The ``cgu`` settings must equal the clock configuration the board runs
  with, so that only settings known to work are written. ``cgu-unchecked``
  turns this off.
- ``dmcEn`` may not be set, and ``preboot_ddr_cfg`` may not be written while
  it is set. ``dmc-unchecked`` turns this off.

.. _adsp sc58x-otp locking:

Locking
~~~~~~~

A locked part only boots signed boot streams. The boot ROM authenticates them
with the first public key that is not invalidated or, with
``decryptOnlyEn``, decrypts them with the first private key that is not
invalidated. The lock takes effect at the next reset.

U-Boot refuses to lock unless:

- the key secure boot will use is programmed, in the OTP or by the same
  buffer;
- ``gp1`` holds the factory serial number, which a locked part cannot read
  any more (set ``fsn-copy``), or ``fsn-ignore`` is set;
- ``secure_emu_key`` is programmed, or ``emu-key-blank`` is set. A blank key
  is a key of all zeros, which is what debuggers present by default, so
  anyone could debug the locked part. With a key of all ones the boot ROM
  loads no key, and the locked part has no debug access unless the
  application loads a key itself.

U-Boot cannot check the boot streams. Before locking, make sure that the
boot stream in the boot device, U-Boot included, is signed with the matching
private key, has no init block and has a rollback ID of at least the value
of ``antiroll_nv_cntr``. Secure boot streams, and how to test them on a part
that is not locked, are described in
:adi:`EE-366: Secure Booting Guide for Blackfin+ and SHARC+ Processors <media/en/technical-documentation/application-notes/EE366v02.pdf>`,
the boot ROM and its OTP options in
:adi:`EE-384: Tips and Tricks Using the ADSP-SC58x/ADSP-2158x Processor Boot ROM <media/en/technical-documentation/application-notes/EE384v01.pdf>`.

Complete example
----------------

This example provisions a blank part for secure boot and locks it.

Generate the keys with ``signtool`` from CrossCore Embedded Studio: the
keypair that boot streams are signed with, the public key from it for the
OTP, a random AES key for encrypted boot streams and four random 32-bit
values as debug key.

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
second public key, disables the UART and link port boot modes, copies the
factory serial number to ``gp1`` and locks the part:

.. code-block:: json

   {
     "soc": "sc58x",
     "flags": ["lock", "fsn-copy"],
     "fields": {
       "public_key0": { "file": "pubkey.bin" },
       "pvt_128key0": { "file": "enckey.bin" },
       "secure_emu_key": { "userkey": ["0x1c2d3e4f", "0x5a6b7c8d",
                                       "0x9eafb0c1", "0xd2e3f405"] },
       "gp1": { "offset": 0, "data": ["0x42", "0x4f", "0x41", "0x52",
                                      "0x44", "0x30", "0x30", "0x31"] },
       "boot_info": { "bcfg": { "pubkey1Inv": 1 } },
       "bootModeDisable": ["uart", "linkport"],
       "antiroll_nv_cntr": 1
     }
   }

Build the buffer twice. First as a dry run:

.. shell::
   :no-path:

   $tools/adsp_otp_buf.py build provision.json -o check.bin --dry-run
    check.bin: 284 bytes
    OpenOCD, to debug the part once locked (keep it secret): -c "set USERKEY0_Proc0 0x1c2d3e4f; set USERKEY1_Proc0 0x5a6b7c8d; set USERKEY2_Proc0 0x9eafb0c1; set USERKEY3_Proc0 0xd2e3f405"
    dry run: U-Boot will check it and report, but program nothing
    U-Boot: load it to <addr>, then: fuse writebuff <addr>

Then for programming, which prints the same without the dry run line:

.. shell::
   :no-path:

   $tools/adsp_otp_buf.py build provision.json -o provision.bin

``adsp_otp_buf.py show`` decodes a buffer:

.. shell::
   :no-path:

   $tools/adsp_otp_buf.py show provision.bin
    SoC sc58x (0x38354353), flags: lock, fsn-copy
      [0] DATA 0x200 public_key0: 56 bytes, 56 non-zero
      [1] DATA 0x168 pvt_128key0: 16 bytes, 16 non-zero
      [2] DATA 0x1c8 secure_emu_key: 16 bytes, 16 non-zero
      [3] DATA 0x300 gp1: 8 bytes, 8 non-zero
      [4] DATA 0x280 boot_info: 64 bytes, 1 non-zero
      [5] DATA 0x340 bootModeDisable: 2 bytes, 1 non-zero
      [6] COUNTER antiroll_nv_cntr -> 1

Programming
-----------

Load the buffer into memory with any command that loads a file (``tftp``,
``fatload``, ``loady``, ...) and pass its address to ``fuse writebuff``. The
examples use ``${loadaddr}``, the load address of the board (see
:ref:`adsp sc58x-otp processors`).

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
   Programming fuses using a structured buffer in memory starting at addr 0xc3000000
   Copying the factory serial number to gp1 at 0x310
   Locking: secure boot will authenticate with public_key0
     Only secure boot streams for this key will boot, without init blocks; this is not checked here.
     Note: antiroll_nv_cntr will be 1: boot streams need a rollback ID of at least 1
   ADSP-SC58x OTP: 116 byte(s) to program, in 2-byte units
     pvt_128key0        16 byte(s)
     secure_emu_key     16 byte(s)
     public_key0        56 byte(s)
     boot_info           2 byte(s)
     gp1                24 byte(s)
     bootModeDisable     2 byte(s)
     antiroll_nv_cntr  0 -> 1
     lock the part
   Dry run: nothing programmed

The report lists what would be programmed; data that the part already holds
is not counted. If the buffer is refused, the message names the field and
the reason, and nothing is programmed. Then program:

.. code-block:: console

   => tftp ${loadaddr} provision.bin
   => fuse writebuff ${loadaddr}
   Programming fuses using a structured buffer in memory starting at addr 0xc3000000
   Warning: Programming fuses is an irreversible operation!
            This may brick your system.
            Use this command only if you are sure of what you are doing!

   Really perform this fuse programming? <y/N>

After :kbd:`y`, U-Boot prints the same report, programs the fields, reads the
whole OTP back and compares it with what it expects, and only then locks the
part. The command ends with:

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

A single word can also be programmed with ``fuse prog``, under the same
rules. This programs the bytes 0x34, 0x12 at 0x320 in ``gp1``:

.. code-block:: console

   => fuse prog 0 0xc8 0x1234

Reading back and verifying
--------------------------

``fuse read 0 <word> [<count>]`` reads words, with the word numbers of
:numref:`adsp sc58x-otp regions-table`. A word is shown as a number, so its
four bytes appear in reverse order: the ``gp1`` bytes ``42 4f 41 52``
("BOAR") read as ``52414f42``. After the example, ``gp1`` holds the board
serial number:

.. code-block:: console

   => fuse read 0 0xc0 4
   Reading bank 0:

   Word 0x000000c0: 52414f42 31303044 00000000 00000000

The copy of the factory serial number is in the second slot of ``gp1``, words
0xc4 to 0xc7, and equals the words 0xe0 to 0xe3.

``bootModeDisable`` has the bits of the UART and link port boot modes, and
word 10 of ``boot_info`` (0xa0 + 10) has ``pubkey1Inv``:

.. code-block:: console

   => fuse read 0 0xd0
   Reading bank 0:

   Word 0x000000d0: 00000060
   => fuse read 0 0xaa
   Reading bank 0:

   Word 0x000000aa: 00010000

``antiroll_nv_cntr`` reads in an encoding of its own. The report of a dry
run shows its count (``antiroll_nv_cntr  0 -> 1``).

``fuse read`` prints keys on the console. To verify a key without showing
it, read the field to memory with ``fuse readm`` and compare it with the
key file:

.. code-block:: console

   => tftp ${loadaddr} pubkey.bin
   => setexpr keyaddr ${loadaddr} + 0x1000
   => fuse readm 0 0x80 ${keyaddr} 14
   Reading bank 0 len 14 to 0xc3001000
   => cmp.b ${loadaddr} ${keyaddr} 0x38
   Total of 56 byte(s) were the same

``fuse cmp 0 <word> <value>`` compares a single word.

The lock takes effect at the next reset. From then on the two lowest bits of
the ``OTPC_SECU_STATE`` register (``md.l 0x3101102c 1``) read 1, and any
attempt to program is refused:

.. code-block:: console

   => fuse writebuff -y ${loadaddr}
   Programming fuses using a structured buffer in memory starting at addr 0xc3000000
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
   * - ``buffer is for SoC id ..., not ADSP-SC58x ...``
     - Build the buffer for the family of the part.
   * - ``0x300 (gp1 byte 0) is already programmed with a different value``
     - The unit holds other data and cannot be changed. Read the field and
       correct the JSON file.
   * - ``refusing to lock: public_key0, the key secure boot would use, ...``
     - Program the key that secure boot will use.
   * - ``refusing to lock: gp1 does not hold the factory serial number, ...``
     - Set ``fsn-copy`` or ``fsn-ignore``.
   * - ``refusing to lock: secure_emu_key is blank, ...``
     - Program a debug key, or set ``emu-key-blank``.
   * - ``bootModeDisable would disable boot mode 1, ...``
     - Do not disable the boot mode in use, or see
       :ref:`adsp sc58x-otp boot-safety`.
   * - ``boot_info would set ... but the running system uses ...``
     - Use the clock settings the board runs with, or see
       :ref:`adsp sc58x-otp boot-safety`.
   * - ``the OTP cannot be programmed: its lock is programmed ...``,
       ``the OTP cannot be programmed: it is locked``
     - The part is locked and cannot be programmed any more.
