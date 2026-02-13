# Conditional Statements - Problems

## Problem 001
Given a voltage reading, print "Under Voltage", "Nominal", or "Over Voltage".
(Nominal is between 3.0V and 3.3V inclusive.)

**Input:** `3.35`

**Output:** `Over Voltage`

**Solution:**
```python
voltage = float(input())
if voltage < 3.0:
    print("Under Voltage")
elif voltage <= 3.3:
    print("Nominal")
else:
    print("Over Voltage")
```

---

## Problem 002
Take an 8-bit register value and print if the **MSB** (most significant bit) is set or not.

**Input:** `0b10010010`

**Output:** `MSB set`

**Solution:**
```python
reg = int(input(), 2)  # or just input the decimal value
if reg & 0x80:  # Check bit 7 (MSB for 8-bit)
    print("MSB set")
else:
    print("MSB not set")
```

---

## Problem 003
Enter a temperature and print "Overheat" (>75°C), "Normal" (25-75°C), or "Low Temp" (<25°C).

**Input:** `18`

**Output:** `Low Temp`

**Solution:**
```python
temp = int(input())
if temp > 75:
    print("Overheat")
elif temp >= 25:
    print("Normal")
else:
    print("Low Temp")
```

---

## Problem 004
Given two pin logic levels (0 or 1), print the type of logic gate output if these were inputs to an AND, OR, and XOR gate.

**Input:** `1, 0`

**Output:** `AND: 0, OR: 1, XOR: 1`

**Solution:**
```python
a, b = map(int, input().split(','))
print(f"AND: {a & b}, OR: {a | b}, XOR: {a ^ b}")
```

---

## Problem 005
If a sensor value is outside the range 100–900, print "Sensor Fault". If within, print "Sensor OK".

**Input:** `950`

**Output:** `Sensor Fault`

**Solution:**
```python
value = int(input())
if 100 <= value <= 900:
    print("Sensor OK")
else:
    print("Sensor Fault")
```

---

## Problem 006
Take an error code (integer). Print "Critical" if code ≥1000, "Warning" if 100–999, and "Info" if <100.

**Input:** `230`

**Output:** `Warning`

**Solution:**
```python
code = int(input())
if code >= 1000:
    print("Critical")
elif code >= 100:
    print("Warning")
else:
    print("Info")
```

---

## Problem 007
Given three boolean flags: `power_on`, `overcurrent`, `overvoltage`, print:
- "System Safe" if only `power_on` is True.
- "Shut Down: Overcurrent" if `overcurrent` is True.
- "Shut Down: Overvoltage" if `overvoltage` is True.
- "Critical Failure" if both faults are True.

**Input:** `True, True, False`

**Output:** `Shut Down: Overcurrent`

**Solution:**
```python
power_on, overcurrent, overvoltage = True, True, False  # Example input

if overcurrent and overvoltage:
    print("Critical Failure")
elif overcurrent:
    print("Shut Down: Overcurrent")
elif overvoltage:
    print("Shut Down: Overvoltage")
elif power_on:
    print("System Safe")
```

---

## Problem 008
Given a digital input value (0–255), determine and print which of 4 quadrants it falls into:
- 0–63, 64–127, 128–191, 192–255

**Solution:**
```python
value = int(input())
if 0 <= value <= 63:
    print("Quadrant 1 (0-63)")
elif 64 <= value <= 127:
    print("Quadrant 2 (64-127)")
elif 128 <= value <= 191:
    print("Quadrant 3 (128-191)")
elif 192 <= value <= 255:
    print("Quadrant 4 (192-255)")
else:
    print("Out of range")
```

---

## Problem 009
Enter a signal frequency (Hz). Print "Low Band" (<1000), "Mid Band" (1000–9999), "High Band" (10000–99999), or "Out of Range".

**Input:** `8000`

**Output:** `Mid Band`

**Solution:**
```python
freq = int(input())
if freq < 1000:
    print("Low Band")
elif freq < 10000:
    print("Mid Band")
elif freq < 100000:
    print("High Band")
else:
    print("Out of Range")
```

---

## Problem 010
Given three sensor readings, print "Majority High" if at least two readings are above a threshold (e.g., 50), otherwise "Majority Low".

**Input:** `40, 65, 70`

**Output:** `Majority High`

**Solution:**
```python
a, b, c = map(int, input().split(','))
threshold = 50
count = sum([a > threshold, b > threshold, c > threshold])
if count >= 2:
    print("Majority High")
else:
    print("Majority Low")
```

---

## Problem 011
Enter a 16-bit value and print if parity (number of 1s) is even or odd.

**Input:** `0xAAAA`

**Output:** `Parity: Even`

**Solution:**
```python
value = int(input(), 16)  # Input as hex
ones = bin(value).count('1')
if ones % 2 == 0:
    print("Parity: Even")
else:
    print("Parity: Odd")
```

---

## Problem 012
Given a voltage and current reading, print "Power OK" if both are in safe ranges, otherwise print specific error:
- Voltage out of 3.0–3.3V: "Voltage Error"
- Current out of 10–500mA: "Current Error"
- Both out: "Power Error"

**Solution:**
```python
voltage = float(input("Voltage: "))
current = float(input("Current (mA): "))

voltage_ok = 3.0 <= voltage <= 3.3
current_ok = 10 <= current <= 500

if voltage_ok and current_ok:
    print("Power OK")
elif not voltage_ok and not current_ok:
    print("Power Error")
elif not voltage_ok:
    print("Voltage Error")
else:
    print("Current Error")
```

---

## Problem 013
Given the status of three LEDs (on/off as 1/0), print which LEDs are ON. If all are off, print "All LEDs off".

**Input:** `0, 1, 0`

**Output:** `LED2 ON`

**Solution:**
```python
led1, led2, led3 = map(int, input().split(','))

on_leds = []
if led1:
    on_leds.append("LED1")
if led2:
    on_leds.append("LED2")
if led3:
    on_leds.append("LED3")

if on_leds:
    print(", ".join(on_leds) + " ON")
else:
    print("All LEDs off")
```

---

## Problem 014
Accept a device mode value:
- 0: "Standby"
- 1: "Active"
- 2: "Fault"
- Any other: "Unknown mode"

**Solution:**
```python
mode = int(input())

if mode == 0:
    print("Standby")
elif mode == 1:
    print("Active")
elif mode == 2:
    print("Fault")
else:
    print("Unknown mode")
```

---

## Problem 015
Enter two analog readings. Print "Match" if they are within 5 units of each other, "No Match" otherwise.

**Input:** `98, 101`

**Output:** `Match`

**Solution:**
```python
a, b = map(int, input().split(','))
if abs(a - b) <= 5:
    print("Match")
else:
    print("No Match")
```
