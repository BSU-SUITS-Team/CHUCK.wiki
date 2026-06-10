# Overview
The Artificial Inelegance Assistant (AIA) is a virtual assistant that can open/close windows and read/relay biometric information
from the TSS to the user.

## Interaction
To get information and perform actions, it has tools in `context.py` and `aia_events.py` that let it fetch data from the TSS and send standard web socket events to the MCP. These are the same web socket events that the website uses to open and close windows. If the MCP is disconnected from the headset, than neither of these (or the current arm bar) will be able to control the windows.

## Voice
For voice interaction, there is a web socket event sent from the arm bar that toggles the laptop to start listening on the selected microphone. (For development, space on the laptop also works) This causes the agent to start recording, and when the recording is done, it uses whisper to transcribe the entire user request before relaying that to the model. 

The size of the whisper model is a tradeoff here. The larger models have much better accuracy, especially with background noise and/or wind, or other non-ideal conditions. But some of them can also dramatically increase the latency as well.

> Note: To get the audio to the laptop, we ended up using a wireless microphone connected to the laptop that had enough range to connect to it reliably from a good distance away.

## Model

We ended up using `Qwen3.6` as the model for the AIA with reasoning completely disabled. We found that this gave us the best degree of accuracy vs latency, but with the rate that AI models are changing, you will want to run more experiments in the year you are working on this challenge to find the best current model. (Assuming that the AIA is still part of the challenge)