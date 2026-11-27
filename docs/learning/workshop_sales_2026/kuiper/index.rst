.. collection:: Hands-on Activities
   :subtitle: Kuiper hands-on exercises for the Sales 2026 workshop.
   :label: workshop

   Hands-on exercises covering device tree generation, Kuiper image building,
   SD card flashing, boot configuration, and running examples.

   system-level:
     - .

Hands-on Activities
===============================================================================

Hardware Setup
-------------------------------------------------------------------------------


Ensure you have the following hardware available:


Exercise 1: Generate a DTB with Analog Attach
-------------------------------------------------------------------------------

In this exercise, you will generate a Device Tree Blob (DTB) using
Analog Attach.

Option 1: Using agentic AI
~~~~~~~~~~~~~~~~~~~~~~~~~~


Option 2: Using the Analog Attach GUI
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Open a terminal. By default, a new terminal session opens in your user's (`analog`)
   home directory. In here, create a new directory for the Analog Attach project
   and navigate to it, by running the following commands:

   .. code-block:: bash

     mkdir attach-gui-proj
     cd attach-gui-proj

2. Launch the Analog Attach GUI:

   .. code-block:: bash

     analog-attach gui

   The GUI is served locally, and the terminal will display the link to it. Hold Ctrl and
   click on the link (`http://127.0.0.1:5177`) to open it in your web browser.

   .. image:: aattach_gui/1_launch_gui.png
      :width: 600px

   You will now be presented with the project setup wizard, which prompts you for the type
   of project you want to create. Select `Linux`.

   .. image:: aattach_gui/2_linux.png
      :width: 600px

   The console at the bottom of the window shows the equivalent `analog-attach` command,
   together with its output, for every action you perform in the GUI.

   The next step asks for the path to a Linux kernel source tree. A usable source tree is
   already cloned on your workstation in `/home/analog/linux`; it is listed under `Found`.
   Select it and click Next Step. The Analog Attach tool will now index all available device
   tree bindings in the kernel source tree; this will take a few seconds.

   .. image:: aattach_gui/3_source_tree.png
      :width: 600px

   You will now be prompted to select the base device tree used in this project. Start typing
   `coraz7s` into the path field (1) and select `xilinx/zynq-coraz7s.dts` (2) once it appears
   in the search results. Click Next Step.

   .. image:: aattach_gui/4_select_dt.png
      :width: 600px

   For the overlay, you can use the default file name and overlay syntax. Because the default
   bootloader used on the Cora-Z7 cannot load device tree overlays (the default output for
   Analog Attach), you have to set the `output` to `devicetree` (1), so that a full device tree
   binary is generated. Click Create Overlay (2).

   .. image:: aattach_gui/5_config.png
      :width: 600px

   The project should now be initialized and you should be presented with the following window:

   .. image:: aattach_gui/6_newproj.png
      :width: 600px

3. Add the ADXL355 accelerometer to the device tree

   Click Add Device. In the window that opens, type `adxl355` into the search field (1) and
   select `adi,adxl355` (2) from the list.

   .. image:: aattach_gui/7_search_adxl.png
      :width: 600px

   The Analog Attach GUI will ask you for the details of the device. Leave the `Empty node`
   option selected, make sure the bus is `spi0` and the chip select is `0`. The `spi0` bus is
   disabled in the base device tree, but it needs to be enabled for the ADXL355 to work in our
   system; keep the `Turn spi0 on` option ticked. Click Add Device.

   .. image:: aattach_gui/8_add_adxl.png
      :width: 600px

   The ADXL355 has now been added to the device tree, under `spi0`, and its properties are
   presented on the right:

   .. image:: aattach_gui/9_add_property.png
      :width: 600px

   We also have to set the maximum clock frequency of the device. Click Add Property, type
   `spi-max-frequency` and select it from the list.

   .. image:: aattach_gui/10_max_freq.png
      :width: 600px

   Type in `1000000` (1 MHz) and click Add spi-max-frequency.

   .. image:: aattach_gui/11_1MHz.png
      :width: 600px

4. Build the device tree

   The property should now be listed among the properties of the ADXL355. To validate the
   current state of the device tree, click Validate (1). The `Valid` badge in the top bar
   should be displayed, meaning the tool reports no errors. Now click Build Devicetree (2).

   .. image:: aattach_gui/12_adxl_full.png
      :width: 600px

   The console should inform you the build completed successfully and that `overlay.dtb`
   was built. You can ignore the warning about a duplicate unit-address for `/memory@0`,
   it comes from the base device tree.

   .. image:: aattach_gui/13_build_result.png
      :width: 600px

   The generated files can be found in the `build` directory of your project.


Exercise 2: Build a Kuiper Image using Kuiper Imager
-------------------------------------------------------------------------------

In this exercise, you will use Kuiper Imager to build a custom Kuiper image.

Steps
~~~~~


Exercise 3: Flash Kuiper on SD Card using Kuiper Imager
-------------------------------------------------------------------------------

In this exercise, you will flash the Kuiper image onto an SD card using
Kuiper Imager.

Steps
~~~~~


Exercise 4: Configure Boot Partition using Kuiper Imager
-------------------------------------------------------------------------------

In this exercise, you will configure the boot partition using Kuiper Imager.

Steps
~~~~~



Exercise 5: Running an Example
-------------------------------------------------------------------------------

In this exercise, you will run an example to verify the setup.

Steps
~~~~~

