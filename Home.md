#  FRC Team 9313 - Python Naming Conventions 

##  General Rules
- **Variables & Functions:** `snake_case`
- **Constants:** `UPPER_CASE`
- **Classes:** `PascalCase`
- **Files & Folders:** `snake_case.py` and lowercase

## 📁 Folder Structure

`/robot`
    `/commands`
    `/subsystems`
    `/utils`
    `/vision`
    `/constants`

## 📝 Example Naming Conventions
```python
`# Variables`
`motor_speed = 0.75`
`is_enabled = True`

`# Constants`
`MAX_SPEED = 1.0`

`# Functions`
`def set_motor_speed(speed):`
    `self.motor.set(speed)`

`# Classes`
`class Drivetrain(SubsystemBase):`
    `pass`
