# Overview
The ARM Bar is a wearable input device designed to improve user interaction within the HoloLens environment. During UX testing, we found that users often interacted too slowly, struggled to reach menus positioned far away, and had difficulty using gesture-based controls while in awkward physical positions.

To address these challenges, we developed the ARM Bar, which consists of eight physical buttons connected to a Raspberry Pi 5. Button presses are transmitted to the HoloLens for processing, allowing users to interact with menus and features more quickly and reliably than with gestures alone.

The ARM Bar uses an Active Window system. A manager determines which menu the user is currently viewing and maps button functionality accordingly:

2 buttons provide consistent actions across all menus:
Close Window
Pin Window
4 buttons perform context-specific actions based on the active menu.
2 global buttons function independently of any menu:
Toggle AiA (Artificial Intelligence Assistant) On/Off
Close All Open Windows

Each menu includes visual indicators showing the function assigned to each button in the current context.

## Connectivity


### Bluetooth
The Raspberry Pi 5 communicates with the HoloLens via Bluetooth. Button press events are transmitted to the HoloLens, where they are interpreted and executed by the ARM Bar manager system. This is done by connecting to the IP address through the terminal
### Wifi

## Hardware
Components
Raspberry Pi 5
8 Physical Push Buttons
ARM Bar Mounting Assembly
Power Supply/Battery System
Bluetooth Communication Module (integrated with Raspberry Pi 5)
HoloLens Device
## Known Issues/Improvements
Known Issues
ARM Bar Disconnection

Occasional loss of connection between the ARM Bar and the HoloLens can interrupt user interaction and require reconnection.

Button Pin Configuration

Button pin assignments and initialization occasionally required adjustment to ensure reliable startup and operation.

TSS Connection Reliability

Communication with the TSS system may experience connectivity issues that affect protocol functionality.

AiA Transcription Reliability

Speech transcription services may occasionally produce inaccurate or delayed results.

Startup Reliability

Earlier versions of the ARM Bar required manual intervention during startup. This issue has since been addressed through improvements to the startup process.

Overheating issues

Improvements in the future:
ARM Bar Improvements 
Hardware and Mechanical
Material Upgrade - Thermoplastic Polyurethane (TPU) Flexible Filament
