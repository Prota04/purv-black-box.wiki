To interface with the MIPI-CSI camera, the application utilizes Video4Linux2 (V4L2), the standard Linux kernel framework for real-time video capture. The primary challenge in an accident detection system is minimizing the latency between the physical impact and the availability of the image. Initializing a camera, configuring the sensor, and starting the stream can take several seconds—time that is unacceptable for a crash response system.

To solve this, the camera_capture_v4l2.c module implements a continuous background streaming architecture that keeps the V4L2 pipeline active and ready to deliver a fresh frame the exact millisecond it is requested.

## Continuous Background Streaming
Instead of turning the camera on only after an accident is detected, the camera_capture_init() function starts the V4L2 stream during the system's boot sequence.
1. Subdevice Configuration: Before opening the main video node (/dev/video0), the software configures the IMX219 sensor subdevice (/dev/v4l-subdev0) via VIDIOC_SUBDEV_S_FMT to output the MEDIA_BUS_FMT_SRGGB10_1X10 format. This ensures the hardware pipeline is correctly aligned for 10-bit RAW capture.
2. Memory Mapping (MMAP): The system requests 4 video buffers from the V4L2 driver using VIDIOC_REQBUFS and maps them directly into user space using mmap(). This zero-copy approach prevents the overhead of copying large image frames between kernel and user space.
3. The Streaming Thread: A dedicated background thread (camera_stream_thread) is spawned. This thread continuously polls the camera file descriptor. When a frame is ready, it dequeues the buffer (VIDIOC_DQBUF), and immediately requeues it (VIDIOC_QBUF) so the hardware can fill it with the next frame. This relentless cycle ensures the V4L2 pipeline never stalls and the camera is always producing fresh frames.

## The Snapshot Mechanism
When Task 1 detects an accident and wakes up Task 2, Task 2 does not need to initialize the camera. Instead, it calls trigger_camera_capture(), which invokes camera_capture_snapshot().
This function simply sets a flag (capture_requested = 1) and waits on a condition variable. The background streaming thread, upon dequeuing the next completed frame, checks this flag. If set, it copies the raw frame data from the MMAP buffer into a dedicated, secure user-space buffer (secure_image_memory) and signals Task 2 that the image is ready.

## Latency Measurement and Memory Safety
A critical requirement of the project is measuring the exact latency from the moment the accident threshold is crossed to the moment the first byte of the image is available in user space.

Timestamping: Inside the background thread, right before the memcpy operation begins, the system calls clock_gettime(CLOCK_MONOTONIC) to record first_byte_timestamp_ns. This precise timestamp is passed back to Task 2 to calculate the end-to-end system latency.

Memory Locking: To guarantee that the secure image buffer is never swapped out to the SD card by the Linux kernel's virtual memory manager (which would introduce massive, unpredictable latency), the buffer is locked into physical RAM using the mlock() system call immediately after allocation.

