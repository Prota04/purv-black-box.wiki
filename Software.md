# LSM9DS1 Userspace Driver

The LSM9DS1 userspace driver provides an interface for communication with the LSM9DS1 Inertial Measurement Unit (IMU) integrated into the Raspberry Pi Sense HAT.

The LSM9DS1 is a 9-axis motion sensor containing a three-axis accelerometer, a three-axis gyroscope, and a three-axis magnetometer. For the Black Box accident detection system, only the accelerometer and gyroscope are used.

The accelerometer measures acceleration along the X, Y, and Z axes, while the gyroscope measures angular velocity around these axes. The collected measurements are used by the accident detection algorithm to identify potential collisions and vehicle rollovers.

The driver is implemented in C and operates in Linux userspace. It communicates with the sensor through the Linux I2C device.

### Source Files

- `include/lsm9ds1.h` — Public interface and data structure definitions.
- `src/lsm9ds1.c` — Sensor initialization, I2C communication, raw data acquisition, and unit conversion.
- `include/uapi.h` — Shared definitions for sensor addresses and raw sample structures.
- `src/task1_lsm9ds1.c` — Periodic sensor sampling and integration with the accident detection system.

### Sensor Configuration

The accelerometer and gyroscope are configured for high-frequency measurement in order to support real-time accident detection.

| Parameter | Configuration |
| --- | --- |
| Communication interface | I2C |
| I2C bus | `/dev/i2c-1` |
| Accelerometer/gyroscope I2C address | `0x6A` |
| Expected WHO_AM_I value | `0x68` |
| Accelerometer full-scale range | ±16 g |
| Gyroscope full-scale range | ±500 dps |
| Sensor output data rate | 952 Hz |
| Application sampling frequency | 500 Hz |
| Application sampling period | 2 ms |
| Measurement resolution | 16 bits |

The sensor output data rate and application sampling frequency are different parameters. The sensor is internally configured to generate measurements at 952 Hz, while the real-time application requests measurements periodically at 500 Hz.

The selected accelerometer range of ±16 g allows the system to measure acceleration values exceeding the configured 4 g impact detection threshold.

### I2C Communication

The driver uses the Linux `i2c-dev` interface to communicate with the sensor from userspace.

The communication procedure consists of opening the I2C device, selecting the sensor slave address, configuring the sensor registers, and reading the measurement data.

The `lsm9ds1_open()` function opens `/dev/i2c-1` using `open()` and selects the LSM9DS1 accelerometer/gyroscope address through the `I2C_SLAVE` ioctl command.

Configuration registers are written using the `write()` system call, while measurement registers are accessed using the `read()` system call.

The sensor supports register auto-increment, configured using the `IF_ADD_INC` bit in `CTRL_REG8`. This enables consecutive measurement registers to be accessed during a multi-byte transfer.

### Register Configuration

The driver configures the following registers during sensor initialization.

| Register | Address | Value | Purpose |
| --- | --- | --- | --- |
| WHO_AM_I | `0x0F` | `0x68` (expected) | Device identification |
| CTRL_REG1_G | `0x10` | `0xC8` | Gyroscope data rate and range |
| CTRL_REG4 | `0x1E` | `0x38` | Enable gyroscope X, Y, Z axes |
| CTRL_REG5_XL | `0x1F` | `0x38` | Enable accelerometer X, Y, Z axes |
| CTRL_REG6_XL | `0x20` | `0xC8` | Accelerometer data rate and range |
| CTRL_REG8 | `0x22` | `0x44` | Block Data Update and auto-increment |

The `CTRL_REG8` configuration enables Block Data Update (BDU), which prevents output registers from being updated in the middle of a multi-byte measurement read.

The initialization procedure also includes a 20 ms delay after configuration, allowing the sensor to start producing measurements.

### Sensor Data Acquisition

Raw acceleration measurements are read from consecutive registers beginning at `OUT_X_L_XL` (`0x28`).

Raw gyroscope measurements are read from consecutive registers beginning at `OUT_X_L_G` (`0x18`).

Each axis measurement is represented as a signed 16-bit integer stored in two consecutive 8-bit registers.

The driver reconstructs the measurement using little-endian byte ordering.

The function `lsm9ds1_read_sample()` obtains raw measurements and converts them into physical units.

For the configured ±16 g accelerometer range:

$$
a[g] = a_{raw} \cdot 0.000732
$$

For the configured ±500 dps gyroscope range:

$$
\omega[rad/s] = \omega_{raw} \cdot 0.01750 \cdot \frac{\pi}{180}
$$

Converted acceleration values are stored in units of g, while angular velocity values are stored in radians per second.

Both raw and converted measurements are made available to the application.

### Integration with the Black Box System

The LSM9DS1 userspace driver is used by Task 1, the highest-priority real-time thread.

Task 1 periodically calls `lsm9ds1_read_sample()` to obtain accelerometer and gyroscope measurements.

The raw sensor data is timestamped and written to the custom kernel-space circular buffer through `/dev/crash_buffer`.

The converted measurements are passed to the accident detection algorithm for collision and rollover analysis.

This separation allows the userspace driver to remain responsible for sensor communication, while the accident detection module performs higher-level signal processing.





# SOS LED matrix output

The display_sos_led_matrix() function in task2_camera.c is responsible for rendering a scrolling "SOS" message in bright red across the LED matrix. This provides undeniable visual confirmation that the Black Box has detected a crash and has secured the data.

## Low-Level Framebuffer Implementation
To ensure maximum performance and avoid the overhead of high-level Python libraries or complex graphics stacks, the SOS animation is implemented using direct, low-level hardware access via the Linux Framebuffer (/dev/fbX) interface.
1. Device Discovery: The system does not hardcode the framebuffer device path (e.g., /dev/fb1), as it can change depending on the connected displays. Instead, the open_sense_hat_framebuffer() function iterates through the sysfs directory (/sys/class/graphics/fbX/name). It reads the name of each framebuffer until it finds the one matching "RPi-Sense FB" or "rpisense", ensuring the correct hardware is targeted.
2. Direct Memory Writes: Once the framebuffer is opened, the software writes pixel data directly to the device file descriptor. The Sense HAT expects 16-bit RGB565 pixel data. The color red is defined as 0xF800. The write_frame() function uses lseek() to reset the file pointer to the beginning of the framebuffer and writes the 128 bytes (8x8 pixels * 2 bytes) required to update the entire matrix in a single, atomic operation.

## The Scrolling Animation Algorithm
The "SOS" text is generated using a predefined 5x11 pixel bitmap font matrix stored in a 2D array (sos[5][MESSAGE_WIDTH]). Because the physical LED matrix is only 8x8 pixels, the 11-pixel wide message cannot be displayed all at once.

To solve this, the software implements a horizontal scrolling animation:
1. Frame Generation: The create_scroll_frame() function takes the current horizontal offset (message_x) and maps the 5x11 bitmap onto the 8x8 grid. It calculates the screen coordinates for each pixel, ignoring any parts of the text that have scrolled off the left or right edges of the display.
2. Animation Loop: A for loop shifts the message_x coordinate from the right edge of the matrix (MATRIX_WIDTH) to the left edge (-MESSAGE_WIDTH).
3. Timing: After writing each frame to the framebuffer, the thread calls nanosleep() with a delay of 150 milliseconds (150L * 1000L * 1000L nanoseconds). This creates a smooth, easily readable scrolling effect.
4. Cleanup: Once the text has completely scrolled off the left side of the matrix, the function writes a blank frame (all zeros) to turn off the LEDs, and closes the framebuffer device.

## Real-Time Execution Context
The SOS display logic is executed entirely within Task 2, which operates under the SCHED_FIFO real-time scheduling policy with a priority of 95.
Because Task 2 is awakened by a real-time signal (SIGRTMIN) from Task 1 the moment an accident is detected, the execution of the LED matrix code is guaranteed to be preemptive and deterministic. This ensures that the SOS signal begins flashing almost instantaneously after the physical impact, fulfilling the system's requirement for rapid emergency response signaling.
