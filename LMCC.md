The Local Mission Control Center (LMCC) is a website that displays the current mission status, logs for events from the MCP, and allows window events to be sent manually (mostly for dev, but was useful for test week as well)

## Procedures

<img width="1505" height="883" alt="image" src="https://github.com/user-attachments/assets/d1eb07c2-5240-40db-bee4-74068241f1e7" />

The LMCC has a window for displaying current procedures and allowing them to be sent to (opened on) the HoloLens.

## Biometrics
<img width="1506" height="884" alt="image" src="https://github.com/user-attachments/assets/141c1188-6c77-4f7a-b11b-7e900551b65f" />

The LMCC Biometrics page has tabs for the current biometrics of both of the EVs and their current ranges

## Camera feeds (unused in 2026)
This was from a few years ago when streaming camera feeds was a major part of the LMCC. 

## Event Log

<img width="1503" height="885" alt="image" src="https://github.com/user-attachments/assets/86b13f3d-dc2b-46c7-9961-ce3cf929e467" />

A log of the WebSocket events that have been received from the MCP. This is mostly a debug tool used for figuring out why stuff isn't working as expected and to figure out the part that is failing

## Map

<img width="1235" height="833" alt="image" src="https://github.com/user-attachments/assets/768f712b-2717-4000-adb3-db64f45397b7" />

This shows the dockyard map, and allows pins to be placed on it. Currently the pin functional does not work. It used to be synced to a central pin source, but when we reworked the HMD navigation we ended up getting rid of that source and never reimplemented either feature to make them compatible again. In a future year, it would probably be good to update this and make pins sync to the HoloLens.


