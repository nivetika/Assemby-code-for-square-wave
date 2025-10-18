# Assemby-code-for-square-wave
## AIM
To Write a 8051 program to genrate a square wave with frequency of 50khz.
---

## Apparatus Required
- Personal Computer  
- Keil µVision software  
---
## Algorithm
1. **Initialize Timer 0** in Mode 1 (16-bit timer).
2. **Main Loop**:
   - Set Port 1 HIGH.
   - Call DELAY subroutine.
   - Set Port 1 LOW.
   - Call DELAY subroutine.
   - Repeat indefinitely to generate a square wave.
3. **DELAY Subroutine**:
   - Load TH0 and TL0 with appropriate values.
   - Start Timer 0.
   - Wait until Timer 0 overflows.
   - Stop Timer 0 and clear overflow flag.
   - Return to main loop.

## Program
```
ORG 0000H         

MOV TMOD, #01H    

AGAIN: 
    MOV P1, #0FFH  
    CALL DELAY      
    MOV P1, #00H    
    CALL DELAY      
    SJMP AGAIN      
DELAY: 
    MOV TH0, #0FFH
MOV TL0, #0FAH
    SETB TR0       
WAIT: 
    JNB TF0, WAIT  
    CLR TR0      
    CLR TF0      
    RET           
END
```

## OUTPUT
![WhatsApp Image 2025-10-18 at 12 42 38_42affa60](https://github.com/user-attachments/assets/5dd20faf-8f95-4a56-9ce7-48b4d09b1a09)

## Result
Thus assembly code of Square wave was done using 8051 keil software.
