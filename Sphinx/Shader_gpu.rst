Shader_gpu
========================================


:mod:`Shader_gpu.pyx`

---------------------

.. currentmodule:: Shader_gpu

GPU-Accelerated Library
-------------------------------------------

This library provides GPU-accelerated image processing functionality
leveraging **CUDA** (via **CuPy**) to efficiently perform various image
transformations and filters on **NVIDIA GPUs**. Its main purpose is to
speed up computationally expensive image processing operations that would
otherwise be slow on a CPU.

|

.. py:function:: get_gpu_free_mem()

    Returns the amount of currently available free memory on the active GPU device.

    The function queries the active GPU device through ``GPU_DEVICE.mem_info`` and retrieves its current memory information. The first value returned by this property corresponds to the amount of free device memory available at the time of the query.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import get_gpu_free_mem

        # Retrieve the currently available GPU memory.
        free_mem = get_gpu_free_mem()

        # Display the available memory in megabytes.
        print(
            f"Available GPU memory: {free_mem / (1024 ** 2):.2f} MB"
        )

    **Parameters:**

    This function does not require any parameters.

    **Returns:**

    :rtype: long long int

    Returns the amount of currently available GPU device memory, expressed in bytes.

    **Notes:**

    - The returned value represents the free memory currently reported by the active GPU device or context.
    - It does not represent the amount of GPU memory allocated specifically by the current application.
    - The available memory can change depending on GPU activity, other applications, and memory allocations.

|

.. py:function:: get_gpu_pci_bus_id()

    Returns the PCI Bus ID of the active GPU device.

    The function queries the active GPU device and retrieves its PCI bus identifier. This identifier specifies the GPU's physical location on the system PCI bus and is particularly useful for identifying devices in multi-GPU configurations, debugging hardware configurations, and managing GPU resources.

    The PCI Bus ID follows the standard format:

    .. code-block:: text

        [domain]:[bus]:[device].[function]

    For example:

    .. code-block:: text

        0000:01:00.0

    **Example Usage:**

    .. code-block:: python

        from PygameShader import get_gpu_pci_bus_id

        # Retrieve the GPU PCI Bus ID.
        pci_id = get_gpu_pci_bus_id()

        print(f"GPU PCI Bus ID: {pci_id}")

    **Parameters:**

    This function does not require any parameters.

    **Returns:**

    :rtype: str

    Returns the PCI Bus ID of the active GPU device as a string, using the format ``[domain]:[bus]:[device].[function]``.

    **Notes:**

    - The domain, bus, device, and function components are represented as hexadecimal values.
    - The PCI Bus ID identifies the GPU's location on the system PCI bus.
    - It is especially useful when working with multiple GPUs or diagnosing GPU device-selection issues.

|

.. py:function:: get_gpu_maxmem()

    Returns the total memory capacity of the active GPU device.

    The function queries the active GPU device through ``GPU_DEVICE.mem_info`` and retrieves its memory information. The second value returned by this property corresponds to the total device memory capacity (VRAM).

    **Example Usage:**

    .. code-block:: python

        from PygameShader import get_gpu_maxmem

        # Retrieve the total GPU memory capacity.
        total_mem = get_gpu_maxmem()

        # Display the total memory in megabytes.
        print(
            f"Total GPU memory: {total_mem / (1024 ** 2):.2f} MB"
        )

    **Parameters:**

    This function does not require any parameters.

    **Returns:**

    :rtype: long long int

    Returns the total GPU device memory capacity, expressed in bytes.

    **Notes:**

    - The returned value represents the total physical VRAM capacity reported by the active GPU device.
    - It is independent of the amount of memory currently allocated by the application.
    - The reported capacity is determined by the active GPU device and its memory context.

|

.. py:function:: get_compute_capability()

    Returns the CUDA compute capability of the active GPU device.

    Compute capability identifies the CUDA architecture supported by the GPU. It describes the hardware features and instruction capabilities available to CUDA applications and helps determine compatibility with specific CUDA features, libraries, and GPU-accelerated operations.

    The function queries ``GPU_DEVICE.compute_capability`` and returns the major and minor compute capability indices as a string in the ``major.minor`` format.

    For example:

    .. code-block:: text

        Compute capability: 7.5
        Returned value: "7.5"

    **Example Usage:**

    .. code-block:: python

        from PygameShader import get_compute_capability

        # Retrieve the GPU compute capability.
        capability = get_compute_capability()

        print(f"GPU Compute Capability: {capability}")

    **Parameters:**

    This function does not require any parameters.

    **Returns:**

    :rtype: str

    Returns the GPU compute capability as a string in the ``major.minor`` format, such as ``"7.5"``.

    **Notes:**

    - The compute capability identifies the CUDA architecture supported by the active GPU.
    - It consists of a major version and a minor version.
    - Depending on the underlying GPU API, ``GPU_DEVICE.compute_capability`` may provide the value without a separator.
      The returned string represents the capability in ``major.minor`` format.
    - This information is useful for checking GPU architecture compatibility with CUDA libraries and features.

|

.. py:function:: get_max_grid_per_block()

    Returns the maximum number of simultaneously resident CUDA blocks allowed per multiprocessor for the active GPU architecture.

    The function determines the GPU's compute capability and retrieves the corresponding block residency limit from the ``COMPUTE_CAPABILITY`` lookup table.

    This value indicates how many thread blocks can be resident simultaneously on a single Streaming Multiprocessor (SM). It is useful when configuring CUDA kernel launches and optimizing GPU occupancy.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import get_max_grid_per_block

        # Retrieve the maximum resident blocks per multiprocessor.
        max_blocks = get_max_grid_per_block()

        print(
            f"Max resident blocks per multiprocessor: {max_blocks}"
        )

    **Parameters:**

    This function does not require any parameters.

    **Returns:**

    :rtype: unsigned int

    Returns the maximum number of simultaneously resident CUDA thread blocks per multiprocessor for the active GPU architecture.

    **Notes:**

    - The returned value depends on the compute capability of the active GPU.
    - The value is retrieved from the ``COMPUTE_CAPABILITY`` lookup table.
    - It represents a per-multiprocessor block residency limit.
    - It must not be confused with the maximum number of blocks that can be specified in a CUDA grid launch.
    - Actual block residency can also depend on kernel resource requirements, including register usage and shared memory consumption.

|

.. py:function:: grid_block(w, h)

    Automatically computes suitable CUDA grid and block dimensions for a two-dimensional computational domain.

    The function determines the largest valid block dimensions that evenly divide the supplied width and height. Each block dimension is limited to a maximum of 32 threads. The corresponding grid dimensions are then calculated to ensure that the entire computational domain is covered exactly, without requiring partial blocks.

    **Algorithm:**

    1. Determines the proper divisors of the supplied width and height.
    2. Calculates possible block dimensions by dividing the computational dimensions by their respective divisors.
    3. Selects the largest valid block dimensions that do not exceed 32 threads per dimension.
    4. Calculates the corresponding grid dimensions from the selected block sizes.
    5. Verifies that the resulting grid and block dimensions exactly cover the original computational domain.

    Because the divisors are ordered in ascending order, the resulting block-size candidates are ordered in descending order. Consequently, the first valid candidate provides the largest block dimension.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import grid_block

        # Define the computational domain.
        width = 128
        height = 64

        # Calculate CUDA grid and block dimensions.
        grid, block = grid_block(width, height)

        print("Grid:", grid)
        print("Block:", block)

        # Returned dimensions use (Y, X) ordering.
        grid_y, grid_x = grid
        block_y, block_x = block

        # Convert to conventional CUDA (X, Y) ordering.
        cuda_grid = (grid_x, grid_y)
        cuda_block = (block_x, block_y)

        print("CUDA grid:", cuda_grid)
        print("CUDA block:", cuda_block)

    **Example Output:**

    .. code-block:: text

        Grid: (2, 4)
        Block: (32, 32)
        CUDA grid: (4, 2)
        CUDA block: (32, 32)

    **Parameters:**

    :param Py_ssize_t w: Width of the computational domain. Must be greater than zero.
    :param Py_ssize_t h: Height of the computational domain. Must be greater than zero.

    **Returns:**

    :rtype: tuple

    Returns a tuple containing ``(grid, block)``:

    - ``grid``: A two-element tuple ``(grid_y, grid_x)`` specifying the number of blocks along the Y and X dimensions.
    - ``block``: A two-element tuple ``(block_y, block_x)`` specifying the number of threads along the Y and X dimensions of each block.

    Both tuples intentionally use ``(Y, X)`` ordering rather than the conventional CUDA ``(X, Y)`` ordering. This convention is maintained for consistency with the array and image coordinate conventions used by the surrounding code.

    When passing the returned dimensions directly to a CUDA kernel, reverse the tuple elements:

    .. code-block:: python

        cuda_grid = (grid[1], grid[0])
        cuda_block = (block[1], block[0])

    **Raises:**

    :raises AssertionError: If ``w`` or ``h`` is less than or equal to zero.
    :raises AssertionError: If the computed grid and block dimensions do not exactly cover the supplied computational dimensions.

    **Notes:**

    - Each block dimension is limited to a maximum of 32 threads.
    - The selected block dimensions exactly divide the corresponding computational dimensions.
    - No partial blocks are required to cover the computational domain.
    - The largest valid block dimensions are selected from the available divisor-based candidates.
    - The returned grid and block tuples use ``(Y, X)`` ordering. Reverse their elements when using conventional CUDA ``(X, Y)`` launch dimensions.

|

.. py:function:: conv(v)

    Converts a numeric value representing a size into a human-readable string with an appropriate binary unit.

    The function repeatedly divides the input value by 1024 until the resulting value is smaller than 1024 or the largest available unit is reached. This makes it suitable for formatting memory sizes, GPU memory capacity, file sizes, and other data-volume measurements.

    The converted value is formatted to three decimal places when necessary, followed by its corresponding unit.

    **Example Usage:**

    .. code-block:: python

        # Convert byte values into human-readable sizes.
        print(conv(512))
        print(conv(1024))
        print(conv(1048576))
        print(conv(123456789))

    **Example Output:**

    .. code-block:: text

        512 B
        1.0 KB
        1.0 MB
        117.738 MB

    **Parameters:**

    :param int or float v: Numeric value to convert, typically representing a memory or data size in bytes.

    **Returns:**

    :rtype: str

    Returns a human-readable string containing the converted numeric value followed by its corresponding unit, formatted to three decimal places.

    **Notes:**

    - Uses binary conversion units based on a factor of 1024:

      - ``1024 B`` = ``1 KB``
      - ``1024 KB`` = ``1 MB``
      - ``1024 MB`` = ``1 GB``
      - ``1024 GB`` = ``1 TB``
      - ``1024 TB`` = ``1 PB``

    - The unit sequence must be ordered from smallest to largest, starting with ``B``.
    - Conversion stops when the value becomes smaller than 1024 or when the largest available unit is reached.
    - Useful for displaying GPU memory capacity, available VRAM, file sizes, and other byte-based measurements.

|

.. py:function:: grid_and_block_info(const Py_ssize_t w, const Py_ssize_t h)

    Calculates, validates, and displays detailed CUDA grid and block configuration information for a computational domain.

    The function uses ``grid_block()`` to determine the largest valid CUDA block dimensions for the specified width and height. It then validates the resulting grid and block dimensions to ensure that they exactly cover the computational domain.

    The displayed information includes the computational domain dimensions, grid dimensions, block dimensions, total number of CUDA blocks, threads per block, and total number of launched CUDA threads.

    **Example Usage:**

    .. code-block:: python

        # Display CUDA grid and block information.
        grid_and_block_info(1920, 1080)

    **Example Output:**

    .. code-block:: text

        CUDA COMPUTATIONAL DOMAIN
            Width                 : 1920 pixels
            Height                : 1080 pixels
            Total pixels          : 2073600

        CUDA GRID
            Grid Y                : 34 blocks
            Grid X                : 60 blocks
            Total CUDA blocks     : 2040 blocks

        CUDA BLOCK
            Block Y               : 32 threads
            Block X               : 32 threads
            Threads per block     : 1024 threads

        CUDA EXECUTION
            Total CUDA threads    : 2088960 threads
            Threads per pixel     : 1

    **Parameters:**

    :param Py_ssize_t w: Width of the computational domain. Must be greater than zero.
    :param Py_ssize_t h: Height of the computational domain. Must be greater than zero.

    **Returns:**

    :rtype: None

    Displays the calculated CUDA grid and block configuration. The function does not return a value.

    **Raises:**

    :raises ValueError: If ``w`` or ``h`` is less than or equal to zero.
    :raises ValueError: If the calculated grid and block dimensions do not exactly cover the computational domain.

    **Notes:**

    - ``grid_block()`` returns dimensions in the following order:

      .. code-block:: python

          (grid_y, grid_x), (block_y, block_x)

    - This ordering is opposite to the native CUDA convention, which expects dimensions in X, Y order:

      .. code-block:: python

          (grid_x, grid_y), (block_x, block_y)

    - The displayed dimensions are explicitly labelled as ``X`` and ``Y`` to avoid confusion.
    - The total number of CUDA blocks is calculated as:

      .. math::

          N_{\text{blocks}} = grid_x \times grid_y

    - The number of threads in each block is calculated as:

      .. math::

          N_{\text{threads/block}} = block_x \times block_y

    - The total number of launched CUDA threads is calculated as:

      .. math::

          N_{\text{threads}} =
          grid_x \times grid_y \times block_x \times block_y

    - Because the selected grid and block dimensions exactly cover the computational domain,
      the total number of CUDA threads is equal to ``w * h``.

|

.. py:function:: get_gpu_info()

    Retrieves and displays detailed information about the active GPU device and its CUDA environment.

    The function queries the active GPU device and displays a comprehensive overview of its hardware specifications and execution capabilities. The reported information includes GPU identification, CUDA environment details, memory usage, compute capability, multiprocessor resources, thread limits, grid and block dimensions, shared memory capacity, register limits, clock frequencies, memory bus information, and PCI identification.

    Device properties are queried using ``cupy.cuda.runtime.getDeviceProperties()`` and retrieved once for the information report.

    **Example Usage:**

    .. code-block:: python

        # Display detailed information about the active GPU.
        get_gpu_info()

    **Parameters:**

    This function does not accept any parameters.

    **Returns:**

    :rtype: None

    Displays GPU information directly to the console. The function does not return a value.

    **Notes:**

    - GPU memory values are displayed both as raw byte counts and in human-readable format using ``conv()``.
    - CUDA Runtime and Driver API versions are retrieved as integer version values and converted into the conventional ``major.minor`` representation.
    - Device properties are queried once using ``cupy.cuda.runtime.getDeviceProperties()``.
    - The reported specifications describe the active GPU device and its available CUDA capabilities.

|

.. py:function:: validate_cuda_parameters(object surface_, tuple block_, tuple grid_)

    Validates the Python-level parameters required by a CUDA image-processing operation.

    The function checks that ``surface_`` is a valid ``pygame.Surface`` with a supported pixel format and non-zero dimensions. It also verifies that ``block_`` and ``grid_`` are tuples containing exactly two elements, representing the CUDA thread-block and grid dimensions respectively.

    This validation ensures that the basic input objects have the expected types and structure before they are used to configure a CUDA operation.

    **Parameters:**

    :param pygame.Surface surface_: Source or destination surface. Must use either 3 bytes per pixel (24-bit RGB) or 4 bytes per pixel (32-bit RGB/RGBA), and must have non-zero dimensions.
    :param tuple block_: CUDA thread-block dimensions, represented as a two-element tuple ``(x, y)``.
    :param tuple grid_: CUDA grid dimensions, represented as a two-element tuple ``(x, y)``.

    **Returns:**

    :rtype: tuple

    Returns a tuple containing the validated CUDA parameters.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``, or if ``block_`` or ``grid_`` does not contain exactly two elements.
    :raises ValueError: If the surface pixel format is unsupported, if ``block_`` or ``grid_`` is ``None``, or if the surface has invalid dimensions.

    **Notes:**

    - This function validates the basic Python-level structure and types of the parameters used by CUDA image-processing operations.
    - It does not validate the individual numerical values contained in ``block_`` and ``grid_``.
    - The expected CUDA dimension ordering for both tuples is ``(x, y)``.


|

.. py:function:: invert_gpu(object surface_)

    Performs GPU-accelerated color inversion on a Pygame surface using CuPy.

    The function exposes the source ``pygame.Surface`` pixel buffer as a one-dimensional unsigned-byte memoryview and transfers the data to the GPU. Each byte is inverted independently using the operation:

    .. math::

        \text{inverted\_value} = 255 - \text{value}

    The resulting GPU array is synchronized, transferred back to CPU memory, and used to create a new Pygame surface. The original surface remains unchanged.

    Both 24-bit BGR and 32-bit BGRA pixel formats are supported.

    **Example Usage:**

    .. code-block:: python

        import pygame

        # Load the source image.
        surface = pygame.image.load("image.png").convert()

        # Perform GPU-accelerated color inversion.
        inverted_surface = invert_gpu(surface)

        # Save the resulting image.
        pygame.image.save(inverted_surface, "inverted_image.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to invert. Supports 24-bit BGR and 32-bit BGRA pixel formats.

    **Returns:**

    :rtype: pygame.Surface

    Returns a new Pygame surface containing the inverted image. The output pixel format is selected according to the source surface:

    - ``"BGR"`` for 24-bit surfaces.
    - ``"BGRA"`` for 32-bit surfaces.

    The original surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface pixel buffer cannot be referenced as a one-dimensional array, or if the surface has a zero-length pixel buffer.

    **Notes:**

    - Pixel inversion is performed entirely on the GPU using CuPy.
    - The source Pygame surface is never modified.
    - Every byte in the pixel buffer is inverted, including the alpha channel of 32-bit surfaces.
    - GPU synchronization is performed before the processed data is transferred back to CPU memory.
    - The function assumes that the source surface uses a 24-bit BGR or 32-bit BGRA pixel layout.

|

.. py:function:: invert_gpu_inplace(object surface_)

    Performs in-place GPU-accelerated color inversion on a Pygame surface using CuPy.

    The function exposes the surface pixel buffer as a one-dimensional unsigned-byte memoryview and transfers it to the GPU. Every byte is inverted using a bitwise XOR operation with ``0xFF``:

    .. math::

        \text{inverted\_value} = \text{value} \oplus 0xFF

    After GPU processing, the resulting data is synchronized and copied back into the original surface pixel buffer using ``memcpy()``.

    The supplied surface is modified directly. No additional Pygame surface is created.

    **Example Usage:**

    .. code-block:: python

        import pygame

        surface = pygame.image.load("image.png").convert_alpha()

        # Invert the surface directly on the GPU.
        invert_gpu_inplace(surface)

        pygame.image.save(surface, "inverted_image.png")

    **Parameters:**

    :param pygame.Surface surface_: Pygame surface whose pixel data will be inverted. Supports 24-bit BGR and 32-bit BGRA pixel formats.

    **Returns:**

    :rtype: None

    Modifies the supplied Pygame surface in-place. The function does not return a value.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface pixel buffer cannot be exposed as a one-dimensional array, or if the pixel buffer has zero length.

    **Notes:**

    - Pixel inversion is performed on the GPU using CuPy.
    - The original surface is modified in-place.
    - The operation uses ``value ^ 0xFF`` instead of ``255 - value``.
    - Every byte in the pixel buffer is inverted, including the alpha channel of 32-bit surfaces.
    - ``gpu_array.get()`` performs the GPU-to-CPU synchronization before the result is copied back into the original surface.
    - No second Pygame surface is allocated.

|

.. py:function:: invert_buffer_gpu(unsigned char [::1] bgr_array)

    Performs in-place GPU-accelerated inversion of a one-dimensional unsigned-byte pixel buffer using CuPy.

    The input buffer is transferred to the GPU, where every byte is inverted using a bitwise XOR operation with ``0xFF``. The processed data is then transferred back to CPU memory and copied into the original buffer using ``memcpy()``.

    **Example Usage:**

    .. code-block:: python

        import numpy as np

        # Create a contiguous unsigned-byte pixel buffer.
        pixels = np.array(
            [0x00, 0xFF, 0x55, 0xAA],
            dtype=np.uint8
        )

        # Invert the buffer on the GPU.
        invert_buffer_gpu(pixels)

        print(pixels)

    **Example Output:**

    .. code-block:: text

        [255   0 170  85]

    **Parameters:**

    :param unsigned char [::1] bgr_array: Mutable, contiguous one-dimensional unsigned-byte pixel buffer. The buffer may originate from a NumPy array, Python buffer object, or Cython memoryview.

    **Returns:**

    :rtype: None

    Modifies the supplied buffer in-place. The function does not return a value.

    **Raises:**

    :raises ValueError: If ``bgr_array`` has zero length.

    **Notes:**

    - Pixel inversion is performed on the GPU using CuPy.
    - The original buffer is modified in-place.
    - The operation uses ``value ^ 0xFF``, which is equivalent to ``255 - value`` for unsigned 8-bit data.
    - Every byte is inverted, including alpha bytes if the buffer contains BGRA data.
    - ``gpu_array.get()`` synchronizes the GPU operation and transfers the processed data back to CPU memory.
    - The function expects a writable, contiguous one-dimensional memoryview.

|

.. py:function:: invert_rgb_array_inplace(rgb_array)

    Performs in-place GPU-accelerated inversion of an RGB image array using CuPy.

    The function accepts a three-dimensional NumPy array or compatible memoryview containing unsigned 8-bit RGB pixel data. The image is transferred to the GPU, where each channel is inverted using a bitwise XOR operation with ``0xFF``.

    The processed RGB channels are copied back individually into the original array. The input array is therefore modified directly without creating a separate output image.

    The expected image layout is ``(height, width, 3)``, with the last dimension representing the red, green, and blue channels.

    **Example Usage:**

    .. code-block:: python

        import numpy as np

        # Create a white RGB image.
        rgb_image = np.ones(
            (100, 100, 3),
            dtype=np.uint8
        ) * 255

        # Invert the image on the GPU.
        invert_rgb_array_inplace(rgb_image)

        print(rgb_image[0, 0])

    **Example Output:**

    .. code-block:: text

        [0 0 0]

    **Parameters:**

    :param numpy.ndarray or memoryview rgb_array: Three-dimensional RGB image array with shape ``(height, width, 3)`` and ``numpy.uint8`` data type. Memoryview inputs must provide a compatible three-dimensional layout.

    **Returns:**

    :rtype: None

    Modifies the supplied RGB array in-place. The function does not return a value.

    **Raises:**

    :raises TypeError: If ``rgb_array`` is neither a NumPy array nor a compatible memoryview.
    :raises ValueError: If a NumPy array does not have the ``numpy.uint8`` data type, if it does not have exactly three dimensions, or if its width or height is zero.

    **Notes:**

    - Pixel inversion is performed on the GPU using CuPy.
    - The original array is modified in-place.
    - The inversion operation is equivalent to ``255 - channel`` for unsigned 8-bit RGB values.
    - Only the three RGB channels are processed.
    - The GPU results are transferred back to CPU memory separately for each channel.
    - The expected array layout is ``(height, width, 3)``.

|

.. py:function:: sepia_gpu(object surface_)

    Applies a GPU-accelerated Sepia effect to a Pygame surface and returns a new 24-bit RGB surface.

    The function accepts a 24-bit RGB or 32-bit RGBA Pygame surface. It obtains a three-channel RGB view of the source pixel buffer and transfers the image data to the GPU using CuPy.

    The Sepia transformation is performed by the GPU-based ``sepia_cupy()`` kernel. The processed image is then transposed from Pygame's ``(width, height, channels)`` layout into ``(height, width, channels)`` layout and made C-contiguous before being transferred back to CPU memory.

    A new 24-bit RGB Pygame surface is created from the processed pixel data. Any alpha channel present in the original surface is discarded.

    **Example Usage:**

    .. code-block:: python

        import pygame

        # Load a source image.
        surface = pygame.image.load("image.png").convert_alpha()

        # Apply the GPU-accelerated Sepia effect.
        sepia_surface = sepia_gpu(surface)

        # Save the processed image.
        pygame.image.save(sepia_surface, "sepia_image.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to process. Supports 24-bit RGB and 32-bit RGBA formats.

    **Returns:**

    :rtype: pygame.Surface

    Returns a new 24-bit RGB Pygame surface containing the processed Sepia image. The original surface is not modified, and any source alpha channel is discarded.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use a 24-bit or 32-bit pixel format, if its dimensions are invalid, or if its RGB pixel data cannot be referenced as a three-dimensional array.

    **Notes:**

    - The Sepia transformation is performed on the GPU using CuPy.
    - The source surface is not modified by the function.
    - The input surface must use either 3 or 4 bytes per pixel.
    - Only the RGB channels are processed; the alpha channel is discarded.
    - Pygame's pixel view uses the layout ``(width, height, channels)``.
    - The GPU array is transposed and made C-contiguous before being passed to ``frombuffer()``.
    - The returned surface always uses a 24-bit RGB pixel format.

|

.. py:function:: sepia_rgb_array_gpu(rgb_array)

    Applies a GPU-accelerated Sepia filter in-place to a NumPy RGB image array using CuPy.

    The function processes a three-dimensional NumPy array containing unsigned 8-bit image data. The expected array layout is ``(width, height, channels)``, where the first two dimensions represent the image dimensions and the last dimension contains either three RGB channels or four RGBA channels.

    The image data is transferred to GPU memory using ``cp.asarray()``. The Sepia transformation is then calculated by ``sepia_kernel()``, which processes the red, green, and blue channels independently.

    The resulting RGB channels are transferred back to CPU memory and copied into the corresponding channels of the original NumPy array. The input array is therefore modified directly without creating a separate output image array.

    **Example Usage:**

    .. code-block:: python

        import numpy as np

        # Create a sample RGB image.
        rgb_array = np.full(
            (640, 480, 3),
            255,
            dtype=np.uint8
        )

        # Apply the GPU-accelerated Sepia filter.
        sepia_rgb_array_gpu(rgb_array)

        # The original array now contains the processed RGB values.

    **Parameters:**

    :param numpy.ndarray rgb_array: Three-dimensional NumPy array representing an RGB or RGBA image. Expected shape is ``(width, height, 3)`` or ``(width, height, 4)`` and data type must be ``numpy.uint8``.

    **Returns:**

    :rtype: None

    Modifies the input ``rgb_array`` in-place. The function does not return a value.

    **Raises:**

    :raises TypeError: If ``rgb_array`` is not a ``numpy.ndarray`` instance.
    :raises ValueError: If ``rgb_array`` does not have the ``numpy.uint8`` data type, if it is not three-dimensional, if its channel count is neither 3 nor 4, or if its width or height is zero.

    **Notes:**

    - The Sepia transformation is performed on the GPU using CuPy.
    - The original NumPy array is modified in-place.
    - Both three-channel RGB and four-channel RGBA arrays are accepted.
    - Only the first three channels (Red, Green, and Blue) are processed.
    - For four-channel RGBA arrays, the alpha channel is left unchanged.
    - Each processed RGB channel is transferred back from GPU memory separately using ``.get()``.
    - The expected array layout is ``(width, height, channels)``.

|

.. py:function:: sepia_buffer_gpu(tuple grid_, tuple block_, const Py_ssize_t w, const Py_ssize_t h, unsigned char [::1] bgr_array, bint format_32=False)

    Applies a GPU-accelerated Sepia filter in-place to a packed BGR or BGRA image buffer using a CUDA kernel.

    The function accepts a contiguous one-dimensional unsigned-byte buffer containing packed image data. Each pixel occupies either three bytes (BGR) or four bytes (BGRA), depending on the ``format_32`` parameter.

    The input buffer is transferred to GPU memory using CuPy. The CUDA ``sepia_buffer_kernel()`` processes the image in parallel, applying the Sepia transformation to the Blue, Green, and Red channels. For BGRA images, the alpha channel is preserved because the kernel modifies only the color channels.

    After processing, the GPU data is transferred back to CPU memory and copied into the original buffer using ``memcpy()``. The input buffer is therefore modified in-place without creating a separate image buffer.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from pygame.image import tostring

        surface = pygame.image.load("image.png").convert()

        w, h = surface.get_size()
        grid, block = grid_block(w, h)

        # Obtain the packed BGR pixel data.
        pixels = bytearray(tostring(surface, "BGR"))

        # Apply the GPU Sepia filter.
        sepia_buffer_gpu(
            grid,
            block,
            w,
            h,
            pixels,
            format_32=False
        )

    **Parameters:**

    :param tuple grid_: CUDA grid dimensions used for the kernel launch.
    :param tuple block_: CUDA thread-block dimensions used for the kernel launch.
    :param Py_ssize_t w: Image width in pixels. Must be greater than zero.
    :param Py_ssize_t h: Image height in pixels. Must be greater than zero.
    :param unsigned char [::1] bgr_array: Contiguous one-dimensional unsigned-byte buffer containing packed BGR or BGRA pixel data. Expected length is ``w * h * 3`` for BGR or ``w * h * 4`` for BGRA.
    :param bint format_32: Selects the input pixel format. ``False`` indicates BGR (3 bytes per pixel), while ``True`` indicates BGRA (4 bytes per pixel). Default is ``False``.

    **Returns:**

    :rtype: None

    Modifies ``bgr_array`` in-place. The function does not return a value.

    **Raises:**

    :raises TypeError: If ``bgr_array`` is neither a NumPy array nor a compatible memoryview.
    :raises ValueError: If the image dimensions are invalid, if the CUDA grid and block dimensions do not match the image dimensions, or if the buffer length does not match the expected BGR or BGRA image size.

    **Notes:**

    - The Sepia transformation is performed on the GPU using ``sepia_buffer_kernel()``.
    - The input buffer is modified in-place.
    - BGR pixels occupy 3 bytes; BGRA pixels occupy 4 bytes.
    - The alpha channel is preserved for BGRA buffers.
    - The expected buffer length is calculated from the image dimensions and selected pixel format.
    - The CUDA grid and block dimensions must satisfy:

      .. math::

          grid_x \times block_x = w

          grid_y \times block_y = h

    - The processed GPU data is transferred back to CPU memory before being copied into the original buffer.

|

.. py:function:: bpf_gpu(object surface_, unsigned char threshold_=128)

    Applies a GPU-accelerated Bright Pass Filter (BPF) to a Pygame surface and returns a new RGB surface.

    The function obtains a three-dimensional RGB pixel view of the source ``pygame.Surface`` using ``pixels3d()`` and transfers the image data to GPU memory using CuPy.

    The GPU-based ``bpf_cupy()`` operation calculates pixel luminance using an integer approximation of the ITU-R BT.601 luma coefficients. Pixels whose luminance is greater than the specified threshold are retained and scaled according to their luminance. Pixels with luminance equal to or below the threshold are set to black.

    After GPU processing, the image is transposed from Pygame's ``(width, height, channels)`` layout to ``(height, width, channels)`` and converted into a new 24-bit RGB Pygame surface.

    The original surface is not modified. If the source surface contains an alpha channel, it is not included in the output.

    **Example Usage:**

    .. code-block:: python

        import pygame

        # Load the source image.
        surface = pygame.image.load("image.png").convert_alpha()

        # Apply the Bright Pass Filter.
        bright_surface = bpf_gpu(
            surface,
            threshold_=128
        )

        # Display or save the resulting RGB image.
        pygame.image.save(bright_surface, "bright_pass.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to process. Supports 24-bit RGB and 32-bit RGBA surfaces.
    :param unsigned char threshold_: Luminance threshold in the range ``[0, 255]``. Pixels with luminance greater than this value are processed; pixels with luminance equal to or below it are set to black. Default is ``128``.

    **Returns:**

    :rtype: pygame.Surface

    Returns a new 24-bit RGB Pygame surface containing the Bright Pass Filter result. The output has the same width and height as the source surface. The original surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the source surface does not use a 24-bit or 32-bit pixel format, if its pixel data cannot be referenced as a three-dimensional array, or if its dimensions are invalid.

    **Notes:**

    - The Bright Pass Filter is performed on the GPU using CuPy.
    - Luminance is calculated using an integer approximation of the ITU-R BT.601 coefficients.
    - Only the RGB channels are processed.
    - The alpha channel of a 32-bit source surface is not passed to the BPF operation and is discarded in the returned image.
    - The source surface is not modified.
    - Pygame's ``pixels3d()`` view uses the layout ``(width, height, channels)``.
    - The processed GPU array is transposed before being converted into the output surface.
    - The returned surface always uses a 24-bit RGB pixel format.

|

.. py:function:: bpf_inplace_gpu(tuple grid_, tuple block_, surface_, unsigned char threshold_=128)

    Applies a GPU-accelerated Bright Pass Filter (BPF) directly to a Pygame surface.

    The function obtains a three-dimensional pixel view of the source ``pygame.Surface`` and transfers the RGB image data to GPU memory using CuPy. The Bright Pass Filter is then applied using a CUDA kernel operating on the RGB channels.

    Pixel luminance is calculated using an integer approximation of the ITU-R BT.601 coefficients. Pixels with luminance greater than the specified threshold are retained and scaled according to their brightness. Pixels with luminance equal to or below the threshold are set to black.

    After GPU processing, the resulting RGB data is copied back into the original surface pixel buffer. The supplied surface is therefore modified in-place, without creating a new Pygame surface.

    **Example Usage:**

    .. code-block:: python

        import pygame

        surface = pygame.image.load("image.png").convert()

        w, h = surface.get_size()
        grid, block = grid_block(w, h)

        # Apply the Bright Pass Filter directly to the surface.
        bpf_inplace_gpu(
            grid,
            block,
            surface,
            threshold_=128
        )

        pygame.image.save(surface, "bright_pass.png")

    **Parameters:**

    :param tuple grid_: CUDA grid dimensions used to launch the BPF kernel.
    :param tuple block_: CUDA thread-block dimensions used to launch the BPF kernel.
    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit RGB and 32-bit RGBA pixel formats.
    :param unsigned char threshold_: Luminance threshold in the range ``[0, 255]``. Pixels with luminance greater than this value are processed; pixels with luminance equal to or below it are set to black. Default is ``128``.

    **Returns:**

    :rtype: None

    Modifies the supplied Pygame surface in-place. The function does not return a value.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use a 24-bit or 32-bit pixel format, if its pixel data cannot be referenced as a three-dimensional array, or if its width or height is less than one.

    **Notes:**

    - The Bright Pass Filter is performed on the GPU.
    - Pixel luminance is calculated using an integer approximation of the ITU-R BT.601 coefficients.
    - Only the RGB channels are processed.
    - The original surface is modified in-place.
    - No additional Pygame output surface is created.
    - The CUDA grid and block dimensions must be compatible with the surface dimensions.
    - The alpha channel of a 32-bit surface is not described as being modified by the BPF operation.
    - The expected Pygame pixel-array layout is ``(width, height, channels)``.

|

.. py:function:: bpf_buffer_gpu(tuple grid, tuple block, const Py_ssize_t w, const Py_ssize_t h, unsigned char [::1] bgr_array, const unsigned char bytesize, unsigned char threshold_=128, bint format_32=False)

    Applies a GPU-accelerated Bright Pass Filter (BPF) to a packed BGR or BGRA image buffer using a CUDA kernel.

    The function transfers the input pixel buffer to GPU memory using CuPy and processes the image in parallel using the BPF CUDA kernel. The filtered image data is then transferred back to CPU memory and copied into the original buffer.

    The operation modifies the supplied buffer in-place without creating a separate output image.

    The input buffer must contain contiguous packed pixel data, with three bytes per pixel for BGR or four bytes per pixel for BGRA.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from pygame.image import tostring

        surface = pygame.image.load("image.png").convert()

        w, h = surface.get_size()
        grid, block = grid_block(w, h)

        # Extract packed BGR pixel data.
        pixels = bytearray(tostring(surface, "BGR"))

        # Apply the Bright Pass Filter.
        bpf_buffer_gpu(
            grid,
            block,
            w,
            h,
            pixels,
            3,
            threshold_=128,
            format_32=False
        )

    **Parameters:**

    :param tuple grid: CUDA grid dimensions, expressed as the number of blocks along each grid dimension.
    :param tuple block: CUDA block dimensions, expressed as the number of threads per block.
    :param Py_ssize_t w: Image width in pixels.
    :param Py_ssize_t h: Image height in pixels.
    :param unsigned char [::1] bgr_array: Contiguous one-dimensional image buffer containing packed BGR or BGRA pixel data. The buffer is modified in-place.
    :param unsigned char bytesize: Number of bytes per pixel. Use ``3`` for BGR or ``4`` for BGRA.
    :param unsigned char threshold_: Threshold used by the Bright Pass Filter. Default is ``128``.
    :param bint format_32: Indicates whether the image uses a 32-bit BGRA pixel format. ``True`` selects BGRA (4 bytes per pixel); ``False`` selects BGR (3 bytes per pixel). Default is ``False``.

    **Returns:**

    :rtype: None

    Modifies ``bgr_array`` in-place with the filtered pixel data. The function does not return a value.

    **Raises:**

    :raises TypeError: If ``bgr_array`` is neither a NumPy array nor a compatible memoryview.
    :raises ValueError: If the input buffer is empty or its length does not match the expected image dimensions and pixel format.

    **Notes:**

    - The Bright Pass Filter is performed on the GPU using a CUDA kernel.
    - The original input buffer is modified in-place.
    - BGR images use 3 bytes per pixel; BGRA images use 4 bytes per pixel.
    - ``bytesize`` specifies the number of bytes per pixel, while ``format_32`` indicates the selected pixel format.
    - The CUDA grid and block dimensions determine the execution configuration.
    - The processed GPU data is transferred back to CPU memory and copied into the original buffer.

|

.. py:function:: grayscale_bt601_gpu(object surface_)

    Converts a Pygame surface to grayscale using GPU acceleration and the ITU-R BT.601 luminance standard.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the pixel data to GPU memory as a CuPy array. A grayscale CUDA kernel processes the RGB channels using the BT.601 luminance calculation.

    After GPU processing, the resulting pixel data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import grayscale_bt601_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()
        grayscale_surface = grayscale_bt601_gpu(surface)

        pygame.image.save(grayscale_surface, "grayscale.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing 24-bit or 32-bit RGB pixel data.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the grayscale image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface pixel data cannot be exposed as a three-dimensional RGB view, or if its width or height is less than one.

    **Notes:**

    - Grayscale conversion uses the ITU-R BT.601 luminance standard.
    - GPU processing is performed using CuPy and a CUDA kernel.
    - The source surface supports 24-bit and 32-bit pixel formats.
    - The resulting surface is always 24-bit RGB; the original alpha channel is not included.
    - Pygame's three-dimensional surface view uses the layout ``(width, height, channels)``.
    - The resulting CuPy array is transposed to ``(height, width, channels)`` before being passed to ``pygame.image.frombuffer()``.
    - The original surface remains unchanged.

|

.. py:function:: grayscale_bt709_gpu(object surface_)

    Converts a Pygame surface to grayscale using GPU acceleration and the ITU-R BT.709 luma standard.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the pixel data to GPU memory using CuPy. A CUDA grayscale kernel then processes the RGB channels using the BT.709 luma coefficients.

    The kernel implements the coefficients using fixed-point integer arithmetic, avoiding floating-point calculations during pixel processing.

    After GPU processing, the resulting grayscale RGB data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import grayscale_bt709_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()
        grayscale_surface = grayscale_bt709_gpu(surface)

        pygame.image.save(grayscale_surface, "grayscale_bt709.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing 24-bit or 32-bit RGB pixel data.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the grayscale image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface pixel data cannot be exposed as a three-dimensional RGB view, or if its width or height is less than one.

    **Notes:**

    - Grayscale conversion uses the ITU-R BT.709 luma standard.
    - The BT.709 luma calculation is:

      .. math::

          Y = 0.2126R + 0.7152G + 0.0722B

    - The CUDA kernel implements the coefficients using fixed-point integer arithmetic.
    - GPU processing is performed using CuPy and a CUDA kernel.
    - The source surface supports 24-bit and 32-bit pixel formats.
    - The resulting surface is always 24-bit RGB; the original alpha channel is not included.
    - Pygame exposes the three-dimensional pixel view using the layout ``(width, height, channels)``.
    - The processed array is transposed to ``(height, width, channels)`` before being converted into the output surface.
    - The original surface remains unchanged.

|

.. py:function:: median_generic_filter_gpu(object surface_, unsigned int size_=5)

    Applies a GPU-accelerated generic median filter to a Pygame surface using CuPy and a CUDA kernel.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory. The generic median filter kernel processes each color channel independently, replacing pixel values with the median of the neighboring pixels within the specified filter window.

    The filtered RGB data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    The generic implementation uses a ``double`` buffer to store neighborhood values. This provides flexibility for median-filter processing but can be slower than specialized GPU median filters optimized for 8-bit image data.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import median_generic_filter_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply a 5x5 median filter.
        filtered_surface = median_generic_filter_gpu(
            surface,
            size_=5
        )

        pygame.image.save(filtered_surface, "median_filtered.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing 24-bit or 32-bit RGB pixel data.
    :param unsigned int size_: Size of the median-filter neighborhood. Must be greater than zero. Default is ``5``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the median-filtered image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If ``size_`` is less than ``1``, if the surface pixel data cannot be exposed as a three-dimensional RGB view, or if the surface width or height is less than one.

    **Notes:**

    - The median filter operates independently on the red, green, and blue channels.
    - GPU processing is performed using CuPy and a generic CUDA median-filter kernel.
    - The generic kernel uses a ``double`` buffer for neighborhood values, which may require more processing time than specialized kernels designed for 8-bit image data.
    - The source surface supports 24-bit and 32-bit pixel formats.
    - The resulting surface is always 24-bit RGB; the original alpha channel is not included.
    - Pygame exposes the three-dimensional pixel view using the layout ``(width, height, channels)``.
    - The processed CuPy array is transposed to ``(height, width, channels)`` before being converted into the output surface.
    - The original surface remains unchanged.

|

.. py:function:: median_filter_gpu(object surface_, unsigned int size_=5)

    Applies a GPU-accelerated median filter to a Pygame surface using CuPy and ``cupyx.scipy.ndimage.median_filter``.

    A median filter is a non-linear image-processing operation commonly used to reduce noise while preserving edges. Each pixel is replaced by the median value of its surrounding neighborhood. The operation is performed independently on the red, green, and blue channels.

    The function obtains a three-dimensional RGB pixel view of the source surface, transfers the image data to GPU memory, and applies the median filter using CuPy. The processed pixel data is then transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface.

    The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import median_filter_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply a 5x5 median filter.
        filtered_surface = median_filter_gpu(
            surface,
            size_=5
        )

        pygame.image.save(filtered_surface, "median_filtered.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param unsigned int size_: Size of the median-filter neighborhood. Must be greater than zero. Default is ``5``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the median-filtered image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If ``size_`` is less than or equal to zero, if the surface does not use 3 or 4 bytes per pixel, if its pixel data cannot be referenced as a three-dimensional array, or if its width or height is less than one.

    **Notes:**

    - The red, green, and blue channels are filtered independently.
    - GPU processing is performed using CuPy and ``cupyx.scipy.ndimage.median_filter``.
    - The input surface is not modified.
    - The output is always a 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: gaussian_5x5_gpu(object surface_, unsigned char times=5)

    Applies a GPU-accelerated 5x5 Gaussian blur to a Pygame surface using CuPy and ``cupyx.scipy.ndimage.convolve``.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory. A predefined 5x5 Gaussian kernel, ``gaussian_kernel_5x5``, is applied independently to the red, green, and blue channels.

    The convolution is repeated ``times`` times. Increasing this value produces progressively stronger smoothing.

    After processing, the resulting RGB data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import gaussian_5x5_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply the 5x5 Gaussian blur five times.
        blurred_surface = gaussian_5x5_gpu(
            surface,
            times=5
        )

        pygame.image.save(blurred_surface, "gaussian_blur.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param unsigned char times: Number of times the 5x5 Gaussian convolution is applied. Must be greater than zero. Default is ``5``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the blurred image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if its pixel data cannot be referenced as a three-dimensional array, if its width or height is less than one, or if ``times`` is zero.

    **Notes:**

    - The Gaussian blur uses the predefined ``gaussian_kernel_5x5``.
    - The red, green, and blue channels are processed independently.
    - The convolution is repeated ``times`` times.
    - GPU processing uses CuPy and ``cupyx.scipy.ndimage.convolve``.
    - Increasing ``times`` produces progressively stronger smoothing.
    - The input surface is not modified.
    - The output is always a 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: gaussian_3x3_gpu(object surface_, unsigned char times=5)

    Applies a GPU-accelerated 3x3 Gaussian blur to a Pygame surface using CuPy and ``cupyx.scipy.ndimage.convolve``.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory. A predefined 3x3 Gaussian kernel, ``gaussian_kernel_3x3``, is applied independently to the red, green, and blue channels.

    The convolution is repeated ``times`` times. Increasing this value produces progressively stronger smoothing.

    After GPU processing, the resulting RGB data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import gaussian_3x3_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply the 3x3 Gaussian blur five times.
        blurred_surface = gaussian_3x3_gpu(
            surface,
            times=5
        )

        pygame.image.save(blurred_surface, "gaussian_blur_3x3.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param unsigned char times: Number of times the 3x3 Gaussian convolution is applied. Must be greater than zero. Default is ``5``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the blurred image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if its pixel data cannot be referenced as a three-dimensional array, if its width or height is less than one, or if ``times`` is zero.

    **Notes:**

    - The Gaussian blur uses the predefined ``gaussian_kernel_3x3``.
    - The red, green, and blue channels are processed independently.
    - The convolution is repeated ``times`` times.
    - GPU processing uses CuPy and ``cupyx.scipy.ndimage.convolve``.
    - The convolution uses ``mode='constant'`` with ``cval=0.0`` for pixels outside the image boundaries.
    - Increasing ``times`` produces progressively stronger smoothing.
    - The input surface is not modified.
    - The output is always a 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: sobel_gpu(object surface_)

    Applies the Sobel edge detection filter to a Pygame surface using GPU acceleration and CuPy.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory. The Sobel filter is then applied using ``sobel_cupy()``, which performs the edge detection operation on the GPU.

    The implementation uses the red channel (R) to calculate image gradients. It therefore assumes that the input image is grayscale, with identical intensity values in the red, green, and blue channels. If the input is a color image, the detected edges are determined by the red channel only and may differ from the edges perceived in the full-color image.

    After GPU processing, the resulting image data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import sobel_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply Sobel edge detection.
        edge_surface = sobel_gpu(surface)

        pygame.image.save(edge_surface, "sobel_edges.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing 24-bit or 32-bit RGB pixel data.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the Sobel edge detection result. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface has invalid dimensions or its pixel data cannot be exposed as a three-dimensional array.

    **Notes:**

    - GPU processing is performed using CuPy and ``sobel_cupy()``.
    - The Sobel operation uses the red channel (R) for edge detection.
    - The function assumes that the input image is grayscale, with identical intensity values across the RGB channels.
    - For non-grayscale input, the detected edges are based exclusively on the red channel.
    - The resulting image retains the RGB format, but only the red channel is modified by the Sobel operation.
    - The output is always a 24-bit RGB surface.
    - The original surface remains unchanged.

|

.. py:function:: prewitt_gpu(object surface_)

    Applies the Prewitt edge detection filter to a Pygame surface using GPU acceleration and CuPy.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory. The predefined Prewitt filter is then applied to the red channel using ``prewitt_cupy()``.

    The resulting edge-detection data is written to all three RGB channels, producing a grayscale edge image.

    For accurate grayscale edge detection, the input image should contain equivalent intensity values in its red, green, and blue channels. If the input is a color image, the detected edges are determined exclusively by the red channel.

    After GPU processing, the resulting RGB data is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import prewitt_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply Prewitt edge detection.
        edge_surface = prewitt_gpu(surface)

        pygame.image.save(edge_surface, "prewitt_edges.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the Prewitt edge-detection result. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if its pixel data cannot be referenced as a three-dimensional array, or if its width or height is less than one.

    **Notes:**

    - GPU processing is performed using CuPy and the predefined Prewitt kernel in ``prewitt_cupy()``.
    - Prewitt edge detection is applied exclusively to the red channel.
    - The resulting edge image is written to all three RGB channels, producing a grayscale output.
    - For accurate grayscale edge detection, the input RGB channels should contain equivalent intensity values.
    - The input surface is not modified.
    - The output is always a 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: canny_gpu(object surface_)

    Applies the Canny edge detection algorithm to a Pygame surface using GPU acceleration.

    The function obtains a three-dimensional RGB pixel view of the source surface and processes the red channel using GPU-accelerated Canny edge detection.

    The resulting edge map is copied to all three RGB channels, producing a grayscale edge-detection image.

    For consistent edge detection across the image, a grayscale input is recommended, with equivalent intensity values in the red, green, and blue channels. If the input is a color image, edge detection is based exclusively on the red channel.

    The processed image is converted into a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import canny_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply Canny edge detection.
        edge_surface = canny_gpu(surface)

        pygame.image.save(edge_surface, "canny_edges.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the Canny edge-detection result. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if its pixel data cannot be accessed as a three-dimensional array, or if its width or height is zero or negative.

    **Notes:**

    - Canny edge detection is applied exclusively to the red channel.
    - The resulting edge map is copied to the red, green, and blue channels, producing a grayscale output.
    - A grayscale input image is recommended for consistent results.
    - For color input, edge detection is based on the red channel only.
    - The original surface is not modified.
    - The output is always a 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: color_reduction_gpu(object surface_, int color_number=8)

    Applies GPU-accelerated color quantization to a Pygame surface, reducing the number of available intensity levels in each RGB channel.

    The red, green, and blue channels are quantized independently. The ``color_number`` parameter determines the number of intensity levels available for each channel.

    For example, setting ``color_number=8`` provides approximately 8 intensity levels per channel, resulting in a theoretical maximum of 512 possible RGB color combinations (8 × 8 × 8).

    Higher values preserve more color detail, while lower values produce stronger color reduction and a more posterized appearance.

    The processed image is returned as a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import color_reduction_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Reduce each RGB channel to 8 intensity levels.
        reduced_surface = color_reduction_gpu(surface, color_number=8)

        pygame.image.save(reduced_surface, "color_reduced.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param int color_number: Number of quantization levels available for each individual RGB channel. Must be greater than zero. Defaults to ``8``.

        Examples:

        - ``2``: 2 levels per channel.
        - ``4``: 4 levels per channel.
        - ``8``: 8 levels per channel.
        - ``16``: 16 levels per channel.

        The theoretical maximum number of RGB color combinations is ``color_number ** 3``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the color-quantized image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a valid ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if its dimensions are invalid, if its pixel data cannot be referenced as a three-dimensional array, or if ``color_number`` is less than or equal to zero.

    **Notes:**

    - Quantization is performed independently on the red, green, and blue channels.
    - The maximum number of possible RGB combinations is determined by ``color_number ** 3``.
    - A smaller ``color_number`` produces a stronger posterization effect.
    - A larger ``color_number`` preserves more of the original color information.
    - The output is always a new 24-bit RGB surface, including when the input is 32-bit.
    - The original surface is not modified.

|

.. py:function:: hsv_gpu(object surface_, const float val_, tuple grid_=None, tuple block_=None)

    Applies GPU-accelerated HSV hue rotation to a Pygame surface using a CUDA kernel through CuPy.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the pixel data to GPU memory as a ``float32`` CuPy array. RGB channel values are normalized before being processed by ``hsv_cupy()``.

    The CUDA kernel converts each pixel from RGB to HSV, modifies its hue component according to ``val_``, and converts the resulting HSV values back to RGB.

    After GPU processing, the resulting image is converted back to 8-bit RGB data and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import hsv_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA grid and block dimensions.
        grid, block = grid_block(surface.get_width(), surface.get_height())

        # Apply HSV hue rotation.
        rotated_surface = hsv_gpu(
            surface,
            val_=0.5,
            grid_=grid,
            block_=block
        )

        pygame.image.save(rotated_surface, "hue_rotated.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel). Only the RGB channels are processed.
    :param float val_: Normalized hue rotation value in the range ``[0.0, 1.0]``. The exact angular interpretation is determined by the ``rgb2hsv`` CUDA kernel.
    :param tuple grid_: CUDA grid dimensions in ``(x, y)`` format. Both dimensions must be positive integers. Defaults to ``None``.
    :param tuple block_: CUDA block dimensions in ``(x, y)`` format. Both dimensions must be positive integers, and the resulting number of threads must comply with the CUDA device limits. Defaults to ``None``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the HSV hue-rotated image. The source surface is not modified. An alpha channel from a 32-bit input surface is not preserved.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance, or if ``grid_`` or ``block_`` is not a tuple containing two integers.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if ``grid_`` or ``block_`` is missing or contains invalid dimensions, if the pixel data cannot be accessed as a three-dimensional RGB array, if the surface dimensions are invalid, or if ``val_`` is outside the range ``[0.0, 1.0]``.

    **Notes:**

    - RGB channel values are converted to ``float32`` before GPU processing.
    - RGB-to-HSV conversion, hue modification, and HSV-to-RGB conversion are performed by the CUDA kernel.
    - The processed image remains in GPU memory until it is transferred back to CPU memory.
    - CUDA grid and block dimensions must be valid for the target GPU.
    - The original surface is not modified.
    - The output is always a new 24-bit RGB surface.
    - The original alpha channel is not included in the output.

|

.. py:function:: bloom_gpu(object surface_, unsigned char threshold_=128, bint fast_=True, unsigned int flag_=pygame.BLEND_RGB_ADD, unsigned short int factor_=0)

    Applies a GPU-accelerated bloom effect to a Pygame surface by extracting bright image regions, blurring them at multiple resolutions, and additively blending the resulting layers onto a copy of the original image.

    The processing pipeline uses a bright-pass filter to isolate pixels above the specified brightness threshold. Gaussian blur is then applied to the extracted bright regions, and the resulting images are upscaled to the original resolution.

    Each downscaled image is generated independently from the original GPU image rather than from a previously downscaled image.

    The number of bloom layers processed depends on ``fast_``:

    - When ``fast_=True``, fewer downscaled layers are processed to reduce GPU and CPU workload.
    - When ``fast_=False``, the available x2, x4, x8, and x16 resolution layers are processed to produce a more detailed multi-resolution bloom effect.

    The processed layers are converted back to Pygame surfaces and additively blended onto a copy of the original surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import bloom_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply GPU-accelerated bloom.
        bloom_surface = bloom_gpu(
            surface,
            threshold_=128,
            fast_=True,
            factor_=0
        )

        pygame.image.save(bloom_surface, "bloom_effect.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit RGB and 32-bit RGBA pixel formats.
    :param unsigned char threshold_: Brightness threshold used by the bright-pass filter. Pixels below the threshold are suppressed, while brighter pixels contribute to the bloom effect. Valid range: ``0`` to ``255``. Defaults to ``128``.
    :param bool fast_: Controls the number of bloom layers processed. When ``True``, fewer downscaled layers are processed for better performance. When ``False``, the available x2, x4, x8, and x16 layers are processed for a more detailed bloom effect. Defaults to ``True``.
    :param unsigned int flag_: Pygame blending flag intended for combining bloom layers with the original surface. Defaults to ``pygame.BLEND_RGB_ADD``.

        **Note:** The current implementation uses ``pygame.BLEND_RGB_ADD`` directly. The ``flag_`` argument is therefore not currently used.
    :param unsigned short int factor_: Initial downscaling factor applied to the input surface before GPU processing. Valid range: ``0`` to ``4``. The value determines the initial resolution reduction using a bit shift:

        - ``0``: No initial reduction.
        - ``1``: Divide each dimension by 2.
        - ``2``: Divide each dimension by 4.
        - ``3``: Divide each dimension by 8.
        - ``4``: Divide each dimension by 16.

        Defaults to ``0``.

    **Returns:**

    :rtype: pygame.Surface

    A copy of the input Pygame surface with the generated bloom layers additively blended onto it. The original surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface is not a 24-bit or 32-bit surface, if ``factor_`` is greater than ``4``, or if the resulting image is too small to generate the required downscaled bloom levels.

    **Notes:**

    - Each bloom layer follows the processing sequence: ``downscale -> bright-pass filter -> Gaussian blur -> upscale``.
    - Each downscaled image is generated from the original GPU image, not from another downscaled layer.
    - In fast mode, fewer resolution levels are processed to reduce computational workload.
    - Normal mode processes the available x2, x4, x8, and x16 resolution layers.
    - Bloom layers are additively blended onto a copy of the original surface.
    - Although ``flag_`` is provided as a parameter, the current implementation uses ``pygame.BLEND_RGB_ADD`` directly.
    - The input surface is not modified.

|

.. py:function:: bloom_array(object gpu_array_, unsigned int threshold_=128, bint fast_=True, int flag_=pygame.BLEND_RGB_ADD, object mask_=None)

    Applies a multi-resolution bloom effect to an image represented by a GPU-resident CuPy array.

    The function generates progressively smaller versions of the input image at x2, x4, x8, and x16 resolutions. A bright-pass filter isolates high-intensity pixels in each resolution level, and Gaussian blur is applied to the extracted bright regions to create a glow effect.

    The processed layers are returned as Pygame surfaces at their respective downscaled resolutions. They can subsequently be upscaled and blended with the original image to produce the final bloom effect.

    The number of resolution levels used depends on ``fast_``:

    - When ``fast_=True``, only the x16 downscaled level is used, reducing processing time.
    - When ``fast_=False``, the x2, x4, x8, and x16 levels are processed to produce a richer multi-resolution bloom effect.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import cupy as cp
        from PygameShader import bloom_array

        pygame.init()

        # Example GPU image array with uint8 RGB data.
        gpu_array = cp.asarray(
            pygame.surfarray.array3d(
                pygame.image.load("image.png").convert()
            ),
            dtype=cp.uint8
        )

        # Generate bloom layers.
        bloom_surfaces = bloom_array(
            gpu_array,
            threshold_=128,
            fast_=True
        )

        # Access the x16 bloom layer in fast mode.
        s16 = bloom_surfaces[3]

    **Parameters:**

    :param cupy.ndarray gpu_array_: Three-dimensional CuPy array containing the source image in GPU memory. The array must use the ``cupy.uint8`` data type.
    :param unsigned int threshold_: Brightness threshold used by the bright-pass filter. Pixels above this value contribute to the bloom effect. Valid range: ``[0, 255]``. Defaults to ``128``.
    :param bool fast_: Controls the number of downscaled resolution levels processed. When ``True``, only the x16 level is used. When ``False``, the x2, x4, x8, and x16 levels are processed. Defaults to ``True``.
    :param int flag_: Pygame blending mode intended for merging the bloom effect layers. Defaults to ``pygame.BLEND_RGB_ADD``.
    :param object mask_: Reserved for future implementations. This parameter is currently unused and defaults to ``None``.

    **Returns:**

    :rtype: tuple of pygame.Surface

    A tuple containing the processed bloom effect surfaces at the x2, x4, x8, and x16 downscaling levels, in that order. When ``fast_=True``, only the x16 level is used.

    **Notes:**

    - The input image is expected to be a GPU-resident CuPy array with ``uint8`` elements.
    - The bloom effect is generated using progressively smaller image resolutions.
    - Each resolution level undergoes bright-pass filtering and Gaussian blurring.
    - In fast mode, only the x16 downscaled level is used.
    - In normal mode, all four resolution levels are processed.
    - The ``mask_`` parameter is currently unused.
    - The ``flag_`` parameter specifies the intended blending mode for subsequent layer composition.

|

.. py:function:: cartoon_gpu(object surface_, unsigned char sobel_threshold_=128, unsigned char median_kernel_=3, unsigned int color_=8, bint contour_=False, unsigned char flag_=BLEND_RGB_ADD)

    Applies a GPU-accelerated cartoon effect to a Pygame surface by combining edge detection, median filtering, and color quantization.

    The processing pipeline uses Sobel edge detection to identify image boundaries, median filtering to reduce noise while preserving edges, and color reduction to produce a simplified, posterized appearance.

    An optional contour effect can be enabled to emphasize detected edges. The resulting cartoon image is returned as a Pygame surface.

    Supports both 24-bit RGB and 32-bit RGBA input surfaces.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import cartoon_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply the cartoon effect.
        cartoon_surface = cartoon_gpu(
            surface,
            sobel_threshold_=128,
            median_kernel_=3,
            color_=8,
            contour_=True
        )

        pygame.image.save(cartoon_surface, "cartoon_effect.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit RGB and 32-bit RGBA formats.
    :param unsigned char sobel_threshold_: Threshold value used by the Sobel edge detection filter. Defaults to ``128``.
    :param unsigned char median_kernel_: Kernel size used by the median filter to reduce noise while preserving image edges. Defaults to ``3``.
    :param unsigned int color_: Number of color levels used for color reduction. Smaller values produce stronger color simplification and a more posterized appearance. Defaults to ``8``.
    :param bool contour_: Enables or disables contour outlining based on the detected edges. When ``True``, contours are drawn to emphasize image boundaries. Defaults to ``False``.
    :param unsigned char flag_: Pygame blending flag used to combine the effect with the original image. Defaults to ``BLEND_RGB_ADD``.

        Available blending modes include:

        - ``BLEND_RGB_ADD``
        - ``BLEND_RGB_SUB``
        - ``BLEND_RGB_MULT``
        - ``BLEND_RGB_MAX``
        - ``BLEND_RGB_MIN``

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the processed cartoon effect.

    **Notes:**

    - The effect combines Sobel edge detection, median filtering, and color quantization.
    - ``sobel_threshold_`` controls the edge detection threshold.
    - ``median_kernel_`` controls the median filtering kernel size.
    - ``color_`` controls the number of color levels used in the cartoon effect.
    - Set ``contour_=True`` to enable contour outlining.
    - Supports 24-bit and 32-bit input surfaces.

|

.. py:function:: sharpen_gpu(object surface_, unsigned char repeat=1)

    Applies a GPU-accelerated 3x3 sharpening filter to a Pygame surface using CuPy and ``cupyx.scipy.ndimage.generic_filter()``.

    The function obtains a three-dimensional RGB pixel view of the input surface and transfers the image data to GPU memory. The predefined sharpening kernel is applied independently to the red, green, and blue channels.

    The sharpening kernel is selected according to the requested number of passes:

    - A single pass uses a stronger sharpening kernel to produce a more pronounced sharpening effect.
    - Multiple passes use a softer kernel to reduce excessive sharpening and limit image degradation caused by repeated filtering.

    Each pass processes all three RGB channels independently. The filtered pixel values are converted to 8-bit unsigned integers before being stored in the GPU array.

    The resulting image is transferred back to CPU memory and used to create a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import sharpen_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply one sharpening pass.
        sharpened = sharpen_gpu(surface, repeat=1)

        # Apply multiple sharpening passes.
        sharpened_strong = sharpen_gpu(surface, repeat=3)

        pygame.image.save(sharpened, "sharpened.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the RGB image to sharpen.
    :param unsigned char repeat: Number of sharpening passes to perform. Valid range: ``[1, 10]``. A single pass uses the stronger sharpening kernel, while multiple passes use a softer kernel to reduce accumulated sharpening artifacts. Defaults to ``1``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the sharpened image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If ``repeat`` is zero or greater than ``10``, if the RGB pixel data cannot be referenced as a three-dimensional array, or if the surface has zero width or height.

    **Notes:**

    - Sharpening is performed independently on the red, green, and blue channels.
    - GPU processing uses CuPy and ``cupyx.scipy.ndimage.generic_filter()``.
    - The source RGB array has the shape ``(width, height, 3)``.
    - Before conversion to bytes for ``pygame.image.frombuffer()``, the processed array is transposed to ``(height, width, 3)``.
    - The input surface is not modified.
    - The output is always a new 24-bit RGB surface.
    - A maximum of 10 sharpening passes is allowed to limit excessive image degradation.

|

.. py:function:: ripple_effect_gpu(tuple grid, tuple block, const Py_ssize_t w, const Py_ssize_t h, object previous, object current, object texture_array, object background_array, const float dispersion, const float visual_distortion)

    Executes one GPU-accelerated water ripple simulation step on an RGB texture by launching the CUDA ``ripple_kernel``.

    The kernel updates the ripple height field using the previous simulation state stored in ``previous`` and the current state stored in ``current``. The resulting height variations are used to displace the texture coordinates of ``texture_array``, generating a distorted image that is written to ``background_array``.

    All simulation and image buffers are CuPy arrays residing in GPU memory. They are passed directly to the CUDA kernel without transferring their contents back to CPU memory.

    This function prepares the kernel arguments and launches ``ripple_kernel`` using the supplied CUDA grid and block configuration. The ripple calculations themselves are performed by the CUDA kernel.

    **Example Usage:**

    .. code-block:: python

        import cupy as cp
        from PygameShader import ripple_effect_gpu, grid_block

        w, h = 800, 600

        # Configure CUDA execution dimensions.
        grid, block = grid_block(w, h)

        # Initialize ripple simulation buffers.
        previous = cp.zeros((w, h), dtype=cp.float32)
        current = cp.zeros((w, h), dtype=cp.float32)

        # Create RGB source and destination textures.
        texture_array = cp.zeros((w, h, 3), dtype=cp.uint8)
        background_array = cp.zeros((w, h, 3), dtype=cp.uint8)

        # Execute one ripple simulation step.
        previous, current = ripple_effect_gpu(
            grid,
            block,
            w,
            h,
            previous,
            current,
            texture_array,
            background_array,
            dispersion=0.99,
            visual_distortion=1.0
        )

    **Parameters:**

    :param tuple grid: CUDA grid dimensions in ``(grid_x, grid_y)`` format. Specifies the number of CUDA blocks launched in each dimension.
    :param tuple block: CUDA block dimensions in ``(block_x, block_y)`` format. Specifies the number of threads per block in each dimension.
    :param Py_ssize_t w: Width of the texture and ripple simulation buffers.
    :param Py_ssize_t h: Height of the texture and ripple simulation buffers.
    :param object previous: CuPy ``float32`` array containing the previous ripple simulation state. Expected shape: ``(w, h)``.
    :param object current: CuPy ``float32`` array containing the current ripple simulation state. Expected shape: ``(w, h)``.
    :param object texture_array: CuPy ``uint8`` array containing the source RGB texture used for texture displacement. Expected shape: ``(w, h, 3)``.
    :param object background_array: CuPy ``uint8`` array receiving the RGB image after ripple displacement. Expected shape: ``(w, h, 3)``.
    :param float dispersion: Ripple damping coefficient passed directly to ``ripple_kernel``. Controls how much energy is removed from the simulated wave during each iteration.
    :param float visual_distortion: Texture displacement coefficient passed directly to ``ripple_kernel``. Controls the strength of the texture-coordinate displacement produced by the ripple height field.

    **Returns:**

    :rtype: tuple

    A tuple containing ``(previous, current)``. These are the same CuPy arrays supplied as input; no new ripple-state arrays are allocated by this function.

    **Notes:**

    - The actual ripple calculations and texture displacement are performed by the CUDA ``ripple_kernel``.
    - All input and output buffers remain in GPU memory during processing.
    - The source texture in ``texture_array`` is not modified.
    - The distorted RGB image is written to ``background_array``.
    - The CUDA grid and block dimensions must be compatible with the texture dimensions and kernel launch requirements.
    - The kernel is launched asynchronously according to the normal CUDA execution model. No explicit device synchronization is performed before returning.
    - The returned ripple-state buffers can be used for subsequent simulation steps, exchanging their roles between iterations as required by the simulation.
    - This function performs one simulation step only; repeated calls are required to advance the ripple animation.

|

.. py:function:: sharpen1_gpu(object surface_, tuple grid_, tuple block_)

    Applies a GPU-accelerated 5-point sharpening convolution to a Pygame surface using a custom CUDA ``RawKernel``.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory as a CuPy array. The source data is converted to ``float32`` before being processed by ``sharpen1_kernel``.

    Each RGB channel is processed independently using the following 5-point sharpening stencil::

                         -1
                   -1     5     -1
                         -1

    For each color component, the convolution calculates the sharpened pixel value as follows::

        result = -top - left + (center * 5) - right - bottom

    The CUDA kernel clamps the resulting values to the valid 8-bit image range ``[0, 255]``.

    Border pixels are excluded from the convolution because they do not have all four required neighboring pixels. The destination GPU array is allocated using ``cupy.empty()``, so border values are not explicitly initialized by the function.

    The processed image is transferred back to CPU memory and used to create a new Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import sharpen1_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA launch dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Apply GPU sharpening.
        sharpened = sharpen1_gpu(surface, grid, block)

        pygame.image.save(sharpened, "sharpened.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the RGB image to sharpen.
    :param tuple grid_: CUDA grid dimensions used to launch the RawKernel. Must provide sufficient coverage for the image dimensions.
    :param tuple block_: CUDA block dimensions used to launch the RawKernel. The total number of threads per block is ``block_x * block_y`` and must comply with the CUDA hardware limits.

    **Returns:**

    :rtype: pygame.Surface

    A new Pygame surface containing the sharpened RGB image. The original surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface pixels cannot be referenced as a three-dimensional array, or if the surface width or height is zero.

    **Notes:**

    - GPU processing is performed using a custom CUDA ``RawKernel`` named ``sharpen1_kernel``.
    - The sharpening convolution is applied independently to the red, green, and blue channels.
    - Source and destination GPU arrays use the logical shape ``(width, height, 3)``.
    - Each pixel contains three consecutive floating-point values representing red, green, and blue.
    - Source pixel data is converted to ``float32`` before convolution.
    - The CUDA kernel clamps the output values to the 8-bit range ``[0, 255]``.
    - Border pixels are not processed by the convolution and are not explicitly initialized in the destination array.
    - The CUDA grid and block dimensions must provide sufficient image coverage and comply with device launch limits.
    - The original surface is not modified.

|

.. py:function:: mirroring_gpu(object surface_, tuple grid_, tuple block_, bint format_=0)

    Applies a GPU-accelerated mirroring effect to a Pygame surface using a CUDA kernel.

    The function obtains a three-dimensional pixel view of the source surface and transfers the pixel data to GPU memory. The mirroring operation is then performed by the CUDA kernel using the supplied grid and block dimensions.

    Supports 24-bit RGB and 32-bit RGB/RGBA pixel formats (3 or 4 bytes per pixel).

    The processed image is returned as a Pygame surface containing the mirrored result.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import mirroring_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Apply the GPU mirroring effect.
        mirrored = mirroring_gpu(
            surface,
            grid,
            block,
            format_=False
        )

        pygame.image.save(mirrored, "mirrored.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface whose pixel data will be mirrored. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param tuple grid_: CUDA grid dimensions specified as ``(x, y)``. Must contain exactly two elements.
    :param tuple block_: CUDA block dimensions specified as ``(x, y)``. Must contain exactly two elements.
    :param bool format_: Selects the pixel format handling used by the GPU implementation. Defaults to ``False`` (``0``).

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the mirrored image.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance, or if ``grid_`` or ``block_`` is not a tuple containing exactly two elements.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if ``grid_`` or ``block_`` is ``None``, if the pixel buffer cannot be referenced as a three-dimensional array, or if the surface has zero width or height.

    **Notes:**

    - Pixel data is transferred to GPU memory before processing.
    - The mirroring operation is performed by a CUDA kernel.
    - The CUDA grid and block dimensions must be compatible with the image dimensions and kernel launch requirements.
    - The ``format_`` parameter controls pixel format handling in the GPU implementation.
    - Supports both 24-bit RGB and 32-bit RGB/RGBA input surfaces.

|

.. py:function:: saturation_gpu(object surface_, tuple grid_, tuple block_, float val_=1.0)

    Adjusts the colour saturation of a Pygame surface using GPU acceleration and CuPy.

    The function obtains a three-dimensional pixel view of the source surface using Pygame's ``get_view('3')`` interface and transfers the RGB pixel data to GPU memory.

    Saturation adjustment is performed in HSV colour space by the GPU implementation. The RGB image is converted to HSV, the saturation component is modified according to ``val_``, and the resulting HSV values are converted back to RGB using ``saturation_cupy()`` and ``saturation_kernel``.

    The processed image is returned as a new 24-bit RGB Pygame surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import saturation_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Increase saturation.
        saturated = saturation_gpu(
            surface,
            grid,
            block,
            val_=0.8
        )

        # Convert the image to grayscale.
        grayscale = saturation_gpu(
            surface,
            grid,
            block,
            val_=-1.0
        )

        pygame.image.save(saturated, "saturated.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Its pixel buffer must be accessible through ``get_view('3')``.
    :param tuple grid_: CUDA grid dimensions used by the saturation kernel. Must provide sufficient thread coverage to process the entire image.
    :param tuple block_: CUDA thread-block dimensions used by the saturation kernel. The total number of threads per block is ``block_x * block_y`` and must comply with CUDA hardware limits.
    :param float val_: Saturation adjustment value in the range ``[-1.0, 1.0]``.

        - ``-1.0``: Completely removes saturation, producing a grayscale image.
        - ``0.0``: Leaves the original saturation unchanged.
        - ``1.0``: Increases saturation to the maximum allowed value.

        Defaults to ``1.0``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the saturation-adjusted image.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface pixel buffer cannot be referenced as a three-dimensional array, if the surface width or height is zero, or if ``val_`` is outside the range ``[-1.0, 1.0]``.

    **Notes:**

    - Saturation adjustment is performed in HSV colour space.
    - RGB-to-HSV conversion, saturation modification, and HSV-to-RGB conversion are performed on the GPU.
    - GPU processing uses CuPy and the ``saturation_kernel`` CUDA implementation.
    - The CUDA grid and block dimensions must provide sufficient coverage for the image and comply with device launch limits.
    - The output is always a new 24-bit RGB Pygame surface.

|

.. py:function:: bilateral_gpu(object surface_, const unsigned int kernel_size_)

    Applies a GPU-accelerated bilateral filter to a Pygame surface using CuPy.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to a contiguous CuPy array in GPU memory.

    The bilateral filter is applied independently to the red, green, and blue channels using ``bilateral_cupy()`` and the custom ``bilateral_kernel`` through ``cupyx.scipy.ndimage.generic_filter()``.

    Unlike a conventional Gaussian blur, bilateral filtering performs edge-preserving smoothing by considering both the spatial distance between neighbouring pixels and their intensity differences. This reduces image noise while helping preserve important edges and boundaries.

    The filtered image is converted back to 8-bit RGB data and returned as a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import bilateral_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply bilateral filtering.
        filtered_surface = bilateral_gpu(
            surface,
            kernel_size_=5
        )

        pygame.image.save(filtered_surface, "bilateral_filtered.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit RGB and 32-bit RGBA pixel formats (3 or 4 bytes per pixel).
    :param unsigned int kernel_size_: Size of the filtering neighbourhood used by the bilateral filter. Must be greater than zero. Larger values increase the neighbourhood considered during filtering.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the bilateral-filtered image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use a 24-bit or 32-bit pixel format, if its width or height is zero, if its pixel data cannot be referenced through a three-dimensional buffer, or if ``kernel_size_`` is less than or equal to zero.

    **Notes:**

    - GPU processing uses CuPy and ``cupyx.scipy.ndimage.generic_filter()``.
    - The bilateral filter is applied independently to the red, green, and blue channels.
    - Both spatial distance and pixel intensity differences influence the filtering operation.
    - Edge-preserving smoothing helps reduce noise without excessively blurring image boundaries.
    - The original surface is not modified.
    - The output is always a new 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: emboss3x3_gpu(object surface_)

    Applies a GPU-accelerated 3x3 emboss convolution to a Pygame surface using CuPy.

    The function obtains a three-dimensional pixel view of the source surface and transfers the RGB pixel data to a contiguous CuPy array in GPU memory. The image is then processed by ``emboss3x3_cupy()`` using the predefined 3x3 emboss convolution kernel::

        [-2.0, -1.0,  0.0]
        [-1.0,  1.0,  1.0]
        [ 0.0,  1.0,  2.0]

    Each RGB channel is processed independently. The convolution emphasizes directional intensity transitions, creating a raised or engraved appearance that highlights image edges and surface details.

    The processed image is converted back to 8-bit RGB data and returned as a new 24-bit Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import emboss3x3_gpu

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Apply the 3x3 emboss effect.
        embossed = emboss3x3_gpu(surface)

        pygame.image.save(embossed, "embossed.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to process. Supports 24-bit RGB and 32-bit RGBA pixel formats (3 or 4 bytes per pixel).

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the embossed image. The source surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use a 24-bit or 32-bit pixel format, if its pixel data cannot be accessed through a three-dimensional buffer, or if its width or height is zero.

    **Notes:**

    - GPU processing uses CuPy through ``emboss3x3_cupy()``.
    - The predefined 3x3 emboss kernel is applied independently to the red, green, and blue channels.
    - The convolution emphasizes directional intensity transitions to create an embossed appearance.
    - The original surface is not modified.
    - The output is always a new 24-bit RGB surface, including when the input is 32-bit.
    - The original alpha channel is not included in the output.

|

.. py:function:: area24_gpu(const int x, const int y, object rgb_array, object mask_alpha, float intensity=<float>1.0, color=cupy.asarray([128.0, 128.0, 128.0], dtype=cupy.float32, order='C'))

    Applies an intensity-scaled alpha mask to a local RGB image area using GPU acceleration and CuPy.

    The function extracts a rectangular region from ``rgb_array`` centred around the coordinates ``(x, y)`` and applies the corresponding region of ``mask_alpha`` to the RGB channels.

    The source RGB image must use the layout ``(height, width, 3)``, where axis 0 represents the vertical coordinate (Y), axis 1 represents the horizontal coordinate (X), and axis 2 contains the RGB channels. The alpha mask must use the layout ``(height, width)``.

    Mask values are multiplied by ``ONE_255 * intensity`` to calculate an intensity factor. This factor is then applied independently to each RGB channel. The resulting pixel values are clamped to the valid 8-bit range ``[0, 255]`` and converted to ``uint8``.

    The requested area is automatically clipped when it extends beyond the image boundaries. Only the portion of the mask that overlaps the source image is processed.

    If ``x`` or ``y`` lies outside the source image, the function returns an empty Pygame surface with ``SRCALPHA``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import cupy
        from PygameShader import area24_gpu

        # Example source image and alpha mask.
        height, width = 600, 800

        rgb_array = cupy.zeros(
            (height, width, 3),
            dtype=cupy.uint8
        )

        mask_alpha = cupy.ones(
            (100, 100),
            dtype=cupy.uint8
        ) * 255

        # Apply the mask around the image centre.
        result, result_width, result_height = area24_gpu(
            width // 2,
            height // 2,
            rgb_array,
            mask_alpha,
            intensity=1.0
        )

        print("Processed area:", result_width, result_height)

    **Parameters:**

    :param int x: X-coordinate of the centre of the requested area in the source image.
    :param int y: Y-coordinate of the centre of the requested area in the source image.
    :param cupy.ndarray rgb_array: Three-dimensional CuPy array containing the source RGB image. Must use the layout ``(height, width, 3)``.
    :param cupy.ndarray mask_alpha: Two-dimensional CuPy array containing the alpha/intensity mask. Must use the layout ``(height, width)``.
    :param float intensity: Scaling factor applied to the alpha mask. The current implementation requires a value greater than zero. Defaults to ``1.0``.
    :param cupy.ndarray color: Three-element RGB colour array. Defaults to a contiguous ``float32`` CuPy array containing ``[128.0, 128.0, 128.0]``. This parameter is retained for API compatibility but is not currently used by the implementation.

    **Returns:**

    :rtype: tuple

    Returns a tuple containing ``(surface, width, height)``:

    - ``surface``: A 24-bit RGB Pygame surface containing the processed image area.
    - ``width``: Actual width of the processed area after clipping.
    - ``height``: Actual height of the processed area after clipping.

    If the requested centre coordinates are outside the source image, an empty Pygame surface with ``SRCALPHA`` is returned.

    **Raises:**

    :raises TypeError: If ``rgb_array`` or ``mask_alpha`` is not a CuPy ndarray.
    :raises ValueError: If ``intensity`` is less than or equal to zero, or if the dimensions of the supplied arrays cannot be determined.

    **Notes:**

    - GPU processing uses CuPy arrays.
    - The source RGB array uses ``(height, width, 3)`` layout, not Pygame's conventional ``(width, height, channels)`` surfarray layout.
    - The alpha mask uses a two-dimensional ``(height, width)`` layout.
    - The mask is applied independently to the three RGB channels.
    - Pixel values are clamped to ``[0, 255]`` before conversion to ``uint8``.
    - Areas extending beyond the source image boundaries are automatically clipped.
    - The ``color`` parameter is currently unused.

|

.. py:function:: brightness_gpu(object surface_, const float brightness_factor, tuple grid_, tuple block_)

    Adjusts the brightness of a Pygame surface using GPU acceleration and CuPy.

    The function obtains a three-dimensional pixel view of the source surface and transfers the pixel data to a CuPy array in GPU memory. The image data is converted to single-precision floating-point values before being processed by the CUDA brightness kernel.

    Brightness adjustment is performed in HSL colour space. The ``brightness_factor`` modifies the lightness component while preserving hue and saturation for chromatic pixels. Achromatic pixels are handled directly by the CUDA kernel.

    The brightness factor is restricted to the range ``[-1.0, 1.0]``:

    - ``-1.0``: Maximum decrease in lightness.
    - ``0.0``: No brightness adjustment.
    - ``1.0``: Maximum increase in lightness.

    The processed image is returned as a Pygame surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import brightness_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Increase image brightness.
        brighter = brightness_gpu(
            surface,
            0.5,
            grid,
            block
        )

        # Decrease image brightness.
        darker = brightness_gpu(
            surface,
            -0.5,
            grid,
            block
        )

        pygame.image.save(brighter, "brighter.png")
        pygame.image.save(darker, "darker.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param float brightness_factor: Amount by which the image lightness is adjusted. Valid range is ``[-1.0, 1.0]``. Negative values decrease lightness, positive values increase it, and zero leaves the image unchanged.
    :param tuple grid_: CUDA grid dimensions used to launch the brightness kernel. Must provide sufficient thread coverage for the image.
    :param tuple block_: CUDA thread-block dimensions used to launch the brightness kernel. Must comply with CUDA hardware thread and block limits.

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the brightness-adjusted image.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, if its pixel buffer cannot be exposed as a three-dimensional array, if its width or height is zero, or if ``brightness_factor`` is outside the range ``[-1.0, 1.0]``.

    **Notes:**

    - GPU processing uses CuPy and a CUDA brightness kernel.
    - Pixel data is converted to single-precision floating-point values before processing.
    - Brightness adjustment is performed in HSL colour space by modifying the lightness component.
    - Hue and saturation are preserved for chromatic pixels.
    - Achromatic pixels are processed directly by the CUDA kernel.
    - The CUDA grid and block dimensions must be compatible with the image dimensions and device launch limits.
    - Supports both 24-bit and 32-bit input surfaces.

|

.. py:function:: hsl_gpu(object surface_, const float val_, tuple grid_=None, tuple block_=None)

    Applies a GPU-accelerated hue rotation to a Pygame surface using CuPy and a CUDA kernel.

    The function obtains a three-dimensional RGB pixel view of the source surface and transfers the image data to GPU memory as a single-precision floating-point CuPy array.

    The RGB channels are processed by ``hsl_cupy()``, which converts each pixel from RGB to HSL colour space, applies the requested hue rotation, and converts the resulting values back to RGB.

    The hue rotation is specified in normalized HSL units using ``val_``:

    - ``0.0``: No hue rotation.
    - ``0.5``: Half a rotation (180 degrees).
    - ``1.0``: Complete rotation (360 degrees), returning to the original hue.

    After GPU processing, the image is converted back to 8-bit RGB data and returned as a new Pygame surface. The original surface remains unchanged.

    Supports 24-bit RGB and 32-bit RGBA input surfaces.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import hsl_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Rotate the hue by 180 degrees.
        rotated = hsl_gpu(
            surface,
            0.5,
            grid,
            block
        )

        pygame.image.save(rotated, "hue_rotated.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the RGB image. Supports 24-bit and 32-bit pixel formats.
    :param float val_: Hue rotation amount in normalized HSL units. Valid range is ``[0.0, 1.0]``, where ``1.0`` represents a complete 360-degree rotation.
    :param tuple grid_: CUDA grid dimensions expressed as ``(grid_y, grid_x)``. Defaults to ``None``.
    :param tuple block_: CUDA thread-block dimensions expressed as ``(block_y, block_x)``. Defaults to ``None``.

    **Returns:**

    :rtype: pygame.Surface

    A new Pygame surface containing the hue-rotated 24-bit RGB image. The original surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use a 24-bit or 32-bit pixel format, if its dimensions are invalid, if its pixels cannot be exposed as a three-dimensional RGB array, or if ``val_`` is outside the range ``[0.0, 1.0]``.

    **Notes:**

    - GPU processing uses CuPy and ``hsl_cupy()``.
    - RGB-to-HSL conversion, hue rotation, and HSL-to-RGB conversion are performed on the GPU.
    - The input pixel data is transferred as a ``float32`` CuPy array.
    - The output is converted back to ``uint8`` RGB data.
    - The original surface remains unchanged.
    - The output is a new 24-bit RGB surface; the original alpha channel is not included.
    - CUDA grid and block dimensions are expressed in ``(Y, X)`` order.

|

.. py:function:: blue_noise_dithering_gpu(object surface_, tuple grid_, tuple block_, const unsigned char[:, :] blue_noise)

    Applies GPU-accelerated blue-noise ordered dithering to a Pygame surface using CUDA.

    The function transfers the source surface pixel data to GPU memory and processes it using a CUDA blue-noise dithering kernel.

    The two-dimensional blue-noise threshold map determines the dithering threshold applied to each pixel. Its spatial distribution helps produce a visually uniform dithering pattern while reducing the structured patterns commonly associated with conventional ordered dithering.

    The processed image is converted back into RGB pixel data and returned as a new Pygame surface. The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import blue_noise_dithering_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Create or load a square blue-noise threshold map.
        blue_noise = np.random.randint(
            0,
            256,
            size=(64, 64),
            dtype=np.uint8
        )

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Apply blue-noise dithering.
        dithered = blue_noise_dithering_gpu(
            surface,
            grid,
            block,
            blue_noise
        )

        pygame.image.save(dithered, "blue_noise_dithered.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the RGB pixel data to process.
    :param tuple grid_: CUDA grid dimensions expressed as ``(grid_x, grid_y)``.
    :param tuple block_: CUDA thread-block dimensions expressed as ``(block_x, block_y)``.
    :param const unsigned char[:, :] blue_noise: Two-dimensional square blue-noise threshold map used by the CUDA kernel to determine the dithering threshold for each pixel. The array must contain unsigned 8-bit values.

    **Returns:**

    :rtype: pygame.Surface

    A new Pygame surface containing the blue-noise dithered RGB image. The original surface is not modified.

    **Raises:**

    :raises ValueError: If the CUDA parameters or Pygame pixel view cannot be created, or if the blue-noise threshold map is not square.

    **Notes:**

    - Dithering is performed on the GPU using a CUDA kernel.
    - The blue-noise map must be a two-dimensional square array.
    - The map supplies spatially distributed thresholds for the dithering operation.
    - CUDA grid and block dimensions are expressed in ``(X, Y)`` order.
    - The processed image is returned as a new Pygame RGB surface.

|

.. py:function:: bayer_dithering_gpu(object surface_, tuple grid_, tuple block_)

    Applies GPU-accelerated 4x4 Bayer ordered dithering to a Pygame surface using CUDA and CuPy.

    The function obtains a three-dimensional pixel view of the source surface and transfers the RGB pixel data to GPU memory using CuPy. The pixel values are converted to ``float32`` before being processed by the Bayer CUDA kernel.

    The 4x4 Bayer threshold matrix determines the intensity adjustment applied to individual pixels according to their spatial position. This produces an ordered dithering pattern that simulates additional tonal detail using spatially distributed pixel intensity variations.

    After GPU processing, the resulting array is converted back to ``uint8`` RGB data and transposed into the appropriate layout before being converted into a new Pygame surface.

    The original surface remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import bayer_dithering_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Apply 4x4 Bayer ordered dithering.
        dithered = bayer_dithering_gpu(
            surface,
            grid,
            block
        )

        pygame.image.save(dithered, "bayer_dithered.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to process.
    :param tuple grid_: CUDA grid dimensions expressed as ``(x, y)``.
    :param tuple block_: CUDA thread-block dimensions expressed as ``(x, y)``.

    **Returns:**

    :rtype: pygame.Surface

    A new RGB Pygame surface containing the 4x4 Bayer-dithered image. The original surface is not modified.

    **Raises:**

    :raises TypeError: If the supplied surface, grid, or block parameters are invalid.
    :raises ValueError: If the Pygame surface pixels cannot be referenced as a three-dimensional array.

    **Notes:**

    - Uses a fixed 4x4 Bayer ordered dithering matrix.
    - Source RGB pixels are accessed through a Pygame three-dimensional pixel view.
    - Pixel data is transferred to GPU memory using CuPy and converted to ``float32`` before CUDA processing.
    - The processed GPU array is converted back to ``uint8`` and transposed before creating the output surface.
    - CUDA grid and block dimensions are expressed in ``(X, Y)`` order.
    - The output is a new RGB Pygame surface.

|

.. py:function:: fisheye_gpu(object surface_, const float focal, const float focal_texture, tuple grid_, tuple block_)

    Applies a GPU-accelerated fisheye distortion to a Pygame surface using CuPy and a CUDA kernel.

    The function obtains a three-dimensional RGB pixel view of the source surface using Pygame's ``get_view('3')`` interface. The pixel data is transferred to GPU memory as a CuPy array and made contiguous before being processed by the CUDA fisheye kernel.

    The CUDA kernel calculates the radial distance of each pixel from the image centre, applies the fisheye transformation controlled by ``focal`` and ``focal_texture``, and samples the corresponding RGB pixel from the source image.

    The ``focal`` parameter controls the strength of the radial distortion, while ``focal_texture`` scales the transformed radial coordinates relative to the normalized texture boundary.

    The processed image is returned as a new 24-bit RGB Pygame surface. The original surface remains unchanged.

    Supports 24-bit RGB and 32-bit RGBA input surfaces.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import fisheye_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(
            surface.get_width(),
            surface.get_height()
        )

        # Apply fisheye distortion.
        distorted = fisheye_gpu(
            surface,
            focal=1.5,
            focal_texture=1.0,
            grid_=grid,
            block_=block
        )

        pygame.image.save(distorted, "fisheye.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit and 32-bit pixel formats (3 or 4 bytes per pixel).
    :param float focal: Controls the strength of the radial fisheye distortion. Increasing this value increases the radial displacement applied by the transformation. Positive values are recommended; the useful range depends on ``focal_texture`` and the desired distortion.
    :param float focal_texture: Scales the radial position produced by the fisheye transformation. Increasing this value causes transformed coordinates to reach the normalized texture boundary more quickly. Positive values are recommended; the useful range depends on ``focal`` and the desired image coverage.
    :param tuple grid_: CUDA grid dimensions used to distribute the image-processing workload across the GPU.
    :param tuple block_: CUDA thread-block dimensions specifying the number of CUDA threads assigned to each block. The total number of threads must comply with GPU hardware limits.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the fisheye-transformed image. The original surface is not modified.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a valid ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, or if its pixel data cannot be accessed as a three-dimensional array.

    **Notes:**

    - GPU processing uses CuPy and a CUDA fisheye kernel.
    - The source pixels are accessed through Pygame's ``get_view('3')`` interface.
    - The pixel data is transferred to GPU memory and made contiguous before CUDA processing.
    - The transformation calculates radial distances relative to the image centre.
    - ``focal`` and ``focal_texture`` jointly control the distortion and texture sampling behaviour.
    - The CUDA grid and block dimensions should be selected according to the image dimensions and GPU capabilities.
    - The original surface remains unchanged.
    - The output is always a new 24-bit RGB surface; the original alpha channel is not included.

|

.. py:function:: swirl_gpu(object surface_, const float rad, tuple grid_, tuple block_, const unsigned int centre_x, const unsigned int centre_y)

    Applies a GPU-accelerated swirl distortion effect to a Pygame surface using CuPy.

    The function obtains a three-dimensional pixel view of the source surface through Pygame's ``get_view('3')`` interface and transfers the pixel data to GPU memory as a contiguous CuPy array.

    The swirl transformation is performed by ``swirl_cupy()``, which applies a radial rotation around the specified centre coordinates. The rotation angle is controlled by ``rad`` and determines the intensity of the distortion. Pixels are rotated according to their distance from the swirl centre, producing a circular twisting effect around that point.

    Supports input surfaces using 3 or 4 bytes per pixel.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import swirl_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width = surface.get_width()
        height = surface.get_height()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(width, height)

        # Define the swirl centre.
        centre_x = width // 2
        centre_y = height // 2

        # Apply the swirl distortion.
        swirled = swirl_gpu(
            surface,
            rad=3.0,
            grid_=grid,
            block_=block,
            centre_x=centre_x,
            centre_y=centre_y
        )

        pygame.image.save(swirled, "swirled.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to process. Supports pixel formats using 3 or 4 bytes per pixel.
    :param float rad: Swirl rotation angle in radians. Controls the intensity of the distortion applied around the swirl centre.
    :param tuple grid_: CUDA grid dimensions passed to the GPU implementation, expressed as ``(grid_y, grid_x)``.
    :param tuple block_: CUDA thread-block dimensions passed to the GPU implementation, expressed as ``(block_y, block_x)``. The total number of threads per block must comply with CUDA device limits.
    :param unsigned int centre_x: X-coordinate of the swirl centre in the source image.
    :param unsigned int centre_y: Y-coordinate of the swirl centre in the source image.

    **Returns:**

    :rtype: object

    A Pygame-compatible image result returned by ``swirl_cupy()`` after the swirl transformation has been applied.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel, or if its pixel data cannot be referenced as a three-dimensional array.

    **Notes:**

    - GPU processing uses CuPy and ``swirl_cupy()``.
    - Source pixels are accessed through Pygame's ``get_view('3')`` interface.
    - ``cupy.ascontiguousarray()`` ensures that the GPU pixel array has contiguous memory before processing.
    - The swirl transformation applies radial rotation around ``(centre_x, centre_y)``.
    - The ``rad`` parameter controls the rotation angle in radians.
    - CUDA grid and block dimensions are expressed in ``(Y, X)`` order.

|

.. py:function:: wave_gpu(object surface_, const float rad_, const int size_, tuple grid_, tuple block_)

    Applies a GPU-accelerated wave distortion effect to a Pygame surface using CuPy.

    The function obtains a three-dimensional pixel view of the source surface and transfers the image data to GPU memory as a CuPy array. The wave transformation is then performed by ``wave_cupy()``, which generates a continuously variable displacement across the image.

    The wave phase is controlled by ``rad_``. Changing this value between successive calls produces an animated wave effect.

    The ``size_`` parameter controls the displacement magnitude. For a realistic-looking wave effect, values below 15 are recommended.

    The resulting image can optionally be enlarged slightly to hide texture wrap-around along the left and bottom borders when displaced coordinates sample pixels outside the original image boundaries.

    Supports 24-bit RGB and 32-bit RGBA input surfaces.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import wave_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width = surface.get_width()
        height = surface.get_height()

        # Calculate CUDA execution dimensions.
        grid, block = grid_block(width, height)

        # Apply an initial wave distortion.
        phase = 0.0

        wave_surface = wave_gpu(
            surface,
            phase,
            10,
            grid,
            block
        )

        pygame.image.save(wave_surface, "wave.png")

        # For animation, increment phase between successive calls.
        # phase += 0.05

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the image to process. Supports 24-bit and 32-bit pixel formats.
    :param float rad_: Wave phase or angle in radians. Incrementing this value between successive calls produces an animated wave effect.
    :param int size_: Controls the wave displacement size. Values below 15 are recommended for a realistic wave effect.
    :param tuple grid_: CUDA grid dimensions, typically expressed as ``(grid_y, grid_x)``. The configuration must be compatible with the processed image dimensions and CUDA block configuration.
    :param tuple block_: CUDA thread-block dimensions, typically expressed as ``(block_y, block_x)``. The product of ``block_y`` and ``block_x`` must not exceed the maximum number of threads supported by the CUDA device. For example, ``(32, 32)`` uses 1024 threads per block.

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the GPU-generated wave distortion.

    **Notes:**

    - GPU processing uses CuPy and ``wave_cupy()``.
    - Source pixels are accessed through a three-dimensional Pygame pixel view.
    - The wave phase can be varied between calls to create animation.
    - The ``size_`` parameter controls the displacement magnitude.
    - The output may be enlarged slightly to conceal texture wrap-around along the left and bottom borders.
    - CUDA grid and block dimensions are typically expressed in ``(Y, X)`` order.

|

.. py:function:: chromatic_gpu(object surface_, unsigned int delta_x, unsigned int delta_y, tuple grid_, tuple block_, float zoom=0.999, float fx=0.05)

    Applies a CUDA-accelerated chromatic displacement effect to a Pygame surface using CuPy.

    The effect creates color separation by applying horizontal and vertical displacement to the RGB channels. The displacement strength is controlled by ``delta_x``, ``delta_y``, and ``fx``, while ``zoom`` controls the scale of the processed image.

    The function exposes the input surface pixels as a three-dimensional array and transfers them to GPU memory as a CuPy array. The chromatic transformation is then performed by ``chromatic_cupy()``.

    Supports 24-bit RGB and 32-bit RGBA input surfaces. The processing pipeline returns a new 24-bit RGB Pygame surface containing the resulting image.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import chromatic_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        chromatic_surface = chromatic_gpu(
            surface,
            10,
            10,
            grid,
            block,
            zoom=0.999,
            fx=0.05
        )

        pygame.image.save(chromatic_surface, "chromatic.png")

    **Parameters:**

    :param pygame.Surface surface_: Input Pygame surface to process. Must use either 3 or 4 bytes per pixel.
    :param unsigned int delta_x: Horizontal displacement applied to the chromatic effect. The value is normalized to the image width before GPU processing.
    :param unsigned int delta_y: Vertical displacement applied to the chromatic effect. The value is normalized to the image height before GPU processing.
    :param tuple grid_: CUDA grid dimensions defining the number of thread blocks used for parallel processing.
    :param tuple block_: CUDA block dimensions defining the number of threads in each block. The product of ``block_x`` and ``block_y`` must not exceed the CUDA device's maximum threads per block.
    :param float zoom: Zoom factor controlling the scale of the processed image. Must be greater than ``0.0`` and less than or equal to ``1.0``. Defaults to ``0.999``.
    :param float fx: Chromatic displacement intensity controlling the strength of RGB channel separation. Must be in the range ``[0.0, 0.2]``. Defaults to ``0.05``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the chromatic displacement effect.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel.
    :raises ValueError: If the surface width or height is zero.
    :raises ValueError: If ``delta_x`` or ``delta_y`` is negative.
    :raises ValueError: If ``zoom`` is outside the range ``(0.0, 1.0]``.
    :raises ValueError: If ``fx`` is outside the range ``[0.0, 0.2]``.
    :raises ValueError: If the surface pixel data cannot be exposed as a three-dimensional array.

    **Notes:**

    - The chromatic transformation is performed on the GPU using CuPy and ``chromatic_cupy()``.
    - Horizontal and vertical displacement values are normalized to the input image dimensions.
    - The output is a 24-bit RGB surface, regardless of whether the input is 24-bit or 32-bit.
    - CUDA grid and block dimensions must be compatible with the image dimensions and the device's execution limits.

|

.. py:function:: rgb_split_gpu(object surface_, float delta_x, float delta_y, tuple grid_, tuple block_)

    Applies a GPU-accelerated RGB channel split effect to a Pygame surface using CuPy and a CUDA kernel.

    The function exposes the input surface pixels as a three-dimensional array and transfers the pixel data to GPU memory through CuPy. The CUDA kernel then applies independent spatial displacements to the individual color channels, producing a chromatic aberration or RGB-split effect.

    The displacement values are reduced modulo the original image dimensions before being passed to the CUDA implementation. This keeps the resulting offsets within the image dimensions.

    Supports 24-bit RGB and 32-bit RGBA input surfaces.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import rgb_split_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        result = rgb_split_gpu(
            surface,
            10.0,
            5.0,
            grid,
            block
        )

        pygame.image.save(result, "rgb_split.png")

    **Parameters:**

    :param pygame.Surface surface_: Input Pygame surface containing the image to process. Supports 24-bit RGB and 32-bit RGBA formats.
    :param float delta_x: Horizontal displacement applied to the color channels, measured in pixels. Must be greater than zero.
    :param float delta_y: Vertical displacement applied to the color channels, measured in pixels. Must be greater than zero.
    :param tuple grid_: CUDA grid dimensions used to launch the GPU kernel. The configuration should be compatible with the image dimensions and target GPU.
    :param tuple block_: CUDA block dimensions used to launch the GPU kernel. The configuration must respect the target GPU's execution limits.

    **Returns:**

    :rtype: pygame.Surface

    A new Pygame surface containing the RGB channel split effect.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.
    :raises ValueError: If the input surface does not use 3 or 4 bytes per pixel.
    :raises ValueError: If the input surface has a zero width or height.
    :raises ValueError: If ``delta_x`` or ``delta_y`` is less than or equal to zero.
    :raises ValueError: If the surface pixel buffer cannot be accessed as a three-dimensional array.

    **Notes:**

    - The RGB split effect shifts color information spatially between individual channels.
    - The effect is suitable for glitch, distortion, and chromatic aberration effects.
    - Displacement values are reduced modulo the original image dimensions before GPU processing.
    - Pixel processing is performed on the GPU using CuPy and a CUDA kernel.
    - CUDA grid and block dimensions should be selected according to the image dimensions and target GPU.

|

.. py:function:: zoom_gpu(object surface_, unsigned int centre_x, unsigned int centre_y, tuple grid_, tuple block_, float zoom=<float>1.0)

    Applies a CUDA-accelerated zoom transformation to a Pygame surface using CuPy.

    The function exposes the input surface pixels as a three-dimensional RGB array and transfers the data to GPU memory. A CUDA kernel then processes the image in parallel, using ``(centre_x, centre_y)`` as the focal point of the zoom transformation.

    The ``zoom`` parameter controls the scaling transformation. A value of ``1.0`` leaves the image scale unchanged, while smaller positive values move pixels toward the specified zoom centre, producing an increasingly strong zoom effect.

    Supports 24-bit RGB and 32-bit RGBA input surfaces. The processing pipeline returns a new 24-bit RGB Pygame surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import zoom_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        zoom_surface = zoom_gpu(
            surface,
            width // 2,
            height // 2,
            grid,
            block,
            zoom=0.8
        )

        pygame.image.save(zoom_surface, "zoom.png")

    **Parameters:**

    :param pygame.Surface surface_: Input Pygame surface to process. Must use either 3 or 4 bytes per pixel.
    :param unsigned int centre_x: Horizontal coordinate of the zoom centre. The value is normalized to the image width before being passed to the CUDA kernel.
    :param unsigned int centre_y: Vertical coordinate of the zoom centre. The value is normalized to the image height before being passed to the CUDA kernel.
    :param tuple grid_: CUDA grid dimensions defining the number of thread blocks used for parallel processing.
    :param tuple block_: CUDA block dimensions defining the number of threads contained in each block. The product of ``block_x`` and ``block_y`` must not exceed the CUDA device's maximum number of threads per block.
    :param float zoom: Zoom factor controlling the scaling transformation. Must be greater than ``0.0`` and less than or equal to ``1.0``. A value of ``1.0`` produces no scaling, while smaller positive values increase the zoom effect. Defaults to ``1.0``.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit RGB Pygame surface containing the zoom-transformed image.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.
    :raises ValueError: If the surface does not use 3 or 4 bytes per pixel.
    :raises ValueError: If the surface width or height is zero.
    :raises ValueError: If ``zoom`` is outside the range ``(0.0, 1.0]``.
    :raises ValueError: If the surface pixel data cannot be exposed as a three-dimensional array.

    **Notes:**

    - Pixel processing is performed on the GPU using CuPy and a CUDA kernel.
    - The zoom transformation is centred on the coordinates specified by ``centre_x`` and ``centre_y``.
    - The centre coordinates are normalized to the corresponding image dimensions before GPU processing.
    - The output is a 24-bit RGB surface, regardless of whether the input is 24-bit or 32-bit.
    - CUDA grid and block dimensions must be compatible with the image dimensions and the target GPU's execution limits.

|

.. py:function:: wavelength_colorize_gpu(object surface_, tuple grid_, tuple block_, unsigned short int layer_=0)

    Applies a wavelength-based RGB color map to a Pygame surface using CUDA acceleration.

    The function exposes the source surface pixels as a three-dimensional memory view and transfers the pixel data to GPU memory. A CUDA kernel then applies the selected wavelength color map according to the accumulated RGB intensity of each pixel.

    The ``layer_`` parameter selects the wavelength range used for color mapping:

    - ``0``: Red wavelength range.
    - ``1``: Green wavelength range.
    - ``2``: Blue wavelength range.

    The function returns a new RGB Pygame surface containing the wavelength-mapped image.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import wavelength_colorize_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        # Apply the red wavelength map.
        result = wavelength_colorize_gpu(
            surface,
            grid,
            block,
            layer_=0
        )

        pygame.image.save(result, "wavelength_red.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface containing the RGB pixel data.
    :param tuple grid_: CUDA grid dimensions defining the number of thread blocks used for parallel processing.
    :param tuple block_: CUDA thread-block dimensions defining the number of threads per block.
    :param unsigned short int layer_: Selects the wavelength map to apply. Supported values are ``0`` for red, ``1`` for green, and ``2`` for blue. Defaults to ``0``.

    **Returns:**

    :rtype: pygame.Surface

    A new RGB Pygame surface containing the wavelength-mapped image.

    **Raises:**

    :raises ValueError: If the surface pixels cannot be exposed through a three-dimensional memory view.

    **Notes:**

    - Pixel processing is performed on the GPU using a CUDA kernel.
    - The wavelength map is selected through ``layer_``.
    - The color mapping is based on the accumulated RGB intensity of each pixel.
    - The function returns a new surface rather than documenting an in-place modification of the source.
    - CUDA grid and block dimensions should be configured according to the image dimensions and target GPU.

|

.. py:function:: heatmap_gpu(object surface_, tuple grid_, tuple block_, bint invert_=False)

    Applies a GPU-accelerated heatmap effect to a Pygame surface using CuPy and a CUDA kernel.

    The function exposes the input surface pixels as a three-dimensional memory view and transfers the pixel data to GPU memory as a CuPy array. A CUDA kernel then performs the heatmap transformation and generates the resulting RGB image.

    The ``invert_`` parameter controls the direction of the heatmap color mapping. When set to ``False``, the normal heatmap mapping is applied. When set to ``True``, the color mapping is reversed.

    Supports 24-bit RGB and 32-bit RGBA input surfaces. The original surface is not modified; the processed image is returned as a new Pygame surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import heatmap_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        # Apply the standard heatmap.
        heatmap_surface = heatmap_gpu(
            surface,
            grid,
            block
        )

        # Apply the inverted heatmap.
        inverted_surface = heatmap_gpu(
            surface,
            grid,
            block,
            invert_=True
        )

        pygame.image.save(heatmap_surface, "heatmap.png")
        pygame.image.save(inverted_surface, "heatmap_inverted.png")

    **Parameters:**

    :param pygame.Surface surface_: Input Pygame surface to process. Supports 24-bit RGB and 32-bit RGBA formats (3 or 4 bytes per pixel).
    :param tuple grid_: CUDA grid dimensions used to launch the heatmap kernel.
    :param tuple block_: CUDA block dimensions used to launch the heatmap kernel.
    :param bint invert_: If ``True``, reverses the heatmap color mapping. If ``False``, applies the normal heatmap mapping. Defaults to ``False``.

    **Returns:**

    :rtype: pygame.Surface

    A new Pygame surface containing the heatmap-transformed RGB image.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.
    :raises ValueError: If ``surface_`` does not use 3 or 4 bytes per pixel.
    :raises ValueError: If the surface width or height is zero.
    :raises ValueError: If the surface pixel buffer cannot be accessed as a three-dimensional array.

    **Notes:**

    - Pixel processing is performed on the GPU using CuPy and a CUDA kernel.
    - The original surface is not modified.
    - The processed result is returned as a new Pygame surface.
    - The ``invert_`` parameter reverses the heatmap color mapping.
    - CUDA grid and block dimensions should be selected according to the input image dimensions and the capabilities of the target GPU.

|

.. py:function:: heatmap_gpu_inplace(object surface_, tuple grid_, tuple block_, bint invert_=False)

    Applies a GPU-accelerated heatmap effect directly to an existing Pygame surface using CuPy and a CUDA kernel.

    The function accesses the surface pixel data as a three-dimensional RGB array through ``pixels3d()`` and exposes the resulting memory view to CuPy for GPU processing. The heatmap transformation is applied directly to the existing pixel buffer, modifying the original surface without creating a new Pygame surface.

    The ``invert_`` parameter controls the direction of the heatmap mapping. When set to ``True``, the heatmap mapping is inverted. Otherwise, the normal heatmap mapping is applied.

    Supports 24-bit RGB and 32-bit RGBA input surfaces.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import heatmap_gpu_inplace, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        # Apply the heatmap directly to the original surface.
        heatmap_gpu_inplace(
            surface,
            grid,
            block,
            invert_=False
        )

        pygame.image.save(surface, "heatmap_inplace.png")

    **Parameters:**

    :param pygame.Surface surface_: Pygame surface to process. Must use either 3 or 4 bytes per pixel (24-bit RGB or 32-bit RGBA).
    :param tuple grid_: CUDA grid dimensions used to launch the heatmap kernel.
    :param tuple block_: CUDA block dimensions used to launch the heatmap kernel.
    :param bint invert_: If ``True``, inverts the heatmap color mapping. If ``False``, applies the normal heatmap mapping. Defaults to ``False``.

    **Returns:**

    :rtype: None

    The function modifies ``surface_`` directly and does not return a value.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.
    :raises ValueError: If ``surface_`` does not use 3 or 4 bytes per pixel.
    :raises ValueError: If the surface width or height is zero.
    :raises ValueError: If the surface pixel buffer cannot be accessed as a three-dimensional array.

    **Notes:**

    - The pixel buffer is accessed through ``pixels3d()``.
    - The resulting memory view is exposed to CuPy without explicitly duplicating the pixel data.
    - The heatmap transformation is performed in place, modifying the original Pygame surface.
    - No new Pygame surface is created or returned.
    - CUDA grid and block dimensions should be selected according to the image dimensions and target GPU.

|

.. py:function:: predator_gpu(object surface_, tuple grid_, tuple block_, unsigned int bloom_smooth=50, unsigned int bloom_threshold=50, bint inv_colormap=False, int blend=pygame.BLEND_RGB_ADD, bint bloom_flag=pygame.BLEND_RGB_ADD)

    Applies a predator vision effect to a Pygame surface using GPU acceleration.

    The function processes the input surface using CUDA kernel execution and applies a predator-style color mapping. The colormap can optionally be inverted, and the final rendering can use a configurable Pygame RGB blending mode.

    Bloom processing can also be controlled through the ``bloom_smooth``, ``bloom_threshold``, and ``bloom_flag`` parameters.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import predator_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        result = predator_gpu(
            surface,
            grid,
            block,
            bloom_smooth=50,
            bloom_threshold=50,
            inv_colormap=False,
            blend=pygame.BLEND_RGB_ADD,
            bloom_flag=pygame.BLEND_RGB_ADD
        )

        pygame.image.save(result, "predator_vision.png")

    **Parameters:**

    :param pygame.Surface surface_: Input Pygame surface to process.
    :param tuple grid_: CUDA grid dimensions used for GPU kernel execution.
    :param tuple block_: CUDA block dimensions used for GPU kernel execution.
    :param unsigned int bloom_smooth: Smoothing factor controlling the bloom effect. Defaults to ``50``.
    :param unsigned int bloom_threshold: Intensity threshold used for the bloom effect. Defaults to ``50``.
    :param bint inv_colormap: If ``True``, inverts the colormap. If ``False``, uses the normal colormap. Defaults to ``False``.
    :param int blend: Pygame RGB blending mode used for final rendering. Defaults to ``pygame.BLEND_RGB_ADD``.
    :param bint bloom_flag: Flag controlling the bloom effect. Defaults to ``pygame.BLEND_RGB_ADD``.

    **Returns:**

    :rtype: pygame.Surface

    A processed Pygame surface containing the predator vision effect.

    **Notes:**

    - GPU processing uses CUDA grid and block dimensions supplied through ``grid_`` and ``block_``.
    - The colormap can be inverted using ``inv_colormap``.
    - The final rendering blend mode is configurable through ``blend``.
    - Bloom processing is configured through ``bloom_smooth``, ``bloom_threshold``, and ``bloom_flag``.
    - The supplied documentation does not specify supported input pixel formats, parameter ranges, or possible exceptions.

|

.. py:function:: downscale_surface_gpu(object surface_, tuple grid_, tuple block_, const int new_width, const int new_height)

    Downscales a Pygame surface using GPU acceleration.

    The function exposes the source surface pixel data as a three-dimensional memory view, transfers it to GPU memory as a contiguous CuPy array, and passes the resulting array to the GPU downscaling function for processing.

    The output dimensions are explicitly specified through ``new_width`` and ``new_height``. Both dimensions must be at least 1 and must not exceed the corresponding dimensions of the source surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import downscale_surface_gpu, grid_block

        pygame.init()

        surface = pygame.image.load("image.png").convert()

        width, height = surface.get_size()
        grid, block = grid_block(width, height)

        # Downscale the image to half its original dimensions.
        result = downscale_surface_gpu(
            surface,
            grid,
            block,
            width // 2,
            height // 2
        )

        pygame.image.save(result, "downscaled.png")

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to downscale.
    :param tuple grid_: CUDA grid dimensions expressed as ``(grid_x, grid_y)``.
    :param tuple block_: CUDA thread-block dimensions expressed as ``(block_x, block_y)``.
    :param int new_width: Requested width of the output surface. Must be between 1 and the source surface width, inclusive.
    :param int new_height: Requested height of the output surface. Must be between 1 and the source surface height, inclusive.

    **Returns:**

    :rtype: pygame.Surface

    The downscaled Pygame surface returned by the GPU processing function.

    **Raises:**

    :raises ValueError: If the requested output dimensions are outside the source surface bounds.
    :raises ValueError: If the surface pixels cannot be exposed as a three-dimensional array.

    **Notes:**

    - The source pixel data is accessed through a three-dimensional memory view.
    - Pixel data is transferred to GPU memory as a contiguous CuPy array before processing.
    - CUDA grid and block dimensions use ``(X, Y)`` ordering.
    - The output dimensions are determined by ``new_width`` and ``new_height``.


