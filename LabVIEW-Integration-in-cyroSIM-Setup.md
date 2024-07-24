# Overview
In our cyroSIM setup, the LabVIEW Virtual Instrument (VI) is pivotal in bridging communication between the Microscope Cockpit GUI and the hardware components. Specifically, it interacts with the NI cRIO 9048 FPGA module chassis that holds two analogue I/O modules. These modules are essential for controlling the fiber optic components critical for microscopic imaging and manipulation.

The LabVIEW VI establishes a dynamic and stable communication link that facilitates data exchange between the cockpit software and the FPGA. This setup allows users to control FPGA analogue outputs through the GUI, ensuring the software remains synchronously updated with the FPGA's operational status, including output values and any error states.

9048 main Front Panel:
![image](https://github.com/user-attachments/assets/afdcc74b-06e4-4a67-9c1b-01d3e99800ff)

9048 main Block Diagram:
![9048__maind](https://github.com/user-attachments/assets/66cdd820-03a2-46e6-9482-24fcf898d3c3)

9048 main Block Diagram with marked sections:
![9048__maind_comment](https://github.com/user-attachments/assets/b81d1776-f528-4fc6-9fdc-1d907cdf2110)


## Line Assignment Convention

The configuration of input/output lines is critical for precise control over the microscopy setup. Here's how the lines are assigned within our system:

- **Digital Outputs for Laser Control:**
  - **Digital 0**: Toggle for 638 nm laser (green)
  - **Digital 1**: Toggle for 532 nm laser (red)
  - **Digital 2**: Toggle for 488 nm laser (blue)
  - **Digital 3**: Toggle for 408 nm laser (violet)

- **Analogue Outputs for Fine Control:**
  - **Analogue 0**: Controls the angle via an optical switch, adjusting the direction of the light path.
  - **Analogue 1**: Modifies the phase via a phase shifter, essential for phase-contrast microscopy.
  - **Analogue 2**: Adjusts the color filter via an attenuator, allowing for precise color balancing.
  - **Analogue 3-6**: Manages the power output for each of the lasers, ensuring optimal illumination levels for imaging.

## Network Configuration and Commands

The NI cRIO 9048 is configured to receive its IP address through an Ethernet connection with the host computer. It processes commands formatted as JSON strings via TCP, which include the following fields:
- **Command**: An index specifying a particular action.
- **Message Length**: The number of bits per encoded message following the JSON command.
- **Number of Messages**: The total number of messages following the initial JSON command.

**Command Functions:**
- **Write Digital/Analogue**: Directly sets the digital or analogue line outputs with the specified line number.
- **Send Digitals/Analogues**: Sends a sequence of actions for digital or analogue lines. Each action, defined as a tuple with a timestamp and value, is executed at the specified time.
- **Trigger Experiment**: Initiates the experiment, signaling the FPGA to process the stored actions at the appropriate timestamps.

**Complete Command Set Includes:**
- Commands 100, 200-206: Manage digital and analogue line outputs.
- Commands 301-304: Include functionalities for aborting and reinitializing the FPGA or host system.
- Commands 405-413: Update experimental parameters, run sequences, and manage action tables.

## Real-Time Monitoring and Control

The `9048_main.vi` continuously polls the state of each line, transmitting this data back to the cockpit software via UDP. This ensures the GUI reflects the real-time status of each component accurately. The analogue modules are controlled through the FPGA target VI, which utilizes a suite of subVIs for direct voltage controls and predefined voltage settings. These components work together to ensure that the system's operations are both reliable and highly responsive to user inputs. The following sections aim to explain what each loop and section does, in a fairly detailed fashion.

## TCP Communication: Receiving and Acknowledging Commands 

A TCP connection is established within a dedicated TCP loop. The process begins by creating a TCP listener which awaits incoming connections on a specific 'send port'. This 'send port' must match the configuration specified in `depot.conf` to ensure consistency across the network communication setup. The listener remains active, reading from the socket until it detects a CRLF (Carriage Return Line Feed), indicating the end of a command message. Commands are transmitted as JSON strings from the cockpit software. These strings are then unflattened and decoded to parse out three critical fields: 
* **Command**: Specifies the operation to be executed. 
* **Message Length**: The size of each message that follows in bits. 
* **Number of Messages**: The total number of messages to be processed in sequence. 

Based on the 'command' field extracted from the JSON string, the TCP loop employs a case structure to determine the appropriate action:
* **Buffered Reading**: For commands indicating multiple messages, the loop enters a for-loop, iterating 'number of messages' times. Each iteration reads 'message length' bits from the socket, ensuring all data following the JSON string is consumed correctly. This process prepares the system to accurately decode subsequent commands. 
* **Operational Execution**: For commands related to device control, the relevant bits are decoded to execute operations such as setting digital/analogue values or reinitializing systems.
* **Non-implemented Commands**: Commands not yet supported are acknowledged but do not trigger any system changes. 

If a malformed JSON string is detected (e.g., incorrect format, missing fields), the TCP listener will:
* **Cancel the Malformed JSON Error**: This prevents the system from pausing or logging an unnecessary error, maintaining operational continuity. 
* **Exit the Listening Loop**: Concluding that the connection has likely been aborted by the cockpit software, the system will cease current operations and revert to a state ready to accept a new connection. 

### Command 100: sendDigitals

### Command 200-206: sendAnalogues

### Command 301: abort

### Command 302-303: reInit and reInitHost

### Command 304: reInitFPGA

### Command 405: updateNrReps

### Command 406: sendStartStopIndexes

### Command 407: initProfile

### Command 408: triggerExperiment

### Command 409: flushFIFOs

### Command 410-411: writeDigitals and writeAnalogue

