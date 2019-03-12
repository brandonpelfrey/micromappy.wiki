## Chassis
- Custom PCB doubles as chassis.
- All sensors/motors directly mount or screw with nuts into the PCB.

## Actuation
- Brushed DC motors. Exact models to consider are TBD
- Wheels are TBD.
- Cheap dual H bridge for fwd/rev on each motor. TBD (Not L239D, it requires 4.5v)

## Sensors
- Wheel Encoders (Odometry solution)
- 6 DOF Accelerometer/Gyroscope (Odometry solution)
- N simple IR LED+Phototransistor pairs. Like MicroMouse Half Size

## Compute
- ~$3 ESP32 (WiFi/BT + dual core @ 240 MHz, many peripherals)

## Power
- Can everything be ~3v?
  - Ubiquitous single cell LiPos.
  - Might be difficult to find motors at 3v..