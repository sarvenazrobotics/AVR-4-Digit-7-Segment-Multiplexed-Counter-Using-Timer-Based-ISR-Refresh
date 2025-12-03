# AVR 4-Digit 7-Segment Counter

A real-time, interrupt-driven 4-digit 7-segment counter implemented on the **ATmega328P** using **CodeVisionAVR**.

## Features
- Counts from **0000 to 9999** with automatic rollover  
- **Timer0**: Drives multiplexed display refresh (~250 Hz scan rate)  
- **Timer2**: Provides precise 100 ms tick for auto-increment  
- Uses **common cathode** 7-segment display with cathode-switched digit control  
- Fully **non-blocking**: Main loop is empty; all logic runs in ISRs  
- Minimal CPU usage and flicker-free display

## Hardware Connections
- **Segments**:  
  - A → PC0, B → PB5, C → PC1, D → PC2, E → PC3, F → PC4, G → PC5, DP → PD0  
- **Digits (cathodes)**:  
  - DIG1 → PD1, DIG2 → PD2, DIG3 → PD3, DIG4 → PD4  
- Current-limiting resistors (e.g., 330Ω) on segment lines

## Build & Flash
- Compile with **CodeVisionAVR**  
- Target MCU: **ATmega328P**  
- Clock: Default internal (1 MHz) or external (adjust timer reload values if needed)

> Designed by Sarve — embedded C for AVR microcontrollers.
> <img width="584" height="277" alt="image" src="https://github.com/user-attachments/assets/9731d751-8a66-4e93-b0b2-a1d8468a17d8" />

