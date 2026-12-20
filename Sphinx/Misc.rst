Misc
========================================

:mod:`Misc.pyx`

---------------

.. currentmodule:: Misc

.. py:function:: swap_channels_rgba(image_surface, channel_order)

    Reorders the RGB channels of a 32-bit Pygame surface and returns the resulting pixel data as a NumPy array in RGBA format.

    The function performs per-pixel channel remapping using Cython memory views and parallel processing loops. For performance, pixel data is processed through a flat one-dimensional buffer rather than iterating over individual pixels using Python-level operations.

    The ``channel_order`` argument specifies how the three RGB output channels are constructed. Each output channel can copy one of the original RGB channels or be set to zero. The alpha channel is retained unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import swap_channels_rgba

        pygame.init()

        # Load a 32-bit image with per-pixel alpha.
        image = pygame.image.load("image.png").convert_alpha()

        # Swap the red and blue channels.
        rgba_array = swap_channels_rgba(image, "BGR")

        print(rgba_array.shape)  # (height, width, 4)
        print(rgba_array.dtype)  # uint8

        # Create another array with the blue channel set to zero.
        rgba_array = swap_channels_rgba(image, "RG0")

    **Parameters:**

    :param pygame.Surface image_surface: Input Pygame surface. Must be a contiguous 32-bit surface with the ``SRCALPHA`` flag and support ``get_size()``, ``get_bitsize()``, and ``get_buffer()``.
    :param str channel_order: Three-character string defining the output RGB channel mapping. Each character must be ``'R'``, ``'G'``, ``'B'``, or ``'0'``:

        - ``'R'``: Copy the original red channel.
        - ``'G'``: Copy the original green channel.
        - ``'B'``: Copy the original blue channel.
        - ``'0'``: Set the corresponding output channel to zero.

        Examples:

        - ``'RGB'``: Preserve the original RGB channel order.
        - ``'BGR'``: Swap the red and blue channels.
        - ``'RG0'``: Set the output blue channel to zero.

    **Returns:**

    :rtype: numpy.ndarray

    A NumPy array with shape ``(height, width, 4)`` and dtype ``uint8``, containing the remapped RGB channels and the original alpha channel in RGBA order.

    **Raises:**

    :raises TypeError: If the input surface is not 32-bit, is not contiguous, or does not have the ``SRCALPHA`` flag.
    :raises ValueError: If ``channel_order`` is invalid.

    **Notes:**

    - Only 32-bit Pygame surfaces with per-pixel alpha (``SRCALPHA``) are supported.
    - Assumes a little-endian pixel format of ``0xAABBGGRR``.
    - The output always contains four channels in RGBA order.
    - Only the RGB channels are remapped; the alpha channel is preserved.
    - Pixel processing uses Cython memory views and parallel loops without holding the Python GIL (``nogil``).
    - Non-contiguous surfaces and 24-bit surfaces are not supported.

|

.. py:function:: swap_channels_rgb(image_surface, channel_order)

    Reorders or nullifies the RGB color channels of a Pygame surface according to a specified channel mapping.

    The ``channel_order`` argument determines how the three output RGB channels are constructed. Each character selects one of the original RGB channels or sets the corresponding output channel to zero.

    The function creates and returns a new 24-bit Pygame surface containing the remapped pixel colors. The input surface is not described as being modified.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import swap_channels_rgb

        pygame.init()

        # Load an image.
        image = pygame.image.load("image.png").convert()

        # Preserve the original RGB channel order.
        result_rgb = swap_channels_rgb(image, "RGB")

        # Nullify the green channel.
        result_no_green = swap_channels_rgb(image, "R0B")

        # Swap the red and blue channels.
        result_bgr = swap_channels_rgb(image, "BGR")

    **Parameters:**

    :param pygame.Surface image_surface: Input Pygame surface whose RGB channels will be remapped.
    :param str channel_order: Exactly three characters defining the output RGB channel mapping. Each character must be ``'R'``, ``'G'``, ``'B'``, or ``'0'``:

        - ``'R'``: Copy the source red channel.
        - ``'G'``: Copy the source green channel.
        - ``'B'``: Copy the source blue channel.
        - ``'0'``: Set the corresponding output channel to zero.

        Examples:

        - ``'RGB'``: Keep the original channel order.
        - ``'R0B'``: Preserve red and blue while setting green to zero.
        - ``'BGR'``: Swap red and blue.

    **Returns:**

    :rtype: pygame.Surface

    A new 24-bit Pygame surface containing the RGB channels in the requested order.

    **Raises:**

    :raises ValueError: If ``channel_order`` is invalid or the surface pixel data cannot be accessed.

|

.. py:function:: create_line_gradient_rgb(const int length, tuple color_start=(255, 0, 0), tuple color_end=(0, 255, 0))

    Generates a one-dimensional RGB linear gradient by interpolating between two specified colors.

    The function creates a horizontally interpolated gradient containing ``length`` pixels, transitioning smoothly from ``color_start`` to ``color_end``. Each pixel is stored as three consecutive unsigned 8-bit values in RGB order.

    The generated data is returned as a one-dimensional, C-contiguous NumPy array with ``length * 3`` elements. The implementation delegates the interpolation to a low-level Cython kernel and uses fixed-point arithmetic to reduce floating-point overhead.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import create_line_gradient_rgb

        # Generate a five-pixel gradient from red to green.
        gradient = create_line_gradient_rgb(
            5,
            color_start=(255, 0, 0),
            color_end=(0, 255, 0)
        )

        print(gradient.shape)  # (15,)

        # Create a Pygame surface from the RGB gradient.
        surface = pygame.image.frombuffer(
            gradient.tobytes(),
            (5, 1),
            "RGB"
        )

    **Parameters:**

    :param int length: Number of pixels in the gradient. Must be greater than 1.
    :param tuple color_start: Starting RGB color as a tuple of three integers in the range ``[0, 255]``. Defaults to ``(255, 0, 0)`` (red).
    :param tuple color_end: Ending RGB color as a tuple of three integers in the range ``[0, 255]``. Defaults to ``(0, 255, 0)`` (green).

    **Returns:**

    :rtype: numpy.ndarray

    A one-dimensional, C-contiguous NumPy array of dtype ``uint8`` and shape ``(length * 3,)``. The array owns its data and stores pixels as consecutive RGB byte triplets:

    .. code-block:: text

        [R, G, B, R, G, B, ...]

    **Raises:**

    :raises ValueError: If ``length`` is less than or equal to 1, or if either color tuple is invalid or contains channel values outside the range ``[0, 255]``.

    **Notes:**

    - Gradient computation is delegated to a low-level Cython kernel.
    - The Python color tuples are unpacked internally before being passed to the kernel.
    - Fixed-point arithmetic is used to reduce floating-point computation overhead.
    - The returned array is suitable for direct use with low-level image and pixel-processing APIs.
    - The function is declared ``inline`` for efficient execution.

|

.. py:function:: create_line_gradient_rgba(const int length, tuple color_start=(255, 0, 0, 255), tuple color_end=(0, 255, 0, 0))

    Generates a one-dimensional linear RGBA gradient by interpolating between two specified colors over the requested number of pixels.

    The function computes the gradient using the Cython-optimized ``create_line_gradient_rgba_c`` routine. Each pixel is represented by four consecutive unsigned 8-bit values in RGBA order: red, green, blue, and alpha.

    Each channel is interpolated independently from its starting value to its ending value across the horizontal gradient. The result is returned as a new, contiguous, one-dimensional NumPy array.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import create_line_gradient_rgba

        # Generate a gradient from opaque red to transparent green.
        gradient = create_line_gradient_rgba(
            5,
            color_start=(255, 0, 0, 255),
            color_end=(0, 255, 0, 0)
        )

        print(gradient.shape)  # (20,)
        print(gradient.dtype)  # uint8

        # Create a Pygame surface from the RGBA gradient.
        surface = pygame.image.frombuffer(
            gradient,
            (5, 1),
            "RGBA"
        )

        # Scale the gradient to the desired dimensions.
        surface = pygame.transform.smoothscale(surface, (640, 480))

    **Parameters:**

    :param int length: Number of pixels in the gradient. Must be greater than 1.
    :param tuple color_start: Starting RGBA color as a tuple of four integers in the range ``[0, 255]``. Defaults to ``(255, 0, 0, 255)`` (opaque red).
    :param tuple color_end: Ending RGBA color as a tuple of four integers in the range ``[0, 255]``. Defaults to ``(0, 255, 0, 0)`` (transparent green).

    **Returns:**

    :rtype: numpy.ndarray

    A new, one-dimensional, C-contiguous NumPy array of dtype ``uint8`` and shape ``(length * 4,)``. Each consecutive group of four elements represents one pixel in RGBA order:

    .. code-block:: text

        [R, G, B, A, R, G, B, A, ...]

    The returned array owns its data and can be modified independently of the internal C buffer.

    **Raises:**

    :raises ValueError: If ``length`` is less than or equal to 1, if either color argument is not a tuple of four integers, or if any RGBA component is outside the range ``[0, 255]``.

    **Notes:**

    - Gradient computation is delegated to the low-level ``create_line_gradient_rgba_c`` routine.
    - Each RGBA channel is interpolated independently using linear interpolation:

      .. math::

          value = start + t \times (end - start)

      where ``t`` varies from ``0`` to ``1`` across the gradient.
    - The implementation operates without holding the Python GIL and may use ``prange`` for parallel processing.
    - The returned NumPy array is contiguous and owns its data.
    - The output can be passed directly to ``pygame.image.frombuffer()`` to create an RGBA surface.
    - The function is declared ``inline`` for efficient execution.

|

.. py:function:: horizontal_rgb_gradient(const int w, const int h, tuple color_start=(255, 0, 0), tuple color_end=(0, 255, 0), bint convert=False, object rgb_buffer=None)

    Generates a Pygame surface containing a smooth horizontal RGB gradient between two specified colors.

    The function computes the gradient for a single horizontal row using the Cython-optimized ``horizontal_rgb_gradient_c`` routine. The generated row is then duplicated vertically using fast memory copying (``memcpy``) to produce the requested surface dimensions.

    The underlying implementation uses fixed-point arithmetic with 16-bit fractional precision to reduce per-pixel floating-point operations. The computation runs without holding the Python GIL and may use parallel execution through ``prange``, depending on the build configuration.

    An optional preallocated buffer can be supplied to avoid repeated memory allocations. When ``convert=False``, the returned surface directly references the RGB buffer without copying its pixel data.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import horizontal_rgb_gradient

        pygame.init()

        # Generate a horizontal gradient from red to blue.
        surface = horizontal_rgb_gradient(
            400,
            200,
            color_start=(255, 0, 0),
            color_end=(0, 0, 255)
        )

        # Reuse a preallocated RGB buffer.
        buffer = np.empty(400 * 200 * 3, dtype=np.uint8)

        surface = horizontal_rgb_gradient(
            400,
            200,
            color_start=(255, 0, 0),
            color_end=(0, 255, 0),
            convert=False,
            rgb_buffer=buffer
        )

        # Display the gradient.
        screen = pygame.display.set_mode((400, 200))
        screen.blit(surface, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param int w: Width of the gradient surface in pixels. Must be greater than 1.
    :param int h: Height of the gradient surface in pixels. Must be greater than 0.
    :param tuple color_start: Starting RGB color as a tuple of three integers in the range ``[0, 255]``. Defaults to ``(255, 0, 0)`` (red).
    :param tuple color_end: Ending RGB color as a tuple of three integers in the range ``[0, 255]``. Defaults to ``(0, 255, 0)`` (green).
    :param bool convert: If ``True``, converts the resulting surface using ``Surface.convert()``, producing a copy optimized for blitting to the current display without an alpha channel. If ``False``, uses the surface returned by ``pygame.image.frombuffer()`` directly, without an additional pixel-data copy.
    :param object rgb_buffer: Optional preallocated writable buffer used to store the gradient. The buffer must support the Python buffer protocol, be contiguous, contain one-dimensional ``uint8`` data, and have exactly ``w * h * 3`` elements. If omitted, a new buffer is allocated internally.

    **Returns:**

    :rtype: pygame.Surface

    A 24-bit RGB Pygame surface of dimensions ``(w, h)`` containing the horizontal gradient.

    **Raises:**

    :raises ValueError: If ``w`` is less than or equal to 1, ``h`` is less than or equal to 0, either RGB color tuple is invalid, a color component is outside ``[0, 255]``, or ``rgb_buffer`` is incompatible or non-contiguous.
    :raises TypeError: If ``rgb_buffer`` does not support the Python buffer protocol.

    **Notes:**

    - Only RGB components are generated; the output has no alpha channel.
    - The gradient is calculated once for a single row and duplicated vertically using ``memcpy``.
    - Fixed-point arithmetic with 16-bit fractional precision is used to reduce floating-point overhead.
    - The core implementation runs without holding the Python GIL and may use ``prange`` for parallel execution, depending on the build configuration.
    - With ``convert=False``, the returned surface shares memory with the underlying buffer. Modifying the buffer directly modifies the surface.
    - The buffer must remain alive for as long as the surface references it.
    - With ``convert=True``, ``Surface.convert()`` creates a converted copy of the surface.
    - Reusing ``rgb_buffer`` across calls can reduce memory allocations in performance-critical applications.

|


.. py:function:: horizontal_rgba_gradient(const int w, const int h, tuple color_start=(255, 0, 0, 255), tuple color_end=(0, 255, 0, 0), bint convert=False, object surf=None)

    Generates a Pygame surface containing a smooth horizontal RGBA gradient between two specified colors.

    The function performs linear interpolation independently across the red, green, blue, and alpha channels, transitioning from ``color_start`` on the left to ``color_end`` on the right.

    The gradient is computed for a single horizontal scanline using the Cython-optimized ``horizontal_rgba_gradient_c`` routine. The resulting scanline is then duplicated vertically using fast memory copying to produce the requested surface dimensions.

    An optional existing Pygame surface can be supplied through ``surf`` to reuse its pixel buffer and reduce memory allocations. When ``convert=False``, the surface returned by ``pygame.image.frombuffer()`` directly references the underlying buffer without copying the pixel data.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import horizontal_rgba_gradient

        pygame.init()

        # Generate an opaque horizontal gradient.
        gradient = horizontal_rgba_gradient(
            500,
            300,
            color_start=(255, 0, 0, 255),
            color_end=(0, 255, 0, 255)
        )

        # Generate a transparency gradient.
        transparent_gradient = horizontal_rgba_gradient(
            400,
            200,
            color_start=(0, 0, 0, 0),
            color_end=(0, 0, 0, 255)
        )

        # Display the gradient.
        screen = pygame.display.set_mode((500, 300))
        screen.blit(gradient, (0, 0))
        pygame.display.flip()

        # Reuse an existing 32-bit surface.
        reusable_surface = pygame.Surface((500, 300), pygame.SRCALPHA, 32)

        gradient = horizontal_rgba_gradient(
            500,
            300,
            surf=reusable_surface
        )

    **Parameters:**

    :param int w: Width of the gradient surface in pixels. Must be greater than 1.
    :param int h: Height of the gradient surface in pixels. Must be greater than 0.
    :param tuple color_start: Starting RGBA color as a tuple of four integers in the range ``[0, 255]``. Defaults to ``(255, 0, 0, 255)`` (fully opaque red).
    :param tuple color_end: Ending RGBA color as a tuple of four integers in the range ``[0, 255]``. Defaults to ``(0, 255, 0, 0)`` (fully transparent green).
    :param bool convert: If ``True``, converts the resulting surface using ``Surface.convert_alpha()``, producing a new surface optimized for blitting with per-pixel alpha. If ``False``, uses the surface returned by ``pygame.image.frombuffer()`` directly without copying the pixel data.
    :param pygame.Surface surf: Optional existing writable 32-bit surface whose pixel buffer is reused for the gradient. It must provide four bytes per pixel and sufficient buffer capacity for ``w * h * 4`` bytes.

    **Returns:**

    :rtype: pygame.Surface

    A 32-bit RGBA Pygame surface of dimensions ``(w, h)`` containing the generated horizontal gradient.

    **Raises:**

    :raises ValueError: If ``w`` is less than or equal to 1, ``h`` is less than or equal to 0, either color argument is not a tuple of four integers, or any RGBA component is outside the range ``[0, 255]``.
    :raises TypeError: If ``surf`` does not provide a compatible writable buffer.

    **Notes:**

    - The gradient is computed once for a single scanline and duplicated vertically using fast memory copying (such as ``memcpy``).
    - The core implementation runs without holding the Python Global Interpreter Lock (GIL).
    - Fixed-point arithmetic, typically with 16-bit fractional precision, is used to reduce floating-point overhead and provide deterministic results across platforms.
    - Each RGBA channel is interpolated independently using linear interpolation:

      .. math::

          value = start + t \times (end - start)

      where ``t`` varies from ``0.0`` to ``1.0`` across the horizontal axis.
    - Alpha is interpolated in the same way as the RGB channels, allowing smooth transparency transitions such as fade-in and fade-out effects.
    - When ``convert=False``, the returned surface directly references the underlying buffer. The buffer must remain alive for the lifetime of the surface.
    - Supplying ``surf`` allows an existing surface buffer to be reused, reducing memory allocations in performance-critical applications.
    - The function is declared ``inline`` for efficient execution.

|

.. py:function:: radial_gradient(const int w, const int h, float offset_x=0.5, float offset_y=0.5, tuple color_start=(255, 0, 0), tuple color_end=(0, 0, 0), object precomputed_gradient=None, float scale_factor=r_max, unsigned short int threads=8)

    Generates a radial RGB gradient and returns it as a 24-bit Pygame surface.

    The function creates a radial gradient centered at the normalized coordinates ``(offset_x, offset_y)``. For each pixel, its distance from the specified center is calculated and mapped to an index in a one-dimensional RGB gradient array. The corresponding RGB color is then used to generate the output pixel.

    The one-dimensional gradient can be supplied through ``precomputed_gradient`` to avoid generating it repeatedly. If no precomputed gradient is provided, the function generates one internally using ``color_start`` and ``color_end``.

    The ``scale_factor`` parameter controls how radial distances are mapped across the gradient, while ``threads`` specifies the number of threads used for parallel pixel processing.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import radial_gradient

        pygame.init()

        # Generate a radial gradient centered in the image.
        gradient = radial_gradient(
            640,
            480,
            offset_x=0.5,
            offset_y=0.5,
            color_start=(255, 0, 0),
            color_end=(0, 0, 0)
        )

        # Generate an off-center radial gradient.
        gradient_offcenter = radial_gradient(
            640,
            480,
            offset_x=0.3,
            offset_y=0.4,
            color_start=(0, 255, 255),
            color_end=(0, 0, 0),
            threads=8
        )

        # Display the gradient.
        screen = pygame.display.set_mode((640, 480))
        screen.blit(gradient, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param int w: Width of the output surface in pixels. Must be greater than 1.
    :param int h: Height of the output surface in pixels. Must be greater than 1.
    :param float offset_x: Horizontal position of the radial gradient center, expressed in normalized coordinates ``[0.0, 1.0]``. Defaults to ``0.5``.
    :param float offset_y: Vertical position of the radial gradient center, expressed in normalized coordinates ``[0.0, 1.0]``. Defaults to ``0.5``.
    :param tuple color_start: Starting RGB color of the gradient, represented by three integer components. Defaults to ``(255, 0, 0)``.
    :param tuple color_end: Ending RGB color of the gradient, represented by three integer components. Defaults to ``(0, 0, 0)``.
    :param object precomputed_gradient: Optional one-dimensional RGB gradient array of shape ``(N * 3,)`` and dtype ``uint8``. If omitted, the gradient is generated internally.
    :param float scale_factor: Scaling factor applied to the radial distance when mapping pixels to gradient indices. Defaults to ``r_max``.
    :param unsigned short int threads: Number of threads used for parallel computation. Defaults to ``8``.

    **Returns:**

    :rtype: pygame.Surface

    A 24-bit RGB Pygame surface containing the generated radial gradient, with dimensions ``(w, h)``.

    **Raises:**

    :raises ValueError: If the dimensions, colors, or gradient format are invalid.
    :raises TypeError: If ``precomputed_gradient`` is not contiguous or has an unsupported data type.

    **Notes:**

    - The radial center is specified using normalized coordinates rather than pixel coordinates.
    - Each pixel's distance from the radial center determines its corresponding position in the one-dimensional gradient.
    - Supplying ``precomputed_gradient`` allows an existing RGB gradient to be reused.
    - The gradient is generated internally when ``precomputed_gradient`` is ``None``.
    - The ``scale_factor`` controls the radial distance mapping.
    - The ``threads`` parameter controls the number of threads used for parallel processing.
    - The output is a 24-bit RGB surface without an alpha channel.

|

.. py:function:: radial_gradient_rgba(const int w, const int h, float offset_x=0.5, float offset_y=0.5, tuple color_start=(255, 0, 0, 255), tuple color_end=(0, 0, 0, 0), object precomputed_gradient=None, float scale_factor=r_max, unsigned short int threads=8)

    Generates a radial RGBA gradient and returns it as a 32-bit Pygame surface.

    The function creates a radial gradient centered at the normalized coordinates ``(offset_x, offset_y)``. Each pixel is assigned a color according to its radial distance from the specified center, using a one-dimensional precomputed RGBA gradient as the color lookup source.

    Pixel positions are evaluated in normalized coordinate space:

    .. math::

        n_x = \frac{i}{w} - offset_x

        n_y = \frac{j}{h} - offset_y

    The distance from the center determines the corresponding index in the one-dimensional gradient array. The gradient can be supplied through ``precomputed_gradient`` or generated internally using ``color_start`` and ``color_end``.

    Each pixel is computed independently, making the function suitable for parallel processing using Cython's ``prange``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import radial_gradient_rgba

        pygame.init()

        # Generate a radial gradient with opaque red at the center
        # and transparent black toward the outer region.
        gradient = radial_gradient_rgba(
            640,
            480,
            offset_x=0.5,
            offset_y=0.5,
            color_start=(255, 0, 0, 255),
            color_end=(0, 0, 0, 0)
        )

        # Generate an off-center RGBA gradient.
        gradient_offcenter = radial_gradient_rgba(
            640,
            480,
            offset_x=0.3,
            offset_y=0.4,
            color_start=(0, 255, 255, 255),
            color_end=(0, 0, 0, 0),
            scale_factor=1.0,
            threads=8
        )

        # Display the gradient.
        screen = pygame.display.set_mode((640, 480))
        screen.blit(gradient, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param int w: Width of the output surface in pixels. Must be greater than 1.
    :param int h: Height of the output surface in pixels. Must be greater than 1.
    :param float offset_x: Horizontal position of the radial gradient center, expressed in normalized coordinates ``[0.0, 1.0]``. Defaults to ``0.5``.
    :param float offset_y: Vertical position of the radial gradient center, expressed in normalized coordinates ``[0.0, 1.0]``. Defaults to ``0.5``.
    :param tuple color_start: Starting RGBA color, represented by four integer components. Defaults to ``(255, 0, 0, 255)``.
    :param tuple color_end: Ending RGBA color, represented by four integer components. Defaults to ``(0, 0, 0, 0)``.
    :param object precomputed_gradient: Optional one-dimensional RGBA gradient array of dtype ``uint8`` and shape ``(N * 4,)``. The array must use RGBA channel ordering. If omitted, the gradient is generated internally.
    :param float scale_factor: Scaling factor controlling the spread of the radial gradient. Defaults to ``r_max``.
    :param unsigned short int threads: Number of threads used for parallel computation. Defaults to ``8``.

    **Returns:**

    :rtype: pygame.Surface

    A 32-bit RGBA Pygame surface containing the generated radial gradient, with dimensions ``(w, h)``.

    **Raises:**

    :raises ValueError: If the dimensions, colors, or gradient format are invalid.
    :raises TypeError: If ``precomputed_gradient`` is not contiguous or has an unsupported data type.

    **Notes:**

    - The radial center is specified using normalized coordinates.
    - Each pixel's radial distance determines its corresponding position in the one-dimensional RGBA gradient.
    - The gradient array must be flat, contiguous, and use RGBA channel ordering.
    - An existing gradient can be supplied through ``precomputed_gradient`` to avoid generating it internally.
    - If ``precomputed_gradient`` is ``None``, the gradient is generated from ``color_start`` and ``color_end``.
    - The ``scale_factor`` parameter controls the spread of the radial gradient.
    - Each pixel is computed independently, allowing parallel execution using ``prange``.
    - The output is a 32-bit RGBA surface with an alpha channel.

|

.. py:function:: quadrant_radial_gradient(const int w, const int h, tuple color_start=(255, 0, 0), tuple color_end=(0, 0, 0), object gradient_lut=None, float scale_factor=1.4, unsigned short int threads=8)

    Generates a radial RGB gradient using quadrant symmetry to reduce pixel computation.

    Instead of calculating the entire image, the function computes only the top-left quarter of the gradient and mirrors the resulting pixel data into the other three quadrants (north-east, south-east, and south-west). This approach reduces the amount of gradient computation by approximately four times compared with processing every pixel independently.

    Colors are sampled from a one-dimensional RGB lookup table (``gradient_lut``). The lookup table can be supplied as a precomputed buffer or generated internally from ``color_start`` and ``color_end``.

    The implementation uses Cython's ``prange`` for parallel processing and ``memcpy`` for efficient copying of RGB pixel data between quadrants.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import quadrant_radial_gradient

        pygame.init()

        # Generate a radial gradient from red to black.
        gradient = quadrant_radial_gradient(
            640,
            480,
            color_start=(255, 0, 0),
            color_end=(0, 0, 0),
            scale_factor=1.4,
            threads=8
        )

        # Display the generated gradient.
        screen = pygame.display.set_mode((640, 480))
        screen.blit(gradient, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param int w: Width of the output image in pixels.
    :param int h: Height of the output image in pixels.
    :param tuple color_start: Starting RGB color of the gradient, represented as ``(R, G, B)``. Defaults to ``(255, 0, 0)``.
    :param tuple color_end: Ending RGB color of the gradient, represented as ``(R, G, B)``. Defaults to ``(0, 0, 0)``.
    :param object gradient_lut: Optional one-dimensional ``uint8`` RGB lookup table containing interleaved RGB values (``R, G, B, R, G, B, ...``). If omitted, the lookup table is generated internally.
    :param float scale_factor: Scaling factor controlling the effective radius and spread of the gradient. Larger values stretch the gradient outward. Defaults to ``1.4``.
    :param unsigned short int threads: Number of threads used for parallel computation. Defaults to ``8``.

    **Returns:**

    :rtype: object

    An image-like RGB buffer with C-contiguous memory layout and dimensions ``(h, w, 3)``.

    **Notes:**

    - Only the top-left quarter of the image is computed directly.
    - The computed quadrant is mirrored into the other three quadrants to produce the complete radial gradient.
    - Quadrant symmetry reduces the amount of pixel computation by approximately four times.
    - The implementation uses ``prange`` for parallel processing, with quadrant partitioning to avoid conflicting writes.
    - ``memcpy`` is used to copy RGB pixel data efficiently, with three bytes per pixel.
    - The RGB lookup table uses interleaved channel ordering.
    - The ``scale_factor`` parameter controls the effective radial spread.

|

.. py:function:: quadrant_radial_gradient_alpha(const int w, const int h, tuple color_start=(255, 0, 0, 255), tuple color_end=(0, 0, 0, 0), object gradient_lut=None, float scale_factor=1.4, unsigned short int threads=8)

    Generates a radial RGBA gradient using quadrant symmetry and a one-dimensional lookup table.

    The function computes the gradient for the top-left quadrant only, then mirrors the result into the other three quadrants (north-east, south-east, and south-west). This approach reduces the amount of gradient computation by approximately four times compared with processing the entire image.

    Colors are sampled from a one-dimensional RGBA lookup table (``gradient_lut``). Each lookup-table entry consists of four consecutive bytes in RGBA order (red, green, blue, alpha). The lookup table can be supplied as a precomputed buffer or generated internally from ``color_start`` and ``color_end``.

    The implementation uses Cython's ``prange`` for parallel processing and ``memcpy`` for efficient pixel writes.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import quadrant_radial_gradient_alpha

        pygame.init()

        # Generate a radial gradient from opaque red to transparent black.
        gradient = quadrant_radial_gradient_alpha(
            640,
            480,
            color_start=(255, 0, 0, 255),
            color_end=(0, 0, 0, 0),
            scale_factor=1.4,
            threads=8
        )

        # Display the generated RGBA gradient.
        screen = pygame.display.set_mode((640, 480))
        screen.blit(gradient, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param int w: Width of the output image in pixels.
    :param int h: Height of the output image in pixels.
    :param tuple color_start: Starting RGBA color, represented as ``(R, G, B, A)``. Defaults to ``(255, 0, 0, 255)``.
    :param tuple color_end: Ending RGBA color, represented as ``(R, G, B, A)``. Defaults to ``(0, 0, 0, 0)``.
    :param object gradient_lut: Optional one-dimensional ``uint8`` RGBA lookup table containing interleaved channel values (``R, G, B, A, R, G, B, A, ...``). If omitted, the lookup table is generated internally.
    :param float scale_factor: Controls the radial spread of the gradient. Larger values stretch the gradient outward. Defaults to ``1.4``.
    :param unsigned short int threads: Number of threads used for parallel computation with ``prange``. Defaults to ``8``.

    **Returns:**

    :rtype: object

    An image-like RGBA buffer with C-contiguous memory layout and dimensions ``(h, w, 4)``.

    **Notes:**

    - Only the top-left quadrant is computed directly.
    - The computed quadrant is mirrored into the other three quadrants to produce the complete radial gradient.
    - Quadrant symmetry reduces the amount of gradient computation by approximately four times.
    - The lookup table uses interleaved RGBA channel ordering.
    - Each pixel occupies four bytes: red, green, blue, and alpha.
    - ``memcpy`` is used for efficient pixel writes.
    - The implementation uses ``prange`` for parallel processing.
    - Quadrant partitioning prevents overlapping writes during parallel execution.

|

.. py:function:: scroll_surface(surface, const short int dx, const short int dy)

    Returns a new Pygame surface with its pixel data cyclically shifted horizontally, vertically, or in both directions.

    The function shifts the input surface by the specified offsets. Pixels that move beyond an image boundary wrap around and reappear on the opposite side, producing a toroidal scrolling effect.

    The function supports 24-bit RGB surfaces and 32-bit surfaces with per-pixel alpha. It automatically adapts to the input format and preserves the pixel data, including the alpha channel when present.

    The operation uses low-level memory operations such as ``memcpy`` to copy pixel data, avoiding slower pixel-by-pixel Python processing.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import scroll_surface

        pygame.init()

        surface = pygame.image.load("image.png").convert_alpha()

        # Shift 10 pixels right and 5 pixels up.
        shifted = scroll_surface(surface, dx=10, dy=-5)

        screen = pygame.display.set_mode(shifted.get_size())
        screen.blit(shifted, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface: Input Pygame surface. Supported formats are 24-bit RGB and 32-bit surfaces with per-pixel alpha.
    :param short int dx: Horizontal shift in pixels. Positive values shift right; negative values shift left.
    :param short int dy: Vertical shift in pixels. Positive values shift down; negative values shift up.

    **Returns:**

    :rtype: pygame.Surface

    A new Pygame surface containing the cyclically shifted image. The output retains the input format: 24-bit RGB or 32-bit with per-pixel alpha.

    **Raises:**

    :raises TypeError: If ``surface`` is not an instance of ``pygame.Surface``.

    **Notes:**

    - The input surface is not modified; the function returns a new surface.
    - Pixels shifted beyond the image boundaries wrap around to the opposite edges.
    - The operation supports horizontal and vertical shifts simultaneously.
    - The alpha channel is preserved for supported 32-bit surfaces.
    - The implementation uses low-level memory operations such as ``memcpy`` for efficient buffer copying.
    - The function is designed to be faster than pixel-by-pixel Python implementations.

|

.. py:function:: scroll_buffer(unsigned char[::1] src_buffer, const short int dx, const short int dy, const Py_ssize_t h, const Py_ssize_t w, const short int byte_size)

    Performs a cyclic (wrap-around) shift of a contiguous raw pixel buffer.

    This Python-accessible wrapper delegates the scrolling operation to the optimized low-level implementation ``scroll_buffer_c``. The buffer is shifted horizontally and vertically using toroidal wrapping: pixels that move beyond an image boundary reappear on the opposite side.

    The input buffer must be tightly packed, with no padding between rows. Its expected size is ``h * w * byte_size`` bytes.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import scroll_buffer

        width = 640
        height = 480
        byte_size = 3

        # Create a contiguous RGB buffer.
        src_buffer = np.zeros(
            height * width * byte_size,
            dtype=np.uint8
        )

        # Shift 10 pixels right and 5 pixels up.
        shifted_buffer = scroll_buffer(
            src_buffer,
            dx=10,
            dy=-5,
            h=height,
            w=width,
            byte_size=byte_size
        )

    **Parameters:**

    :param unsigned char[::1] src_buffer: Input contiguous, one-dimensional pixel buffer. Its size must be ``h * w * byte_size`` bytes.
    :param short int dx: Horizontal shift in pixels. Positive values shift right; negative values shift left.
    :param short int dy: Vertical shift in pixels. Positive values shift down; negative values shift up.
    :param Py_ssize_t h: Image height in pixels (number of rows).
    :param Py_ssize_t w: Image width in pixels (number of columns).
    :param short int byte_size: Number of bytes per pixel. Use ``3`` for RGB or ``4`` for RGBA with per-pixel alpha.

    **Returns:**

    :rtype: unsigned char[::1]

    A newly allocated, contiguous one-dimensional buffer containing the cyclically shifted pixel data.

    **Notes:**

    - This function is a public wrapper around the optimized low-level implementation ``scroll_buffer_c``.
    - The input buffer must be tightly packed, without row padding.
    - The expected buffer size is ``h * w * byte_size`` bytes.
    - The function performs no input validation for performance reasons.
    - The returned buffer is newly allocated; the source buffer is used as input.

|

.. py:function:: scroll_inplace(surface, const short int dx, const short int dy)

    Performs an in-place cyclic (wrap-around) scroll of a Pygame surface.

    The function shifts the surface pixel data horizontally and/or vertically using toroidal wrapping. Pixels that move beyond one edge reappear on the opposite edge. The operation directly modifies the original surface without creating a separate output surface.

    Both 24-bit RGB surfaces (3 bytes per pixel) and 32-bit surfaces with per-pixel alpha (4 bytes per pixel) are supported. The function determines the pixel size dynamically using ``surface.get_bytesize()`` to perform the appropriate memory operations.

    Pixel data is accessed directly through ``surface.get_view('3')``, avoiding Python-level pixel copying.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import scroll_inplace

        pygame.init()

        surface = pygame.image.load("image.png").convert_alpha()

        # Shift the surface 5 pixels left and 2 pixels down.
        scroll_inplace(surface, dx=5, dy=-2)

        screen = pygame.display.set_mode(surface.get_size())
        screen.blit(surface, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface: Pygame surface to scroll. Supported formats are 24-bit RGB and 32-bit surfaces with per-pixel alpha.
    :param short int dx: Horizontal displacement in pixels. Positive values shift left; negative values shift right.
    :param short int dy: Vertical displacement in pixels. Positive values shift up; negative values shift down.

    **Returns:**

    :rtype: None

    The original surface is modified directly. No new surface is returned.

    **Raises:**

    :raises TypeError: If ``surface`` is not an instance of ``pygame.Surface``.
    :raises ValueError: If the surface does not provide a compatible pixel view.

    **Notes:**

    - The operation modifies the original surface in place.
    - Pixels shifted beyond the surface boundaries wrap around to the opposite edges.
    - The function supports 24-bit RGB and 32-bit surfaces with per-pixel alpha.
    - The pixel size is determined dynamically using ``surface.get_bytesize()``.
    - Pixel data is accessed through ``surface.get_view('3')``.
    - Direct memory access avoids Python-level pixel copying.
    - The alpha channel is preserved when scrolling supported 32-bit surfaces.
    - The implementation is designed to be faster than high-level pixel manipulation methods.

|

.. py:function:: roll3d_inplace(unsigned char[:, :, :] rgb_array, const short int dx, const short int dy, bint format_32=False)

    Performs an in-place cyclic shift (roll) of a three-dimensional image array.

    The function shifts the image horizontally by ``dx`` and vertically by ``dy``, using toroidal wrapping. Pixels that move beyond an array boundary reappear on the opposite side. The input array is modified directly.

    The function supports 24-bit RGB images and 32-bit RGBA images with per-pixel alpha. By default, it processes three bytes per pixel. Set ``format_32=True`` to use four bytes per pixel.

    The expected array layout is ``(w, h, 3)``, as typically returned by ``pygame.surfarray.pixels3d``. For 32-bit images, the underlying surface must be converted using ``Surface.convert_alpha()`` and contain a valid per-pixel alpha channel.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import roll3d_inplace

        pygame.init()

        # Create a 24-bit RGB surface.
        surface = pygame.image.load("image.png").convert()

        # Obtain a direct pixel view of the surface.
        rgb_array = pygame.surfarray.pixels3d(surface)

        # Shift 5 pixels left and 2 pixels down.
        roll3d_inplace(rgb_array, dx=5, dy=-2)

        # Release the pixel view before using the surface elsewhere.
        del rgb_array

    **Parameters:**

    :param unsigned char[:, :, :] rgb_array: Three-dimensional unsigned 8-bit image array or memory view, typically with shape ``(w, h, 3)``. For RGBA processing, the array must provide access to four bytes per pixel.
    :param short int dx: Horizontal displacement in pixels. Positive values shift left; negative values shift right.
    :param short int dy: Vertical displacement in pixels. Positive values shift up; negative values shift down.
    :param bool format_32: If ``True``, processes four bytes per pixel (RGBA with per-pixel alpha). If ``False``, processes three bytes per pixel (RGB). Defaults to ``False``.

    **Returns:**

    :rtype: None

    The input array is modified directly. No new array is returned.

    **Raises:**

    :raises TypeError: If the input is not a NumPy array or memory view.
    :raises ValueError: If the array shape or data type is invalid.

    **Notes:**

    - The operation is performed in place.
    - Pixels shifted beyond the array boundaries wrap around to the opposite side.
    - The expected array layout is ``(w, h, 3)``, matching the typical output of ``pygame.surfarray.pixels3d``.
    - Set ``format_32=True`` when processing a 32-bit RGBA surface with a valid per-pixel alpha channel.
    - The underlying surface should be converted using ``Surface.convert_alpha()`` for 32-bit processing.
    - The function uses three bytes per pixel in RGB mode and four bytes per pixel in RGBA mode.

|

.. py:function:: roll2d_inplace(unsigned char[:, :] alpha_array, const short int dx, const short int dy)

    Performs an in-place toroidal (wrap-around) shift of a two-dimensional alpha channel array.

    This function provides a Python-accessible wrapper for the optimized low-level C kernel. It shifts the alpha values horizontally by ``dx`` and vertically by ``dy``. Values that move beyond an array boundary wrap around to the opposite side.

    The input array is modified directly, without allocating a new array. It is intended for per-pixel transparency buffers obtained from ``pixel_alpha`` or ``array_alpha``.

    Alpha values represent pixel transparency:

    - ``0``: Fully transparent.
    - ``255``: Fully opaque.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import roll2d_inplace

        # Create a 2D alpha channel buffer.
        alpha_array = np.full((480, 640), 255, dtype=np.uint8)

        # Shift alpha values 5 pixels left and 2 pixels down.
        roll2d_inplace(alpha_array, dx=5, dy=-2)

    **Parameters:**

    :param unsigned char[:, :] alpha_array: Two-dimensional unsigned 8-bit array containing per-pixel alpha values.
    :param short int dx: Horizontal displacement in pixels. Positive values shift left; negative values shift right.
    :param short int dy: Vertical displacement in pixels. Positive values shift up; negative values shift down.

    **Returns:**

    :rtype: None

    The input alpha array is modified directly. No new array is returned.

    **Notes:**

    - The operation uses toroidal wrapping at the array boundaries.
    - The input array is modified in place.
    - No additional array allocation is performed.
    - The function acts as a Python-accessible wrapper for the optimized C kernel.
    - Intended for alpha buffers produced by ``pixel_alpha`` and ``array_alpha``.

|

.. py:function:: rgb_to_int(const uint8_t red, const uint8_t green, const uint8_t blue)

    Converts three 8-bit RGB color components into a packed 32-bit unsigned integer.

    Each color component is stored in one byte of the resulting integer using bit shifting. The packed value follows the ``0xRRGGBB`` representation:

    - Red occupies bits ``[23:16]``.
    - Green occupies bits ``[15:8]``.
    - Blue occupies bits ``[7:0]``.

    The function is declared ``inline`` to minimize call overhead and ``nogil`` so it can be called from Cython code running without the Global Interpreter Lock.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import rgb_to_int

        color = rgb_to_int(255, 128, 64)

        print(color)       # 16744512
        print(hex(color))  # 0xff8040

    **Parameters:**

    :param uint8_t red: Red channel value in the range ``[0, 255]``.
    :param uint8_t green: Green channel value in the range ``[0, 255]``.
    :param uint8_t blue: Blue channel value in the range ``[0, 255]``.

    **Returns:**

    :rtype: uint32_t

    Packed RGB color represented as a 32-bit unsigned integer in ``0xRRGGBB`` format.

    **Notes:**

    - Each RGB component occupies exactly eight bits.
    - The function uses bit shifting and bitwise OR operations to pack the components.
    - The ``inline`` declaration minimizes function call overhead.
    - The ``nogil`` declaration allows the function to be called from Cython code executing without the GIL.
    - Explicit integer casting can be used internally to ensure the intended bit-shifting behavior.

|

.. py:function:: int_to_rgb(const unsigned int n)

    Converts a packed 32-bit unsigned integer into its three RGB color components.

    The function extracts the red, green, and blue values from the packed integer and returns them as a tuple of unsigned 8-bit integers. Each component is in the range ``[0, 255]``.

    The packed integer uses the ``0xRRGGBB`` representation, where red occupies bits ``[23:16]``, green occupies bits ``[15:8]``, and blue occupies bits ``[7:0]``.

    The function is declared ``inline`` to minimize call overhead and ``nogil`` so it can be called from Cython code executing without the Global Interpreter Lock.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import int_to_rgb

        color = 0xFF8040

        red, green, blue = int_to_rgb(color)

        print(red, green, blue)  # 255 128 64

    **Parameters:**

    :param unsigned int n: Packed 32-bit unsigned integer representing an RGB color.

    **Returns:**

    :rtype: tuple

    A tuple containing three unsigned 8-bit integers in the order ``(red, green, blue)``, each in the range ``[0, 255]``.

    **Notes:**

    - The function extracts each RGB component using bit shifting and bit masking.
    - The returned components are ordered as red, green, and blue.
    - The function is declared ``inline`` to reduce function call overhead.
    - The ``nogil`` declaration allows it to be called from Cython code running without the GIL.

|

.. py:function:: randRangeTLSFast(int lower, int upper)

    Generates a random integer within the inclusive range ``[lower, upper]`` using a thread-local random number generator.

    This function is a fast, thread-safe, GIL-free wrapper around the low-level C function ``randRangeTLS()``. The underlying implementation uses a thread-local xorshift32 pseudo-random number generator and rejection sampling to avoid modulo bias.

    It is designed for multithreaded Cython code and can be used inside parallel loops such as ``cython.parallel.prange``.

    **Example Usage:**

    .. code-block:: cython

        from cython.parallel cimport prange
        from PygameShader cimport randRangeTLSFast, seed_rng_tls

        cdef int i
        cdef int value

        # Initialize the thread-local RNG state before generating values.
        seed_rng_tls()

        for i in prange(100, nogil=True):
            value = randRangeTLSFast(0, 100)

    **Parameters:**

    :param int lower: Inclusive lower bound of the random integer range.
    :param int upper: Inclusive upper bound of the random integer range.

    **Returns:**

    :rtype: int

    A pseudo-random integer between ``lower`` and ``upper``, inclusive.

    **Notes:**

    - The function is declared ``inline`` to minimize function call overhead.
    - The ``nogil`` declaration allows execution without holding the Python Global Interpreter Lock.
    - The underlying generator uses a thread-local xorshift32 RNG.
    - Rejection sampling is used to avoid modulo bias.
    - Each thread should initialize its own RNG state using ``seed_rng_tls()`` before calling this function.
    - Suitable for use in multithreaded code and Cython ``prange`` loops.

|

.. py:function:: seed_rng(unsigned int seed)

    Initializes the thread-local random number generator (RNG) for the current thread.

    Each thread maintains its own independent RNG state and random number sequence. This allows random number generation to be used safely in multithreaded Cython code and ``nogil`` contexts, including parallel loops implemented with ``cython.parallel.prange``.

    A seed value of zero is accepted but is internally replaced with a safe, non-zero default value.

    **Example Usage:**

    .. code-block:: cython

        from cython.parallel cimport prange, threadid
        from PygameShader cimport seed_rng, randRangeTLSFast

        cdef int i
        cdef int value

        for i in prange(100, nogil=True):
            seed_rng(threadid() + 12345)
            value = randRangeTLSFast(0, 100)

    **Parameters:**

    :param unsigned int seed: Initial seed value used to initialize the current thread's RNG state. Zero is allowed and is internally replaced with a safe, non-zero default.

    **Returns:**

    :rtype: None

    Initializes the RNG state for the current thread. No value is returned.

    **Notes:**

    - The function is declared ``nogil`` and can execute without holding the Python Global Interpreter Lock.
    - Each thread maintains an independent random number generator state.
    - Call this function once per thread before generating random numbers.
    - Different seeds produce independent random streams.
    - No locking or synchronization is required between threads.
    - A zero seed is internally replaced with a safe, non-zero default.

    **See Also:**

    - ``randRangeTLSFast``: Generates fast thread-safe random integers within an inclusive range.
    - ``randRangeFFast``: Generates fast random floating-point values.

|

.. py:function:: randRangeFFast(const float lower, const float upper)

    Generates a random floating-point number within the half-open interval ``[lower, upper)``.

    This function provides a high-performance alternative to Python's ``random.uniform(lower, upper)``. It delegates random number generation to the low-level C implementation ``randRangeFloatFast``, avoiding Python-level overhead and making it suitable for performance-critical numerical computations.

    The function is declared ``inline`` and ``nogil`` to minimize call overhead and allow execution without holding the Python Global Interpreter Lock.

    **Example Usage:**

    .. code-block:: cython

        from cython.parallel cimport prange
        from PygameShader cimport seed_rng, randRangeFFast

        cdef int i
        cdef float value

        for i in prange(100, nogil=True):
            seed_rng(i + 12345)
            value = randRangeFFast(0.0, 1.0)

    **Parameters:**

    :param float lower: Inclusive lower bound of the random range.
    :param float upper: Exclusive upper bound of the random range.

    **Returns:**

    :rtype: float

    A pseudo-random floating-point value in the interval ``[lower, upper)``.

    **Notes:**

    - The function is declared ``inline`` to reduce function call overhead.
    - The ``nogil`` declaration allows execution without holding the Python Global Interpreter Lock.
    - Random number generation is delegated to the low-level C function ``randRangeFloatFast``.
    - Assumes ``lower < upper``; no runtime validation is performed.
    - The function is not cryptographically secure.
    - Thread safety depends on the underlying RNG state implementation. If the RNG uses shared state, concurrent calls are not thread-safe.
    - For thread-local random number generation, initialize each thread's RNG state using ``seed_rng()`` before generating values.

|

.. py:function:: _randf(const float lower, const float upper)

    Generates a random floating-point number within the half-open interval ``[lower, upper)``.

    This function is an optimized alternative to Python's ``random.uniform(lower, upper)``. It delegates random number generation to the external low-level C function ``randRangeFloat`` to reduce Python-level overhead and improve performance.

    The function is declared ``inline`` and ``nogil``, allowing it to execute without holding the Python Global Interpreter Lock and making it suitable for parallel Cython computations.

    **Example Usage:**

    .. code-block:: cython

        from PygameShader cimport _randf

        cdef float value

        value = _randf(0.0, 1.0)

    **Parameters:**

    :param float lower: Inclusive lower bound of the random range.
    :param float upper: Exclusive upper bound of the random range.

    **Returns:**

    :rtype: float

    A random floating-point value in the interval ``[lower, upper)``.

    **Notes:**

    - The function is declared ``inline`` to minimize function call overhead.
    - The ``nogil`` declaration allows execution without holding the Python Global Interpreter Lock.
    - Random number generation is delegated to the external C function ``randRangeFloat``.
    - Designed for performance-critical numerical computations and parallel Cython code.

|

.. py:function:: _randi(const int lower, const int upper)

    Generates a random integer within the inclusive range ``[lower, upper]``.

    This function is an optimized alternative to Python's ``random.randint(lower, upper)``. It delegates random number generation to the external low-level C function ``randRange`` to reduce Python-level overhead and improve performance.

    The function is declared ``inline`` to minimize function call overhead and ``nogil`` to allow execution without holding the Python Global Interpreter Lock. It is suitable for performance-critical and parallelized Cython code.

    **Example Usage:**

    .. code-block:: cython

        from PygameShader cimport _randi

        cdef int value

        value = _randi(0, 100)

    **Parameters:**

    :param int lower: Inclusive lower bound of the random integer range.
    :param int upper: Inclusive upper bound of the random integer range.

    **Returns:**

    :rtype: int

    A random integer in the inclusive interval ``[lower, upper]``.

    **Notes:**

    - The function is declared ``inline`` to reduce function call overhead.
    - The ``nogil`` declaration allows execution without holding the Python Global Interpreter Lock.
    - Random number generation is delegated to the external C function ``randRange``.
    - No validation is performed to check whether ``lower <= upper``.
    - Passing an invalid range may result in undefined behavior, depending on the implementation of ``randRange``.

|

.. py:function:: combine_rgba_buffers(const Py_ssize_t w, const Py_ssize_t h, const unsigned char[::1] rgb_buffer, const unsigned char[::1] alpha_channel, unsigned char[::1] output_rgba_buffer, bint transpose_output=False)

    Combines a flat RGB pixel buffer and a separate alpha channel buffer into a flat RGBA buffer.

    The function merges three RGB components from ``rgb_buffer`` with one alpha component from ``alpha_channel`` for each pixel. The resulting output contains four consecutive bytes per pixel in RGBA order.

    An optional transposition can be applied to the resulting RGBA buffer. When ``transpose_output=True``, the function allocates and returns a separate transposed buffer. Otherwise, it writes directly into the preallocated ``output_rgba_buffer``.

    Most of the processing is performed without the Python Global Interpreter Lock. The implementation uses Cython's ``prange`` for parallel pixel processing and ``memcpy`` for efficient byte-level copying.

    **Example Usage:**

    .. code-block:: cython

        import numpy as np
        from PygameShader import combine_rgba_buffers

        cdef Py_ssize_t width = 640
        cdef Py_ssize_t height = 480

        # Create contiguous RGB and alpha buffers.
        rgb_buffer = np.zeros(width * height * 3, dtype=np.uint8)
        alpha_channel = np.full(width * height, 255, dtype=np.uint8)

        # Allocate the destination RGBA buffer.
        output_rgba_buffer = np.empty(
            width * height * 4,
            dtype=np.uint8
        )

        # Combine RGB and alpha data.
        rgba_buffer = combine_rgba_buffers(
            width,
            height,
            rgb_buffer,
            alpha_channel,
            output_rgba_buffer
        )

        # Request a transposed RGBA buffer.
        transposed_buffer = combine_rgba_buffers(
            width,
            height,
            rgb_buffer,
            alpha_channel,
            output_rgba_buffer,
            transpose_output=True
        )

    **Parameters:**

    :param Py_ssize_t w: Image width in pixels (number of columns). Must be positive.
    :param Py_ssize_t h: Image height in pixels (number of rows). Must be positive.
    :param const unsigned char[::1] rgb_buffer: Contiguous one-dimensional RGB input buffer containing ``w * h * 3`` bytes. Each pixel is stored in RGB order.
    :param const unsigned char[::1] alpha_channel: Contiguous one-dimensional alpha buffer containing ``w * h`` bytes, with one alpha value per pixel.
    :param unsigned char[::1] output_rgba_buffer: Preallocated contiguous destination buffer containing at least ``w * h * 4`` bytes for the resulting RGBA data.
    :param bool transpose_output: If ``True``, returns a newly allocated transposed RGBA buffer. If ``False``, returns the supplied output buffer. Defaults to ``False``.

    **Returns:**

    :rtype: unsigned char[::1]

    A flat contiguous RGBA buffer containing four bytes per pixel in ``R, G, B, A`` order.

    - If ``transpose_output=False``, returns ``output_rgba_buffer``.
    - If ``transpose_output=True``, returns a newly allocated transposed RGBA buffer.

    **Raises:**

    :raises ValueError: If the dimensions are invalid or the input and output buffer sizes do not match the expected sizes.

    **Notes:**

    - The input RGB buffer must contain exactly ``w * h * 3`` bytes.
    - The alpha buffer must contain exactly ``w * h`` bytes.
    - The output buffer must provide space for ``w * h * 4`` bytes.
    - All buffers must use contiguous one-dimensional memory layouts (``::1``).
    - Most of the processing is performed without holding the Python Global Interpreter Lock.
    - Cython's ``prange`` is used for parallel pixel-wise processing.
    - ``memcpy`` is used for efficient byte-level copying.
    - Transposition is performed in a separate processing pass.
    - When transposition is requested, the function returns a newly allocated buffer rather than the supplied output buffer.

|

.. py:function:: normalize_2d(const unsigned char[:, :] array2d)

    Normalizes a two-dimensional unsigned 8-bit integer array into floating-point values in the range ``[0.0, 1.0]``.

    Each input element, originally in the range ``[0, 255]``, is converted to a ``float32`` value by multiplying it by ``1.0 / 255.0``.

    The function allocates a new output array and delegates the normalization computation to the low-level Cython function ``norm_2darray_c`` for improved performance.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import normalize_2d

        # Create a 2D uint8 grayscale array.
        image_array = np.array(
            [
                [0, 128, 255],
                [64, 192, 255]
            ],
            dtype=np.uint8
        )

        # Normalize values to the range [0.0, 1.0].
        normalized = normalize_2d(image_array)

        print(normalized)

    **Parameters:**

    :param const unsigned char[:, :] array2d: Input two-dimensional unsigned 8-bit integer array or memory view, typically containing grayscale or image data with values in the range ``[0, 255]``.

    **Returns:**

    :rtype: float[:, :]

    A newly allocated two-dimensional ``float32`` memory view containing normalized values in the range ``[0.0, 1.0]``.

    **Raises:**

    :raises ValueError: If the input array is not two-dimensional.

    **Notes:**

    - The input array is not modified.
    - A new output array is allocated for the normalized values.
    - Each element is multiplied by ``1.0 / 255.0``.
    - The computation is delegated to the low-level Cython function ``norm_2darray_c``.
    - Bounds checking and safety checks are disabled to improve execution speed.

|

.. py:function:: render_visible_spectrum(const int width, const int height, float gamma=1.0)

    Creates a Pygame surface displaying the visible light spectrum, covering wavelengths from approximately 380 nm to 750 nm.

    The function maps visible wavelengths to their corresponding RGB color values and generates a horizontal color gradient across the output surface. It acts as a Python-exposed wrapper around the low-level Cython implementation ``generate_spectrum_surface_c``, which performs the spectrum generation.

    The ``gamma`` parameter controls the brightness correction applied to the generated spectrum.

    **Visible Spectrum Reference:**

    - **Violet:** 380–450 nm
    - **Blue:** 450–495 nm
    - **Green:** 495–570 nm
    - **Yellow:** 570–590 nm
    - **Orange:** 590–620 nm
    - **Red:** 620–750 nm

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import render_visible_spectrum

        pygame.init()

        width, height = 800, 100

        # Generate the visible spectrum.
        spectrum = render_visible_spectrum(
            width,
            height,
            gamma=1.0
        )

        screen = pygame.display.set_mode((width, height))
        screen.blit(spectrum, (0, 0))

        pygame.display.flip()

    **Parameters:**

    :param int width: Width of the output surface in pixels.
    :param int height: Height of the output surface in pixels.
    :param float gamma: Gamma correction factor controlling the brightness of the generated spectrum. Defaults to ``1.0``.

    **Returns:**

    :rtype: pygame.Surface

    A 24-bit RGB Pygame surface with dimensions ``(width, height)``, displaying the visible light spectrum as a horizontal gradient.

    **Notes:**

    - The visible wavelength range is approximately 380–750 nm.
    - Wavelengths are mapped to RGB color values to generate the spectrum.
    - The actual computation is performed by the low-level Cython function ``generate_spectrum_surface_c``.
    - The returned surface is suitable for display and further image processing.

|

.. py:function:: bubble_sort(unsigned char[::1] nums, const unsigned int size)

    Sorts a one-dimensional array of unsigned 8-bit integer values in ascending order using the bubble sort algorithm.

    The algorithm repeatedly compares adjacent elements and swaps them whenever they are in the wrong order. It continues performing passes through the array until a complete pass finishes without any swaps, indicating that the elements are sorted.

    The function operates directly on the supplied memory buffer and sorts it in place without allocating another array. It is declared ``inline`` and ``nogil`` for efficient execution within Cython code without holding the Python Global Interpreter Lock.

    **Example Usage:**

    .. code-block:: cython

        from PygameShader cimport bubble_sort

        cdef unsigned char[::1] nums = bytearray([4, 2, 3, 1, 5])

        bubble_sort(nums, 5)

        # nums now contains: [1, 2, 3, 4, 5]

    **Parameters:**

    :param unsigned char[::1] nums: One-dimensional contiguous memory view containing the unsigned 8-bit integer values to sort. Typically used for byte data or pixel values.
    :param unsigned int size: Number of elements to sort in ``nums``.

    **Returns:**

    :rtype: void

    The function returns no value. It modifies the supplied ``nums`` buffer directly.

    **Notes:**

    - Sorting is performed in place; the original input buffer is modified.
    - The algorithm compares and swaps adjacent elements until no swaps are required.
    - The best-case time complexity is ``O(n)`` when the input is already sorted.
    - Average-case and worst-case time complexity are ``O(n²)``.
    - Bubble sort is simple but generally unsuitable for large datasets.
    - The ``inline`` declaration reduces function call overhead.
    - The ``nogil`` declaration allows execution without holding the Python Global Interpreter Lock.
    - The ``size`` argument should not exceed the number of elements available in ``nums``.
