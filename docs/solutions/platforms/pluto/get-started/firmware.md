(pluto getstarted firmware_upgrade_section)=
# Updating the Firmware

Shortly after plugging Pluto in your PC it should appear as a storage device:  

```{image} resources/usb_drive.svg
:width: 300px
:align: center
```


Open Pluto and click  on info.html. 
Click on the Firmware (or Version) button:  

```{image} resources/version_button.png
:width: 800px
:align: center
```  


```{image} resources/firmware_version.png
:width: 800px
:align: center
```  


Download the **ADALM-PLUTO (PlutoSDR)** firmware ZIP from
{ref}`pluto firmware downloads` and extract it. Follow the
{ref}`mass storage update instructions <pluto firmware mass-storage-update>`
to copy the required `.frm` files to the PlutoSDR USB drive. The `.dfu` files
are for DFU mode, not for copying to the USB drive.

```{image} resources/firmware_copy.svg
:width: 500px
:align: center
```  


After copying the files, eject the PlutoSDR drive without unplugging the
device. On Windows, right-click the drive and select **Eject**:

```{image} resources/firmware_eject.svg
:width: 500px
:align: center
```  

```{warning}
Do not disconnect PlutoSDR while the blue LED is flashing rapidly. The update
is complete when the USB drive reappears and the LED returns to a slow blink.
```

If an interrupted update leaves the device unresponsive, follow the
{ref}`DFU update procedure <pluto firmware dfu>`. After an update
that includes `boot.frm`, you may need to reapply any changes you made to the
U-Boot environment.

For Linux steps, see the {ref}`USB update instructions <pluto firmware mass-storage-update>`.
If your computer does not allow writing to a USB drive, you can
{ref}`update PlutoSDR over the network <pluto firmware network-update>`.

You can now head straight over to the {ref}`Software <pluto software software_section>` section. 

## Further Reading

- {ref}`Complete Firmware Upgrade Instructions <pluto firmware>`
- {ref}`Building the Firmware <pluto building_the_image>`
- {ref}`Build Sources <pluto obtaining_the_sources>`
- {ref}`Rebooting <pluto reboot>`



```{clear-content}
```
```{note}
For questions or help with the Pluto SDR, please visit:
{ez}`adieducation/university-program`
```


