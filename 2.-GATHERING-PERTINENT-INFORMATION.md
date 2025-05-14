| SL.NO | Electronic parts used | Mechanical parts used    | Mechanism/working principle |
|-------|----------|---------------|-------------------|
| 1     |  ESP32   |   | Receive sensor signals and send commands to the motor.  |
| 2     |  Ultrasonic sensor   | ultrasonic sensor  | Reads water level and sends readings to ESP32.  | 
| 3     |  Soil moisture sensor   |  Soil moisture sensor | Reads moisture level in soil and sends readings to ESP32.   |
| 4     |   Dc motor  | Gears  | Receives signal from ESP32 and starts motor which will rotate the gear's.  |
| 4     |   Archimedes screw   | PVC pipe along with flexible pipe |  While gear's starts to rotate, the Archimedes screw rotates and pull the water up. |