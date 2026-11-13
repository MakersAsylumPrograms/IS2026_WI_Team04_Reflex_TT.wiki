## DAY 4

**Code for ESP 32 Test: **
void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.println("================================");
  Serial.println("       REFLEXTT ESP32 TEST       ");
  Serial.println("================================");
}

void loop() {
  Serial.println("ESP32 is working!");
  delay(1000);
}

This code basically checks if the ESP32 is working by checking if theres a signal by printing the text on the serial monitor if it doesnt print its not working.

**Code To test if Servo is functional (Worked)(With ESP32):**
#include <ESP32Servo.h>

Servo feederServo;

void setup() {
  Serial.begin(115200);

  feederServo.attach(18);

  Serial.println("ReflexTT Servo Test Started");
}

void loop() {
  feederServo.write(0);
  Serial.println("Position: 0 degrees");
  delay(1000);

  feederServo.write(90);
  Serial.println("Position: 90 degrees");
  delay(1000);

  feederServo.write(180);
  Serial.println("Position: 180 degrees");
  delay(1000);
}

**This code basically turns the servo motor blade by 90 degrees every 1 second.**

**Code for test to see if OLED display is functional:**
#include <SPI.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

#define OLED_SCK 14
#define OLED_MOSI 13
#define OLED_DC 16
#define OLED_RESET 17
#define OLED_CS 5

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &SPI,
  OLED_DC,
  OLED_RESET,
  OLED_CS
);

void setup() {
  Serial.begin(115200);

  SPI.begin(OLED_SCK, -1, OLED_MOSI, OLED_CS);

  if (!display.begin(SSD1306_SWITCHCAPVCC)) {
    Serial.println("OLED not found!");
    while (true);
  }

  display.clearDisplay();

  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 5);
  display.println("REFLEXTT");

  display.setCursor(0, 25);
  display.println("OLED TEST");

  display.setCursor(0, 45);
  display.println("Display Working!");

  display.display();

  Serial.println("OLED test successful!");
}

void loop() {
}

**This code basically checks if the OLED display is working by printing text on the screen through the help of the ESP32.**


**Code to test if the arcade buttons are funtional:**const int buttonPin = 23;

void setup() {
  Serial.begin(115200);
  pinMode(buttonPin, INPUT_PULLUP);
}

void loop() {
  if (digitalRead(buttonPin) == LOW) {
    Serial.println("BUTTON PRESSED!");
    delay(200);
  }
}

**This code basically detects a signal whenever the button is pressed and sends the text to the serial monitor.**


# Day 4 – Sensor Testing and Troubleshooting

## Testing the IR Receivers

During Day 4, we focused on developing and troubleshooting the sensor system for our ReflexTT project. Our main aim was to get the sensors working with the ESP32 so that our machine could detect when a table-tennis ball interrupts a laser beam.

We initially worked with infrared (IR) receivers, specifically IR phototransistors. These sensors were intended to detect the light from our laser modules. We connected the sensors to the ESP32 and uploaded code to read their values through the Arduino IDE Serial Monitor.

However, the readings were not behaving as expected. The sensors were not showing the changes in light that we needed for reliable ball detection.

## Identifying the Wavelength Problem

While troubleshooting the sensors, we investigated whether the problem could be related to the type of light being used.

We realised that our IR phototransistors were designed to be sensitive to infrared light, whereas the laser modules we were using produced red light.

The PT333-3B phototransistor has peak sensitivity at approximately 940 nm, while our red laser operates at approximately 650 nm. This meant that the laser wavelength did not match the receiver's strongest sensitivity range.

This could have been one of the reasons why our sensors were not detecting the laser light properly. It also helped us understand that choosing electronic components is not just about checking whether they can be connected together; their technical specifications must also be compatible.

## Troubleshooting the Circuit

After identifying the possible wavelength mismatch, we continued checking our sensor circuit.

We considered several possible causes for the incorrect readings, including:
- Incorrect connections between the phototransistor and ESP32.
- Possible confusion between the collector and emitter pins.
- Incorrect connections involving the 10kΩ resistors.
- Insufficient response from the IR receiver to the red laser light.
- Problems with the power and ground connections.

This process helped us understand the importance of checking each connection individually instead of immediately assuming that a sensor was faulty.

## Switching to an LDR

To continue developing our detection system, we decided to experiment with a light-dependent resistor (LDR).

An LDR changes its resistance depending on the amount of light falling on it. This allows the ESP32 to measure changes in light using one of its analogue input pins.

We connected the LDR to GPIO34 of the ESP32 and used a 10kΩ resistor to create a voltage divider. This connection allowed the ESP32 to receive changing analogue values depending on the light detected by the LDR.

We then uploaded a basic testing programme and used the Serial Monitor to observe the readings. This allowed us to check how the sensor responded to changes in light.

## Developing the Ball Detection Programme

Once we had obtained readings from the LDR, we moved on to developing a more advanced programme for ReflexTT.

The programme was designed to perform several functions:

1. **Calibration:** The ESP32 first records the normal light level detected by the LDR.
2. **Detection:** It continuously checks the sensor readings for a significant change.
3. **Timing:** When the light level changes beyond a set threshold, the programme records the time using the ESP32's `micros()` function.
4. **Beam restoration:** When the normal light level returns, the programme records the ending time.
5. **Calculation:** It calculates how long the light was interrupted and uses this duration to estimate the ball's speed.

For the initial calculation, we used an approximate table-tennis ball diameter of 40 mm. The programme uses this measurement and the time taken for the ball to pass through the detection area to estimate its speed.

This was an important step because it moved our project beyond simply detecting light and towards using sensor readings to calculate useful information about the ball.

## Problems Faced

During the session, we encountered several technical challenges:

**1. IR receiver compatibility**

Our IR phototransistors were designed for infrared light, but our laser modules produced red light. The difference in wavelength may have affected detection.

**2. Incorrect sensor readings**

The readings from our original phototransistors were not behaving as expected, which meant we had to investigate the circuit and its connections.

**3. Understanding sensor connections**

We needed to check the phototransistor's collector and emitter connections, as well as the placement of the resistors.

**4. Finding an alternative sensor**

Since the original setup was not giving us the expected results, we decided to test an LDR as an alternative.

**5. Accuracy of speed measurement**

Although we developed an initial speed-calculation programme, the LDR may respond too slowly to detect a fast-moving table-tennis ball accurately. This means our timing method will need further testing and improvement.

## Skills and Learning Outcomes

During Day 4, we developed our understanding of infrared sensors, phototransistors and light-dependent resistors. We learned that sensor sensitivity depends on the wavelength of the light being detected and that component specifications must be considered when designing an electronic system.

We also gained practical experience with:
- Connecting sensors to an ESP32.
- Reading analogue values using `analogRead()`.
- Understanding voltage dividers and resistors.
- Troubleshooting electronic connections.
- Using the Arduino IDE Serial Monitor.
- Calibrating sensor readings.
- Measuring time using `micros()`.
- Writing programmes that detect changes in light.
- Using sensor data to estimate the speed of a moving object.

## Day 4 Summary

Overall, Day 4 was focused on sensor testing, troubleshooting and programming for our ReflexTT project. We initially worked with IR phototransistors but encountered problems with their readings. After investigating the issue, we identified a possible wavelength mismatch between the infrared receivers and our red laser modules.

To continue making progress, we switched to an LDR and connected it to the ESP32. We then developed a programme that could calibrate the sensor, detect changes in light, measure the interruption time and estimate the speed of a table-tennis ball.

This session helped us understand the importance of component compatibility and systematic troubleshooting. It also brought us closer to developing the ball-detection system required for ReflexTT.


