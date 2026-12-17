.. collection:: ADI DataX: RF Data Offload to HPC Systems via PCIe
   :subtitle: Wideband RF samples streamed over PCIe straight into GPU compute.
   :image: media/demo_block_diagram.svg
   :label: demo

   Stream ADRV9009 IQ data over PCIe into an NVIDIA Jetson and process it on
   the GPU.

   system-level:
     - .

DEMO ADI DataX: RF Data Offload to HPC Systems via PCIe
===============================================================================

Modern signal intelligence, spectrum monitoring and AI-at-the-edge
applications need raw, wideband RF data inside the compute platform, not just
pre-processed results. Moving hundreds of megasamples per second from a
transceiver into GPU memory, reliably and with a standard software stack, is
usually the hardest part of such a system.

This demo shows ADI DataX doing exactly that: an
:adi:`ADRV9009` RF-SOM streams IQ samples over **PCIe Gen3** directly into the
memory of an **NVIDIA Jetson AGX** module, where all signal processing runs on
the GPU and the result is displayed full screen on HDMI. The same open-source
ADI stack (HDL, Linux IIO drivers, libiio) used with Ethernet or USB is used
here; the FPGA simply becomes a PCIe endpoint of the Jetson.

Resources
-------------------------------------------------------------------------------

- HDL branch:   :git-hdl:`pcie_xdma_direct_streaming_pr <pcie_xdma_direct_streaming_pr:>`
  (project :git-hdl:`projects/adrv9009zu11eg/adrv2crr_fmc
  <pcie_xdma_direct_streaming_pr:projects/adrv9009zu11eg/adrv2crr_fmc>`,
  built with ``PCIE=1``)
- Linux branch: :git-linux:`staging/main-pcie-axi <staging/main-pcie-axi:>`
- libiio:       :ref:`libiio` (v0.25)

Block diagram
-------------------------------------------------------------------------------

.. figure:: media/demo_block_diagram.svg
   :align: center
   :width: 900

   Data path of the demo

Demo description
-------------------------------------------------------------------------------

An :ref:`AD-JUPITER-EBZ <ad-jupiter-ebz>` software-defined radio transmits
two signals at 2.4 GHz, cabled to the two receive inputs of chip A of the ADRV9009-ZU11EG:

- **TX1A → RX1A**: a specially crafted waveform whose spectrum, seen in a
  waterfall, *writes the words "ADI" and "DATAX"*.
- **TX2A → RX2A**: one of six modulated signals (BPSK, QPSK, 16QAM, GMSK, FM,
  AM).

The ADRV9009 digitizes both channels at 245.76 MSPS. The FPGA on the
ADRV9009-ZU11EG moves the samples with its DMA engine through a Xilinx XDMA
PCIe bridge into the Jetson's memory, where the Linux IIO framework exposes
them as an ordinary IIO buffer. A Python application reads the buffers with
libiio, copies each block once to the GPU and processes it there with PyTorch:

#. **Real-time spectrum analyzer** (RX1A): FFT, persistence spectrum and
   waterfall at the full ADRV9009 rate; the Jupiter text scrolls through the
   waterfall.
#. **AI modulation classifier** (RX2A): a small convolutional neural network
   recognizes the modulation of the received signal (6 classes and "no
   signal"), with constellation, history and confidence bars.

Both run together in one full-screen application, fed from a single PCIe
buffer.

.. figure:: media/adrv9009zu11eg_xavier_jupiter.jpeg
   :align: center
   :width: 900

   Demo setup: Jetson AGX Xavier (left), ADRV9009-ZU11EG on ADRV2CRR-FMC
   (center), Jupiter SDR (right)

System Capabilities
-------------------------------------------------------------------------------

#. Direct RF-to-GPU data path over PCIe

   * PCIe Gen3 x8 endpoint in the FPGA (Xilinx XDMA in AXI bridge mode): the
     ADI AXI DMAC writes the samples straight into host memory.
   * Sustained 100 % of 245.76 MSPS per channel (about 983 MB/s per channel,
     up to 3.9 GB/s measured with four channels on the Jetson AGX Xavier).
   * No network stack in the data path: the samples land in host memory as
     DMA transfers.

#. Standard ADI software stack on the host

   * The FPGA devices (DMA, JESD204, HMC7044, ADRV9009) are created on the
     host from a device-tree overlay by the ``adi-pcie-of-overlay`` driver
     and handled by the regular ADI Linux drivers.
   * The data is an ordinary IIO buffer: the same libiio / pyadi-iio code,
     IIO Oscilloscope and Scopy work locally on the Jetson or over the
     network through ``iiod``.

#. GPU signal processing

   * Batched FFT, persistence histogram, waterfall and peak detection on the
     GPU for every block (PyTorch / cuFFT).
   * Spectrum analyzer and classifier together use about 3.8 ms of GPU time
     per 4.27 ms block on the Jetson AGX Xavier (98-100 % of the data
     processed).

#. AI inference on live RF data

   * A 1-D CNN trained only on captures from this setup, recognizing BPSK,
     QPSK, 16QAM, GMSK, FM, AM and "no signal".
   * 100 % accuracy on unseen test waveforms; inference on the same GPU as
     the spectrum analyzer.

#. Portable across Jetson generations

   * Validated on the Jetson AGX Xavier (JetPack 5, Linux 5.10) and on the
     Jetson AGX Orin (JetPack 7, Linux 6.12), with the same FPGA design,
     device-tree overlay and applications.

Required Hardware
-------------------------------------------------------------------------------

.. list-table::
   :widths: 20 40 5 25
   :header-rows: 1

   * - Component
     - Role
     - Quantity
     - Notes
   * - :ref:`ADRV9009-ZU11EG RF-SOM <adrv9009-zu11eg>`
     - RF System-on-Module with two ADRV9009 wideband transceivers and a Zynq
       UltraScale+ MPSoC. Digitizes the RF signals and streams them over PCIe.
     - 1
     - Mounted on the ADRV2CRR-FMC carrier.
   * - :ref:`ADRV2CRR-FMC carrier board <adrv9009-zu11eg carrier-board>`
     - Carrier for the RF-SOM; provides the PCIe x8 edge connector, power and
       SD card boot.
     - 1
     - Included with the ADRV9009-ZU11EG kit.
   * - :ref:`Jupiter SDR (AD-JUPITER-EBZ) <ad-jupiter-ebz>`
     - 2 x RxTx software-defined radio based on ADRV9002. Generates the text
       waveform and the modulated signals.
     - 1
     - Controlled from a laptop with Scopy over USB-C.
   * - NVIDIA Jetson AGX Xavier or AGX Orin Developer Kit
     - PCIe root complex and GPU compute platform. Runs the demo
       applications and drives the monitor.
     - 1
     - Uses the developer kit's PCIe x16 slot (x8 electrical).
   * - PCIe x8 extension (riser) cable
     - Connects the Jetson's PCIe slot to the ADRV2CRR-FMC edge connector.
     - 1
     - Shielded ribbon type, as in the pictures.
   * - SMA cables
     - Jupiter TX1A → ADRV9009 RX1A, Jupiter TX2A → ADRV9009 RX2A.
     - 2
     - Jupiter TX attenuation -40 dB, no external attenuators needed.
   * - HDMI / DisplayPort monitor, keyboard
     - Full-screen display of the demo application.
     - 1
     - The demo is controlled from the keyboard.
   * - Laptop
     - Runs Scopy to load the waveforms into the Jupiter.
     - 1
     - Windows or Linux.

.. figure:: media/adrv9009zu11eg_xavier.jpeg
   :align: center
   :width: 900

   Jetson AGX Xavier connected over a PCIe cable to the ADRV9009-ZU11EG on the
   ADRV2CRR-FMC carrier

ADRV9009-ZU11EG Configuration
-------------------------------------------------------------------------------

The ADRV9009-ZU11EG boots from its SD card a design with the PCIe endpoint:

- HDL: check out the HDL branch and build the
  **adrv9009zu11eg/adrv2crr_fmc** project with PCIe support:

  .. shell::

     ~/hdl/projects/adrv9009zu11eg/adrv2crr_fmc
     $make PCIE=1

- Linux on the SoM: the device tree
  :git-linux:`zynqmp-adrv9009-zu11eg-revb-adrv2crr-fmc-revb-jesd204-fsm-pcie.dts
  <staging/main-pcie-axi:arch/arm64/boot/dts/xilinx/zynqmp-adrv9009-zu11eg-revb-adrv2crr-fmc-revb-jesd204-fsm-pcie.dts>`
  from the Linux branch.
- Boot files: :external+hdl:ref:`Build the boot image BOOT.BIN
  <build_boot_bin>` and :dokuwiki:`build the Linux kernel and device tree
  <resources/tools-software/linux-build/generic/zynqmp>`.

..
   TODO (review): confirm the SoM-side boot flow (SD card content, which
   device tree) with the HDL/Linux owners of the PCIe branches.

.. important::

   Power the ADRV9009-ZU11EG **first** and wait until it has booted, then
   power on the Jetson. The Jetson scans its PCIe slots only once, at boot.

Jetson Configuration
-------------------------------------------------------------------------------

The Jetson acts as PCIe root complex. The ADRV9009 and FPGA devices are not
on-board devices of the Jetson, so they are described by a **device-tree
overlay** that is applied when the PCIe endpoint is bound to the
``adi-pcie-of-overlay`` driver.

Kernel
~~~~~~

The Jetson needs a kernel with the ADI PCIe and IIO drivers (AXI DMAC, AXI
JESD204, ADXCVR, HMC7044, ADRV9009, ``adi-pcie-of-overlay``) from the Linux
branch, together with NVIDIA's out-of-tree modules (GPU, display):

.. list-table::
   :header-rows: 1

   * - Platform
     - JetPack / Jetson Linux
     - Kernel
   * - Jetson AGX Xavier
     - JetPack 5 (L4T 35.x), Ubuntu 20.04
     - NVIDIA 5.10 with the ADI PCIe/IIO drivers backported
   * - Jetson AGX Orin
     - JetPack 7.2 (L4T 39.2), Ubuntu 24.04
     - ADI Linux 6.12 (Linux branch) with NVIDIA's OOT modules

..
   TODO: publish/link the Jetson kernel branches and build instructions.

Install the custom kernel as an additional boot entry in
``/boot/extlinux/extlinux.conf`` and keep the stock kernel as the default.

.. note::

   On the Jetson AGX Orin with the ADI 6.12 kernel, add
   ``pd_ignore_unused clk_ignore_unused`` to the kernel command line,
   otherwise the display stays dark.

Device-tree overlay and firmware
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The overlay source is
:git-linux:`zynqmp-adrv9009-zu11eg-revb-adrv2crr-fmc-revb-jesd204-fsm-pcie.dtso
<staging/main-pcie-axi:arch/arm64/boot/dts/xilinx/zynqmp-adrv9009-zu11eg-revb-adrv2crr-fmc-revb-jesd204-fsm-pcie.dtso>`.
Compile it with the kernel headers and copy it, together with the ADRV9009
(Talise) firmware, to ``/lib/firmware`` on the Jetson:

.. shell::

   $sudo cp adrv9009-pcie.dtbo /lib/firmware/
   $sudo cp TaliseTDDArmFirmware.bin TaliseTxArmFirmware.bin \
            TaliseRxArmFirmware.bin TaliseStream.bin /lib/firmware/

Loading the ADRV9009
~~~~~~~~~~~~~~~~~~~~

The ``adi-pcie-of-overlay`` driver has no PCI ID table, so after every boot of
the Jetson the ADRV9009-ZU11EG endpoint is bound to it by hand:

#. Find the Xilinx PCIe endpoint (vendor ID ``10ee``) with ``lspci``.
#. Load ``adi-pcie-of-overlay``, passing the name of the overlay in
   ``/lib/firmware`` as module parameter.
#. Bind the endpoint to the driver through the PCI ``driver_override`` and
   ``drivers_probe`` sysfs files.
#. The driver applies the overlay below the PCIe endpoint; the ADI drivers
   then probe the FPGA devices (DMA, JESD204, clock chips) and the ADRV9009,
   which loads its firmware and brings up the JESD204 links.
#. Restart ``iiod``, so that remote clients also see the new IIO devices.

.. shell::

   $BDF=$(lspci -D -d 10ee: | awk 'NR==1{print $1}')
   $sudo modprobe adi-pcie-of-overlay overlay=adrv9009-pcie.dtbo
   $echo adi-pcie-of-overlay | sudo tee /sys/bus/pci/devices/$BDF/driver_override
   $echo $BDF | sudo tee /sys/bus/pci/drivers_probe
   $sudo systemctl restart iiod

After a successful load, the ``adrv9009-phy``, ``axi-adrv9009-rx`` and
``axi-adrv9009-tx`` IIO devices are present and the JESD204 RX link is in
``DATA`` state. List the IIO devices with:

.. shell::

   $iio_attr -u local: -d

Software packages
~~~~~~~~~~~~~~~~~

- libiio and iiod **v0.25** (Ubuntu 24.04 ships it; on Ubuntu 20.04 build it
  from source, the packaged 0.19 is too old for pylibiio).
- NVIDIA JetPack (CUDA) and PyTorch with CUDA support for the Jetson.
- Python libraries:

  .. list-table::
     :header-rows: 1
     :widths: 25 20 55

     * - Library
       - Version tested
       - Used for
     * - ``torch`` (PyTorch, CUDA build)
       - 2.1 (Xavier), 2.15 (Orin)
       - GPU processing: FFT, spectrum, waterfall, CNN inference
         (TorchScript)
     * - ``pylibiio`` (module ``iio``)
       - 0.25
       - Reading the ADRV9009 IIO buffers and attributes; must match the
         installed libiio
     * - ``numpy``
       - 1.x (1.26 on the Orin)
       - Host-side buffers and arrays
     * - ``PyQt5``
       - distribution package (``python3-pyqt5``)
       - GUI window, widgets and keyboard handling
     * - ``pyqtgraph``
       - 0.12.4
       - Fast plots and images (spectrum, waterfall, constellation)

  Install PyTorch as a build with CUDA support for the Jetson: NVIDIA's
  PyTorch wheel for JetPack 5 on the Xavier, the upstream CUDA 13 (SBSA)
  build on the Orin
  (``pip install torch --index-url https://download.pytorch.org/whl/cu132``).
  The default ``torch`` package from PyPI has no CUDA support on aarch64.
  The CPU/GPU load shown on screen comes from NVIDIA's ``tegrastats`` tool,
  part of Jetson Linux.
- Set the maximum power mode before running the demo, otherwise the GUI and
  the GPU fall behind the data rate:

  .. shell::

     $sudo nvpmodel -m 0
     $sudo jetson_clocks

Jupiter SDR Configuration
-------------------------------------------------------------------------------

The Jupiter is configured from a laptop with Scopy, over USB-C:

- LO frequency 2400 MHz for TX1 and TX2 (same as the ADRV9009 LO), sample
  rate 15.36 MSPS (default profile).
- TX1 and TX2 attenuation -40 dB.
- DAC plugin, buffer mode, buffer size at least the length of the file
  (about 4 M samples):

  - TX1: the "ADI / DATAX" text waveform.
  - TX2: one of the modulation waveforms (BPSK, QPSK, 16QAM, GMSK, FM, AM).

The waveforms are int16 I/Q CSV files with two columns, played in a loop by
the Jupiter.

How the Demo Works
-------------------------------------------------------------------------------

Acquisition
~~~~~~~~~~~

The demo application runs on the Jetson as two processes, so the GUI never
slows down the data acquisition:

- **Worker process**: one thread refills the IIO buffer (2\ :sup:`20`
  samples per channel and block, about 4.27 ms of data at 245.76 MSPS) into a
  pool of pinned host buffers; a second thread copies each block once to the
  GPU and processes it there.
- **GUI process**: Qt (PyQt5 and pyqtgraph); it only draws the results it
  receives from the worker.

One IIO buffer holds both channels (RX1A and RX2A): 2 x 2\ :sup:`20` samples
= 8 MB per block, about 2 GB/s.

.. note::

   One IIO buffer block can be at most 16 MB (2\ :sup:`24` bytes). With two
   channels of int16 I/Q this is 2\ :sup:`21` samples per channel.

Spectrum analyzer (RX1A)
~~~~~~~~~~~~~~~~~~~~~~~~

GPU processing of **every** block:

#. int16 I/Q to complex, Hann window, batched FFT (cuFFT through PyTorch).
#. Selection of the displayed span (zoom), max-pooled to the screen width.
#. Power in dBFS, persistence histogram and waterfall lines.
#. Peak level (max-hold) and a counter for clipped blocks.

The "ADI" / "DATAX" waveform is generated from a bitmap of the text: each
bitmap row becomes one short burst made of one tone per lit pixel, between
+1 and +4 MHz from the LO. In the waterfall, time runs vertically and
frequency horizontally, so the bursts draw the letters. Each word lasts
0.1 s; the waveform is 0.26 s long and played in a loop by the Jupiter. A
slow-motion mode shows the waterfall at 1/2, 1/3 or 1/4 speed without
distorting the letters.

Modulation classifier (RX2A)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **Classes**: BPSK, QPSK, 16QAM, GMSK, FM, AM and "no signal".
- **Signals**: 15.36 MSPS, 1.92 Msym/s (8 samples per symbol),
  root-raised-cosine filter (roll-off 0.35), placed at -3 MHz from the LO.
- **Pre-processing** on the GPU: shift to baseband, FFT brick-wall filter of
  ±1.5 MHz, decimation to 15.36 MSPS, frames of 1024 samples normalized to
  unit power.
- **Model**: small 1-D convolutional network, run as TorchScript on the GPU,
  on 10 blocks per second (32 frames each).
- **Training**: only on captures from this setup (Jupiter → cable →
  ADRV9009), at several transmit levels, with frequency-offset, phase and
  noise augmentation. No frequency-offset correction is needed at run time.
- **Result**: 100 % on test waveforms with different random data than the
  training set.

The screen shows the spectrum of RX2A, the constellation, the confidence for
each class and a 30 s history of the decisions.

Measured Performance
-------------------------------------------------------------------------------

.. list-table::
   :header-rows: 1

   * - Measurement
     - Jetson AGX Xavier
     - Jetson AGX Orin
   * - PCIe link
     - (to confirm)
     - Gen3 x8 (8 GT/s)
   * - RX throughput, 1 channel (245.76 MSPS, int16 IQ)
     - 983 MB/s, 100 %
     - 983 MB/s, 100 %
   * - Maximum measured throughput (4 channels)
     - 3.9 GB/s
     - not measured
   * - Demo application (2 channels, spectrum + CNN)
     - 98-100 % of RX1A processed, ~3.8 ms GPU per 4.27 ms block
     - runs live, all data processed

..
   TODO (review): confirm the Xavier PCIe link width/speed (lspci LnkSta) and
   fill in the Orin measurements.

Demo in Action
-------------------------------------------------------------------------------

.. figure:: media/demo_app.jpeg
   :align: center
   :width: 900

   The demo running on the Jetson AGX Xavier: GPU spectrum analyzer with the
   "ADI" / "DATAX" waterfall (left) and CNN modulation classifier recognizing
   16-QAM (right)
