This wiki page explains how to use the Quansheng UV-K5 radio, when programmed with the RescueOps firmware according to the instructions on [this page](Programming-the-radio).

## Overview

> Note: ● long button push, ○ short button push

![K5_desc](https://github.com/user-attachments/assets/9df00eb7-8da4-4d9d-a50f-4b773738ebe9)

| Action | Howto |
| :---   | :---  |
| Charge battery | Insert the radio in the desktop cradle, or plug it into a 5 Volts USB-C charger.|
| Change channel | Either ○ push the `^` and `v` buttons, or set the channel number with the ○ keyboard buttons.|
| Lock keyboard  | ● long push the `F # 🗝` button of the keyboard. |
| Flashlight     | ○ short push  the lateral `F1` button to cycle between flashlight states. |
| Boost TX power | ● long push the lateral `F1` button to *temporarily* rise the radio transmitting power to the 5W maximum. After channel change, the setting is reset to the default. |
| Set direct TX      | If a repeated channel is selected, a `-` or a `+` symbol is displayed under the channel name. If you need to bypass the repeater and have a direct communication, ● long push the lateral `F2` button to *temporarily* set a direct communication without repeater on the selected channel. A `D` symbol appears under the channel name. After channel change, the setting is reset to the default. |
| Set single or dual RX | ● long push the `M` button to set the radio to *single* or *dual* reception mode. |
| Swap TX channel | ● long push the `2 A/B` button of the keyboard to swap the transmitting channel. |

## Single RX mode

In single reception mode, the radio receives only the communications from the channel that is shown on the screen.

If you ○ push the `PTT` button, the radio transmits to that same channel.

![K5_single_RX_desc](https://github.com/user-attachments/assets/ca3fc7e5-847f-492f-8883-c242449117ac)

## Dual RX mode

In dual reception mode, two channels are shown on the screen. The radio receives the communications from both channels.

If you ○ push the `PTT` button, the radio transmits to the selected channel that shows the `►` symbol. You can select the other channel, by ● long pushing the `2 A/B` button of the keyboard. 

![K5_dual_RX_desc](https://github.com/user-attachments/assets/5065ce57-b3d0-4b51-9edf-3640febc57cc)

## Battery power saving

After 30 minutes of inactivity the radio enters powersave mode. The screen blinks for 10 seconds, then it is switched off. During powersave mode the red led is blinking, and the radio listens for incoming communications every 2 seconds.

When you push any button or receive an incoming communication, the radio exits the powersave mode.