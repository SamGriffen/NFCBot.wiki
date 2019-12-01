# Writing to a Card
NFC tags can be written via the `write_card.ino` sketch. This sketch uses a serial interface, and should guide the user in writing a tag. It is important to note that the language used in this file is not quite accurate, as this can be used for writing a command *or* a number.

When prompted, the user can enter a string. This string is *exactly* what will be written to the card. So, in order to write a "Forward" command, simply enter "F" when prompted. In order to write a number, add the type prefix and value. For example, a 100cm card would require the data: "D100". Likewise, an angle would appear as "A90" for a 90 degree angle.

The prompts should ask for an NFC card when required, this card will be overridden, so make sure it is one you wish to write to.

# Data Format
NFC tag data *must* take the format: `[CHARACTER][NUMBER]`. The number component of the data is optional if it is a command card.

Some examples of valid cards:
- `F`  Forward command
- `L`  Left command
- `D50`  100cm distance card
- `A180`  180 degree angle