# Quadruped Robot

Arduino-based quadruped robot with inverse kinematics, smooth motion control, and pre-programmed movements.

## 🚀 Features

- **Full Locomotion**: Forward, backward, turning movements
- **Expressive Gestures**: Hand wave, shake, body dance
- **Inverse Kinematics**: 3-DOF per leg with smooth interpolation
- **Non-blocking Control**: Timer-based servo updates at 20ms

## 📋 Hardware

**Components:**
- Arduino Uno (or compatible)
- 12x SG90 servos (3 per leg)
- External 5V power supply (~2A)
- Robot chassis

**Dimensions:** Coxa 55mm, Femur 77.5mm, Tibia 27.5mm, Body 71mm

**Pin Assignments:**
- Leg 0 (FR): Pins 2, 3, 4
- Leg 1 (FL): Pins 5, 6, 7
- Leg 2 (BR): Pins 8, 9, 10
- Leg 3 (BL): Pins 11, 12, 13

## 🛠️ Quick Start

1. Install FlexiTimer2 library from https://github.com/wimleers/flexitimer2
2. Open `src/quadruped_bot.ino` in Arduino IDE
3. Select board & port
4. Upload to Arduino
5. Watch the demo sequence!

## 🎮 Usage

Modify `loop()` to create custom sequences:

```cpp
step_forward(5);    // Walk forward
step_back(5);       // Walk backward
turn_left(5);       // Turn left
turn_right(5);      // Turn right
hand_wave(3);       // Wave front leg
hand_shake(3);      // Shake front leg
body_dance(10);     // Body dance
```

**Adjust speeds:**
- `spot_turn_speed = 4` - Turning
- `leg_move_speed = 8` - Leg lifting
- `body_move_speed = 3` - Body shifting
- `stand_seat_speed = 1` - Stand/sit

## 🧮 Technical

- **3-DOF IK**: Cartesian (x,y,z) → Polar (α,β,γ) conversion
- **Trot Gait**: Diagonal leg pairs for stable walking
- **Coordinate System**: X=left/right, Y=forward/back, Z=up/down
- **Serial Monitor**: 115200 baud for status messages

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| Servos not moving | Check 5V power supply & connections |
| Erratic movements | Calibrate servos, check mounting |
| Upload fails | Verify board/port, press reset during upload |
| Leg collisions | Adjust `x_offset`, `y_step` constants |

## 📝 License

Open source - modify and distribute freely.

**Happy building! 🤖**
