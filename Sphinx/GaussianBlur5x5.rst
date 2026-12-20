GaussianBlur5x5
========================================

:mod:`GaussianBlur5x5.pyx`

=====================

.. currentmodule:: GaussianBlur5x5

.. py:function:: blur(surface_, unsigned char npass=1)

    Applies an in-place separable Gaussian blur to a Pygame surface using a fixed 5x5 Gaussian kernel.

    Each blur iteration consists of two one-dimensional convolution passes:

    1. **Horizontal pass:** Applies the Gaussian kernel horizontally across the image.
    2. **Vertical pass:** Applies the same kernel vertically to the intermediate result.

    The actual image processing is performed by the optimized Cython backend ``blur3d_c``. The function accesses the surface pixel data directly through Pygame's ``'3'`` memory view.

    Only the RGB channels are processed. If the surface contains an alpha channel, its values remain unchanged.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import blur

        pygame.init()

        # Load an image.
        surface = pygame.image.load("image.png").convert_alpha()

        # Apply one Gaussian blur iteration.
        blur(surface)

        # Apply three Gaussian blur iterations.
        blur(surface, 3)

        # Display the modified surface.
        screen = pygame.display.set_mode(surface.get_size())
        screen.blit(surface, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Input and output Pygame surface to blur. The surface must provide a compatible three-dimensional RGB pixel view through ``get_view('3')``. Supported formats include 24-bit RGB and 32-bit RGBA surfaces.
    :param unsigned char npass: Number of Gaussian blur iterations to perform. Each iteration applies one horizontal and one vertical convolution. Must be greater than zero. Defaults to ``1``.

    **Returns:**

    :rtype: void

    No value is returned. The supplied Pygame surface is modified directly in place.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.
    :raises ValueError: If the surface does not provide a compatible three-dimensional RGB pixel view.

    **Notes:**

    - The Gaussian kernel used by ``blur3d_c`` is:

      .. math::

          G = \frac{1}{16}[1, 4, 6, 4, 1]

    - The kernel is separable, allowing the 5x5 convolution to be performed as two one-dimensional convolution passes.
    - Increasing ``npass`` produces a progressively wider and smoother blur.
    - Only the red, green, and blue channels are processed. The alpha channel, when present, is left unchanged.
    - Pixel data is accessed directly through Pygame's ``'3'`` memory view, avoiding an explicit NumPy pixel-data copy.
    - The surface is modified in place; create a separate surface beforehand if the original image must be preserved.

|

.. py:function:: blur3d(unsigned char[:, :, :] rgb_array, unsigned char npass=1)

    Applies an in-place separable 5x5 Gaussian blur to a three-dimensional RGB or RGBA image array.

    The function acts as a Python-exposed wrapper around the optimized Cython backend ``blur3d_c``, which performs the actual image processing.

    Each blur iteration consists of two one-dimensional convolution passes:

    1. **Horizontal convolution:** Applies the Gaussian kernel horizontally across the image.
    2. **Vertical convolution:** Applies the Gaussian kernel vertically to the intermediate result.

    The separable kernel reduces computational cost compared with applying the complete 5x5 convolution directly.

    Only the first three channels (red, green and blue) are processed. If the input contains a fourth alpha channel, its values remain unchanged.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blur3d

        # Create a sample RGB image buffer.
        rgb_array = np.random.randint(
            0, 256, (480, 640, 3), dtype=np.uint8
        )

        # Apply one Gaussian blur iteration.
        blur3d(rgb_array)

        # Apply three Gaussian blur iterations.
        blur3d(rgb_array, 3)

        # Apply the blur to an RGBA image.
        rgba_array = np.random.randint(
            0, 256, (480, 640, 4), dtype=np.uint8
        )
        blur3d(rgba_array, 2)

    **Parameters:**

    :param unsigned char[:, :, :] rgb_array: Three-dimensional ``uint8`` image buffer with shape ``(height, width, channels)``. Supports RGB arrays with shape ``(height, width, 3)`` and RGBA arrays with shape ``(height, width, 4)``. Only the first three channels are processed; the alpha channel, if present, is preserved. The memory view does not require the input array to be C-contiguous.
    :param unsigned char npass: Number of Gaussian blur iterations to perform. Each iteration applies one horizontal and one vertical convolution. Must be greater than zero. The default value is ``1``. As an unsigned byte, the parameter can represent values from ``0`` to ``255``.

    **Returns:**

    :rtype: void

    No value is returned. The supplied image array is modified directly in place.

    **Raises:**

    :raises ValueError: If ``npass`` is zero.
    :raises ValueError: If the input array does not contain exactly three or four channels.

    **Notes:**

    - The Gaussian kernel used by ``blur3d_c`` is:

      .. math::

          G = \frac{1}{16}[1, 4, 6, 4, 1]

    - The kernel is separable, so each iteration performs two one-dimensional convolution passes.
    - Only the RGB channels are modified. The alpha channel is preserved for RGBA arrays.
    - The input array is modified in place; no separate output array is returned.
    - The memory view supports non-C-contiguous input arrays.
    - The wrapper performs lightweight validation and delegates the image-processing operations to the optimized Cython function ``blur3d_c``.
    - Increasing ``npass`` produces a progressively wider and smoother blur.

|


.. py:function:: blur1d(unsigned char[::1] bgr_array, const unsigned int width, const unsigned int height, unsigned int npass=1, bint format_32=False)

    Applies an in-place Gaussian blur to a one-dimensional contiguous image buffer containing BGR or BGRA pixel data.

    This function acts as a Python-level wrapper around the optimized Cython backend ``blur1d_c``. It validates the input parameters and buffer size, allocates a temporary working buffer for intermediate processing, and delegates the actual blur computation to the low-level implementation.

    The image is represented as a flat one-dimensional array, with three bytes per pixel for BGR data or four bytes per pixel for BGRA data when ``format_32`` is enabled.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blur1d

        width, height = 640, 480

        # Create a flat BGR image buffer.
        bgr_array = np.random.randint(
            0, 256,
            width * height * 3,
            dtype=np.uint8
        )

        # Apply one Gaussian blur iteration.
        blur1d(bgr_array, width, height)

        # Apply three blur iterations.
        blur1d(bgr_array, width, height, npass=3)

        # Process a BGRA image buffer.
        bgra_array = np.random.randint(
            0, 256,
            width * height * 4,
            dtype=np.uint8
        )

        blur1d(
            bgra_array,
            width,
            height,
            npass=2,
            format_32=True
        )

    **Parameters:**

    :param unsigned char[::1] bgr_array: One-dimensional contiguous ``uint8`` memory view containing the image pixel data. The buffer must contain BGR data (three bytes per pixel) or BGRA data (four bytes per pixel when ``format_32=True``).
    :param unsigned int width: Width of the image in pixels.
    :param unsigned int height: Height of the image in pixels.
    :param unsigned int npass: Number of Gaussian blur iterations to perform. Values less than or equal to zero are replaced with ``1``. Defaults to ``1``.
    :param bint format_32: If ``True``, interprets the input buffer as BGRA with four bytes per pixel. Otherwise, the buffer is interpreted as BGR with three bytes per pixel. Defaults to ``False``.

    **Returns:**

    :rtype: void

    No value is returned. The operation is performed in place on the supplied image buffer.

    **Raises:**

    :raises ValueError: If the input buffer size does not match the expected size calculated from the image dimensions and pixel format.

    **Notes:**

    - The input buffer must be one-dimensional and contiguous.
    - BGR images use three bytes per pixel.
    - BGRA images use four bytes per pixel when ``format_32=True``.
    - A temporary working buffer is allocated for intermediate blur results.
    - The wrapper performs buffer-size validation to help prevent memory corruption.
    - The actual Gaussian blur computation is delegated to the optimized Cython function ``blur1d_c``.
    - The blur is performed using a separable Gaussian kernel over multiple passes.

|


.. py:function:: blur1d_cp(const unsigned char[::1] bgr_array, const unsigned int width, const unsigned int height, unsigned int npass=1, bint format_32=False)

    Applies a multi-pass separable Gaussian blur to a flat, one-dimensional BGR or BGRA image buffer and returns a newly allocated blurred buffer.

    This function wraps a low-level C implementation and validates the input parameters and buffer size before performing the blur operation.

    The input buffer represents a two-dimensional image stored as interleaved unsigned 8-bit pixel data:

    - **BGR:** Three bytes per pixel when ``format_32=False``.
    - **BGRA:** Four bytes per pixel when ``format_32=True``.

    Each blur iteration consists of a horizontal convolution followed by a vertical convolution. Increasing ``npass`` progressively increases the blur strength.

    Unlike the in-place ``blur1d`` function, ``blur1d_cp`` preserves the original input buffer and returns a separate buffer containing the blurred image.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blur1d_cp

        width, height = 640, 480

        # Create a flat BGR image buffer.
        bgr_array = np.random.randint(
            0, 256,
            width * height * 3,
            dtype=np.uint8
        )

        # Apply one Gaussian blur iteration.
        blurred = blur1d_cp(bgr_array, width, height)

        # Apply three blur iterations.
        blurred_stronger = blur1d_cp(
            bgr_array,
            width,
            height,
            npass=3
        )

        # Process a BGRA image buffer.
        bgra_array = np.random.randint(
            0, 256,
            width * height * 4,
            dtype=np.uint8
        )

        blurred_bgra = blur1d_cp(
            bgra_array,
            width,
            height,
            npass=2,
            format_32=True
        )

    **Parameters:**

    :param const unsigned char[::1] bgr_array: One-dimensional contiguous ``uint8`` memory view containing interleaved BGR or BGRA pixel data. The input buffer is not modified.
    :param unsigned int width: Width of the image in pixels.
    :param unsigned int height: Height of the image in pixels.
    :param unsigned int npass: Number of Gaussian blur iterations. Must be greater than zero. Defaults to ``1``.
    :param bint format_32: If ``True``, interprets the input buffer as BGRA with four bytes per pixel. Otherwise, interprets it as BGR with three bytes per pixel. Defaults to ``False``.

    **Returns:**

    :rtype: unsigned char[::1]

    A newly allocated, one-dimensional contiguous memory view containing the blurred image data. The returned buffer retains the input pixel format and image dimensions.

    **Raises:**

    :raises AssertionError: If ``npass`` is less than or equal to zero.
    :raises ValueError: If the input buffer length is invalid or inconsistent with the specified image dimensions and pixel format.

    **Notes:**

    - The input buffer is preserved; all processing is performed without modifying the original data.
    - The returned buffer contains the blurred image.
    - BGR data uses three bytes per pixel.
    - BGRA data uses four bytes per pixel when ``format_32=True``.
    - The blur uses separable horizontal and vertical convolution passes.
    - Increasing ``npass`` produces a progressively stronger blur.
    - The function validates the buffer length before delegating the computation to the low-level implementation.

|

.. py:function:: gaussian_blur24(surface_, unsigned int n=1)

    Applies a fast separable Gaussian blur to a 24-bit RGB Pygame surface and returns a new blurred surface.

    The filter uses a five-tap Gaussian kernel applied in two convolution passes:

    1. **Horizontal convolution:** Applies the Gaussian kernel across each image row.
    2. **Vertical convolution:** Applies the same kernel across each image column.

    Repeating the operation increases the blur radius and produces a progressively smoother result.

    The implementation is optimized for high-performance image processing using integer arithmetic, separable convolution, OpenMP parallelism through ``prange``, and contiguous memory access.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import gaussian_blur24

        pygame.init()

        # Load a 24-bit RGB image.
        surface = pygame.image.load("image.png").convert()

        # Apply one Gaussian blur pass.
        blurred = gaussian_blur24(surface)

        # Apply five blur passes for a stronger effect.
        blurred_strong = gaussian_blur24(surface, 5)

        # Display the blurred result.
        screen = pygame.display.set_mode(surface.get_size())
        screen.blit(blurred, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Input 24-bit RGB Pygame surface. The surface must contain three RGB channels, must not use ``pygame.SRCALPHA``, and must have positive dimensions.
    :param unsigned int n: Number of Gaussian blur iterations to apply. Increasing this value produces a stronger blur effect. Defaults to ``1``.

    **Returns:**

    :rtype: pygame.Surface

    A newly allocated, blurred 24-bit RGB Pygame surface with the same dimensions as the input surface.

    **Notes:**

    - The Gaussian kernel is:

      .. math::

          G = [1, 4, 6, 4, 1]

    - The sum of the kernel coefficients is ``16``.
    - Because the kernel is separable, the two convolution passes have a combined normalization factor of ``256``.
    - Normalization is performed efficiently using a right bit shift (``value >> 8``), avoiding floating-point division.
    - Intermediate calculations use ``uint16`` storage. The maximum intermediate value is ``65280``, which fits within the unsigned 16-bit integer range.
    - The implementation uses integer arithmetic, OpenMP parallelism through ``prange``, contiguous memory access, and branch-minimized inner loops.
    - Edge clamping is used when processing border pixels.
    - The input surface is preserved; the function returns a new blurred surface.

|

.. py:function:: gaussian_blur32(surface_, unsigned int n=1)

    Applies a fast separable Gaussian blur to a 32-bit RGBA Pygame surface and returns a new blurred surface.

    The filter uses a five-tap Gaussian kernel applied in two convolution passes:

    1. **Horizontal convolution:** Applies the Gaussian kernel across each image row.
    2. **Vertical convolution:** Applies the same kernel across each image column.

    Repeating the operation increases the blur radius and produces a progressively smoother result.

    The implementation is optimized for high-performance image processing using integer arithmetic, separable convolution, OpenMP parallelism through ``prange``, and contiguous memory access.

    Unlike the 24-bit RGB version, this function processes all four channels independently:

    - Red
    - Green
    - Blue
    - Alpha

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import gaussian_blur32

        pygame.init()

        # Load a 32-bit RGBA image.
        surface = pygame.image.load("image.png").convert_alpha()

        # Apply one Gaussian blur pass.
        blurred = gaussian_blur32(surface)

        # Apply five blur passes for a stronger effect.
        blurred_strong = gaussian_blur32(surface, 5)

        # Display the blurred result.
        screen = pygame.display.set_mode(surface.get_size())
        screen.blit(blurred, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Input 32-bit RGBA Pygame surface. The surface must use ``pygame.SRCALPHA``, contain four channels (RGBA), and have positive dimensions.
    :param unsigned int n: Number of Gaussian blur iterations to apply. Increasing this value produces a stronger blur effect. Defaults to ``1``.

    **Returns:**

    :rtype: pygame.Surface

    A newly allocated, blurred 32-bit RGBA Pygame surface with the same dimensions as the input surface.

    **Notes:**

    - The Gaussian kernel is:

      .. math::

          G = [1, 4, 6, 4, 1]

    - The sum of the kernel coefficients is ``16``.
    - Because the kernel is separable, the two convolution passes have a combined normalization factor of ``256``.
    - Normalization is performed efficiently using a right bit shift (``value >> 8``), avoiding floating-point division.
    - Intermediate calculations use ``uint16`` storage. The maximum intermediate value is ``65280``, which fits within the unsigned 16-bit integer range.
    - The implementation uses integer arithmetic, OpenMP parallelism through ``prange``, contiguous memory access, RGBA-aligned pixel storage, and branch-minimized inner loops.
    - Edge clamping is used when processing border pixels.
    - All four channels, including alpha, are blurred independently.
    - Blurring the alpha channel can soften semi-transparent edges.
    - The input surface is preserved; the function returns a new blurred surface.

|

.. py:function:: canny3d(unsigned char[:, :, :] rgb_array, unsigned char threshold=50, unsigned char low=0, unsigned char high=20)

    Applies Canny edge detection to a three-dimensional RGB or RGBA image array and returns a Pygame surface containing the detected edges.

    The function implements the classical Canny edge detection pipeline, introduced by John F. Canny in 1986. It identifies image boundaries by detecting intensity gradients, suppressing unwanted responses, and refining the resulting edges through hysteresis.

    The processing pipeline consists of the following stages:

    1. **Gradient computation:** Calculates image intensity gradients using Sobel-like operators.
    2. **Gradient magnitude estimation:** Estimates the strength of each detected gradient.
    3. **Gradient direction quantization:** Classifies gradient orientations into discrete directions.
    4. **Non-maximum suppression:** Thins detected edges by retaining local gradient maxima.
    5. **Double threshold classification:** Separates strong and weak edge responses using threshold values.
    6. **Edge tracking by hysteresis:** Preserves weak edges connected to strong edges and discards isolated responses.

    The algorithm primarily uses the first image channel as the intensity component, assuming a grayscale representation.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        import pygame
        from PygameShader import canny3d

        pygame.init()

        # Create a sample RGB image array.
        rgb_array = np.random.randint(
            0, 256,
            (640, 480, 3),
            dtype=np.uint8
        )

        # Apply Canny edge detection.
        edges = canny3d(
            rgb_array,
            threshold=50,
            low=0,
            high=20
        )

        # Display the detected edges.
        screen = pygame.display.set_mode(edges.get_size())
        screen.blit(edges, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param unsigned char[:, :, :] rgb_array: Input three-dimensional unsigned 8-bit image array or memory view. Supports RGB arrays with shape ``(w, h, 3)`` and RGBA arrays with shape ``(w, h, 4)``. The algorithm primarily uses the first channel as the intensity component.
    :param unsigned char threshold: Pre-threshold applied to the gradient magnitude to suppress very weak responses before non-maximum suppression and hysteresis. Defaults to ``50``.
    :param unsigned char low: Lower hysteresis threshold. Responses below this threshold are discarded unless connected to strong edges. Defaults to ``0``.
    :param unsigned char high: Upper hysteresis threshold. Responses above this threshold are classified as strong edges and preserved. Defaults to ``20``.

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the detected edges as an 8-bit image in RGB or RGBA format.

    **Raises:**

    :raises ValueError: If the input array does not have the required shape ``(w, h, 3)`` or ``(w, h, 4)``, or if an unsupported channel format is provided.

    **Notes:**

    - Only RGB and RGBA input arrays are supported.
    - The first image channel is used as the intensity component, providing a grayscale approximation.
    - The implementation delegates the computational work to an optimized low-level Cython kernel.
    - The ``threshold``, ``low``, and ``high`` parameters influence edge detection and hysteresis classification.
    - Edge quality depends heavily on the selected threshold values.
    - The parameters are unsigned 8-bit integers and therefore accept values from ``0`` to ``255``.

|


.. py:function:: canny1d(unsigned char[::1] bgr_array, unsigned int width, unsigned int height, bint format_32=False, unsigned char threshold=70)

    Applies the Canny edge detection algorithm to a flat one-dimensional image buffer and returns a new Pygame surface containing the detected edges.

    The function processes image pixel data stored in a contiguous 1D buffer, such as a NumPy array or Cython memoryview. The original image dimensions are provided through ``width`` and ``height``, allowing the flat buffer to be interpreted as a two-dimensional image.

    The ``format_32`` parameter determines whether the input buffer uses a 24-bit three-channel layout or a 32-bit four-channel layout. The ``threshold`` parameter controls gradient magnitude sensitivity: higher values suppress weaker edge responses and can reduce noise.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        import pygame
        from PygameShader import canny1d

        pygame.init()

        # Load an image and obtain its pixel data.
        surface = pygame.image.load("image.png").convert()
        width, height = surface.get_size()

        # Create a flat BGR pixel buffer.
        bgr_array = np.frombuffer(
            pygame.image.tostring(surface, "BGR"),
            dtype=np.uint8
        )

        # Apply Canny edge detection.
        edges = canny1d(
            bgr_array,
            width,
            height,
            format_32=False,
            threshold=70
        )

        # Display the resulting edge image.
        screen = pygame.display.set_mode((width, height))
        screen.blit(edges, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param unsigned char[::1] bgr_array: Contiguous one-dimensional unsigned 8-bit image buffer containing pixel data.
    :param unsigned int width: Width of the original image in pixels.
    :param unsigned int height: Height of the original image in pixels.
    :param bint format_32: Selects the input pixel format. Set to ``False`` for 24-bit three-channel data (BGR) or ``True`` for 32-bit four-channel data (BGRA). Defaults to ``False``.
    :param unsigned char threshold: Gradient magnitude threshold used during edge detection. Higher values suppress weaker edge responses and reduce noise. Defaults to ``70``.

    **Returns:**

    :rtype: pygame.Surface

    A newly created Pygame surface containing the result of Canny edge detection.

    **Notes:**

    - The function operates directly on a flat one-dimensional buffer rather than requiring a three-dimensional image array.
    - The input buffer must be contiguous and use an unsigned 8-bit data type.
    - The image dimensions are specified separately through ``width`` and ``height``.
    - Set ``format_32=True`` for four-channel BGRA data or leave it as ``False`` for three-channel BGR data.
    - The threshold controls edge sensitivity. Increasing it generally suppresses weaker edges.

|

.. py:function:: blur3d_cp(unsigned char[:, :, :] rgb_array)

    Applies a blur effect to a three-dimensional image array and returns a newly allocated blurred copy.

    The function accepts a NumPy array or Cython memoryview containing unsigned 8-bit pixel data. It processes the image while preserving its original dimensions and channel layout. The input array remains unchanged.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blur3d_cp

        # Create a sample RGB image array.
        rgb_array = np.random.randint(
            0, 256,
            (640, 480, 3),
            dtype=np.uint8
        )

        # Apply the blur effect.
        blurred_array = blur3d_cp(rgb_array)

        # The returned array has the same shape as the input.
        print(blurred_array.shape)

    **Parameters:**

    :param unsigned char[:, :, :] rgb_array: Three-dimensional unsigned 8-bit image array or memoryview containing pixel data. The expected layout is ``(width, height, channels)``, with channels representing the image components, such as RGB, RGBA, BGR, or BGRA.

    **Returns:**

    :rtype: numpy.ndarray

    A newly allocated NumPy array containing the blurred image. The returned array preserves the input dimensions and channel layout.

    **Notes:**

    - The input array is not modified in-place.
    - The function returns a separate blurred copy of the input image.
    - The original width, height, and number of channels are preserved.
    - Supports three-dimensional image data with unsigned 8-bit components.


