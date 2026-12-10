# Experiment-Design-and-Implementation-of-a-Water-Level-Indicator-Using-STM32
# Aim
To design and implement a Water Level Indicator using STM32 Nucleo-L031K6 that measures the water level using an analog input and displays the water level as LOW, MEDIUM, or HIGH on the Wokwi Serial Monitor.

# Components Required
STM32 Nucleo-L031K6
Potentiometer to simulate the water-level sensor
Wokwi Simulator
Virtual Serial Monitor
Connecting wires
# Theory
A Water Level Indicator is used to monitor the amount of water present in a tank.

In this experiment, a potentiometer is used in Wokwi to simulate the output of a water-level sensor. The potentiometer produces an analog voltage between 0 V and 3.3 V.

The analog signal is connected to the PA0 ADC input of the STM32 Nucleo-L031K6.

The STM32 contains a 12-bit Analog-to-Digital Converter (ADC). Therefore, the analog input voltage is converted into a digital value between:

0 → Minimum water level
4095 → Maximum water level
The ADC value is converted into a percentage, and the water level is classified as:

LOW
MEDIUM
HIGH
The water-level information is displayed on the Wokwi Serial Monitor using UART communication.

Pin Configuration
Component	STM32 Pin	Function
Potentiometer SIG	PA0	ADC input
Potentiometer VCC	3.3V	Power supply
Potentiometer GND	GND	Ground
USART2 TX	PA2	Serial data transmission
USART2 RX	PA15	Serial data reception
Block Diagram
       Potentiometer
   (Water Level Sensor)
          │
          │ Analog Signal
          ▼
       PA0 / ADC
          │
          ▼
+-----------------------+
| STM32 Nucleo-L031K6   |
|                       |
| ADC Conversion        |
|        ↓              |
| Water Level %         |
|        ↓              |
| LOW / MEDIUM / HIGH   |
+-----------+-----------+
            │
            │ USART2
            ▼
      Serial Monitor
            │
            ▼
   Water Level Display
Water Level Classification
Water Level	Percentage	Indication
Low	0–30%	LOW
Medium	31–70%	MEDIUM
High	71–100%	HIGH
Algorithm
Start the program.
Initialize the STM32 HAL library.
Configure the system clock.
Configure PA0 as an analog input.
Initialize ADC1.
Initialize USART2 for serial communication.
Read the analog value from the potentiometer.
Convert the ADC reading into water-level percentage.
Compare the percentage with predefined limits.
If the water level is less than or equal to 30%, display LOW.
If the water level is between 31% and 70%, display MEDIUM.
If the water level is greater than 70%, display HIGH.
Display the ADC value, water-level percentage, and status on the Serial Monitor.
Wait for one second.
Repeat continuously.
Program
Circuit Connections
Potentiometer
Potentiometer Pin	STM32 Connection
VCC	3.3V
GND	GND
SIG / Middle Pin	PA0
# Circuit Diagram
              Potentiometer
         (Water Level Sensor)
        +--------------------+
3.3V ---| VCC                |
GND  ---| GND                |
        | SIG                 |
        +--+-----------------+
           |
           |
          PA0
           |
           v
+---------------------------+
| STM32 Nucleo-L031K6       |
|                           |
| PA0  -> ADC Input         |
|                           |
| PA2  -> USART2 TX         |
| PA15 -> USART2 RX         |
+-------------+-------------+
              |
              | UART
              v
       Wokwi Serial Monitor
# Procedure
Open Wokwi.
Select the STM32 Nucleo-L031K6 board.
Add a potentiometer.
Connect the potentiometer VCC pin to 3.3V.
Connect the potentiometer GND pin to GND.
Connect the potentiometer SIG pin to PA0.
Enter the STM32 HAL program.
Compile the program.
Start the simulation.
Open the Serial Monitor.
Rotate the potentiometer to simulate different water levels.
Observe the ADC value, water-level percentage, and water-level status.
Expected Output
Low Water Level
ADC Value: 800
Water Level: 19%
Status: LOW
Medium Water Level
ADC Value: 2200
Water Level: 53%
Status: MEDIUM
High Water Level
ADC Value: 3500
Water Level: 85%
Status: HIGH
image
Working
The potentiometer produces an analog voltage that represents the water level in the tank.

The STM32 reads this analog voltage through the PA0 ADC input. Since the ADC has a 12-bit resolution, the analog signal is converted into a digital value between 0 and 4095.

The ADC value is converted into water-level percentage using:

Water Level (%) = (ADC Value × 100) / 4095

The STM32 then classifies the water level as:

0–30% → LOW
31–70% → MEDIUM
71–100% → HIGH
The ADC value, percentage, and water-level status are transmitted through USART2 and displayed on the Wokwi Serial Monitor.

# Result
Thus, the Water Level Indicator using STM32 Nucleo-L031K6 was designed and implemented successfully. The water level was measured using the ADC and displayed as LOW, MEDIUM, or HIGH on the Wokwi Serial Monitor.
