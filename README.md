```asm
section .data

name:  db "siregon72"
role:  db "Security Engineer"
stack: db "ASM, C, Python"
focus: db "Networking"

section .text
global _start

_start:
    call connect
    jmp keep_learning
```
