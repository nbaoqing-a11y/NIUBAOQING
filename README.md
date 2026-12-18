# NIUBAOQING

Siemens S7-1500 PLC programs and TIA Portal projects.

## Motor start-stop （起保停）

- CPU: S7-1500 (default CPU 1511-1 PN, firmware V2.8 for TIA Portal V16; actual model to confirm)
- I0.0 Start (NO), I0.1 Stop (NC), I0.2 E-Stop (NC), I0.3 Overload (NC)
- Q0.0 Motor contactor, Q0.1 Run lamp
- M0.0 run self-lock, M0.1 fault
- PLCSIM tests: start-hold, stop, overload, e-stop, no self-start on power-up — pending verification （待验证）
