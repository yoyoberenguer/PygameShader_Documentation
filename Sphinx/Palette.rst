Palette
========================================

:mod:`Palette.pyx`

=====================

.. currentmodule:: Palette

.. py:function:: palette_change(object image_surface, const unsigned char[:, ::1] color_palette)

    Replaces the colors of a Pygame surface with the closest matching colors from a specified RGB palette.

    The function processes each pixel of the input surface and compares its RGB components against every color in the supplied palette. It calculates the squared Euclidean distance in RGB space and selects the palette entry with the smallest distance.

    The selected palette color replaces the original pixel's RGB components, while the original alpha channel is preserved. The operation modifies the input surface directly, without creating a separate output surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import palette_change

        pygame.init()

        # Load an image with an alpha channel.
        image = pygame.image.load("image.png").convert_alpha()

        # Define a palette containing RGB colors.
        color_palette = np.array([
            [255, 0, 0],      # Red
            [0, 255, 0],      # Green
            [0, 0, 255],      # Blue
            [255, 255, 0]     # Yellow
        ], dtype=np.uint8)

        # Replace each pixel with its closest palette color.
        palette_change(image, color_palette)

    **Parameters:**

    :param pygame.Surface image_surface: Surface whose pixel colors will be modified in place. The surface must expose a writable BGRA pixel buffer.
    :param unsigned char[:, ::1] color_palette: Two-dimensional palette array of shape ``(N, 3)``, containing RGB colors as unsigned 8-bit values in the range ``[0, 255]``. Each row represents one palette color in ``(R, G, B)`` order.

    **Returns:**

    :rtype: None

    The function modifies ``image_surface`` in place and does not return a new surface.

    **Raises:**

    :raises TypeError: If ``image_surface`` is not a ``pygame.Surface``.
    :raises ValueError: If the surface buffer cannot be accessed or is incompatible.

    **Notes:**

    - Color matching uses the squared Euclidean distance between RGB values.
    - Every pixel is compared against the palette entries to find the closest color.
    - The original alpha channel is preserved.
    - The input surface must provide a writable BGRA pixel buffer.
    - The palette must contain three channels per entry, ordered as RGB.

|

.. py:function:: palette_quantize_cielab(object image_surface, const unsigned char[:, ::1] color_palette)

    Quantizes the colors of a Pygame surface by replacing each pixel with the nearest color from a predefined RGB palette, using the CIE L*a*b* color space for perceptual color matching.

    The function first converts the palette colors from sRGB to CIE L*a*b*. It then converts each image pixel to the same color space and compares it against the precomputed palette entries using the squared CIE76 color difference:

    .. math::

        d^2 = (\Delta L^*)^2 + (\Delta a^*)^2 + (\Delta b^*)^2

    The palette color with the smallest squared distance is selected and replaces the original pixel. The operation modifies the input surface in place, preserving the alpha channel when present.

    Pixel processing is internally parallelized using Cython's ``prange``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import palette_quantize_cielab

        pygame.init()

        # Load an image.
        image = pygame.image.load("image.png").convert_alpha()

        # Define an RGB palette.
        color_palette = np.array([
            [255, 0, 0],      # Red
            [0, 255, 0],      # Green
            [0, 0, 255],      # Blue
            [255, 255, 0]     # Yellow
        ], dtype=np.uint8)

        # Quantize the image using perceptual CIELAB color matching.
        palette_quantize_cielab(image, color_palette)

    **Parameters:**

    :param pygame.Surface image_surface: Pygame surface whose colors will be quantized in place. Supported pixel formats are 24-bit BGR and 32-bit BGRA.
    :param unsigned char[:, ::1] color_palette: Two-dimensional palette array of shape ``(N, 3)``, containing unsigned 8-bit RGB colors in the range ``[0, 255]``. Each row represents one palette color in ``[R, G, B]`` order.

    **Returns:**

    :rtype: None

    The function modifies ``image_surface`` in place and does not return a separate surface.

    **Raises:**

    :raises TypeError: If ``image_surface`` is not a ``pygame.Surface``.
    :raises ValueError: If the palette is empty, the surface pixel format is unsupported, or a writable pixel buffer cannot be obtained.

    **Notes:**

    - Palette colors are converted from sRGB to CIE L*a*b* once before pixel processing begins.
    - Pixel comparisons are performed in perceptual CIELAB space rather than directly in RGB space.
    - Color matching uses the squared CIE76 distance.
    - The original alpha channel is preserved when present.
    - Supported surface formats are 24-bit BGR and 32-bit BGRA.
    - Pixel processing is parallelized internally using ``prange``.

|

.. py:function:: make_palette(const int palette_size, const float hue_scale, const float saturation, const float lightness_scale)

    Generates a one-dimensional RGB palette by sampling the HSL color space and converting the resulting HSL colors into packed RGB values.

    The function creates ``palette_size`` colors using the underlying Cython/C routine ``make_palette_c()``. The hue component is multiplied by ``hue_scale``, while saturation remains fixed at the supplied ``saturation`` value. Lightness is varied according to ``lightness_scale``.

    The function acts as a lightweight Python wrapper around the underlying implementation and returns the generated palette as a NumPy array without copying the data.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import make_palette

        # Generate a standard 256-color palette.
        palette = make_palette(256, 6.0, 255.0, 2.0)

        # Generate a palette with fewer hue repetitions.
        palette_reduced = make_palette(256, 4.0, 255.0, 2.0)

        print(palette.shape)
        print(palette.dtype)

    **Parameters:**

    :param int palette_size: Number of RGB colors to generate.
    :param float hue_scale: Scaling factor applied to the hue component. Larger values produce more hue cycles across the palette.
    :param float saturation: Saturation value in the range ``[0.0, 255.0]``. Values outside this range are handled by the underlying implementation.
    :param float lightness_scale: Scaling factor applied to the lightness component.

    **Returns:**

    :rtype: numpy.ndarray

    A one-dimensional NumPy array of type ``uint8`` containing the generated packed RGB color values.

    **Notes:**

    - Palette generation is performed by the underlying ``make_palette_c()`` Cython/C routine.
    - The returned NumPy array references the memory produced by the underlying routine; the palette data is not copied.
    - The palette is suitable for fast color lookup in rendering, visualization, image processing, and procedural graphics applications.
    - The function is declared ``inline`` for efficient execution.

|

.. py:function:: create_surface_from_palette(const unsigned int[::1] palette_c, const Py_ssize_t width, const Py_ssize_t height)

    Creates a Pygame surface from a one-dimensional array of packed 32-bit RGB palette values.

    Each palette entry is unpacked into its individual 8-bit red, green, and blue components to create an intermediate RGB image that is one pixel wide and contains one row per palette color. The intermediate image is then scaled to the requested dimensions using Pygame's ``pygame.transform.smoothscale()``.

    The resulting surface displays the palette colors as a vertical gradient.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader import create_surface_from_palette

        pygame.init()

        # Define a palette of packed 32-bit RGB colors.
        palette = np.array([
            0xFF0000,  # Red
            0x00FF00,  # Green
            0x0000FF,  # Blue
            0xFFFF00   # Yellow
        ], dtype=np.uint32)

        # Create a surface from the palette.
        surface = create_surface_from_palette(palette, 256, 512)

        # Display the resulting surface.
        screen = pygame.display.set_mode((256, 512))
        screen.blit(surface, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param unsigned int[::1] palette_c: One-dimensional contiguous array containing packed 32-bit RGB color values. Each entry represents one palette color.
    :param Py_ssize_t width: Width of the output surface in pixels. Must be greater than zero.
    :param Py_ssize_t height: Height of the output surface in pixels. Must be greater than zero.

    **Returns:**

    :rtype: pygame.Surface

    A Pygame surface containing the palette colors arranged as a vertical gradient and scaled to the requested ``(width, height)`` dimensions.

    **Raises:**

    :raises ValueError: If ``palette_c`` is empty or if ``width`` or ``height`` is less than or equal to zero.
    :raises RuntimeError: If the Pygame surface cannot be created.

    **Notes:**

    - Each packed RGB value is unpacked into separate 8-bit red, green, and blue components.
    - Color unpacking is performed without holding the Python Global Interpreter Lock (GIL).
    - An intermediate one-pixel-wide RGB image is created from the palette.
    - The output surface is generated using ``pygame.transform.smoothscale()``.
