You can set some environment variables before running an nCine application to override the values set in the `AppConfiguration` class:

- `NCINE_APPCFG_LOG_FILE`

  The path for the log file.

  `NCINE_APPCFG_LOG_FILE="ncine_log.txt"`

- `NCINE_APPCFG_CONSOLE_LOG_LEVEL`

  The logging level for messages printed on the console.
  Its value should go from 0 (`OFF`) to 6 (`FATAL`).

  `NCINE_APPCFG_CONSOLE_LOG_LEVEL=3`

- `NCINE_APPCFG_FILE_LOG_LEVEL`

  The logging level for messages written in the log file.
  Its value should go from 0 (`OFF`) to 6 (`FATAL`).

  `NCINE_APPCFG_FILE_LOG_LEVEL=5`

- `NCINE_APPCFG_FRAME_TIMER_LOG_INTERVAL`

  The interval for frame timer accumulation average and log.

  `NCINE_APPCFG_FRAME_TIMER_LOG_INTERVAL=5.0`

---

- `NCINE_APPCFG_RESOLUTION`

  The window size or the resolution of the closest video mode if going full screen.
  Note: If either the `x` or `y` components are zero or negative, the application will go in full screen at the current screen resolution.

  `NCINE_APPCFG_RESOLUTION=1280x720`

  `NCINE_APPCFG_RESOLUTION=1280,720`

- `NCINE_APPCFG_REFRESH_RATE`

  The refresh rate of the screen mode used to go in full screen.
  Note: If it is zero, when requesting a full screen mode the current refresh rate will not be changed.

  `NCINE_APPCFG_REFRESH_RATE=0.0`

- `NCINE_APPCFG_WINDOW_POSITION`

  The window position coordinates in the virtual screen made of all the connected monitors.
  Note: It can also be used to go full screen on a monitor that is not the primary one of the system.
  The `WindowPositionIgnore` (2147483647) value can be used in either or both dimensions when a specific position is not needed.

  `NCINE_APPCFG_WINDOW_POSITION=2147483647x2147483647`

  `NCINE_APPCFG_WINDOW_POSITION=2147483647,2147483647`

- `NCINE_APPCFG_FULLSCREEN`

  Set it to `1` for the application to go in full screen mode, or 0 otherwise.

  `NCINE_APPCFG_FULLSCREEN=0`

- `NCINE_APPCFG_RESIZABLE`

  Set it to `1` for the window to be resizable, or 0 otherwise.

  `NCINE_APPCFG_RESIZABLE=0`

- `NCINE_APPCFG_WINDOW_SCALING`

  Set it to `1` for the window size to be automatically scaled according to the display factor, or 0 otherwise.

  `NCINE_APPCFG_WINDOW_SCALING=1`

- `NCINE_APPCFG_FRAME_LIMIT`

  The maximum number of frames to render per second or 0 for no limit.

  `NCINE_APPCFG_FRAME_LIMIT=0`

---

- `NCINE_APPCFG_WINDOW_TITLE`

  The window title.

  `NCINE_APPCFG_WINDOW_TITLE="nCine"`

- `NCINE_APPCFG_WINDOW_ICON_FILENAME`

  The window icon filename.

  `NCINE_APPCFG_WINDOW_ICON_FILENAME="icons/icon48.png"`

---

- `NCINE_APPCFG_BUFFER_MAPPING`

  Set this to `1` for mapping to be used to update OpenGL buffers, or 0 otherwise.

  `NCINE_APPCFG_BUFFER_MAPPING=0`

- `NCINE_APPCFG_DEFER_SHADER_QUERIES`

  Set this to `1` to defer error checking and introspection of shader programs to first use, or 0 otherwise.
  Note: The value is only taken into account when the scenegraph is being used.

  `NCINE_APPCFG_DEFER_SHADER_QUERIES=1`

- `NCINE_APPCFG_FIXED_BATCH_SIZE`

  Fixed size of render commands to be collected for batching on Emscripten and ANGLE.
  Note: Increasing this value too much might negatively affect batching shaders compilation time.
  A value of zero restores the default behavior of non fixed size for batches.
  Warning: If this value is changed, the binary shader cache needs to be manually cleared.

  `NCINE_APPCFG_FIXED_BATCH_SIZE=0`

- `NCINE_APPCFG_BINARY_SHADER_CACHE`

  Set this to `1` for the shader cache to be enabled for loading and saving binary shader programs, or 0 otherwise.
  Note: Even if the flag is `1`, the functionality might still not be supported by the OpenGL context.

  `NCINE_APPCFG_BINARY_SHADER_CACHE=0`

- `NCINE_APPCFG_SHADER_CACHE_DIRNAME`

  The directory name (not the complete path) for the binary shaders cache.

  `NCINE_APPCFG_SHADER_CACHE_DIRNAME="nCineShaderCache"`

- `NCINE_APPCFG_COMPILE_BATCHED_SHADERS_TWICE`

  Set this to `1` for batched shaders to be compiled twice, on devices with UBOs smaller than 64 KB, to identify their maximum batch size, or 0 otherwise.
  Note: When enabled, compatibility with such devices will increase because shaders with standard batch size will not compile.

  `NCINE_APPCFG_COMPILE_BATCHED_SHADERS_TWICE=1`

---

- `NCINE_APPCFG_VBO_SIZE`

  The maximum size in bytes for each VBO collecting geometry data.

  `NCINE_APPCFG_VBO_SIZE=524288`

- `NCINE_APPCFG_IBO_SIZE`

  The maximum size in bytes for each IBO collecting index data.

  `NCINE_APPCFG_IBO_SIZE=131072`

- `NCINE_APPCFG_VAO_POOL_SIZE`

  The maximum size for the pool of VAOs.

  `NCINE_APPCFG_VAO_POOL_SIZE=16`

- `NCINE_APPCFG_RENDER_COMMAND_POOL_SIZE`

  The initial size for the pool of render commands.

  `NCINE_APPCFG_RENDER_COMMAND_POOL_SIZE=32`

---

- `NCINE_APPCFG_OUTPUT_AUDIO_FREQUENCY`

  The output frequency of the audio system.
  Note: Set this value to zero for the default output frequency of the device.

  `NCINE_APPCFG_OUTPUT_AUDIO_FREQUENCY=0`

- `NCINE_APPCFG_MONO_AUDIO_SOURCES`

  The number of mono audio sources.
  Note: Set this value to zero to request the default number of mono audio sources.

  `NCINE_APPCFG_MONO_AUDIO_SOURCES=31`

- `NCINE_APPCFG_STEREO_AUDIO_SOURCES`

  The number of stereo audio sources.
  Note: Set this value to zero to request the default number of stereo audio sources.

  `NCINE_APPCFG_STEREO_AUDIO_SOURCES=1`

---

- `NCINE_APPCFG_DEBUG_OVERLAY`

  Set this to `1` to enable the debug overlay, or 0 to disable it.

  `NCINE_APPCFG_DEBUG_OVERLAY=0`

- `NCINE_APPCFG_AUDIO`

  Set this to `1` to enable the audio subsystem, or 0 to disable it.

  `NCINE_APPCFG_AUDIO=1`

- `NCINE_APPCFG_JOBSYSTEM`

  Set this to `1` to enable the multi-threaded job system, or 0 to disable it.

  `NCINE_APPCFG_JOBSYSTEM=1`

- `NCINE_APPCFG_NUM_THREADS`

  When the job system is enabled, this variable controls how many worker threads are created in the pool.
  `0`: Automatically choose the number of worker threads based on the system (default value).
  `1`: Use a special serial job system implementation. This class exposes the same API as the parallel version but runs all jobs on the main thread, with no worker threads or synchronization primitives.
  It is useful for debugging and testing: you can confirm jobs work correctly without parallelism, measure their baseline execution time, and compare performance scaling against the multi-threaded version.
  `N > 1`: Create exactly N-1 worker threads in addition to the main thread, which also participates in executing jobs.
  For example, setting `NCINE_APPCFG_NUM_THREADS=2` creates one worker thread, and together with the main thread there are two threads processing jobs.

  `NCINE_APPCFG_NUM_THREADS=0`

- `NCINE_APPCFG_SCENEGRAPH`

  Set this to `1` to enable the scenegraph based rendering, or 0 to disable it.

  `NCINE_APPCFG_SCENEGRAPH=1`

- `NCINE_APPCFG_VSYNC`

  Set this to `1` to enable the vertical synchronization, or 0 to disable it.

  `NCINE_APPCFG_VSYNC=1`

- `NCINE_APPCFG_GL_DEBUG_CONTEXT`

  Set this to `1` to enable the OpenGL debug context, or 0 to disable it.

  `NCINE_APPCFG_GL_DEBUG_CONTEXT=0`

- `NCINE_APPCFG_CONSOLE_COLORS`

  Set this to `1` for the console log messages to use colors, or 0 otherwise.

  `NCINE_APPCFG_CONSOLE_COLORS=1`

---

- `NCINE_APPCFG_DATA_PATH`

  The path for the application to load data from.

  `NCINE_APPCFG_DATA_PATH="nCine-data"`
