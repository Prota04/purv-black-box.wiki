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