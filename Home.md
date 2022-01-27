# Welcome to the Oscup wiki!
### In this section we will treat about what OSCUP is capable to do, what is the main objective of OSCUP and which could be the future workflow for new functionality integrations

## OSCUP's Objective
OSCUP wants to be not only an open source UART protocol, it needs to be simple to use and must let the user choose most of the communication parameters (i.e. port, baudrate, commands, IDs, etc...). This is what custom means.

The basics of a UART communication are
- _**Initialization**_: where the communication parameters are defined and initialized
-_**Packet definition**_: where the message structure is defined
- **_Write & Read functions_**: for sharing data

### Initialization
Inside initialization functions it is decided how the communication will take place. When the code flow reaches this point, all of the UART setting parameters must be defined. In these function there are calls to low level APIs for UART initialization (check Espressif UART API)

### Packet definition
With the aim of being customizable, OSCUP needs a packet which contains most of the feature that a communication could need. In OSCUP packet are implemented:
 - ID: identifies the packet sender
 - COMMAND: a custom uint8_t command, it is the user to decide what to do with this number (i.e. 0x01 --> light on; 0x02 --> light off)
 - LENGTH: contains the numerical length of the packet
 - PAYLOAD: OSCUP uses a fixed payload of 40 bytes
 - CRC: the CRC is calculated over all the packet, not only on payload


### Communication
This section can be customized and modified by us more than the previous one. The aim here is to share data, without errors inside messages and possibly without loosing packets. Communication must be efficient.
Here too we use low level APIs to send and receive data, but it is possible to add a lot of feature. OSCUP sends and receive messages managing ACK and NACK so, if a packet get lost, the write function will send again another identical packet. Packet are sent again also if the receiver sees that the message that has arrived contains an error. By checking the CRC OSCUP is able to detect errors, and will try to send the packet again

## Future implementations
### New features to add
 - Cryptography: for message encription