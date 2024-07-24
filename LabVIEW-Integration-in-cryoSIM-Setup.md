# Overview
In our cyroSIM setup, the LabVIEW Virtual Instrument (VI) is pivotal in bridging communication between the Microscope Cockpit GUI and the hardware components. Specifically, it interacts with the NI cRIO 9048 FPGA module chassis that holds two analogue I/O modules. These modules are essential for controlling the fiber optic components critical for microscopic imaging and manipulation.

The LabVIEW VI establishes a dynamic and stable communication link that facilitates data exchange between the cockpit software and the FPGA. This setup allows users to control FPGA analogue outputs through the GUI, ensuring the software remains synchronously updated with the FPGA's operational status, including output values and any error states.

LabVIEW Project View: 

![image](https://github.com/user-attachments/assets/b1fdf8ab-d4f9-4d33-af57-8870cd3a034c) 
![image_comment](https://github.com/user-attachments/assets/0b4b1a12-1039-4f96-a00b-d1c8e9955728)

9048 main Front Panel (Host VI):
![image](https://github.com/user-attachments/assets/afdcc74b-06e4-4a67-9c1b-01d3e99800ff)

9048 main Block Diagram (Host VI):
![9048__maind](https://github.com/user-attachments/assets/66cdd820-03a2-46e6-9482-24fcf898d3c3)

9048 main Block Diagram with marked sections (Host VI):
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

The `9048_main.vi` (Host VI) continuously polls the state of each line, transmitting this data back to the cockpit software via UDP. This ensures the GUI reflects the real-time status of each component accurately. The analogue modules are controlled through the FPGA target VI, which utilizes a suite of subVIs for direct voltage controls and predefined voltage settings. These components work together to ensure that the system's operations are both reliable and highly responsive to user inputs. The following sections aim to explain what each loop and section does, in a fairly detailed fashion.

# TCP Communication: Receiving and Acknowledging Commands 
![9048__main_TCP_loop](https://github.com/user-attachments/assets/92859c05-9e60-4798-a075-b75d50be0c8c)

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

## Command 100: sendDigitals
![9048__maind2](https://github.com/user-attachments/assets/e6beedde-1e84-440e-a8ea-9fb5e19a6450)

Action.ctl:

![image](https://github.com/user-attachments/assets/aa09e2af-ba62-496f-9c2d-75e1bb79b4fe)

The `sendDigitals` command is initiated by the cockpit software to manage the transfer of digital action tables, which coordinate the control of digital outputs such as laser toggles. Each entry in the action table consists of a timestamp and a corresponding value (see Action.ctl above). 

**Data Representation and Transformation:** 
* Although there are four active digital lines, the digital states are represented as a single unsigned integer. For example, a digital state of `1111`, indicating all lasers are active, is stored as `15` in decimal form within LabVIEW.
* The `ni_cRIO.py` script on the cockpit side handles the conversion of these states. For instance, if a command turns off the second laser (from `1111` to `1011`), the binary representation `1111` is toggled to `1011`, which corresponds to the decimal value `11`. 
* The LabVIEW VI is designed to receive and store this decimal value directly, without needing to manage bit toggling itself. 

**Handling the `sendDigitals` Command:** 
* Upon receipt of the `sendDigitals` command, the Host VI initializes two arrays: 
1. **Transfer Array**: Used to transmit the digital action table to the corresponding FPGA target memory via a dedicated FIFO (First-In, First-Out) queue. 
2. **Display Array**: Used for visualizing the received digital action table on the front panel under the 'Action Tables & Experiment Logging' section. 
* The command sequence reads each action encoded as an unsigned long (64 bits) and appends it to the transfer array. 
* For display purposes, each encoded action is split into two unsigned integers (32 bits each): the timestamp (leading) and the value (following). This encoding method ensures that the digital action table is interpretable both by the system and by operators observing the front panel. 

**Data Transfer and Triggering Mechanism:** 
* Rather than continuously polling the FIFO for data, the FPGA target VI waits for a boolean flag `Load Actions Digitals` to be set to true. This flag, controlled by the Host VI, signals when data transfer from the cockpit software is complete and the FPGA target should begin reading from the FIFO. 
* After all data has been read from the FIFO, the FPGA target resets the flag to false. This mechanism not only ensures efficient data handling but also provides the Host VI with real-time status on whether the FPGA target has completed reading actions and is ready to trigger the experiment. 

This implementation strategy enhances the system's responsiveness and efficiency, crucial for operations requiring rapid execution and precise timing.

## Command 200-206: sendAnalogues
![9048__maind3](https://github.com/user-attachments/assets/99acd056-3bf5-4390-a1f2-899248ab4591)

![9048__maind6](https://github.com/user-attachments/assets/6e1dbe4b-83ae-419e-9403-88f3809cdd79)

The `sendAnalogues` command set mirrors the functionality of the `sendDigitals` command but is tailored for analogue lines 0-2. Each of these lines possesses its own dedicated FIFO (First-In, First-Out) queue and a corresponding load action flag, facilitating independent control and data handling for each line.

**Special Handling for Analogue Lines 3-6:**
* Unlike lines 0-2, analogue lines 3-6 do not utilize individual FIFOs or load action flags. These lines are specifically used to set the power levels for lasers at the outset of an experiment.
* The process for these lines is streamlined to enhance efficiency; the encoded actions are simply parsed, and the values are directly set on the respective lines without additional queuing or flagging mechanisms.

This delineation between analogue lines ensures that those requiring frequent adjustments (lines 0-2) receive rapid and responsive handling through their own queues, while the power settings for lasers (lines 3-6), which typically remain constant throughout an experiment, are set more straightforwardly without the overhead of queuing mechanisms.

## Command 301: abort
![9048__maind9](https://github.com/user-attachments/assets/de751c8d-c9ef-4771-a075-0c1a3d41dc9e)

## Command 302-303: reInit and reInitHost
![9048__maind10](https://github.com/user-attachments/assets/c3526dd8-3a96-41e4-99e7-b4716d637000)
![9048__maind11](https://github.com/user-attachments/assets/f09f6572-3574-4b35-8399-94d1d9e92442)

The `reInit` and `reInitHost` commands are not currently implemented in our control system due to their non-essential status for our operational needs. We primarily rely on the `reInitFPGA` (Command 304) for reinitializing the FPGA target, which resets various control variables to their default states, ensuring the system operates from a known baseline.

**Understanding the Non-Implementation**:

* **Command 302: `reInit`**: This command would theoretically restart the entire Host VI. If implemented, it should initiate a top-level while loop that controls the main execution. Upon activation, this command should ensure that all nested loops within the Host VI are properly terminated, allowing the outermost while loop to commence a fresh iteration. This complete restart is comprehensive, affecting all components managed by the Host VI.

* **Command 303: `reInitHost`**: This command, if implemented, would be designed to reset only the host-specific settings without affecting the FPGA target. The primary focus would be to reset host-side control variables to their default settings. Care must be taken not to alter any FPGA reference indicators or other sensitive variables that could disrupt the ongoing linkage or communication with the FPGA target. Incorrect handling of such variables might lead to system instability or operational errors.

**Implementation Considerations**:

For both commands, careful planning and implementation are crucial to ensure that they do not inadvertently disrupt other system components or lead to unforeseen issues. Each command requires clear delineation of its scope and impact, particularly in systems where host and FPGA interactions are tightly coupled. The implementation should include:

* **Safety Checks**: To prevent system crashes or data corruption, thorough checks and balances should be incorporated.
* **Variable Handling**: Special attention must be paid to how variables are reset and ensure that they do not interfere with ongoing processes or states that should remain unchanged.
* **Loop Management**: Proper management of loop exits and reentries to prevent deadlocks or infinite loops.

Due to these complexities and the sufficient functionality provided by `reInitFPGA`, the decision to omit `reInit` and `reInitHost` was made to streamline system management and maintain stability.

## Command 304: reInitFPGA
![9048__maind12](https://github.com/user-attachments/assets/50235aa9-a5dd-45f8-b553-56c6c9724ac0)

The `reInitFPGA` command is designed to comprehensively reinitialize the FPGA target VI, resetting several key variables to their default states to ensure the system starts from a known good configuration. This command is crucial for maintaining system reliability and recovering from errors or unexpected states during experiments.

**Detailed Variable Resets**:

* **FPGA Tick Reset to True**: This action resets the tick counter within the FPGA to zero, effectively restarting the timing mechanism crucial for synchronized operations.
* **Flush FIFO**: Executes a flush operation on the FIFO queue, clearing all pending actions and data to prevent carryover from previous operations.
* **Load Actions Flag to False**: Halts the loading of new actions into the FPGA, ensuring that no new commands are processed until explicitly restarted.
* **Abort to False**: Resets the abort flag, allowing the target VI to continue execution without interruption.
* **Set Analogue Flags to False**: Resets flags associated with analogue controls, helping to stabilize input handling after changes.
* **Trigger Experiment Flag to False**: Ensures that no experiments are inadvertently started until all settings are confirmed and re-enabled.
* **Status Code to 0**: Resets the system status code to zero, indicating no errors or issues, providing a clear indicator for system health monitoring.
* **Addr Analogue and Digitals to 0**: Clears all memory addresses associated with action storage, ensuring that old or residual commands are wiped clean.
* **Num of Actions to 0**: Clears the count of valid remaining actions, preventing any leftover or incomplete sequences from executing.

After all these actions are completed, the command will perform a flush FIFO routine by first stopping all FIFO transfers and then setting the flush FIFO flag to true. This triggers the cleanup of any residual data in the FIFO on the target VI side.

**Consultation for Further Details**:

For a deeper understanding of how these resets impact the operations and stability of the FPGA target VI, it is recommended to consult the documentation specific to the target VI. This documentation will provide insights into the integral role each variable plays in the operational logic of the system, ensuring that users and technicians can effectively manage and troubleshoot the system as needed.

This command is essential for scenarios requiring a fresh start or recovery from complex errors, ensuring that the FPGA target VI operates consistently and predictably post-reinitialization.

## Command 405: updateNrReps
![9048__maind13](https://github.com/user-attachments/assets/1f057218-c7ee-4c9f-9f6c-e04671d8f765)

## Command 406: sendStartStopIndexes
![9048__maind14](https://github.com/user-attachments/assets/c23a1631-5641-4d14-b756-28e8ea0a7a94)

## Command 407: initProfile
![9048__maind15](https://github.com/user-attachments/assets/a9346c3c-58d9-4ee3-bbdf-e9a9ed8495b1)

## Command 408: triggerExperiment
![9048__maind16](https://github.com/user-attachments/assets/f2454ea7-12df-46b1-9712-b0f186f75cc0)

## Command 409: flushFIFOs
![9048__maind17](https://github.com/user-attachments/assets/a3d6b632-4a19-45a4-bd2f-ef335109c247)

## Command 410-411: writeDigitals and writeAnalogue
![9048__maind18](https://github.com/user-attachments/assets/3e0b60c9-aa27-4541-a8fc-7a1b74424059)
![9048__maind19](https://github.com/user-attachments/assets/e94d17b6-b6dd-42fe-a7b8-eda70efe2a03)

