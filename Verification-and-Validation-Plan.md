```mermaid
gantt
dateFormat YYYY-MM-DD
title Smartfin PCB v3 V&V
section Electrical Verification
Board Prep :active, ee_verify_prep, 2023-10-06, 2023-10-20
DC Tests : ee_verify_dc, after ee_verify_prep, 7d
AC Tests : ee_verify_ac, after ee_verify_dc, 3d
section PCB Integration
TSoM Assembly : pcb_integration_tsom, after ee_verify_ac, 1d
section System Validation
Firmware Tests : sys_valid_fw, after pcb_integration_tsom, 14d
```