# First hardware test

Goal: prove SMS, GPS and data on a live Nepal Telecom SIM, and see what voice does.

## You need

- A7670E board with GPS (see `hardware.md`), LTE and GPS antennas
- Nepal Telecom 4G SIM (NT 4G SIM)
- A battery or supply that can deliver current bursts
- USB-serial connection to a PC (115200 baud is typical; check the board docs)

## Checklist

1. Module responds: `AT` returns `OK`.
2. SIM ready: `AT+CPIN?` returns `READY`.
3. Registered: `AT+CREG?`, `AT+CEREG?` show registered (home).
4. Operator and signal: `AT+COPS?`, `AT+CSQ`.
5. SMS: text mode `AT+CMGF=1`; send with `AT+CMGS="<number>"` then text then Ctrl+Z; set incoming handling with `AT+CNMI` and verify an incoming message arrives.
6. GPS: power on GNSS (`AT+CGNSSPWR=1` on A76xx; check the manual), read position (`AT+CGNSSINFO` or `AT+CGPSINFO`). Go outdoors, allow several minutes.
7. Data: set the APN (`AT+CGDCONT`), open a network connection and a TCP socket to a test server, send bytes, read the reply (`AT+NETOPEN`, `AT+CIPOPEN` family; check the manual).
8. Voice: `ATD<number>;` then `AT+CHUP`. Record the exact error if it fails.

All AT commands above are from memory of SIMCom's A76xx series. Verify every one against the AT Command Manual before use:
- A7670: https://www.elecrow.com/download/product/CRT01260S/A7670_AT_command_manual.pdf
- SIM767XX: https://files.waveshare.com/wiki/ESP32-S3-SIM7670G-4G/SIM767XX_Series_AT_Command_Manual_V1.01.pdf

## What to record

| Test | Result | Notes (error codes, signal, time to fix) |
|---|---|---|
| Registration (4G / fallback) | | |
| SMS send | | |
| SMS receive | | |
| GPS fix | | |
| Data | | |
| Voice | | |

## Interpreting voice failure

If voice fails while SMS and data pass, most likely cause is missing VoLTE provisioning for the device, not a hardware fault. Capture the error and take it to SIMCom/NTC.
