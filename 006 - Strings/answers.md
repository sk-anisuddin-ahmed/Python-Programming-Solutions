# Strings - Challenges

## Problem 001
**Count Number of Kernel Panics and Oops**

*Description:* Given a string containing kernel logs, count how many times "kernel panic" and "Oops" appear (case-insensitive).

**Sample Input:**
```python
log = """
[12345.67] kernel panic - not syncing: Fatal exception
[12345.89] Oops: 0002 [#1] SMP
[12346.00] kernel panic - not syncing: Fatal exception
[12346.13] Oops: 0003 [#2] SMP
"""
```

**Expected Output:**
Kernel panic count: 2
Oops count: 2

**Solution:**
```python
log = """
[12345.67] kernel panic - not syncing: Fatal exception
[12345.89] Oops: 0002 [#1] SMP
[12346.00] kernel panic - not syncing: Fatal exception
[12346.13] Oops: 0003 [#2] SMP
"""

log_lower = log.lower()
panic_count = log_lower.count("kernel panic")
oops_count = log_lower.count("oops")

print(f"Kernel panic count: {panic_count}")
print(f"Oops count: {oops_count}")
```

---

## Problem 002
**Extract All Lines Containing WARNING With Timestamps**

*Description:* From a multiline log string, print all lines that include the word "WARNING" (case-insensitive), including their timestamps.

**Sample Input:**
```python
log = """
[100.123] INFO: Booting Linux
[100.456] WARNING: Low memory detected
[101.000] WARNING: CPU load high
[101.555] INFO: Boot complete
"""
```

**Expected Output:**
[100.456] WARNING: Low memory detected
[101.000] WARNING: CPU load high

**Solution:**
```python
log = """
[100.123] INFO: Booting Linux
[100.456] WARNING: Low memory detected
[101.000] WARNING: CPU load high
[101.555] INFO: Boot complete
"""

for line in log.strip().split('\n'):
    if 'warning' in line.lower():
        print(line)
```

---

## Problem 003
**Top 3 Most Frequent Error Keywords**

*Description:* Given a kernel log string, count the most frequent error keywords: "fail", "error", "timeout", "panic" (case-insensitive). Show the top 3 with their counts.

**Sample Input:**
```python
log = """
[1.11] ERROR: device failed to start
[1.12] ERROR: timeout waiting for response
[1.13] WARNING: low battery
[1.14] PANIC: unrecoverable error
[1.15] device fail detected
[1.16] timeout on bus
"""
```

**Expected Output:**
error: 3
fail: 2
timeout: 2

**Solution:**
```python
log = """
[1.11] ERROR: device failed to start
[1.12] ERROR: timeout waiting for response
[1.13] WARNING: low battery
[1.14] PANIC: unrecoverable error
[1.15] device fail detected
[1.16] timeout on bus
"""

keywords = ["fail", "error", "timeout", "panic"]
log_lower = log.lower()

counts = {}
for keyword in keywords:
    counts[keyword] = log_lower.count(keyword)

# Sort by count descending and get top 3
sorted_counts = sorted(counts.items(), key=lambda x: x[1], reverse=True)
for keyword, count in sorted_counts[:3]:
    print(f"{keyword}: {count}")
```

---

## Problem 004
**Print All Plug/Unplug USB Events**

*Description:* Print all lines that indicate a USB device was plugged in or unplugged (look for "USB disconnect" or "new full-speed USB device" in the log lines).

**Sample Input:**
```python
log = """
[22.1] usb 1-1: USB disconnect, device number 2
[22.3] usb 1-1: new full-speed USB device number 3 using xhci_hcd
[22.5] usb 2-1: reset high-speed USB device number 4 using ehci-pci
"""
```

**Expected Output:**
[22.1] usb 1-1: USB disconnect, device number 2
[22.3] usb 1-1: new full-speed USB device number 3 using xhci_hcd

**Solution:**
```python
log = """
[22.1] usb 1-1: USB disconnect, device number 2
[22.3] usb 1-1: new full-speed USB device number 3 using xhci_hcd
[22.5] usb 2-1: reset high-speed USB device number 4 using ehci-pci
"""

for line in log.strip().split('\n'):
    line_lower = line.lower()
    if 'usb disconnect' in line_lower or 'new full-speed usb device' in line_lower:
        print(line)
```

---

## Problem 005
**Highlight All Error Lines and Show Context**

*Description:* For each line containing "error" (case-insensitive), print that line plus the previous and next line for context.

**Sample Input:**
```python
log = """
[10.00] Starting system
[10.05] Initializing drivers
[10.10] ERROR: Device not found
[10.15] Trying next device
[10.20] ERROR: Timeout waiting for response
[10.25] Reboot recommended
"""
```

**Expected Output:**
[10.05] Initializing drivers
[10.10] ERROR: Device not found
[10.15] Trying next device

[10.15] Trying next device
[10.20] ERROR: Timeout waiting for response
[10.25] Reboot recommended

**Solution:**
```python
log = """
[10.00] Starting system
[10.05] Initializing drivers
[10.10] ERROR: Device not found
[10.15] Trying next device
[10.20] ERROR: Timeout waiting for response
[10.25] Reboot recommended
"""

lines = log.strip().split('\n')

for i, line in enumerate(lines):
    if 'error' in line.lower():
        # Print previous line if exists
        if i > 0:
            print(lines[i - 1])
        # Print current line
        print(line)
        # Print next line if exists
        if i < len(lines) - 1:
            print(lines[i + 1])
        print()  # Empty line between contexts
```
