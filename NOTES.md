# Notes

Working notes for Online_chatting_App.

### 2022-10-25
- Instrument the health endpoint so the same input no longer produces two different results.

### 2022-10-26
- Extract the config loader so the ordering holds across runs.
- Instrument the state reset so the message is written once and read by everyone.

### 2022-10-29
- Harden the write path so the message is written once and read by everyone.
