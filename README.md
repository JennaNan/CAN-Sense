# CAN-Sense

A two-node CAN bus sensor network built on STM32 (NUCLEO-F103RB) and FreeRTOS.

**Status:** Week 1 – toolchain setup and CAN loopback (in progress)

## Planned features
- Sensor node: reads an I2C temperature/humidity sensor under FreeRTOS and sends data over CAN
- Gateway node: receives CAN frames, monitors node heartbeats, forwards data to a PC over UART
- Fault handling: node-offline detection, CAN bus-off recovery, watchdog

## Hardware
- 2 × NUCLEO-F103RB
- 2 × SN65HVD230 CAN transceiver
- SHT30 I2C sensor

## References
- ST bxCAN examples (stm32-hotspot)
- FreeRTOS official tutorials