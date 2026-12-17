.. _alif-dk-e8:

Alif Ensemble E8 DevKit (DK-E8)
================================================================================

Alif Ensemble E8 DevKit, and its rework for automated test setups.

Overview
--------------------------------------------------------------------------------

The `Ensemble E8 DevKit (DK-E8) <https://alifsemi.com/support/kits/ensemble-e8devkit/>`__
from Alif Semiconductor is a single board development kit for the Ensemble E4,
E6 and E8 series.

Features:

- Ensemble E8 fusion processor (AE822FA0E5597LS0): two Cortex-A32 cores, two
  Cortex-M55 cores (High-Performance and High-Efficiency), two Ethos-U55 and
  one Ethos-U85 neural network processors, 5.5 MB MRAM and 9.75 MB SRAM
- On-board J-Link debug probe (J-Link OB), with a USB virtual COM port to the
  Secure Enclave UART or to one of the application UARTs
- USB-C programming (PRG USB) and device (MCU USB) connectors, either of which
  powers the board
- USB Type-A host, 10/100 Ethernet, microSD, MIPI camera and display
  connectors, and 3.5 mm audio jacks
- mikroBUS (Click) socket and four 2x20 GPIO expansion headers

.. carousel::

   .. figure:: images/dk-e8-top.jpg
      :alt: Top view of the DK-E8

      DK-E8 top

   .. figure:: images/dk-e8-bottom.jpg
      :alt: Bottom view of the DK-E8, with the PRG USB (J3) and MCU USB (J2)
            connectors

      DK-E8 bottom, with the PRG USB (J3) and MCU USB (J2) connectors

Prerequisites
--------------------------------------------------------------------------------

Hardware prerequisites
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. The DK-E8, and a USB-C cable
#. Host PC (Windows or Linux)

Software prerequisites
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. The Alif Security Toolkit (SETOOLS), from the
   `Alif software and tools <https://alifsemi.com/support/software-tools/view-all/>`__
   page, to program the MRAM
#. UART terminal application (PuTTY/TeraTerm/Minicom)

Quick start
--------------------------------------------------------------------------------

#. Connect the PRG USB connector to the host PC. It powers the board, and its
   serial port is the virtual COM port of the J-Link OB.
#. Set **SW4** to **SE** and program the MRAM with SETOOLS, see
   :ref:`alif-dk-e8 mram`.
#. Set **SW4** to the UART of the console of your application, see
   :ref:`alif-dk-e8 uart`, open the serial port, and press the reset button.

Hardware
--------------------------------------------------------------------------------

The complete user guide of the DK-E8 is the
`Ensemble E8 DevKit user guide <https://alifsemi.com/download/AUGD0023>`__. This
section only describes what is needed to set up the board.

.. _alif-dk-e8 uart:

UART selection (SW4)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The J-Link OB has one virtual COM port. Switch **SW4** selects the UART it is
connected to. Which UART an application uses for its console depends on the
software.

.. list-table::
   :header-rows: 1

   * - SW4
     - UART
     - Pins
   * - SE (top)
     - Secure Enclave UART
     -
   * - U2 (center)
     - UART2
     - P1_0 (RX), P1_1 (TX)
   * - U4 (bottom)
     - UART4
     - P12_1, P12_2

.. _alif-dk-e8 mram:

Programming the MRAM
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Ensemble E8 boots from its on-chip MRAM. After reset, the Secure Enclave
reads the application table of contents (ATOC) in the MRAM. The ATOC lists the
images, where they are in the MRAM and the cores they start on, and a device
configuration that the Secure Enclave applies before it starts the cores, for
example the firewall, the pin multiplexing and the clocks. JTAG can only attach
to a core after the Secure Enclave has started it, so it cannot be used to load
an image.

The MRAM is programmed with SETOOLS over the Secure Enclave UART, with **SW4**
at SE. SETOOLS builds the ATOC from a JSON description of the images, signs it,
and writes the ATOC and the images to the MRAM.

For a complete example, see the readme of the ``alif_devkit_e8_defconfig``
Buildroot configuration,
:git-buildroot:`board/alif/devkit-e8/readme.txt <alif-dk-e8-support:board/alif/devkit-e8/readme.txt>`.
It describes the boot chain and the MRAM layout of a Linux system, and how to
program it.

Board identification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The J-Link OB is soldered on the board, so its serial number identifies the
board. On Linux, the J-Link OB enumerates as ``1366:1024``, and its virtual
COM port appears as
``/dev/serial/by-id/usb-SEGGER_J-Link_<serial>-if00``.

Remote power cycling (D2)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The board is powered through a diode-OR: **D1** brings in VBUS from **J2**
(MCU USB) and **D2** brings in VBUS from **J3** (PRG USB). Both feed
``VIN_RAW``, the input of the regulator that makes ``V_3V3`` and ``V_1V8_R``.

So while a USB cable is connected to J3, for the J-Link OB, turning off the
power of J2 does not power off the board. To power cycle the board from J2,
for example with a switched power distribution unit (PDU) in an automated test
setup, remove the diode **D2**. D2 is on the top side of the board, next to
the LINE OUT jack **J12**, above the PRG USB connector on the bottom side.

After this rework, the board is only powered from J2. The J-Link OB is powered
from the board, so it also disappears from the host when J2 is off.

To check the rework, connect only J3: **TP3** and **TP5** read 0 V and the
power LED **D3** stays off. Then connect J2: TP3 reads about 3.3 V and TP5
about 1.85 V.

Separate consoles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The J-Link OB connects only one UART at a time. To use the consoles separately,
connect to the UART pins on the headers, for example UART2 on pins 12 (P1_0,
RX) and 14 (P1_1, TX) of **J8**.

.. warning::

   The I/O of the Ensemble E8 is 1.8 V. Use a USB to UART adapter with 1.8 V
   I/O.

Helpful documents
--------------------------------------------------------------------------------

- `Ensemble E8 DevKit user guide <https://alifsemi.com/download/AUGD0023>`__
- `Ensemble E8 DevKit schematic <https://alifsemi.com/download/SCHEM00010>`__

Warning
--------------------------------------------------------------------------------

.. esd-warning::

Help and support
--------------------------------------------------------------------------------

Please go to :ref:`Help and Support <help-and-support>` page.
