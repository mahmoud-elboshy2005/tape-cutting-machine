
# 🎞️ Arduino-Based Tape Cutting Machine

This project is an automatic tape cutting machine built using an **Arduino Mega**.
It allows users to cut tape either by specifying a desired length or manually on demand.

## ⚙️ Hardware Used

* Arduino Mega
* Stepper motor (for tape rotation)
* Servo motor (for cutting mechanism)
* Dual 7 segment display (length display)
* Push buttons (length input & control)
* Breadboard
* Jumper wires

## 🔁 Operating Modes

### Automatic Mode

* The user sets the desired tape length using push buttons.
* The selected length is displayed on the 7 segment display.
* The machine automatically feeds and cuts a new tape segment when the previous one is removed.

### Manual Mode

* The user presses a button to cut a new tape segment.

## 🧠 How It Works

* Push buttons are used to enter and adjust the required tape length.
* The 7 segment display shows the selected length.
* The stepper motor rotates the tape by the required amount.
* The servo motor moves to cut the tape.
* A cutting mechanism is triggered based on the selected mode.

## 🚀 Notes

* Designed for educational and small workshop use.
* Easily extendable with sensors, LCDs, or enclosures.
