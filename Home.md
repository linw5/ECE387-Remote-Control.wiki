Welcome to the ECE387-Remote-Control wiki!
This project is using Rc(Remote-Control) to turn on and off three LEDs. You need an IRremote Library for this project.
These project will cost 
An Ardunio board $20
LEDs and wires $1
breadboard $5
Infrared (IR) Receiver $5
LG TV remote control $10
total cost $41

1. Detect the code of each bottom.
Use the detect_code and press the bottom on the Remote control. You will get the number like 20DF8877, then you change the hex number to Decimal number, you will get 551520375. it will be able to understand by ardunio.
2. Run the Rc code.
If you not using the LG TV remote control, you have to change the number on the code to make sure they are satisfied. (See the step 1).
3. Press the remote control
After you upload the code, when you press 1, the first LED will turn on and turn off when you press the number 4.
The second LED will turn on when number 2 is pressed and turn off when number 5 is pressed.
The third LED will turn on when the number 3 is pressed and turn off when the number 6 is pressed.

