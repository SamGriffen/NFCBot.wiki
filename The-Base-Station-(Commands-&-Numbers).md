## Overview
In order to program a command, both a command and a number must be combined. Once a valid pair has been scanned, the base station will transmit a command to the robot.

Commands and numbers are stored on seperate NFC tags, so in order to make the robot drive forwards 100cm the "Forwards" command must be scanned, as well as the "100cm" number. A more in depth explanation of how command data should be stored on NFC tags is given [here.](https://github.com/SamGriffen/NFCBot/wiki/Writing-NFC-Tags-(Writing-Method-&-Data-Structure))

The base station will indicate status via obnoxious beepig noises.

## Commands
Commands are made up of a single character. Some commands are stored to transmit to the robot, others execute immediately on the base station. Available commands are as follows:

- **F:** Forward, can be paired with a distance to make the robot move forwards.
- **B:** Backward, can be paired with a distance to make the robot move backwards.
- **L:** Turn left, can be paired with an angle.
- **R:** Turn right, can be paired with an angle.
- **C:** Clear, executes on the base station. Clears the currently saved command/number.

## Numbers
NFC tags can contain numbers in the following formats:

- **A:** Angle. This can be paired with an **L** or **R** command in order to make the robot turn a specific angle.
- **D:** Distance. This can be paired with an **F** or **B** command in order to make the robot move forwards or backwards.

## Reading Tags
When the base station reads a tag, it will give it's status in the form of obnoxious beeping noises. The beep sequences are as follows:

- **Read Failed:** High note, Low note.
- **Read Successful:** Two fast, high notes.
- **Invalid Command/Number Pair:** Two long, low notes.
- **Cleared Memory:** Three low beeps.
- **Command Sent:** Three notes, in ascending pitch.

## Adding Commands
A new command must be assigned a letter. This letter must then be added to the `commands` string on [line 25 of `base_station.ino`](https://github.com/SamGriffen/NFCBot/blob/7e16c728f3e6e106d9c916991dd63a1fde730e80/base_station/base_station.ino#L25) and on [line 22 of `robot.ino`.](https://github.com/SamGriffen/NFCBot/blob/7e16c728f3e6e106d9c916991dd63a1fde730e80/robot/robot.ino#L22)

Once added here, basestation logic can be defined in the [`processCard` method around about line 126.](https://github.com/SamGriffen/NFCBot/blob/7e16c728f3e6e106d9c916991dd63a1fde730e80/base_station/base_station.ino#L126), whereas robot logic can be defined in the [`runCommand` method around about line 69 in `robot.ino`.](https://github.com/SamGriffen/NFCBot/blob/7e16c728f3e6e106d9c916991dd63a1fde730e80/robot/robot.ino#L69)

