BlendFlags
========================================

:mod:`BlendFlags.pyx`

=====================

.. currentmodule:: BlendFlags

.. py:function:: blit_s(destination, image, tuple position=(0, 0))

    Blends an image onto a destination Pygame surface at the specified position using manual pixel-level operations.

    This function provides an alternative to ``pygame.Surface.blit()`` by directly accessing and processing the pixel data of both surfaces. The source image is overlaid onto the destination surface at the coordinates specified by ``position``.

    The operation modifies the destination surface in place. The pixel formats of the source and destination surfaces must match, and their pixel data must be accessible as three-dimensional arrays.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import blit_s

        pygame.init()

        destination = pygame.Surface((800, 600))
        image = pygame.image.load("sprite.png").convert()

        # Blend the image onto the destination surface.
        blit_s(
            destination,
            image,
            position=(100, 150)
        )

        screen = pygame.display.set_mode((800, 600))
        screen.blit(destination, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param object destination: Target ``pygame.Surface`` onto which the source image is blended. This surface is modified in place.
    :param object image: Source ``pygame.Surface`` containing the image to overlay onto the destination.
    :param tuple position: Two-element tuple ``(x, y)`` specifying the top-left position where the source image is placed on the destination surface. Defaults to ``(0, 0)``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination surface is modified directly.

    **Raises:**

    :raises TypeError: If ``destination`` or ``image`` is not a ``pygame.Surface``.
    :raises ValueError: If the pixel formats of ``destination`` and ``image`` do not match.
    :raises ValueError: If ``position`` contains negative coordinates.
    :raises ValueError: If the pixel data cannot be accessed as a three-dimensional array.

    **Notes:**

    - The function performs manual pixel-level blending rather than using the standard Pygame blitting operation.
    - The source image is positioned using its top-left coordinates relative to the destination surface.
    - The destination surface is modified in place; no new surface is created.
    - Both surfaces must have compatible pixel formats.
    - The function requires pixel data that can be accessed as three-dimensional arrays.
    - This function is declared ``inline`` in Cython.

|

.. py:function:: blend_add_surface(image1, image2)

    Performs additive blending between two Pygame surfaces, equivalent to the ``pygame.BLEND_RGB_ADD`` operation.

    The function adds the RGB pixel values of ``image2`` to the corresponding pixel values of ``image1``. The destination surface, ``image1``, is modified directly in place, without creating a new surface.

    Both surfaces must have identical dimensions and compatible 24-bit or 32-bit pixel formats.

    This function is implemented as a Python-accessible Cython hook and is declared ``inline`` for efficient execution.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import blend_add_surface

        pygame.init()

        # Load two surfaces with matching dimensions and compatible formats.
        image1 = pygame.image.load("background.png").convert()
        image2 = pygame.image.load("overlay.png").convert()

        # Add the pixel values of image2 to image1.
        blend_add_surface(image1, image2)

        # Display the modified destination surface.
        screen = pygame.display.set_mode(image1.get_size())
        screen.blit(image1, (0, 0))
        pygame.display.flip()

    **Equivalent Pygame Operation:**

    .. code-block:: python

        image1.blit(
            image2,
            (0, 0),
            special_flags=pygame.BLEND_RGB_ADD
        )

    **Parameters:**

    :param object image1: Destination ``pygame.Surface`` whose RGB pixel values are modified by the additive blending operation.
    :param object image2: Source ``pygame.Surface`` whose RGB pixel values are added to the corresponding pixels of ``image1``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination surface ``image1`` is modified in place.

    **Raises:**

    No exceptions are specified in the supplied function documentation.

    **Notes:**

    - Both surfaces must have the same dimensions.
    - Both surfaces must use compatible 24-bit or 32-bit pixel formats.
    - The operation is equivalent to ``pygame.BLEND_RGB_ADD``.
    - The source surface ``image2`` is used for the additive operation; the destination surface ``image1`` is modified.
    - No new surface is created.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_add_bgra_inplace(unsigned char[::1] bgra_array1, const unsigned char[::1] bgra_array2, bint format_32=True)

    Performs in-place additive blending between two flat, contiguous image buffers, equivalent to the ``pygame.BLEND_RGB_ADD`` operation.

    The function adds the pixel-channel values of ``bgra_array2`` to the corresponding values in ``bgra_array1``. Each resulting channel value is clamped to the maximum unsigned 8-bit value of ``255`` to prevent overflow.

    The operation is performed directly on ``bgra_array1``, which serves as the destination buffer. The source buffer, ``bgra_array2``, remains unchanged.

    The ``format_32`` parameter determines the pixel format used during processing. When set to ``True``, the buffers are treated as 32-bit BGRA data. When set to ``False``, they are treated as 24-bit BGR data.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_add_bgra_inplace

        # Two 32-bit BGRA buffers containing two pixels each.
        bgra1 = np.array(
            [100, 150, 200, 255, 50, 75, 100, 255],
            dtype=np.uint8
        )

        bgra2 = np.array(
            [50, 50, 50, 255, 50, 50, 50, 255],
            dtype=np.uint8
        )

        # Perform additive blending in place.
        blend_add_bgra_inplace(bgra1, bgra2, format_32=True)

        print(bgra1)

    **Parameters:**

    :param unsigned char[::1] bgra_array1: Destination buffer containing flat, contiguous BGRA or BGR pixel data. Modified in place by the additive blending operation.
    :param const unsigned char[::1] bgra_array2: Source buffer containing flat, contiguous BGRA or BGR pixel data. Its channel values are added to the corresponding values in ``bgra_array1``.
    :param bint format_32: Determines the pixel format. If ``True``, buffers are interpreted as 32-bit BGRA data. If ``False``, they are interpreted as 24-bit BGR data. Defaults to ``True``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination buffer ``bgra_array1`` is modified directly.

    **Raises:**

    No exceptions are specified in the supplied function documentation.

    **Notes:**

    - Both buffers must have the same length and pixel format.
    - The buffers must contain contiguous unsigned 8-bit pixel data.
    - ``format_32=True`` selects four-channel BGRA processing.
    - ``format_32=False`` selects three-channel BGR processing.
    - Channel addition is performed independently, with each result clamped to ``255``.
    - The source buffer ``bgra_array2`` is not modified.
    - The implementation uses Cython memoryviews for efficient buffer access.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_add_alpha(unsigned char[:, :] alpha_array1, const unsigned char[:, :] alpha_array2)

    Performs in-place additive blending between two two-dimensional unsigned 8-bit arrays, typically representing image alpha channels.

    The function adds the corresponding pixel values of ``alpha_array2`` to ``alpha_array1`` element by element. The resulting values are stored directly in ``alpha_array1``. Each addition is clamped to the range ``[0, 255]`` to prevent unsigned 8-bit overflow.

    The actual blending operation is delegated to the optimized C-level implementation ``blend_add_alpha_c`` for improved execution performance.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_add_alpha

        alpha1 = np.array(
            [[100, 150, 200],
             [50, 75, 100]],
            dtype=np.uint8
        )

        alpha2 = np.array(
            [[50, 50, 100],
             [100, 100, 200]],
            dtype=np.uint8
        )

        # Add alpha values in place.
        blend_add_alpha(alpha1, alpha2)

        print(alpha1)

    **Parameters:**

    :param unsigned char[:, :] alpha_array1: Destination two-dimensional array containing alpha values. Modified in place by the additive blending operation.
    :param const unsigned char[:, :] alpha_array2: Source two-dimensional array containing alpha values to be added element-wise to ``alpha_array1``. The source array is read-only during the operation.

    **Returns:**

    :rtype: None

    The function does not return a value. The resulting alpha values are stored directly in ``alpha_array1``.

    **Notes:**

    - Both arrays must have identical dimensions.
    - Both arrays contain unsigned 8-bit values representing alpha levels.
    - Addition is performed element-wise.
    - Resulting values are clamped to the range ``[0, 255]`` to prevent overflow.
    - The destination array ``alpha_array1`` is modified in place.
    - The optimized C-level implementation ``blend_add_alpha_c`` performs the actual blending operation.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_sub_surface(image1, image2)

    Performs per-pixel subtractive blending between two Pygame surfaces.

    The function subtracts the RGB pixel values of ``image2`` from the corresponding RGB values of ``image1``. The subtraction is performed element-wise, and the resulting values are clamped to the range ``[0, 255]`` to prevent underflow.

    The destination surface, ``image1``, is modified directly in place. Only the RGB channels are processed; alpha channels are ignored.

    The implementation uses OpenMP to parallelize pixel processing and improve execution performance.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import blend_sub_surface

        pygame.init()

        # Load two surfaces with matching dimensions and formats.
        image1 = pygame.image.load("background.png").convert()
        image2 = pygame.image.load("overlay.png").convert()

        # Subtract the RGB values of image2 from image1.
        blend_sub_surface(image1, image2)

        screen = pygame.display.set_mode(image1.get_size())
        screen.blit(image1, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param object image1: Destination ``pygame.Surface`` whose RGB pixel values are modified by the subtractive blending operation.
    :param object image2: Source ``pygame.Surface`` whose RGB pixel values are subtracted from the corresponding RGB values of ``image1``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination surface ``image1`` is modified in place.

    **Raises:**

    :raises ValueError: If either surface cannot be accessed as a three-dimensional pixel array.
    :raises ValueError: If the two surfaces have different dimensions.
    :raises ValueError: If the surfaces use different pixel formats.

    **Notes:**

    - Both surfaces must have identical dimensions.
    - Both surfaces must use compatible pixel formats.
    - Only RGB channels are processed; alpha channels are ignored.
    - Subtraction is performed independently on each RGB channel.
    - Resulting channel values are clamped to ``[0, 255]`` to prevent underflow.
    - The destination surface ``image1`` is modified in place.
    - OpenMP is used for parallel pixel processing.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_sub_array(const Py_ssize_t w, const Py_ssize_t h, unsigned char[:, :, :] rgb_array1, const unsigned char[:, :, :] rgb_array2)

    Performs per-pixel subtractive blending between two three-dimensional RGB image arrays.

    The function subtracts the pixel-channel values of ``rgb_array2`` from the corresponding values in ``rgb_array1``. The operation is performed element-wise on the RGB channels, with resulting values clamped to the range ``[0, 255]`` to prevent unsigned 8-bit underflow.

    The destination array, ``rgb_array1``, is modified directly in place. The source array, ``rgb_array2``, remains unchanged.

    The implementation uses OpenMP parallel processing through Cython's ``prange`` to improve execution performance. It must be called from a context where the GIL is released.

    **Example Usage:**

    .. code-block:: cython

        import numpy as np
        from cython.parallel cimport parallel
        from PygameShader import blend_sub_array

        cdef Py_ssize_t w = 640
        cdef Py_ssize_t h = 480

        cdef unsigned char[:, :, :] rgb1 = np.zeros((w, h, 3), dtype=np.uint8)
        cdef unsigned char[:, :, :] rgb2 = np.full((w, h, 3), 50, dtype=np.uint8)

        # Initialize the destination array.
        rgb1[:, :, :] = 200

        # Perform subtractive blending without holding the GIL.
        with nogil:
            blend_sub_array(w, h, rgb1, rgb2)

    **Parameters:**

    :param Py_ssize_t w: Width of the image arrays.
    :param Py_ssize_t h: Height of the image arrays.
    :param unsigned char[:, :, :] rgb_array1: Destination RGB array with shape ``(w, h, 3)``. Its pixel values are modified in place.
    :param const unsigned char[:, :, :] rgb_array2: Source RGB array with shape ``(w, h, 3)``. Its pixel values are subtracted from the corresponding values in ``rgb_array1``.

    **Returns:**

    :rtype: None

    The function does not return a value. The resulting pixel values are stored directly in ``rgb_array1``.

    **Notes:**

    - Both arrays must have matching dimensions and the expected shape ``(w, h, 3)``.
    - The final dimension represents the three RGB color channels.
    - Only RGB channels are processed; alpha channels are not part of the operation.
    - Subtraction is performed independently for each color channel.
    - Resulting values are clamped to ``[0, 255]`` to prevent underflow.
    - The destination array ``rgb_array1`` is modified in place.
    - OpenMP parallelization is performed using ``prange``.
    - The function must be called from a ``nogil`` context.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_sub_bgra_inplace(unsigned char[::1] bgra_array1, const unsigned char[::1] bgra_array2, bint format_32=True)

    Performs in-place per-pixel subtractive blending between two flat image buffers containing BGRA or BGR pixel data.

    The function subtracts the channel values of ``bgra_array2`` from the corresponding values in ``bgra_array1``. Each resulting value is clamped to the range ``[0, 255]`` to prevent unsigned 8-bit underflow.

    This function acts as a Python-accessible Cython wrapper around the optimized C-level implementation ``blend_sub_bgra_inplace_c``, which performs the actual subtraction.

    The ``format_32`` parameter determines the pixel format used during processing. When ``True``, the buffers are interpreted as 32-bit BGRA data. When ``False``, they are interpreted as 24-bit BGR data.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_sub_bgra_inplace

        # Two 32-bit BGRA buffers containing two pixels each.
        bgra1 = np.array(
            [200, 150, 100, 255, 180, 120, 80, 255],
            dtype=np.uint8
        )

        bgra2 = np.array(
            [50, 60, 70, 10, 80, 90, 100, 20],
            dtype=np.uint8
        )

        # Perform subtractive blending in place.
        blend_sub_bgra_inplace(
            bgra1,
            bgra2,
            format_32=True
        )

        print(bgra1)

    **Parameters:**

    :param unsigned char[::1] bgra_array1: Destination flat, contiguous image buffer containing BGRA or BGR pixel data. Modified in place by the subtraction operation.
    :param const unsigned char[::1] bgra_array2: Source flat, contiguous image buffer containing pixel data to subtract from ``bgra_array1``. The source buffer is read-only during the operation.
    :param bint format_32: Determines the pixel format. If ``True``, buffers are interpreted as 32-bit BGRA data (four channels per pixel). If ``False``, they are interpreted as 24-bit BGR data (three channels per pixel). Defaults to ``True``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination buffer ``bgra_array1`` is modified directly.

    **Notes:**

    - Both buffers must have the same length.
    - Both buffers must use the same pixel format.
    - ``format_32=True`` selects four-channel BGRA processing.
    - ``format_32=False`` selects three-channel BGR processing.
    - Subtraction is performed per channel.
    - Resulting values are clamped to ``[0, 255]`` to prevent underflow.
    - The actual processing is delegated to ``blend_sub_bgra_inplace_c``.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_min_surface(image1, image2)

    Performs per-pixel minimum blending between two Pygame surfaces.

    The function compares the corresponding RGB channel values of ``image1`` and ``image2`` and stores the minimum value in each channel of ``image1``. The operation is performed directly on the destination surface, modifying it in place.

    The actual pixel-processing operation is delegated to the optimized C-level implementation ``blend_min_array_c``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import blend_min_surface

        pygame.init()

        # Load two surfaces with matching dimensions and formats.
        image1 = pygame.image.load("background.png").convert()
        image2 = pygame.image.load("overlay.png").convert()

        # Apply per-channel minimum blending.
        blend_min_surface(image1, image2)

        screen = pygame.display.set_mode(image1.get_size())
        screen.blit(image1, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param object image1: Destination ``pygame.Surface`` whose RGB channel values are replaced with the minimum of the corresponding values from both surfaces. Modified in place.
    :param object image2: Source ``pygame.Surface`` whose RGB channel values are compared with those of ``image1``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination surface ``image1`` is modified directly.

    **Raises:**

    :raises ValueError: If the surfaces have different bit depths.
    :raises ValueError: If either surface cannot be accessed as a three-dimensional pixel array.
    :raises ValueError: If the surfaces have different dimensions.

    **Notes:**

    - Both surfaces must have the same pixel format and bit depth.
    - Both surfaces must have identical dimensions.
    - Each RGB channel is processed independently using the minimum of the two corresponding channel values.
    - The destination surface ``image1`` is modified in place.
    - The actual pixel-processing operation is delegated to ``blend_min_array_c``.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_min_array(const Py_ssize_t w, const Py_ssize_t h, unsigned char[:, :, :] rgb_array1, const unsigned char[:, :, :] rgb_array2)

    Performs per-pixel minimum blending between two three-dimensional RGB image arrays.

    The function compares the corresponding RGB channel values in ``rgb_array1`` and ``rgb_array2`` and stores the minimum value in each channel of ``rgb_array1``. The operation is performed element-wise, modifying the destination array in place.

    Pixel processing is parallelized using OpenMP through Cython's ``prange`` to improve execution performance. The function must be called from a context where the GIL is released.

    **Example Usage:**

    .. code-block:: cython

        import numpy as np
        from PygameShader import blend_min_array

        cdef Py_ssize_t w = 640
        cdef Py_ssize_t h = 480

        cdef unsigned char[:, :, :] rgb1 = np.full(
            (w, h, 3), 180, dtype=np.uint8
        )
        cdef unsigned char[:, :, :] rgb2 = np.full(
            (w, h, 3), 100, dtype=np.uint8
        )

        # Perform minimum blending without holding the GIL.
        with nogil:
            blend_min_array(w, h, rgb1, rgb2)

    **Parameters:**

    :param Py_ssize_t w: Width of the image arrays.
    :param Py_ssize_t h: Height of the image arrays.
    :param unsigned char[:, :, :] rgb_array1: Destination RGB array with shape ``(w, h, 3)``. Its channel values are replaced with the minimum of the corresponding values from both arrays.
    :param const unsigned char[:, :, :] rgb_array2: Source RGB array with shape ``(w, h, 3)``. Its channel values are compared with those of ``rgb_array1`` and remain unchanged.

    **Returns:**

    :rtype: None

    The function does not return a value. The resulting pixel values are stored directly in ``rgb_array1``.

    **Notes:**

    - Both arrays must have matching dimensions and the expected shape ``(w, h, 3)``.
    - The last dimension represents the three RGB color channels.
    - Only RGB channels are processed; alpha channels, if present, are ignored.
    - Each output channel contains the minimum of the corresponding values in the two input arrays.
    - The destination array ``rgb_array1`` is modified in place.
    - OpenMP parallelization is performed using ``prange``.
    - The function must be called from a ``nogil`` context.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_min_bgra_inplace(unsigned char[::1] bgra_array1, const unsigned char[::1] bgra_array2, bint format_32=True)

    Performs in-place per-pixel minimum blending between two flat image buffers containing BGRA or BGR pixel data.

    The function compares the corresponding channel values in ``bgra_array1`` and ``bgra_array2`` and stores the minimum value in each channel of the destination buffer, ``bgra_array1``.

    This function provides a Python-accessible interface to the optimized C-level implementation ``blend_min_bgra_inplace_c``. Pixel processing uses OpenMP parallelization to improve execution performance.

    The ``format_32`` parameter determines the pixel format used during processing. When ``True``, the buffers are interpreted as 32-bit BGRA data. When ``False``, they are interpreted as 24-bit BGR data.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_min_bgra_inplace

        # Two 32-bit BGRA buffers containing two pixels each.
        bgra1 = np.array(
            [200, 150, 100, 255, 180, 120, 80, 255],
            dtype=np.uint8
        )

        bgra2 = np.array(
            [100, 180, 50, 200, 200, 100, 90, 255],
            dtype=np.uint8
        )

        # Perform minimum blending in place.
        blend_min_bgra_inplace(
            bgra1,
            bgra2,
            format_32=True
        )

        print(bgra1)

    **Parameters:**

    :param unsigned char[::1] bgra_array1: Destination flat, contiguous image buffer containing BGRA or BGR pixel data. Modified in place with the minimum channel values.
    :param const unsigned char[::1] bgra_array2: Source flat, contiguous image buffer containing pixel data compared with ``bgra_array1`` to determine the minimum channel values.
    :param bint format_32: Determines the pixel format. If ``True``, buffers are interpreted as 32-bit BGRA data (four channels per pixel). If ``False``, they are interpreted as 24-bit BGR data (three channels per pixel). Defaults to ``True``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination buffer ``bgra_array1`` is modified directly.

    **Notes:**

    - Both input buffers must have the same length.
    - Both buffers must use the same pixel format.
    - ``format_32=True`` selects four-channel BGRA processing.
    - ``format_32=False`` selects three-channel BGR processing.
    - Each destination channel is replaced with the minimum of the corresponding source and destination channel values.
    - The blending operation modifies ``bgra_array1`` in place.
    - The actual processing is delegated to ``blend_min_bgra_inplace_c``.
    - OpenMP is used for parallel processing.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_max_surface(image1, image2)

    Performs in-place per-pixel maximum blending between two Pygame surfaces.

    The function compares the corresponding RGB channel values of ``image1`` and ``image2`` and stores the maximum value in each channel of ``image1``. The operation modifies the destination surface directly.

    The pixel-processing operation is delegated to the optimized C-level implementation ``blend_max_array_c``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import blend_max_surface

        pygame.init()

        # Load two surfaces with matching dimensions and formats.
        image1 = pygame.image.load("background.png").convert()
        image2 = pygame.image.load("overlay.png").convert()

        # Apply per-channel maximum blending.
        blend_max_surface(image1, image2)

        screen = pygame.display.set_mode(image1.get_size())
        screen.blit(image1, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param object image1: Destination ``pygame.Surface`` whose RGB channel values are replaced with the maximum of the corresponding values from both surfaces. Modified in place.
    :param object image2: Source ``pygame.Surface`` whose pixel values are compared with those of ``image1`` during blending.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination surface ``image1`` is modified directly.

    **Raises:**

    :raises ValueError: If the surfaces have different pixel formats or byte sizes.
    :raises ValueError: If the surfaces have different dimensions.

    **Notes:**

    - Both surfaces must have the same pixel format and dimensions.
    - Each RGB channel is processed independently using the maximum of the two corresponding channel values.
    - The destination surface ``image1`` is modified in place.
    - The actual pixel-processing operation is delegated to ``blend_max_array_c``.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_max_array(const Py_ssize_t w, const Py_ssize_t h, unsigned char[:, :, :] rgb_array1, const unsigned char[:, :, :] rgb_array2)

    Performs per-channel maximum blending between two three-dimensional RGB image arrays.

    The function compares the corresponding RGB channel values in ``rgb_array1`` and ``rgb_array2`` and stores the maximum value in each channel of ``rgb_array1``. The operation processes all pixels and modifies the destination array in place.

    The actual pixel-processing operation is delegated to the optimized C-level implementation ``blend_max_array_c``.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_max_array

        w, h = 640, 480

        # Create two RGB arrays with matching dimensions.
        rgb1 = np.full((w, h, 3), 100, dtype=np.uint8)
        rgb2 = np.full((w, h, 3), 180, dtype=np.uint8)

        # Apply per-channel maximum blending.
        blend_max_array(w, h, rgb1, rgb2)

        print(rgb1[0, 0])  # [180 180 180]

    **Parameters:**

    :param Py_ssize_t w: Width of the image arrays.
    :param Py_ssize_t h: Height of the image arrays.
    :param unsigned char[:, :, :] rgb_array1: Destination RGB array. Its channel values are replaced with the maximum of the corresponding values from both arrays.
    :param const unsigned char[:, :, :] rgb_array2: Source RGB array whose channel values are compared with those of ``rgb_array1``. The source array is read-only during the operation.

    **Returns:**

    :rtype: None

    The function does not return a value. The resulting pixel values are stored directly in ``rgb_array1``.

    **Notes:**

    - Both arrays must have matching dimensions.
    - The arrays represent RGB image data with three channels per pixel.
    - Each RGB channel is processed independently.
    - The destination array ``rgb_array1`` is modified in place.
    - The actual blending operation is performed by ``blend_max_array_c``.
    - The function is declared ``inline`` in Cython.

    **See Also:**

    - ``blend_max_array_c``: C-level function that performs the actual blending operation.

|

.. py:function:: blend_max_bgra_inplace(unsigned char[::1] bgra_array1, const unsigned char[::1] bgra_array2, bint format_32=True)

    Performs in-place per-pixel maximum blending between two flat BGRA or BGR image buffers.

    The function compares the corresponding channel values in ``bgra_array1`` and ``bgra_array2`` and stores the maximum value in each channel of the destination buffer, ``bgra_array1``.

    The ``format_32`` parameter determines the pixel format. When ``True``, the buffers are interpreted as 32-bit BGRA data (four channels per pixel). When ``False``, they are interpreted as 24-bit BGR data (three channels per pixel).

    Pixel processing is parallelized using OpenMP through Cython's ``prange``. The operation runs inside a ``nogil`` block to avoid holding the Python Global Interpreter Lock during processing.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_max_bgra_inplace

        # Two 32-bit BGRA buffers containing two pixels each.
        bgra1 = np.array(
            [100, 150, 200, 255, 80, 120, 160, 255],
            dtype=np.uint8
        )

        bgra2 = np.array(
            [180, 120, 220, 200, 60, 180, 140, 255],
            dtype=np.uint8
        )

        # Apply per-channel maximum blending in place.
        blend_max_bgra_inplace(
            bgra1,
            bgra2,
            format_32=True
        )

        print(bgra1)

    **Parameters:**

    :param unsigned char[::1] bgra_array1: Destination flat, contiguous BGRA or BGR buffer. Modified in place with the maximum channel values.
    :param const unsigned char[::1] bgra_array2: Source flat, contiguous BGRA or BGR buffer. Its channel values are compared with those of ``bgra_array1``.
    :param bint format_32: Determines the pixel format. If ``True``, buffers are interpreted as 32-bit BGRA data (four channels per pixel). If ``False``, they are interpreted as 24-bit BGR data (three channels per pixel). Defaults to ``True``.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination buffer ``bgra_array1`` is modified directly.

    **Raises:**

    :raises ValueError: If ``bgra_array1`` and ``bgra_array2`` have different lengths.

    **Notes:**

    - Both buffers must have the same length and use the same pixel format.
    - ``format_32=True`` selects four-channel BGRA processing.
    - ``format_32=False`` selects three-channel BGR processing.
    - Each channel is replaced with the maximum of the corresponding values in the two buffers.
    - The operation modifies ``bgra_array1`` in place.
    - OpenMP parallelization is performed using ``prange``.
    - Pixel processing is performed inside a ``nogil`` block.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_max_alpha(unsigned char[:, :] alpha1_array, unsigned char[:, :] alpha2_array)

    Performs in-place per-pixel maximum blending between two two-dimensional alpha arrays.

    The function compares the corresponding alpha values in ``alpha1_array`` and ``alpha2_array`` and stores the maximum value in ``alpha1_array``. The destination array is modified directly.

    Pixel processing is parallelized using OpenMP through Cython's ``prange``. The operation runs inside a ``nogil`` block to avoid holding the Python Global Interpreter Lock during processing.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_max_alpha

        # Create two alpha arrays with matching dimensions.
        alpha1 = np.array(
            [[50, 120, 200], [80, 160, 240]],
            dtype=np.uint8
        )

        alpha2 = np.array(
            [[100, 90, 220], [60, 200, 180]],
            dtype=np.uint8
        )

        # Apply per-pixel maximum blending.
        blend_max_alpha(alpha1, alpha2)

        print(alpha1)

    **Parameters:**

    :param unsigned char[:, :] alpha1_array: Destination two-dimensional alpha array. Each value is replaced with the maximum of the corresponding values from both arrays. Modified in place.
    :param unsigned char[:, :] alpha2_array: Source two-dimensional alpha array whose values are compared with those of ``alpha1_array``.

    **Returns:**

    :rtype: None

    The function does not return a value. The resulting alpha values are stored directly in ``alpha1_array``.

    **Raises:**

    :raises ValueError: If ``alpha1_array`` and ``alpha2_array`` have different dimensions.

    **Notes:**

    - Both arrays must have matching dimensions.
    - Each output element contains the maximum of the corresponding alpha values.
    - The destination array ``alpha1_array`` is modified in place.
    - OpenMP parallelization is performed using ``prange``.
    - Pixel processing is performed inside a ``nogil`` block.
    - The function is declared ``inline`` in Cython.

|

.. py:function:: blend_min_alpha(unsigned char[:, :] alpha1_array, unsigned char[:, :] alpha2_array)

    Performs in-place per-pixel minimum blending between two two-dimensional alpha arrays.

    The function compares the corresponding alpha values in ``alpha1_array`` and ``alpha2_array`` and stores the minimum value in ``alpha1_array``. The destination array is modified directly.

    Pixel processing is parallelized using OpenMP through Cython's ``prange``. The operation runs inside a ``nogil`` block to avoid holding the Python Global Interpreter Lock during processing.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import blend_min_alpha

        # Create two alpha arrays with matching dimensions.
        alpha1 = np.array(
            [[50, 120, 200], [80, 160, 240]],
            dtype=np.uint8
        )

        alpha2 = np.array(
            [[100, 90, 220], [60, 200, 180]],
            dtype=np.uint8
        )

        # Apply per-pixel minimum blending.
        blend_min_alpha(alpha1, alpha2)

        print(alpha1)

    **Parameters:**

    :param unsigned char[:, :] alpha1_array: Destination two-dimensional alpha array. Each value is replaced with the minimum of the corresponding values from both arrays. Modified in place.
    :param unsigned char[:, :] alpha2_array: Source two-dimensional alpha array whose values are compared with those of ``alpha1_array``.

    **Returns:**

    :rtype: None

    The function does not return a value. The resulting alpha values are stored directly in ``alpha1_array``.

    **Raises:**

    :raises ValueError: If ``alpha1_array`` and ``alpha2_array`` have different dimensions.

    **Notes:**

    - Both arrays must have matching dimensions.
    - Each output element contains the minimum of the corresponding alpha values.
    - The destination array ``alpha1_array`` is modified in place.
    - OpenMP parallelization is performed using ``prange``.
    - Pixel processing is performed inside a ``nogil`` block.
    - The function is declared ``inline`` in Cython.


