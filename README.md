# Canards Flight Software

Flight firmware for MetRocketry's canard roll-control system. It runs on the custom flight computer I designed, estimates the rocket's attitude and altitude in real time, and steers servo-driven canard fins to keep the rocket from rolling during flight.

<p align="center">
  <img src="https://github.com/user-attachments/assets/243b6694-8d06-4e03-a556-ac10d57bade1" alt="Canards flight computer" width="600">
</p>

## What it does

- **Reads the sensors.** IMU, magnetometer and barometer drivers in C over SPI and I2C, sampled at 50 Hz. Interrupt pins and binary semaphores pace the reads, so there is no busy polling.
- **Estimates where the rocket is pointing.** A quaternion Extended Kalman Filter (C++ / Eigen) for attitude, and a linear Kalman filter fusing baro and accelerometer for altitude and vertical velocity. Updates take 119 us and 6.5 us on the Cortex-M4.
- **Knows what phase of flight it's in.** A state machine detects liftoff, booster burnout, stage separation, sustainer ignition and descent. The canards only get power in the active-control phase.
- **Controls roll.** A PID loop drives the canard servos through an aerodynamic model that corrects for airspeed and air density, with 221 us actuator latency.
- **Logs everything.** Each telemetry snapshot is written to the SD card as a CSV row.
- **Fails safe.** A hardware watchdog is only refreshed when a heartbeat task confirms every flight task is still running.

## How it's built

```
readSensor -> launchDet -> attitude EKF -> altitude KF -> control -> dataStore -> heartbeat
```

Each FreeRTOS task is prioritized along the data pipeline, so every stage runs as soon as its input is ready. Shared sensor data is guarded by mutexes to avoid race conditions.

**Stack:** C, C++, STM32 (Arm Cortex-M4), FreeRTOS, STM32 HAL / CubeMX, CMake, Eigen, FatFs

## Build

Needs the Arm GNU toolchain, CMake and Ninja. Configure with the `Debug` preset, build, then flash with an ST-Link (STM32CubeProgrammer or OpenOCD).

## My role

I built this firmware as MetRocketry's Control Systems Software Lead: the sensor drivers, the attitude and altitude filters, the flight state machine, the FreeRTOS task structure, the canard roll control, SD logging and the watchdog.

## Related

- [Canards-PCB](https://github.com/etthann/Canards-PCB): the flight computer this firmware runs on
- Built for [MetRocketry](https://www.linkedin.com/company/metrocketry/)
