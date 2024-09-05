## Programming the ATtiny85

### Components Needed for Programming
- Arduino UNO (used as a programmer)
- ATtiny85 microcontroller
- Push Buttons
- Breadboard
- 10µF Capacitor
- Jumper wires

> [!NOTE]
> The Arduino UNO is only used as a programmer for the ATtiny85 chip and is not part of the final project.

### Setup for Flashing the ATtiny85

To flash the ATtiny85 with your code, follow these steps:

1. **Prepare the Arduino IDE:**
   - Install the necessary board definitions for ATtiny85 in your Arduino IDE.
   - Select the appropriate board and programmer settings.

2. **Connect the Components:**
   Use the following diagram to connect your ATtiny85 to the Arduino UNO:

   <img src="https://github.com/SahilRaut/ATtiny85-Gift-Box/assets/66782904/1eb3010b-ce1f-47c8-b5bd-f3fac7fa5f58" width="700" alt="ATtiny85 Gift Box"> 

   Please make sure all connections are secure and match the diagram.

3. **Circuit pins in:**
   - The 10µF capacitor is connected between RESET and GND on the Arduino UNO.
   - ATtiny85 pins are connected to the Arduino as follows:
     - Pin 1 (RESET) → Arduino Pin 10
     - Pin 4 (GND) → Arduino GND
     - Pin 5 (MOSI) → Arduino Pin 11
     - Pin 6 (MISO) → Arduino Pin 12
     - Pin 7 (SCK) → Arduino Pin 13
     - Pin 8 (VCC) → Arduino 5V

4. **Flashing Process:**
   - Open your sketch in the Arduino IDE.
   - Select the correct board (ATtiny85) and programmer (Arduino as ISP) from the Tools menu.
   - Click on "Sketch" → "Upload Using Programmer" to flash the ATtiny85.

   ![Arduino IDE Settings](https://github.com/user-attachments/assets/903c1586-d647-488a-a7ab-f914e6605412)

5. **Verification:**
   - Once the upload is complete, you should see a "Done uploading" message in the Arduino IDE.
   - The ATtiny85 is now programmed and ready to be used in your project.

For more detailed instructions on flashing the ATtiny85, including troubleshooting tips, [click here](https://github.com/SahilRaut/ATtiny85-Gift-Box/wiki/Flashing-the-Atiny85).

[... rest of the content ...]



