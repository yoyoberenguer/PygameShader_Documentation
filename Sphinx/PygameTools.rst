PygameTools
========================================

:mod:`PygameTools.pyx`

=====================

.. currentmodule:: PygameTools

.. py:function:: is_contiguous(object surface, bint show=False)

    Determines whether a Pygame surface has contiguous pixel memory.

    A surface is considered contiguous when its pixel rows are stored consecutively in memory without padding between rows. This is verified by checking whether the surface pitch (row size in bytes) exactly matches the expected row size calculated from its width and bytes per pixel:

    .. code-block:: text

        pitch == width * bytes_per_pixel

    The actual memory-layout check is performed by the Cython function ``is_contiguous_c()``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import is_contiguous

        pygame.init()

        surface = pygame.Surface((800, 600), depth=32)

        # Check whether the pixel memory is contiguous.
        result = is_contiguous(surface)

        print("Contiguous:", result)

        # Display memory information during the check.
        result = is_contiguous(surface, show=True)

    **Parameters:**

    :param pygame.Surface surface: Pygame surface whose pixel memory layout is to be checked.
    :param bint show: If ``True``, displays the surface memory information used by the contiguity check. Defaults to ``False``.

    **Returns:**

    :rtype: bool

    Returns ``True`` if the surface pixel memory is contiguous, otherwise returns ``False``.

    **Raises:**

    :raises TypeError: If ``surface`` is not a ``pygame.Surface``.

    **Notes:**

    - Contiguous pixel memory means that each row follows the previous row without additional padding.
    - The expected row size is calculated as ``width * bytes_per_pixel``.
    - The underlying memory-layout validation is performed by ``is_contiguous_c()``.
    - Contiguous memory layout can be useful when working with low-level pixel operations and buffer-based image processing.




|

.. py:function:: remove_alpha(object rgba)

    Removes the alpha channel from a 32-bit RGBA/BGRA image, converting a four-channel ``uint8`` image into a three-channel ``uint8`` image.

    The function copies the first three channels of every pixel into a newly allocated NumPy array and discards the fourth channel (alpha).

    The input buffer is expected to use the ``(w, h, 4)`` layout, where the last dimension contains the four pixel components. The output array uses the ``(h, w, 3)`` layout and is allocated as a C-contiguous NumPy array.

    The actual pixel conversion is performed by ``remove_alpha_c()``, which operates directly on typed Cython memoryviews to minimize Python overhead.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import remove_alpha

        # Create a sample RGBA image with shape (width, height, 4).
        rgba = np.zeros((800, 600, 4), dtype=np.uint8)

        # Remove the alpha channel.
        rgb = remove_alpha(rgba)

        print(rgb.shape)       # (600, 800, 3)
        print(rgb.dtype)       # uint8
        print(rgb.flags.c_contiguous)  # True

    **Parameters:**

    :param object rgba: A three-dimensional, uint8-compatible buffer containing an RGBA or BGRA image with shape ``(w, h, 4)``. The fourth channel is discarded.

    **Returns:**

    :rtype: numpy.ndarray

    A newly allocated, C-contiguous ``uint8`` NumPy array containing the first three channels of the input image, with shape ``(h, w, 3)``.

    **Raises:**

    :raises ValueError: If ``rgba`` cannot be converted to a three-dimensional ``uint8`` memoryview.
    :raises ValueError: If the input image does not contain exactly four channels.
    :raises ValueError: If the input buffer is empty.

    **Notes:**

    - Supports four-channel RGBA and BGRA image buffers.
    - The first three channels are copied without changing their order.
    - The fourth channel (alpha) is discarded.
    - The conversion is not zero-copy because the three-channel destination requires a newly allocated buffer.
    - The output is C-contiguous and uses the ``(h, w, 3)`` layout.
    - The low-level conversion is performed by ``remove_alpha_c()`` using typed Cython memoryviews.

|

.. py:function:: resize_array(object rgb_array, const Py_ssize_t w2, const Py_ssize_t h2, bint has_alpha=False)

    Resizes a three-dimensional RGB or RGBA image array using nearest-neighbor interpolation.

    The input array is expected to use the ``(w, h, 3)`` layout for RGB data or ``(w, h, 4)`` for RGBA data. The function generates a resized image with the requested dimensions and returns a C-contiguous NumPy array using the ``(h2, w2, bytesize)`` layout.

    When the input is obtained from Pygame's ``pixels3d()`` or ``array3d()``, only the RGB color components are available. These functions do not expose the surface alpha channel, so transparent Pygame surfaces still provide a three-channel array with shape ``(w, h, 3)``. In this case, only RGB data is resized.

    For four-channel input, the array is treated as RGBA data. The fourth channel is copied to the output only when ``has_alpha`` is set to ``True``.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import resize_array

        # Create an RGB image with shape (width, height, 3).
        rgb_array = np.zeros((800, 600, 3), dtype=np.uint8)

        # Resize the image to 400 x 300 pixels.
        resized = resize_array(
            rgb_array,
            400,
            300
        )

        print(resized.shape)  # (300, 400, 3)

        # Create an RGBA image.
        rgba_array = np.zeros((800, 600, 4), dtype=np.uint8)

        # Resize while preserving the alpha channel.
        resized_rgba = resize_array(
            rgba_array,
            400,
            300,
            has_alpha=True
        )

        print(resized_rgba.shape)  # (300, 400, 4)

    **Parameters:**

    :param object rgb_array: Three-dimensional ``uint8`` array containing RGB or RGBA image data. Expected layout is ``(w, h, 3)`` or ``(w, h, 4)``.
    :param Py_ssize_t w2: Width of the resized output image in pixels.
    :param Py_ssize_t h2: Height of the resized output image in pixels.
    :param bint has_alpha: If ``True``, copies the fourth channel for RGBA input. Has no effect when the input contains only three channels. Defaults to ``False``.

    **Returns:**

    :rtype: numpy.ndarray

    A C-contiguous ``uint8`` NumPy array with shape ``(h2, w2, bytesize)``, where ``bytesize`` is the number of input channels (3 or 4).

    **Raises:**

    :raises ValueError: If the input cannot be interpreted as a compatible three-dimensional ``uint8`` array.
    :raises ValueError: If the input does not contain exactly 3 or 4 channels.
    :raises ValueError: If any image dimension is less than 1.

    **Notes:**

    - Uses nearest-neighbor interpolation.
    - Input arrays use the ``(width, height, channels)`` layout.
    - Output arrays use the ``(height, width, channels)`` layout.
    - Pygame's ``pixels3d()`` and ``array3d()`` expose RGB data only; they do not provide the surface alpha channel.
    - For four-channel RGBA input, the alpha channel is copied only when ``has_alpha=True``.
    - The output array is C-contiguous.

|

.. py:function:: resize1d(object bgr_array, const Py_ssize_t w, const Py_ssize_t h, const Py_ssize_t w2, const Py_ssize_t h2, const unsigned char bytesize, bint has_alpha=False)

    Resizes a packed RGB or RGBA image stored in a one-dimensional contiguous ``uint8`` buffer using nearest-neighbor interpolation.

    This public wrapper validates the input buffer, pixel format, image dimensions, and required buffer size before invoking the optimized Cython kernel ``resize1d_c``. The kernel performs the actual pixel resizing and returns a newly allocated buffer containing the resized image.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import resize1d

        width, height = 800, 600
        new_width, new_height = 400, 300
        bytesize = 3

        # Create a contiguous packed RGB buffer.
        bgr_array = np.zeros(
            width * height * bytesize,
            dtype=np.uint8
        )

        resized = resize1d(
            bgr_array,
            width,
            height,
            new_width,
            new_height,
            bytesize
        )

        print(resized.shape)  # (360000,)

    **Parameters:**

    :param object bgr_array: Contiguous one-dimensional ``uint8`` buffer containing the packed source image pixels.
    :param Py_ssize_t w: Width of the source image in pixels.
    :param Py_ssize_t h: Height of the source image in pixels.
    :param Py_ssize_t w2: Width of the resized output image in pixels.
    :param Py_ssize_t h2: Height of the resized output image in pixels.
    :param unsigned char bytesize: Number of bytes per pixel. Must be ``3`` for RGB or ``4`` for RGBA.
    :param bint has_alpha: Indicates whether the image contains an alpha channel. Passed to the internal resize kernel; ``bytesize`` determines the actual number of bytes copied per pixel. Defaults to ``False``.

    **Returns:**

    :rtype: unsigned char[::1]

    A newly allocated contiguous one-dimensional ``uint8`` buffer containing the resized RGB or RGBA image. Its required size is ``w2 * h2 * bytesize`` bytes.

    **Raises:**

    :raises ValueError: If the input cannot be interpreted as a compatible contiguous one-dimensional ``uint8`` buffer.
    :raises ValueError: If ``bytesize`` is neither ``3`` nor ``4``.
    :raises ValueError: If any source or output image dimension is less than ``1``.
    :raises ValueError: If the input buffer is too small for the specified source dimensions and pixel format.

    **Notes:**

    - Uses nearest-neighbor interpolation.
    - The input buffer must contain packed RGB or RGBA pixel data.
    - The output buffer is newly allocated and contiguous.
    - ``has_alpha`` is forwarded to the internal kernel; the pixel size is determined by ``bytesize``.

|

.. py:function:: compose_rgba(object rgb, object alpha, bint transpose=True)

    Combines an RGB image array with a separate alpha channel to produce an RGBA array.

    This Python-facing wrapper validates the input arrays and allocates the destination RGBA buffer before delegating pixel composition to the optimized Cython kernel ``compose_rgba_c``.

    The input arrays must have matching spatial dimensions. The RGB array must have the shape ``(w, h, 3)``, while the alpha array must have the shape ``(w, h)``. The resulting RGBA array contains the three RGB components from the source image and the corresponding alpha value from the alpha array.

    By default, ``transpose=True`` swaps the spatial dimensions of the output, producing an array with shape ``(h, w, 4)``. Set it to ``False`` to preserve the input spatial layout and return ``(w, h, 4)``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import compose_rgba

        width, height = 800, 600

        # Create RGB image data and a separate alpha channel.
        rgb = np.zeros((width, height, 3), dtype=np.uint8)
        alpha = np.full((width, height), 255, dtype=np.uint8)

        # Compose the RGB and alpha arrays.
        rgba = compose_rgba(rgb, alpha)

        # Create a Pygame surface from the RGBA buffer.
        surface = pygame.image.frombuffer(
            rgba,
            (width, height),
            "RGBA"
        )

    **Parameters:**

    :param object rgb: Three-dimensional ``uint8`` array-like object containing RGB pixel data. Expected shape is ``(w, h, 3)``, with exactly three components per pixel in RGB order.
    :param object alpha: Two-dimensional ``uint8`` array-like object containing the alpha channel. Expected shape is ``(w, h)`` and must match the spatial dimensions of ``rgb``.
    :param bint transpose: Controls the spatial layout of the output. If ``True`` (default), returns an array with shape ``(h, w, 4)``. If ``False``, preserves the input spatial layout and returns ``(w, h, 4)``.

    **Returns:**

    :rtype: unsigned char[:, :, :]

    An RGBA memoryview containing the RGB components from ``rgb`` and the corresponding alpha component from ``alpha``. The output shape is ``(h, w, 4)`` when ``transpose=True`` or ``(w, h, 4)`` when ``transpose=False``.

    **Raises:**

    :raises TypeError: If ``rgb`` or ``alpha`` cannot be converted to the required unsigned-character Cython memoryview.
    :raises ValueError: If the spatial dimensions of ``rgb`` and ``alpha`` do not match.

    **Notes:**

    - Pixel composition is performed by the optimized Cython kernel ``compose_rgba_c``.
    - The destination RGBA buffer is allocated once and populated directly by the kernel.
    - No intermediate RGB or alpha buffer is created.
    - The RGB source does not need to be contiguous because the kernel accesses it using memoryview strides.
    - The destination RGBA array has a contiguous last dimension.
    - The returned memoryview can be passed to graphics APIs that accept an RGBA byte buffer.

|

.. py:function:: alpha_to_surface(object alpha, object tmp_array=None, bint invert=False)

    Converts a two-dimensional grayscale or alpha array into an RGB buffer suitable for creating a Pygame surface.

    Each input value is replicated across the three RGB channels, producing a grayscale image. When ``invert=True``, each value is inverted using ``255 - value`` before being written to the output buffer.

    The input array uses the ``(w, h)`` layout, where the first axis represents the horizontal coordinate and the second represents the vertical coordinate. The output buffer uses the ``(h, w, 3)`` layout, with pixels arranged in C-contiguous rows:

    .. code-block:: text

        alpha_array[i, j] -> new_array[j, i, 0:3]

    The function can allocate its own output buffer or reuse a compatible preallocated buffer supplied through ``tmp_array``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import alpha_to_surface

        width, height = 800, 600

        # Create a grayscale alpha/mask array.
        alpha = np.zeros((width, height), dtype=np.uint8)
        alpha[200:600, 150:450] = 255

        # Convert the alpha array into an RGB buffer.
        rgb_buffer = alpha_to_surface(alpha)

        # Create a Pygame surface from the RGB buffer.
        surface = pygame.image.frombuffer(
            rgb_buffer,
            (width, height),
            "RGB"
        )

        # Generate an inverted version.
        inverted_buffer = alpha_to_surface(alpha, invert=True)

        # Reuse a preallocated output buffer.
        tmp_array = np.empty(
            (height, width, 3),
            dtype=np.uint8
        )

        reused_buffer = alpha_to_surface(
            alpha,
            tmp_array=tmp_array
        )

    **Parameters:**

    :param object alpha: Two-dimensional ``uint8``-compatible buffer containing grayscale or alpha values. Expected shape is ``(w, h)``, with values in the range ``0`` to ``255``.
    :param object tmp_array: Optional preallocated output buffer. Must be a three-dimensional ``uint8``-compatible array with shape ``(h, w, 3)`` and C-contiguous storage. Reusing this buffer can avoid repeated output allocations in rendering loops. Defaults to ``None``.
    :param bint invert: If ``True``, inverts each input value using ``255 - value`` before replicating it across the RGB channels. Defaults to ``False``.

    **Returns:**

    :rtype: Surface-like object

    An RGB buffer created using ``pygame.image.frombuffer()`` with dimensions ``(w, h)`` and the ``RGB`` pixel format. The underlying output array has shape ``(h, w, 3)`` and C-contiguous storage.

    **Raises:**

    :raises ValueError: If ``alpha`` cannot be converted to a two-dimensional ``uint8`` memoryview.
    :raises ValueError: If ``tmp_array`` cannot be converted to a suitable memoryview.
    :raises ValueError: If the output buffer dimensions do not match the dimensions required by the input array.

    **Notes:**

    - The input and output use different axis orders: ``alpha[i, j]`` is written to ``output[j, i, :]``.
    - The output layout is ``(height, width, RGB)``.
    - Each grayscale value is copied to all three RGB channels.
    - The implementation uses ``prange`` to parallelize row processing and ``memset()`` to write identical values to the RGB channels.
    - Supplying ``tmp_array`` allows the output buffer to be reused, which is useful in repeated rendering operations.
    - Typical applications include:

      - Visualizing alpha and mask buffers.
      - Converting grayscale masks into RGB surfaces.
      - Generating texture overlays.
      - Previewing transparency regions.
      - Preparing image data for rendering pipelines.
      - Creating and visualizing binary or grayscale masks.

|


.. py:function:: bufferize(object rgb, object buffer=None)

    Flattens a three-dimensional ``uint8`` RGB image array into a one-dimensional C-contiguous buffer.

    The input array must have the shape ``(height, width, channels)`` and use the ``uint8`` data type. The function processes the image in H x W x C order, preserving the original pixel and channel sequence.

    The destination buffer can either be allocated internally or supplied through ``buffer``. Providing a preallocated buffer avoids allocating a new destination buffer and is useful when repeatedly processing image data.

    If the input array is not C-contiguous, ``numpy.ascontiguousarray()`` is used to create a contiguous representation before processing. This introduces additional memory allocation and copying overhead. For optimal performance, provide an already C-contiguous input array.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import bufferize

        height, width, channels = 600, 800, 3

        # Create a C-contiguous RGB image.
        rgb = np.zeros(
            (height, width, channels),
            dtype=np.uint8
        )

        # Flatten the image into a one-dimensional buffer.
        flat_buffer = bufferize(rgb)

        print(flat_buffer.shape)
        # (1440000,)

        # Reuse a preallocated destination buffer.
        tmp_buffer = np.empty(
            height * width * channels,
            dtype=np.uint8
        )

        flat_buffer = bufferize(
            rgb,
            buffer=tmp_buffer
        )

    **Parameters:**

    :param object rgb: Three-dimensional ``uint8`` NumPy array containing image data with shape ``(height, width, channels)``. For optimal performance, the array should be C-contiguous. Non-contiguous arrays are automatically converted into a contiguous representation before processing.
    :param object buffer: Optional preallocated one-dimensional C-contiguous ``uint8`` buffer. Its capacity must be at least ``height * width * channels`` bytes. Supplying this buffer avoids allocating a new destination buffer.

    **Returns:**

    :rtype: numpy.ndarray

    A one-dimensional C-contiguous ``uint8`` NumPy array containing the flattened image data. The returned array shares the memory of the destination buffer and does not require an additional copy.

    **Notes:**

    - The input layout is ``(height, width, channels)``.
    - Pixels are flattened in H x W x C order, using the following indexing relationship:

      .. code-block:: text

          output[y * (width * channels) + x * channels + channel]

    - An already C-contiguous input avoids the additional conversion performed by ``numpy.ascontiguousarray()``.
    - Reusing a preallocated destination buffer can reduce memory allocations in repeated image-processing operations.
    - The returned array shares the destination buffer's memory.

|

.. py:function:: unbufferize(const unsigned char[::1] c_buffer, const Py_ssize_t width, const Py_ssize_t height, const Py_ssize_t bytesize)

    Reconstructs a three-dimensional image array from a one-dimensional contiguous image buffer.

    The input buffer is interpreted as an image using the ``(height, width, bytesize)`` layout, with pixel data stored in row-major H x W x C order. Each row contains ``width * bytesize`` consecutive bytes.

    The function allocates a C-contiguous three-dimensional NumPy array and reconstructs the image by copying complete rows from the input buffer using ``memcpy()``. This avoids element-wise copying and provides an efficient way to convert packed image data back into a three-dimensional array.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import unbufferize

        width, height = 800, 600
        bytesize = 3

        # Create a contiguous packed RGB buffer.
        c_buffer = np.zeros(
            height * width * bytesize,
            dtype=np.uint8
        )

        # Reconstruct the three-dimensional RGB image.
        rgb_array = unbufferize(
            c_buffer,
            width,
            height,
            bytesize
        )

        print(rgb_array.shape)
        # (600, 800, 3)

        print(rgb_array.flags.c_contiguous)
        # True

    **Parameters:**

    :param const unsigned char[::1] c_buffer: One-dimensional C-contiguous buffer containing the packed image data. Its size must be exactly ``height * width * bytesize`` bytes.
    :param Py_ssize_t width: Number of pixels per image row. Must be at least ``1``.
    :param Py_ssize_t height: Number of rows in the image. Must be at least ``1``.
    :param Py_ssize_t bytesize: Number of bytes per pixel. Supported values are ``3`` for RGB and ``4`` for RGBA.

    **Returns:**

    :rtype: unsigned char[:, :, :]

    A C-contiguous three-dimensional ``uint8`` array with shape ``(height, width, bytesize)`` containing the reconstructed image data.

    **Raises:**

    :raises ValueError: If ``width`` or ``height`` is less than ``1``.
    :raises ValueError: If ``bytesize`` is neither ``3`` nor ``4``.
    :raises ValueError: If the input buffer size does not exactly match ``height * width * bytesize``.

    **Notes:**

    - The input buffer must be contiguous, as required by the ``[::1]`` memoryview declaration.
    - The output array is always C-contiguous.
    - Each image row is copied using a single ``memcpy()`` operation.
    - The copy operation runs without the GIL.
    - Rows are processed independently using ``prange``.
    - Supports both RGB and RGBA image data.

|


.. py:function:: transpose_image_buffer(const Py_ssize_t width, const Py_ssize_t height, const unsigned short bytesize, const unsigned char[::1] c_buffer, unsigned char[::1] t_buffer)

    Transposes a flat, interleaved image buffer stored in row-major order.

    The input image has dimensions ``height x width``. The function rearranges its pixels so that the output dimensions become ``width x height``, without changing the number of pixels or bytes per pixel.

    Each pixel retains its original component sequence. For example, an RGB pixel remains RGB after transposition; only its spatial position changes.

    The operation is delegated to the optimized Cython kernel ``transpose_image_buffer_c()``, which performs the transpose without the GIL and uses parallel execution.

    Both input and output buffers must be preallocated by the caller and contain exactly ``width * height * bytesize`` bytes.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import transpose_image_buffer

        width, height = 800, 600
        bytesize = 3

        # Allocate packed RGB input and output buffers.
        c_buffer = np.zeros(
            width * height * bytesize,
            dtype=np.uint8
        )

        t_buffer = np.empty_like(c_buffer)

        # Transpose the image buffer.
        transpose_image_buffer(
            width,
            height,
            bytesize,
            c_buffer,
            t_buffer
        )

        # The transposed image has dimensions (height, width)
        # in the original row/column interpretation.

    **Parameters:**

    :param Py_ssize_t width: Number of columns in the input image. Must be at least ``1``.
    :param Py_ssize_t height: Number of rows in the input image. Must be at least ``1``.
    :param unsigned short bytesize: Number of bytes per pixel. For example, ``3`` for RGB/BGR or ``4`` for RGBA/BGRA.
    :param const unsigned char[::1] c_buffer: One-dimensional C-contiguous input buffer containing the interleaved image data in row-major order. Its size must be exactly ``width * height * bytesize`` bytes.
    :param unsigned char[::1] t_buffer: One-dimensional C-contiguous destination buffer for the transposed image. Its size must be exactly ``width * height * bytesize`` bytes.

    **Returns:**

    :rtype: None

    The function returns ``None``. The transposed image data is written directly into the caller-provided ``t_buffer``.

    **Raises:**

    :raises ValueError: If ``width`` or ``height`` is less than ``1``.
    :raises ValueError: If ``c_buffer`` does not contain exactly ``width * height * bytesize`` bytes.
    :raises ValueError: If ``t_buffer`` does not contain exactly ``width * height * bytesize`` bytes.

    **Notes:**

    - Both buffers must be one-dimensional and C-contiguous.
    - The typed memoryviews enforce the ``unsigned char`` element type and contiguous storage.
    - The input and output buffers must be allocated by the caller.
    - The total buffer size remains unchanged after transposition.
    - The actual transpose is performed by ``transpose_image_buffer_c()``.
    - The low-level routine operates without the GIL and uses parallel execution.

|


.. py:function:: transpose_bgra_buffer(const Py_ssize_t width, const Py_ssize_t height, const unsigned char[::1] src_buffer, unsigned char[::1] dst_buffer)

    Transposes a BGRA image stored in a one-dimensional contiguous byte buffer.

    The function interprets ``src_buffer`` as an image with dimensions ``(height, width)`` and four interleaved components per pixel. It exchanges the spatial dimensions while keeping the four BGRA components together.

    The operation is equivalent to:

    .. code-block:: python

        src_buffer.reshape(height, width, 4).transpose(1, 0, 2)

    The BGRA channel order is preserved. Only the pixel row and column coordinates are exchanged. The transpose is performed directly between the input and output buffers without allocating an intermediate three-dimensional NumPy array.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import transpose_bgra_buffer

        width, height = 800, 600

        # Allocate packed BGRA input and output buffers.
        src_buffer = np.zeros(
            width * height * 4,
            dtype=np.uint8
        )

        dst_buffer = np.empty_like(src_buffer)

        # Transpose the BGRA image.
        result = transpose_bgra_buffer(
            width,
            height,
            src_buffer,
            dst_buffer
        )

        print(result.shape)
        # (1920000,)

        # Interpret the result using the transposed dimensions.
        transposed = result.reshape(width, height, 4)

    **Parameters:**

    :param Py_ssize_t width: Width of the input image in pixels. Must be greater than ``0``.
    :param Py_ssize_t height: Height of the input image in pixels. Must be greater than ``0``.
    :param const unsigned char[::1] src_buffer: One-dimensional contiguous input buffer containing BGRA pixel data in row-major order. Its size must be exactly ``width * height * 4`` bytes.
    :param unsigned char[::1] dst_buffer: One-dimensional contiguous writable destination buffer for the transposed BGRA data. Its size must be exactly ``width * height * 4`` bytes.

    **Returns:**

    :rtype: numpy.ndarray

    A one-dimensional NumPy ``uint8`` array containing the transposed BGRA pixel data. The returned array has ``width * height * 4`` elements.

    **Raises:**

    :raises ValueError: If ``width`` or ``height`` is less than or equal to ``0``.
    :raises ValueError: If ``src_buffer`` does not contain exactly ``width * height * 4`` elements.
    :raises ValueError: If ``dst_buffer`` does not contain exactly ``width * height * 4`` elements.

    **Notes:**

    - The input and output buffers must be one-dimensional and contiguous.
    - Each pixel consists of four consecutive bytes in ``[B, G, R, A]`` order.
    - The four BGRA components are copied together, preserving their original channel order.
    - The transpose operates directly on the flat buffers without creating an intermediate three-dimensional array.
    - OpenMP ``prange`` parallelizes processing across image rows.
    - Each parallel iteration writes to a distinct destination region, avoiding write conflicts.
    - The implementation uses ``memcpy`` to copy each complete BGRA pixel.

|


.. py:function:: binary_mask(unsigned char[:, :] mask_alpha)

    Converts a two-dimensional alpha mask into a binary mask in-place.

    Each element is thresholded according to whether its value is zero or non-zero. Zero values remain unchanged, while every non-zero value is converted to ``255``. The resulting mask therefore contains only two possible values: ``0`` and ``255``.

    The input memoryview is modified directly. No additional buffer is allocated, and the function does not return the modified array.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import binary_mask

        # Create a grayscale alpha mask.
        mask_alpha = np.array(
            [
                [0, 32, 128],
                [255, 0, 64],
                [10, 200, 0]
            ],
            dtype=np.uint8
        )

        # Convert the mask to binary values in-place.
        binary_mask(mask_alpha)

        print(mask_alpha)

        # Output:
        # [[  0 255 255]
        #  [255   0 255]
        #  [255 255   0]]

    **Parameters:**

    :param unsigned char[:, :] mask_alpha: Two-dimensional unsigned 8-bit alpha mask to convert in-place. Every zero value remains ``0``, while every non-zero value becomes ``255``.

    **Returns:**

    :rtype: None

    The function returns ``None``. The supplied ``mask_alpha`` memoryview is modified directly.

    **Notes:**

    - Performs binary thresholding using a zero/non-zero test.
    - The resulting mask contains only ``0`` and ``255`` values.
    - Modifies the original buffer in-place without allocating an additional array.
    - Uses OpenMP ``prange`` to parallelize processing over the second dimension.
    - Declared with ``nogil``, allowing execution without holding the Python Global Interpreter Lock.

|


.. py:function:: channels_to_surface32(const unsigned char[:, :] red_channel, const unsigned char[:, :] green_channel, const unsigned char[:, :] blue_channel, const unsigned char[:, :] alpha_channel, object output_rgba_buffer=None)

    Creates a 32-bit RGBA Pygame surface by combining four separate two-dimensional image channel arrays.

    The function combines the red, green, blue, and alpha components into a single RGBA buffer. The resulting buffer is then wrapped directly in a Pygame surface using ``pygame.frombuffer()``.

    The input channels use the ``(width, height)`` indexing convention, while the destination RGBA buffer uses the ``(height, width, 4)`` layout. Each output pixel is assembled as follows:

    .. code-block:: text

        RGBA[y, x] = [R[x, y], G[x, y], B[x, y], A[x, y]]

    Channel values are copied without modification and retain their original RGBA ordering.

    The function can allocate a new destination buffer or reuse a preallocated buffer supplied through ``output_rgba_buffer``. Reusing an existing buffer can reduce memory allocation overhead when processing multiple images.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import channels_to_surface32

        width, height = 800, 600

        # Create separate image channels.
        red = np.zeros((width, height), dtype=np.uint8)
        green = np.zeros((width, height), dtype=np.uint8)
        blue = np.zeros((width, height), dtype=np.uint8)
        alpha = np.full((width, height), 255, dtype=np.uint8)

        red[:, :] = 255
        green[:, :] = 100
        blue[:, :] = 50

        # Combine the channels into an RGBA surface.
        rgba_surface = channels_to_surface32(
            red,
            green,
            blue,
            alpha
        )

        # Convert the surface to the display format with alpha support.
        rgba_surface = rgba_surface.convert_alpha()

        # Alternatively, reuse a preallocated RGBA buffer.
        output_buffer = np.empty(
            (height, width, 4),
            dtype=np.uint8
        )

        rgba_surface = channels_to_surface32(
            red,
            green,
            blue,
            alpha,
            output_rgba_buffer=output_buffer
        )

    **Parameters:**

    :param const unsigned char[:, :] red_channel: Two-dimensional ``uint8`` red channel with shape ``(width, height)``.
    :param const unsigned char[:, :] green_channel: Two-dimensional ``uint8`` green channel with shape ``(width, height)``.
    :param const unsigned char[:, :] blue_channel: Two-dimensional ``uint8`` blue channel with shape ``(width, height)``.
    :param const unsigned char[:, :] alpha_channel: Two-dimensional ``uint8`` alpha channel with shape ``(width, height)``. A value of ``0`` represents full transparency, while ``255`` represents full opacity.
    :param object output_rgba_buffer: Optional preallocated writable ``uint8`` RGBA buffer with shape ``(height, width, 4)``. If ``None``, a new output buffer is allocated. Reusing a buffer can reduce repeated memory allocations.

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the combined image in RGBA format. The surface is created directly from the destination RGBA buffer using ``pygame.frombuffer()``.

    **Raises:**

    :raises TypeError: If an input channel is incompatible with a two-dimensional unsigned 8-bit memoryview.
    :raises TypeError: If ``output_rgba_buffer`` is not contiguous.
    :raises ValueError: If the input channels do not have identical dimensions.
    :raises ValueError: If ``output_rgba_buffer`` does not have the required shape ``(height, width, 4)``.
    :raises ValueError: If the RGBA buffer cannot be initialized.

    **Notes:**

    - All four input channels must describe the same image and have identical ``(width, height)`` dimensions.
    - Input channels use ``(width, height)`` indexing.
    - The destination buffer uses ``(height, width, 4)`` ordering.
    - Channel values are copied without modification.
    - The low-level ``channels_to_surface32_c()`` routine performs the channel composition directly in the destination RGBA buffer.
    - The low-level operation is parallelized over the image height using OpenMP.
    - A preallocated destination buffer can be reused across calls to reduce allocation overhead.
    - ``pygame.frombuffer()`` wraps the existing RGBA buffer directly, avoiding an additional pixel-data copy where supported.
    - The returned surface may share its pixel storage with the supplied or internally allocated RGBA buffer.

|


.. py:function:: channels_to_surface24(const unsigned char[:, :] red_channel, const unsigned char[:, :] green_channel, const unsigned char[:, :] blue_channel, object output_rgb_buffer=None)

    Creates a 24-bit RGB Pygame surface by combining three separate two-dimensional color channel arrays.

    The function combines the red, green, and blue components into a single RGB buffer. The resulting buffer is then wrapped directly in a Pygame surface using ``pygame.frombuffer()``.

    The input channels use the ``(width, height)`` indexing convention, while the destination RGB buffer uses the ``(height, width, 3)`` layout. Each output pixel is assembled as follows:

    .. code-block:: text

        RGB[y, x] = [R[x, y], G[x, y], B[x, y]]

    Channel values are copied without modification and retain their original RGB ordering.

    The function can allocate a new destination buffer or reuse a preallocated buffer supplied through ``output_rgb_buffer``. Reusing an existing buffer can reduce memory allocation overhead when processing multiple images.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import channels_to_surface24

        width, height = 800, 600

        # Create separate RGB channels.
        red = np.zeros((width, height), dtype=np.uint8)
        green = np.zeros((width, height), dtype=np.uint8)
        blue = np.zeros((width, height), dtype=np.uint8)

        red[:, :] = 255
        green[:, :] = 100
        blue[:, :] = 50

        # Combine the channels into an RGB surface.
        rgb_surface = channels_to_surface24(
            red,
            green,
            blue
        )

        # Alternatively, reuse a preallocated RGB buffer.
        output_buffer = np.empty(
            (height, width, 3),
            dtype=np.uint8
        )

        rgb_surface = channels_to_surface24(
            red,
            green,
            blue,
            output_rgb_buffer=output_buffer
        )

    **Parameters:**

    :param const unsigned char[:, :] red_channel: Two-dimensional ``uint8`` red channel with shape ``(width, height)``.
    :param const unsigned char[:, :] green_channel: Two-dimensional ``uint8`` green channel with shape ``(width, height)``.
    :param const unsigned char[:, :] blue_channel: Two-dimensional ``uint8`` blue channel with shape ``(width, height)``.
    :param object output_rgb_buffer: Optional preallocated writable ``uint8`` RGB buffer with shape ``(height, width, 3)``. If ``None``, a new output buffer is allocated. Reusing a buffer can reduce repeated memory allocations.

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the combined image in RGB format. The surface is created directly from the destination RGB buffer using ``pygame.frombuffer()``.

    **Raises:**

    :raises TypeError: If an input channel is incompatible with a two-dimensional unsigned 8-bit memoryview.
    :raises TypeError: If ``output_rgb_buffer`` is not contiguous.
    :raises ValueError: If the input channels do not have identical dimensions.
    :raises ValueError: If ``output_rgb_buffer`` does not have the required shape ``(height, width, 3)``.
    :raises ValueError: If the RGB buffer cannot be initialized.

    **Notes:**

    - All three input channels must describe the same image and have identical ``(width, height)`` dimensions.
    - Input channels use ``(width, height)`` indexing.
    - The destination buffer uses ``(height, width, 3)`` ordering.
    - Channel values are copied without modification.
    - The low-level ``channels_to_surface24_c()`` routine performs channel composition directly in the destination RGB buffer.
    - The low-level operation is parallelized over the image height using OpenMP.
    - A preallocated destination buffer can be reused across calls to reduce allocation overhead.
    - ``pygame.frombuffer()`` wraps the existing RGB buffer directly, avoiding an additional pixel-data copy where supported.
    - The returned surface may share its pixel storage with the supplied or internally allocated RGB buffer.

|

.. py:function:: compare_png32bit(object surface1, object surface2, unsigned char threshold=0)

    Compares two 24-bit or 32-bit Pygame surfaces and returns a new surface containing only the pixels whose channel differences exceed the specified threshold.

    The comparison is performed directly on the raw pixel buffers of both surfaces. For each pixel, the function calculates the maximum absolute difference between corresponding channels:

    .. code-block:: text

        delta = max(
            abs(channel1[0] - channel2[0]),
            abs(channel1[1] - channel2[1]),
            abs(channel1[2] - channel2[2]),
            ...
        )

    A pixel is considered different when ``delta > threshold``. If the maximum difference is less than or equal to the threshold, all channels of the corresponding output pixel are set to zero.

    When ``threshold=0``, the function performs an exact byte-for-byte comparison using ``memcmp()`` for maximum efficiency. For non-zero thresholds, channel differences are evaluated against the specified tolerance.

    The function supports 24-bit BGR and 32-bit BGRA surfaces. For 32-bit surfaces, the alpha channel is also included in the comparison. When a pixel exceeds the threshold, its complete pixel data is copied from ``surface2`` into the output.

    The comparison runs without the Python GIL and uses OpenMP parallelism to process pixels concurrently.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import compare_png32bit

        # Load two images.
        surface1 = pygame.image.load("reference.png").convert_alpha()
        surface2 = pygame.image.load("modified.png").convert_alpha()

        # Perform an exact pixel comparison.
        difference = compare_png32bit(
            surface1,
            surface2,
            threshold=0
        )

        # Ignore small channel differences.
        difference_tolerant = compare_png32bit(
            surface1,
            surface2,
            threshold=10
        )

        pygame.image.save(difference, "difference.png")
        pygame.image.save(difference_tolerant, "difference_tolerant.png")

    **Parameters:**

    :param pygame.Surface surface1: Reference Pygame surface used for comparison.
    :param pygame.Surface surface2: Pygame surface whose pixel data is compared against ``surface1``. Pixels exceeding the threshold are copied from this surface into the output.
    :param unsigned char threshold: Maximum allowed per-channel difference before a pixel is considered different. Must be between ``0`` and ``255``. Defaults to ``0`` for exact comparison.

    **Returns:**

    :rtype: pygame.Surface

    A newly created Pygame surface with the same dimensions and pixel format as the input surfaces. It contains the complete pixels from ``surface2`` wherever the maximum channel difference exceeds ``threshold``. All channels are set to zero for pixels within the threshold.

    **Raises:**

    :raises TypeError: If either argument is not a ``pygame.Surface``.
    :raises ValueError: If the threshold is invalid.
    :raises ValueError: If either surface has an unsupported pixel format or bytesize.
    :raises ValueError: If the surfaces have different dimensions.
    :raises ValueError: If the surfaces have different bytesizes.
    :raises ValueError: If the surfaces have different pitches.
    :raises ValueError: If the raw pixel buffers are incompatible.

    **Notes:**

    - Supports 24-bit BGR and 32-bit BGRA surfaces.
    - The comparison uses the decoded pixel data stored in the Pygame surfaces; PNG or JPEG compression does not affect the comparison after loading.
    - For 24-bit surfaces, the three BGR bytes are compared.
    - For 32-bit surfaces, all four BGRA bytes, including alpha, are compared.
    - A pixel is retained only when its maximum channel difference is strictly greater than ``threshold``.
    - A threshold of ``0`` uses ``memcmp()`` for exact byte-level comparison.
    - Both surfaces must have identical dimensions, bytesizes, and pitches.
    - The raw buffers are accessed through ``get_buffer()``.
    - Processing is performed without the GIL and parallelized using OpenMP.

|


.. py:function:: unmapping_array(const unsigned long[:, :] mapped_array, tmp_array=None, bint has_alpha=False)

    Converts a two-dimensional array of packed pixel values, typically obtained from Pygame's ``pixels2d()``, into a 32-bit RGBA NumPy image.

    The input array uses the ``(width, height)`` layout, where each element contains a packed pixel value. The function extracts the red, green, and blue components and constructs an output image with shape ``(height, width, 4)`` and channel order ``[R, G, B, A]``.

    The ``has_alpha`` parameter controls how the alpha component is handled. When enabled, the alpha value is extracted from each packed pixel and preserved. Otherwise, the output alpha channel is set to ``255`` (fully opaque).

    An optional preallocated destination array can be supplied to avoid allocating a new output buffer. The destination must be a C-contiguous ``uint8`` NumPy array with the required dimensions and four channels.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import unmapping_array

        surface = pygame.image.load("image.png").convert_alpha()

        # Obtain packed pixel values from a 32-bit surface.
        mapped = pygame.surfarray.pixels2d(surface)

        # Convert packed pixels into an RGBA NumPy array.
        rgba = unmapping_array(mapped, has_alpha=True)

        # Release the surface pixel-array lock.
        del mapped

        # Convert the RGBA array into a Pygame Surface.
        height, width, _ = rgba.shape
        result = pygame.image.frombuffer(
            rgba,
            (width, height),
            "RGBA"
        )

    **Parameters:**

    :param const unsigned long[:, :] mapped_array: Two-dimensional array containing packed pixel values, indexed as ``(width, height)``. Typically obtained from ``pygame.surfarray.pixels2d()``.
    :param numpy.ndarray tmp_array: Optional preallocated destination array. Must have shape ``(height, width, 4)``, dtype ``uint8``, and C-contiguous memory. If ``None``, a new output array is allocated.
    :param bint has_alpha: Specifies whether the alpha component stored in each mapped pixel should be preserved. If ``True``, the alpha component is extracted and copied into the output. If ``False``, the output alpha channel is set to ``255``. Defaults to ``False``.

    **Returns:**

    :rtype: numpy.ndarray

    A 32-bit RGBA NumPy array with dtype ``uint8`` and shape ``(height, width, 4)``. The output channel order is ``[R, G, B, A]``.

    **Raises:**

    :raises ValueError: If the temporary destination array cannot be created or initialized.
    :raises ValueError: If the destination array does not contain exactly four channels.
    :raises ValueError: If the destination dimensions do not match the dimensions of ``mapped_array``.

    **Notes:**

    - Designed for packed pixel arrays representing 32-bit images.
    - Pygame's ``pixels2d()`` cannot reference 24-bit surfaces because their pixels do not have a directly accessible packed representation through this interface.
    - Other surface bit depths, including 8-bit, 16-bit, and 32-bit formats, can be referenced using ``pixels2d()``, but this function is intended for mapped values representing 32-bit RGBA pixels.
    - The input dimensions are interpreted as ``(width, height)``.
    - The output dimensions are ``(height, width, 4)`` to provide the memory layout required by the Pygame ``frombuffer()`` conversion path.
    - The output always uses four bytes per pixel, with channels ordered as RGBA.
    - When ``has_alpha=False``, every output alpha value is set to ``255``.
    - Using ``frombuffer()`` allows the resulting image buffer to be converted directly into a Pygame Surface,
      avoiding the slower ``make_surface()`` conversion.

|

.. py:function:: mapping_array(const unsigned char[:, :, :] unmapped_array, tmp_array=None, bint has_alpha=False)

    Converts a 24-bit RGB or 32-bit RGBA NumPy image into a two-dimensional array of 32-bit mapped pixel values.

    The input image must use the NumPy layout ``(height, width, channels)``, with either three channels (RGB) or four channels (RGBA). Each pixel is packed into a single ``uint32`` value, producing an output array with shape ``(width, height)``.

    The ``has_alpha`` parameter determines whether the input alpha component is included in the mapped pixel value. When ``True``, alpha information is included. When ``False``, the mapped pixel is treated as fully opaque.

    An optional preallocated destination array can be provided to avoid allocating a new output buffer. It must be a C-contiguous ``uint32`` NumPy array with the required ``(width, height)`` shape.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import mapping_array

        # Create an RGB image.
        height, width = 600, 800
        rgb_image = np.zeros((height, width, 3), dtype=np.uint8)

        # Convert RGB pixels into packed 32-bit values.
        mapped = mapping_array(rgb_image)

        print(mapped.shape)  # (800, 600)
        print(mapped.dtype)  # uint32

        # Convert an RGBA image while including its alpha component.
        rgba_image = np.zeros((height, width, 4), dtype=np.uint8)
        mapped_rgba = mapping_array(rgba_image, has_alpha=True)

    **Parameters:**

    :param const unsigned char[:, :, :] unmapped_array: Input image represented as a three-dimensional unsigned 8-bit array with shape ``(height, width, channels)``. The channel count must be either ``3`` (RGB) or ``4`` (RGBA).
    :param numpy.ndarray tmp_array: Optional preallocated destination array used to store the mapped pixel values. Must have shape ``(width, height)``, dtype ``uint32``, and C-contiguous memory. If ``None``, a new destination array is allocated.
    :param bint has_alpha: Specifies whether the input alpha component is included in the mapped pixel value. If ``True``, alpha information is included. If ``False``, the mapped pixel is considered fully opaque. Defaults to ``False``.

    **Returns:**

    :rtype: numpy.ndarray

    A two-dimensional ``uint32`` NumPy array containing the mapped 32-bit pixel values, with shape ``(width, height)``.

    **Raises:**

    :raises ValueError: If the input image does not contain exactly three or four channels.
    :raises ValueError: If either input image dimension is less than ``1``.
    :raises ValueError: If the destination array dimensions do not match the input image dimensions.
    :raises ValueError: If the mapped destination array cannot be created or initialized.

    **Notes:**

    - The input image uses the NumPy layout ``(height, width, channels)``.
    - The mapped output uses the layout ``(width, height)``.
    - Each output element is a packed 32-bit pixel value stored as ``uint32``.
    - When ``has_alpha=True``, the input alpha component is included in the mapped value.
    - When ``has_alpha=False``, the mapped pixel is considered fully opaque.
    - The actual channel layout of each mapped value depends on the pixel format used by the mapping operation.
    - A preallocated destination array can be reused to reduce memory allocations.

|

.. py:function:: blend_pixel_mapped_arrays(unsigned int[:, :] target_pixels, const unsigned int[:, :] blend_pixels, unsigned char special_flags=0)

    Blends two two-dimensional arrays of mapped pixel values using a Pygame-compatible special blending mode.

    The blending operation is performed directly on the ``target_pixels`` array, modifying its contents in-place. The ``blend_pixels`` array provides the pixel values used in the blending operation and remains unchanged.

    The ``special_flags`` parameter selects the blending operation:

    - ``0``: No blending is applied.
    - ``1``: ``BLEND_RGB_ADD`` — additive blending.
    - ``2``: ``BLEND_RGB_SUB`` — subtractive blending.
    - ``3``: ``BLEND_RGB_MULT`` — multiplicative blending.
    - ``4``: ``BLEND_RGB_MIN`` — minimum-value blending.
    - ``5``: ``BLEND_RGB_MAX`` — maximum-value blending.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        import pygame
        from PygameShader import blend_pixel_mapped_arrays

        # Create two arrays containing mapped pixel values.
        width, height = 800, 600

        target_pixels = np.zeros((width, height), dtype=np.uint32)
        blend_pixels = np.full(
            (width, height),
            0x00FF0000,
            dtype=np.uint32
        )

        # Apply additive blending in-place.
        blend_pixel_mapped_arrays(
            target_pixels,
            blend_pixels,
            pygame.BLEND_RGB_ADD
        )

        # target_pixels now contains the blended pixel values.

    **Parameters:**

    :param unsigned int[:, :] target_pixels: Writable two-dimensional Cython memoryview or compatible NumPy array containing the target mapped pixel values. The blending operation modifies this array directly.
    :param const unsigned int[:, :] blend_pixels: Read-only two-dimensional Cython memoryview or compatible NumPy array containing the pixel values to blend into ``target_pixels``.
    :param unsigned char special_flags: Blending mode selector compatible with Pygame's RGB blending flags. Supported values are ``0`` through ``5``. Defaults to ``0``, which performs no blending.

    **Returns:**

    :rtype: void

    No value is returned. The function modifies ``target_pixels`` in-place.

    **Raises:**

    :raises TypeError: If either input cannot be used as a compatible Cython memoryview or NumPy array.
    :raises ValueError: If ``target_pixels`` and ``blend_pixels`` have different dimensions.
    :raises ValueError: If ``special_flags`` is outside the supported range ``[0, 5]``.

    **Notes:**

    - Implemented as a ``cpdef inline`` Cython function for performance.
    - The operation modifies ``target_pixels`` directly; create a copy beforehand if the original pixel data must be preserved.
    - ``blend_pixels`` is declared as a ``const`` memoryview and is used as the source of blending data.
    - Both arrays must have identical two-dimensional shapes.
    - The supported blending modes correspond to Pygame's RGB special blending flags.
    - A ``special_flags`` value of ``0`` leaves the target array unchanged.

|


.. py:function:: get_rgb_channel_means(object array3d)

    Computes the mean pixel value independently for each RGB channel of a three-dimensional NumPy image array.

    The input image must have the shape ``(height, width, 3)`` and use the RGB channel order ``[R, G, B]``. The function supports ``numpy.uint8`` and ``numpy.float32`` arrays.

    The calculation produces the average red, green, and blue channel values across all pixels. It also returns the total number of pixels in the image.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import get_rgb_channel_means

        # Create an RGB image.
        image = np.zeros((600, 800, 3), dtype=np.uint8)

        # Calculate the mean value of each RGB channel.
        mean_red, mean_green, mean_blue, pixel_count = (
            get_rgb_channel_means(image)
        )

        print("Mean red:", mean_red)
        print("Mean green:", mean_green)
        print("Mean blue:", mean_blue)
        print("Pixel count:", pixel_count)

    **Parameters:**

    :param numpy.ndarray array3d: Three-dimensional NumPy array representing an RGB image with shape ``(height, width, 3)``. The supported data types are ``numpy.uint8`` and ``numpy.float32``. The channel order must be ``[R, G, B]``.

    **Returns:**

    :rtype: tuple

    A tuple containing four values:

    - ``mean_red``: Mean value of the red channel.
    - ``mean_green``: Mean value of the green channel.
    - ``mean_blue``: Mean value of the blue channel.
    - ``pixel_count``: Total number of pixels, calculated as ``height * width``.

    **Raises:**

    :raises ValueError: If ``array3d`` is not a NumPy array.
    :raises ValueError: If the input array does not have exactly three dimensions or does not contain exactly three channels.
    :raises ValueError: If the array data type is neither ``numpy.uint8`` nor ``numpy.float32``.

    **Notes:**

    - The expected input layout is ``(height, width, 3)``.
    - The RGB channel order must be ``[R, G, B]``.
    - Only ``numpy.uint8`` and ``numpy.float32`` data types are supported.
    - The returned pixel count corresponds to the total number of image pixels, not the total number of individual channel values.

|


.. py:function:: analyze_image_channels(object source_array)

    Computes the normalized mean and population standard deviation independently for each channel of an RGB or RGBA image.

    The function supports three-dimensional NumPy arrays with either three channels (RGB) or four channels (RGBA). The input image must use the layout ``(width, height, channels)`` and have a data type of either ``numpy.uint8`` or ``numpy.float32``.

    For ``uint8`` images, channel values are normalized from the range ``[0, 255]`` to ``[0.0, 1.0]``. Float32 images are assumed to contain values that are already normalized to ``[0.0, 1.0]``.

    The mean and population standard deviation are calculated independently for each channel. For RGB images, both alpha statistics are set to ``0.0``.

    The pixel-processing loops execute without the Python GIL.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import analyze_image_channels

        # Create an RGB image.
        rgb_image = np.random.randint(
            0, 256,
            (800, 600, 3),
            dtype=np.uint8
        )

        # Analyze the RGB channels.
        stats = analyze_image_channels(rgb_image)

        print("Red mean:", stats.red_mean)
        print("Red standard deviation:", stats.red_std_dev)
        print("Green mean:", stats.green_mean)
        print("Green standard deviation:", stats.green_std_dev)
        print("Blue mean:", stats.blue_mean)
        print("Blue standard deviation:", stats.blue_std_dev)

        # Create and analyze an RGBA image.
        rgba_image = np.random.randint(
            0, 256,
            (800, 600, 4),
            dtype=np.uint8
        )

        rgba_stats = analyze_image_channels(rgba_image)

        print("Alpha mean:", rgba_stats.alpha_mean)
        print("Alpha standard deviation:", rgba_stats.alpha_std_dev)

    **Parameters:**

    :param numpy.ndarray source_array: Three-dimensional NumPy array representing an RGB or RGBA image. The expected shape is ``(width, height, 3)`` for RGB or ``(width, height, 4)`` for RGBA. The supported data types are ``numpy.uint8`` and ``numpy.float32``. The channel order must be ``[R, G, B]`` or ``[R, G, B, A]``.

    **Returns:**

    :rtype: im_stats_with_alpha

    A structure containing the normalized mean and population standard deviation for each image channel:

    - ``red_mean``: Mean value of the red channel.
    - ``red_std_dev``: Population standard deviation of the red channel.
    - ``green_mean``: Mean value of the green channel.
    - ``green_std_dev``: Population standard deviation of the green channel.
    - ``blue_mean``: Mean value of the blue channel.
    - ``blue_std_dev``: Population standard deviation of the blue channel.
    - ``alpha_mean``: Mean value of the alpha channel. Set to ``0.0`` for RGB images.
    - ``alpha_std_dev``: Population standard deviation of the alpha channel. Set to ``0.0`` for RGB images.

    All returned statistics are normalized to ``[0.0, 1.0]``.

    **Raises:**

    :raises TypeError: If the input data type is neither ``numpy.uint8`` nor ``numpy.float32``.
    :raises ValueError: If ``source_array`` does not have a valid three-dimensional image shape.
    :raises ValueError: If the input contains a channel count other than three or four.
    :raises ValueError: If any input dimension has a size of zero.
    :raises ValueError: If the internal pixel-count calculation returns zero.

    **Notes:**

    - RGB images contain three channels; RGBA images contain four channels.
    - For ``uint8`` input, channel values are normalized from ``[0, 255]`` to ``[0.0, 1.0]``.
    - Float32 input is assumed to already contain normalized values in ``[0.0, 1.0]``.
    - The population standard deviation is calculated using:

      .. math::

          \\sigma = \\sqrt{\\frac{\\sum_{i=1}^{N}(x_i-\\mu)^2}{N}}

      where ``N`` is the number of pixels and ``mu`` is the channel mean.
    - The alpha channel is processed only for RGBA images.
    - For RGB images, ``alpha_mean`` and ``alpha_std_dev`` are both set to ``0.0``.
    - Pixel-processing loops execute without holding the Python GIL.