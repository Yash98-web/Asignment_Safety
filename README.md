# Safety Module PLC (TwinCAT 3)

TwinCAT 3 Structured Text PLC program for the pneumatic safety system and setup mode (Module 3 - Einrichtbetrieb).

## Hardware I/O Setup
- Term 1: EK1100 (EtherCAT Coupler)
- Term 2-4: EL1904 (4-Channel Fail-Safe Digital Inputs)
- Term 5-6: EL2904 (4-Channel Fail-Safe Digital Outputs)
- Term 7: EL9011 (End Terminal)

## PLC Structure (`TwinCAT Project1/TwinCAT Project1/SafetyPLC`)
- `GVLs/GVL_Safety.TcGVL`: Safe inputs, feedback (EDM), and safe outputs
- `DUTs/ST_SafetyDiag.TcDUT`: Diagnostic status and error codes
- `POUs/FB_DualChannelEval.TcPOU`: 2-channel discrepancy monitoring
- `POUs/FB_EDM.TcPOU`: Valve feedback (EDM) check
- `POUs/FB_SafetyManager.TcPOU`: Main safety logic (Auto / Setup mode, pneumatic venting, clamp, STO/SLS)
- `POUs/MAIN.TcPOU`: Cyclic call

## Running
1. Open `TwinCAT Project1/TwinCAT Project1.sln` in TwinCAT 3.
2. Build Solution (`Ctrl + Shift + B`).
3. Activate Configuration, Login, and Start (`F5`).
