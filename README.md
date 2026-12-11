404: Not Found
https://github.com/Blooket-haker/mynewcode
[★ Sebastian Sage Selector Test ★]

# The Legend of Zelda: Tears of the Kingdom (US)
# TID: 0100F2C0115B6000
# BID: 168DD518D925C7A3

# Controls:
# D-Pad Down + A + Right Stick Click (R3)
# Button Mask: 00008021

[ Trigger: L + D-Pad Down]

80000000 00008040
# Controls:
# D-Pad Down + A + Right Stick Click (R3)
# Button Mask: 00008021

# Main Trigger Check
80000000 00008040

# === TEST FLAG ===
# Writes a test value when trigger is active
040E0000 00D8BF90 00000099

# === SAGE SELECTOR TEST ===

[Trigger: L + D-Pad Down]

040E0000 006AB0C8 00000000   # Tulin
040E0000 008B7024 00000001   # Yunobo
040E0000 00A78658 00000002   # Sidon
040E0000 007E3F18 00000003   # Riju
040E0000 00D8BF90 00000004   # Mineru

20000000

[Select Tulin - Sage of Wind]

80000000 00008021
040E0000 0286DE8C 00000000
20000000


[Select Yunobo - Sage of Fire]

80000000 00008021
040E0000 0286DE88 00000001
20000000


[Select Sidon - Sage of Water]

80000000 00008021
040E0000 0286DE84 00000002
20000000


[Select Riju - Sage of Lightning]

80000000 00008021
040E0000 0286DE80 00000003
20000000


[Select Mineru - Fifth Sage]

80000000 00008021
040E0000 0286DE90 00000004
20000000


[Activate Selected Sage Ability]

80000000 00000001
040E0000 00000010  00000001
20000000
