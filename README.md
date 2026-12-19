# Embedded Systems Journey

A long-term learning and project portfolio focused on MCU firmware development, embedded C, RTOS, and practical industrial-control applications.

**Primary platform:** STM32F103RCT6  
**IDE:** Keil MDK  
**Languages:** C (primary)

## Learning direction

1. Strengthen embedded C and software design fundamentals.
2. Build reliable STM32 peripheral drivers and understand the underlying hardware mechanisms.
3. Learn and apply FreeRTOS, including task scheduling, queues, semaphores, mutexes, and software architecture.
4. Develop integrated projects with clear requirements, design decisions, testing, and debugging records.
5. Gradually improve hardware design and PCB skills.

## Current progress

- [x] C pointers and structures: basic working knowledge
- [x] STM32 Standard Peripheral Library: studied
- [x] STM32 HAL: studied; can use it independently
- [x] GPIO, USART, EXTI, TIM/PWM, ADC, DMA: studied and practiced
- [x] PWM brightness control
- [x] ADC sampling with DMA, average filtering, and PWM control
- [x] Ring buffer: read/write indices, full/empty detection, and overflow handling
- [x] STM32 minimum-system / peripheral expansion board: PCB designed; fabrication not yet completed
- [ ] FreeRTOS: formal study not started
- [ ] Integrated MCU + RTOS project

This checklist reflects the current learning status and will be updated as work is completed.

## Repository structure

| Directory | Purpose |
| --- | --- |
| `01_C_Language` | Embedded C, data structures, state machines, and reusable components |
| `02_STM32` | STM32 peripheral experiments and driver development |
| `03_FreeRTOS` | FreeRTOS concepts, experiments, and applications |
| `04_Projects` | Integrated projects with requirements, architecture, testing, and results |
| `05_PCB` | Schematic, PCB design notes, and board bring-up records |
| `docs` | Learning notes, debugging records, and design documents |

Each experiment should include its purpose, key principles, implementation notes, test method, results, and known issues. Avoid uploading generated build files unless they are specifically needed.

## Project record template

For each substantial project, document:

- **Goal:** What problem does it solve?
- **Requirements:** Functional and non-functional requirements.
- **Hardware:** MCU, modules, wiring, and power considerations.
- **Design:** Module responsibilities, data flow, state machine, and key decisions.
- **Implementation:** Important code and driver interfaces.
- **Verification:** Test cases, observed results, and edge cases.
- **Debugging:** Bugs encountered, root causes, and fixes.
- **Next steps:** Limitations and planned improvements.

## Notes

This repository is a record of genuine learning and engineering practice. Topics are marked complete only after they have been implemented or verified. Do not commit passwords, access tokens, private keys, personal information, or third-party course materials without permission.
