# General Control System Setup Overview
This section serves as a preliminary guide to setting up the control system for a modern microscope. Prior to engaging with component development or integration, it is imperative to acquaint oneself with the foundational software tools and libraries provided by Microscope Cockpit and Python Microscope. A good understanding of these tools will facilitate a seamless integration of hardware and software components.

## Essential Python Libraries
The control system primarily hinges on two pivotal Python packages:

* [Microscope Cockpit](https://microscope-cockpit.org/): This library provides a user-friendly graphical interface, facilitating intuitive interaction with the microscope's control system. It allows for real-time monitoring and manipulation of the microscope's components.

* [Python Microscope](https://python-microscope.org/): Serving as the backbone for device control, this library interfaces directly with the microscope hardware, enabling precise command execution and device management.

## Device Configuration Protocol
Configuring your microscopy system begins with the proper setup of the `depot.conf` file, which resides within the Microscope Cockpit environment. This configuration file acts as a registry for all devices in the microscope assembly, specifying device names, types, and essential parameters needed for proper integration and functionality.

### Categories of Devices
* **Cockpit Device**: Directly manipulated via the Cockpit interface.
* **Python Microscope Device**: Controlled programmatically through scripts and commands within the Python environment.
It is crucial that each device listed in the `depot.conf` is meticulously detailed to ensure that the Cockpit software can accurately render the GUI elements corresponding to each device's control options.

### Network Configuration Essentials
The integration of devices over a network is managed via the Pyro4 library, which enables remote procedure calls over a local network setup. This configuration is vital for laboratories with distributed control systems or those requiring remote access capabilities.

## Device Setup
### Configuring and Adding New Devices To integrate a new device into the existing microscope setup: 
1. **Update the `depot.conf` File:** 
* Add a new entry for the device in the `depot.conf` file. 
* Specify the correct configuration key-value pairs such as device type, ports, wavelengths, etc. These parameters are device-specific, and you should refer to how devices are initialized in the cockpit classes. 
* Ensure all required keys are included and that values are correct to avoid unexpected behavior during device initialization. 

2. **Python Microscope Integration:** 
* If the device is controlled via Python Microscope, add a new entry in the `DEVICE` list variable within `device_server.py`. 
* The new device entry under `depot.conf` must contain its correct URI. 
* Consult the Microscope Cockpit and Python Microscope official documentation for device-specific configurations. 

3. **Network Configuration Adjustments:** 
* If the host computer IP changes, update the host IP in the remote object URI’s. 
* Update the master IP in `ni_cRIO.py`, and adjust the UDP address in the LabVIEW host VI accordingly. 

4. **Developing Support for Unsupported Devices:** 
* When adding a device that is not directly supported by Microscope Cockpit or Python Microscope, ensure that any new classes created (e.g., device class, handler class) are compatible with the existing cockpit software. 
* Analyze how the GUI is constructed and which functions are bound to specific buttons, sliders, or controls. 

## Current Device Inventory
As of September 2024, the following devices constitute our current laboratory setup, each serving a specialized function within the overall microscopy system:

* NI FPGA: Acts as the central processing unit for the control system, orchestrating the operation of various peripheral devices.
* FPGA Angle: Regulates the angular positioning of optical components, crucial for precision imaging.
* FPGA Attenuator: Controls the intensity of signals, pivotal for maintaining optimal imaging conditions.
* Cobolt Skyra: A multi-wavelength laser system adaptable for a range of imaging applications, known for its stability and versatility.
* PCO Panda Camera: Captures high-resolution images, essential for detailed analysis and research documentation.
* ASI Stage: A three-axis positioning stage that accurately manipulates the sample under observation, crucial for fine-scale imaging.

Ensuring that each of these devices is correctly configured and detailed in the depot.conf file is essential for the operational integrity and efficiency of the Microscope Cockpit system. This comprehensive setup provides a robust framework for advanced scientific research and experimentation.
