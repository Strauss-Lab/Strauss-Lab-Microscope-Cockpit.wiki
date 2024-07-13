# Welcome to the Strauss Lab Cockpit Wiki!
Welcome to the Strauss Lab Cockpit Pilot Wiki! This wiki aims to provide new CryoSIM control system developers at Strauss Lab with a comprehensive guide, ensuring a smooth transition of knowledge and work completed over the year 2023-2024.

# Preface
The purpose of this wiki is threefold:

1. **Jumpstart Understanding**: To equip new developers with the foundational knowledge needed to effectively work with the CryoSIM control system.
2. **Smooth Transition**: To facilitate a seamless handover of work done during the 2023-2024 period to new developers, ensuring continuity and progress.
3. **Reminder for Known Issues and Improvements**: To document known issues and potential areas for improvement, helping developers to address and enhance the system moving forward.

# Achievements of 2023-2024
### Designing the CryoSIM Software Control System
Over the past year, we have developed a CryoSIM software control system tailored to the specific needs of Strauss Lab. This system is built on LabVIEW and leverages the powerful FPGA chassis NI cRIO-9048 along with two of its analog input/output modules. This setup provides a robust and flexible foundation for controlling various aspects of the CryoSIM.

### Tailoring Microscope Cockpit Software
Building on the LabVIEW configuration, we have customized the microscope cockpit software to ensure compatibility with our unique setup and design. This involved significant modifications and enhancements to the default software, making it more aligned with our operational requirements.

### Developing Cockpit Pilot Software
In addition to modifying the microscope cockpit software, we have developed a cockpit pilot software to enhance the overall user experience. This software streamlines the complicated Pyro4 device server setup and simplifies the device depot configuration procedures. It also includes various configuration safety checks, ensuring that most device configurations are valid, thereby facilitating a successful launch of the microscope cockpit software.

### Building a Prototype CryoSIM Optical Setup
From the ground up, we have constructed a prototype CryoSIM optical setup. This process included CADing lens holders, slides, lens rings, and other components. This hands-on development ensured that our optical setup was precisely tailored to our specific needs and requirements.

By detailing these accomplishments, this wiki serves as a valuable resource for new developers, providing them with the knowledge and insights needed to continue and build upon our work.

# Overview: General Control System Setup
This section provides a brief walkthrough of the general control system setup:

Before diving into developing new components for the control system, it is highly recommended to read through the official documentation of Microscope Cockpit and Python Microscope. Gaining a rough understanding of what each package does will be beneficial.

### Key Python Packages
There are two essential Python packages used for software control:

**Microscope Cockpit**: This package provides the graphical user interface (GUI) for the control system.
**Python Microscope**: This package is responsible for controlling the microscope devices.
Device Configuration
A set of devices must be added to the depot.conf file in Microscope Cockpit. This file contains all the microscope devices that the user wishes to include in their “device depot,” essentially their microscope setup. The depot.conf file includes device names, types, and all the related data fields required to properly configure the device on the cockpit side.

Devices can belong to either a Cockpit device or a Python Microscope device. Before launching the Cockpit software, the user must ensure that both types of devices are correctly configured. This means the necessary data fields must be present and accurate in depot.conf to allow the Cockpit software to adaptively generate the GUI.

### Network Configuration
Python Microscope uses the Pyro4 package, which implies that all devices are configured to be on the local network and are controlled remotely.

### Our Device Setup
By the end of September 2024, our setup includes the following devices:

* **NI FPGA**: The core of our control system, managing various devices.
* **FPGA Angle**: Controls the angles of specific components within the setup.
* **FPGA Attenuator**: Manages signal attenuation within the system.
* **Cobolt Skyra**: A versatile laser system used for various imaging purposes.
* **PCO Panda Camera**: A high-resolution camera for capturing detailed images.

Ensuring these devices are properly configured in the depot.conf file is crucial for the successful operation of the Microscope Cockpit software. This setup allows for a flexible and powerful control system tailored to our specific needs.






