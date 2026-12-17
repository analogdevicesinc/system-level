---
name: adsp
description: Documents of the ADSP-SC58x, ADSP-SC59x and ADSP-SC84x processors (SC582, SC583, SC584, SC587, SC589, 21583, 21584, 21587, SC591, SC592, SC594, 21591, 21593, 21594, SC595, SC596, SC598, SC844, SC846, 21844, 21846). Use when working on registers, interrupts, boot, peripherals, anomalies or boards of these parts, with the technical-docs skill.
license: MIT
compatibility: Reads raw.githubusercontent.com over the network, through the technical-docs skill.
---

# ADSP processors

Read the documents with the technical-docs skill. Search them by file name:

    Family   Data sheet                                        HRM                              Anomaly list
    SC58x    adsp-sc582_583_584_587_589_adsp-21583_584_587     sc58x-2158x-hrm                  adsp-2158x_adsp-sc58x-sharc-anomaly
    SC592/4  adsp-21593-21594-adsp-sc592-sc594                 adsp-2159x-sc591-592-594-hrm     adsp-21591_21593_21594_adsp-sc591_sc592_sc594-anomaly
    SC59x    adsp-sc596-adsp-sc598                             adsp-sc595-sc596-sc598-hrm       adsp-sc595-sc596-sc598-anomaly
    SC84x    adsp-2184x-adsp-sc84x                             adsp-2184x-adsp-sc84x-hrm        adsp-21844-21846-adsp-sc844-sc846-anomaly

- ADSP-21591/21593 data sheet: adsp-21591-adsp-21593.
- SHARC+ core and instruction set (SC58x, SC592/4, SC59x): sc58x-2158x-prm.
  There is no SHARC-FX programming reference for the SC84x; use its HRM and
  data sheet.
- Application notes:
  - SC58x: ee375v01, ee377v02, ee392v01, ee399v03, ee-400.
  - SC592/4 and SC59x: ee-430, ee432, ee433, ee434, ee-437, ee436v02,
    ee445v01, ee447v01, ee448v01.
  - SC592/4 only: ee449v01, ee458v01.
  - SC59x only: ee-441, ee-443, ee438v01, ee440v01, ee444v01, ee451v01.
- Boards: ev-sc594-som_manual, ev-sc594-som-schematic, ev-sc598-som_manual,
  ev-sc598-som-schematic, ev-sc846-som-manual, mb_ice1500_emu_ug.

## Registers and interrupts

- Each HRM chapter ends with "<peripheral> Register List" (addresses, reset
  values), an "Interrupt List" when the peripheral has interrupts, and the
  register descriptions (bit fields):
  `grep -n '^#.*\(Register\|Interrupt\) List' /tmp/doc.md`. Every HRM also
  ends with a full register list, with the address and reset value of each
  register: `grep -n '^| 0x[0-9A-F]* *| SPI0_CTL ' /tmp/doc.md`.
- Interrupt IDs are SEC IDs. The SHARC cores use them as they are; on the
  Arm cores the GIC number is SEC ID + 32.
- Give the register name with its address, and the document and lines it is
  from.

## Rules

- Check the anomaly list of the family for every subsystem you touch, and
  name the anomaly and its workaround.
- Variants differ: check the data sheet for the cores, memory and peripherals
  of the given part (for example, 2158x, 2159x and 2184x parts have no Arm core).
- Read the value in the document, do not answer addresses, reset values,
  interrupt or anomaly IDs from memory.
