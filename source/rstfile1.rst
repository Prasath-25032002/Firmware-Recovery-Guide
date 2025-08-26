=======================
Firmware Recovery Guide
=======================


Solution Overview
=================

If the bootloader is missing or corrupted, the board will not boot normally.

In this case, **Serial Download Mode (SDP)** can be used to flash a working
bootloader from a host PC. Once the bootloader is restored, you can re-flash
the kernel, device tree, and root filesystem into NAND.


.. figure:: _images/first.png
   :width: 800px
   :align: center

   Board in Serial Download Mode: This screen appears when the bootloader
   is missing or corrupted, preventing normal boot.

Step 1: Prepare the Host PC
===========================

* Operating System: **Ubuntu 22.04** or any compatible Linux distribution.  

* Install the i.MX USB loader tools:


.. code-block:: bash

   sudo apt update
   sudo apt install imx-usb-loader


* Have a **USB OTG cable** available to connect the board to the host PC.


Step 2: Enter Serial Download Mode (SDP)
========================================

1. Connect the board’s USB OTG port to the host PC.(EX: Type-A to Type-A or Type-A to Type-C)  

2. Verify the connection on your host PC:


.. code-block:: bash

   lsusb


3. The output should look similar to:


.. code-block:: text

   Bus 001 Device 058: ID 15a2:007d Freescale Semiconductor, Inc. SE Blank 6UL


Step 3: Flash the Barebox Bootloader
====================================

1. Ensure you have a working ``barebox.bin`` file in your current directory and open terminal same directory.  

2. Run the following command:


.. code-block:: bash

   sudo imx_usb -v barebox.bin


Step 4: Verify Bootloader
=========================

1. Disconnect and reconnect the board’s power supply.  

2. Open a serial console (baud rate: **115200 8N1**).  

3. You should see the following prompt:


.. code-block:: text

   barebox@PHYTEC phyCORE-i.MX6 Ultra Lite SOM with NAND:/


.. note::

   ✅ This confirms that the bootloader is functional.


.. image:: _images/second.png
   :width: 800px
   :align: center


.. raw:: html

   <br>
   
.. warning::

   ⚠️ The bootloader is only loaded temporarily in RAM. You must flash it
   to NAND for permanent use.


Step 5: Reflash NAND Firmware
=============================

Once the bootloader is restored, flash the NAND images as follows:

.. note::

   ⚠️ During this step, wait **3 seconds** before pressing Enter after running
   each command. This ensures NAND operations complete successfully.
.. code-block:: bash

   mount /dev/mmc0.0 /mnt/
   cd /mnt/
   barebox_update -t nand barebox.bin
   erase /dev/nand0.barebox-environment.bb
   ubiformat /dev/nand0.root
   ubiattach /dev/nand0.root
   ubimkvol -t static /dev/nand0.root.ubi kernel 8M
   ubimkvol -t static /dev/nand0.root.ubi oftree 1M
   ubimkvol -t dynamic /dev/nand0.root.ubi root 0
   ubiupdatevol /dev/nand0.root.ubi.kernel zImage
   ubiupdatevol /dev/nand0.root.ubi.oftree oftree
   cp phytec-imx6ul-.rootfs.ubifs /dev/nand0.root.ubi.root
   


