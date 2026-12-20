RGBConvert
========================================

:mod:`RGBConvert.pyx`

=====================

.. currentmodule:: RGBConvert

.. py:function:: rgb_2_yiq(const unsigned char r, const unsigned char g, const unsigned char b)

    Converts an RGB color into the YIQ color model using normalized floating-point calculations.

    The YIQ color model was historically used in NTSC television broadcasting. It separates image information into three components:

    - **Y (Luma):** Represents brightness and is the component used by black-and-white televisions.
    - **I (In-phase):** Represents orange-blue chrominance.
    - **Q (Quadrature):** Represents purple-green chrominance.

    The function accepts individual red, green, and blue channel values in the range ``[0, 255]`` and returns their corresponding YIQ components as floating-point values.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import rgb_2_yiq

        # Convert an RGB color into YIQ.
        red, green, blue = 255, 128, 64

        y, i, q = rgb_2_yiq(red, green, blue)

        print("Luma:", y)
        print("In-phase:", i)
        print("Quadrature:", q)

    **Parameters:**

    :param unsigned char r: Red channel value, in the range ``[0, 255]``.
    :param unsigned char g: Green channel value, in the range ``[0, 255]``.
    :param unsigned char b: Blue channel value, in the range ``[0, 255]``.

    **Returns:**

    :rtype: tuple

    A tuple containing three floating-point YIQ components:

    - ``Y``: Luma component representing brightness.
    - ``I``: In-phase chrominance component representing orange-blue color information.
    - ``Q``: Quadrature chrominance component representing purple-green color information.

    **Raises:**

    :raises ValueError: If any input value is outside the valid range ``[0, 255]``.

    **Notes:**

    - Input RGB components are unsigned 8-bit integer values.
    - The conversion uses normalized floating-point calculations.
    - The returned values represent YIQ components rather than RGB channel intensities.

|

.. py:function:: yiq_2_rgb(const float y, const float i, const float q)

    Converts color components from the YIQ color model into their equivalent RGB values.

    The YIQ color model was historically used in NTSC television broadcasting. It separates image information into three components:

    - **Y (Luma):** Represents brightness and is the component used by black-and-white televisions.
    - **I (In-phase):** Represents orange-blue chrominance.
    - **Q (Quadrature):** Represents purple-green chrominance.

    The function converts the supplied YIQ components into RGB format. The resulting red, green, and blue values are scaled to the range ``[0, 255]`` and rounded to the nearest integer.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import yiq_2_rgb

        # Convert YIQ components into RGB.
        y, i, q = 0.5, 0.2, 0.1

        red, green, blue = yiq_2_rgb(y, i, q)

        print("Red:", red)
        print("Green:", green)
        print("Blue:", blue)

    **Parameters:**

    :param float y: Luma component representing image brightness.
    :param float i: In-phase chrominance component representing orange-blue color information.
    :param float q: Quadrature chrominance component representing purple-green color information.

    **Returns:**

    :rtype: tuple

    A tuple containing three unsigned 8-bit RGB channel values:

    - ``R``: Red component in the range ``[0, 255]``.
    - ``G``: Green component in the range ``[0, 255]``.
    - ``B``: Blue component in the range ``[0, 255]``.

    The output RGB components are rounded to the nearest integer.

    **Notes:**

    - The input components are floating-point YIQ values.
    - The output components are unsigned 8-bit RGB values.
    - The resulting RGB values are scaled to the range ``[0, 255]``.
    - Each output channel is rounded to the nearest integer.

|

.. py:function:: RGB_TO_YIQ_inplace(object image_surface, bint include_y=True, bint include_i=False, bint include_q=False)

    Converts a 24-bit or 32-bit RGB Pygame surface into the YIQ color model in-place.

    The YIQ color model separates image brightness (luma) from color information (chrominance):

    - **Y (Luma):** Represents image brightness and is the component used by black-and-white television.
    - **I (In-phase):** Represents orange-blue chrominance.
    - **Q (Quadrature):** Represents purple-green chrominance.

    The function modifies the pixel data of ``image_surface`` directly rather than creating a new surface. The three boolean parameters control which YIQ components are included in the conversion.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import RGB_TO_YIQ_inplace

        image = pygame.image.load("image.png").convert()

        # Convert using the Y (luma) component.
        RGB_TO_YIQ_inplace(image)

        # Include all three YIQ components.
        RGB_TO_YIQ_inplace(
            image,
            include_y=True,
            include_i=True,
            include_q=True
        )

    **Parameters:**

    :param pygame.Surface image_surface: Pygame surface containing the RGB pixel data. Supports 24-bit and 32-bit surfaces.
    :param bint include_y: If ``True``, includes the Y (luma) component in the conversion. Defaults to ``True``.
    :param bint include_i: If ``True``, includes the I (orange-blue chrominance) component in the conversion. Defaults to ``False``.
    :param bint include_q: If ``True``, includes the Q (purple-green chrominance) component in the conversion. Defaults to ``False``.

    **Returns:**

    :rtype: void

    No value is returned. The function modifies the pixel data of ``image_surface`` in-place.

    **Notes:**

    - Supports 24-bit and 32-bit Pygame surfaces.
    - The conversion is performed directly on the supplied surface.
    - The ``include_y``, ``include_i``, and ``include_q`` parameters control which YIQ components are included in the conversion.
    - The default configuration includes the Y component while excluding I and Q.
    - The original RGB pixel data is overwritten. Use a copy of the surface if the original image must be preserved.

|

.. py:function:: rgb_pixel_to_hsl(const unsigned char r, const unsigned char g, const unsigned char b)

    Converts individual RGB color components into the HSL (Hue, Saturation, Lightness) color model using the standard RGB-to-HSL conversion formula.

    The function accepts unsigned 8-bit RGB values in the range ``[0, 255]`` and returns the corresponding HSL components as floating-point values with the following ranges:

    - **Hue (H):** ``[0, 360]`` degrees.
    - **Saturation (S):** ``[0, 100]``.
    - **Lightness (L):** ``[0, 100]``.

    The function is declared ``inline`` for efficient execution and can be called without holding the Python GIL.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import rgb_pixel_to_hsl

        # Convert pure red from RGB to HSL.
        r, g, b = 255, 0, 0

        h, s, l = rgb_pixel_to_hsl(r, g, b)

        print("Hue:", h)             # 0.0
        print("Saturation:", s)     # 100.0
        print("Lightness:", l)      # 50.0

    **Parameters:**

    :param unsigned char r: Red component of the pixel, in the range ``[0, 255]``.
    :param unsigned char g: Green component of the pixel, in the range ``[0, 255]``.
    :param unsigned char b: Blue component of the pixel, in the range ``[0, 255]``.

    **Returns:**

    :rtype: tuple

    A tuple containing three floating-point HSL components:

    - ``h``: Hue angle in degrees, in the range ``[0, 360]``.
    - ``s``: Saturation percentage, in the range ``[0, 100]``.
    - ``l``: Lightness percentage, in the range ``[0, 100]``.

    **Notes:**

    - Input RGB components are unsigned 8-bit integer values.
    - The conversion follows the standard RGB-to-HSL formula.
    - The returned HSL components are floating-point values.
    - The function is declared ``inline`` and ``nogil``, allowing it to execute without holding the Python GIL.

|

.. py:function:: hsl_to_rgb_pixel(const float h, const float s, const float l)

    Converts normalized HSL (Hue, Saturation, Lightness) components into their equivalent RGB pixel values.

    The function accepts normalized floating-point HSL values and converts them into three unsigned 8-bit RGB components. The input ranges are:

    - **Hue (H):** ``[0.0, 1.0]``, corresponding to ``[0°, 360°]``.
    - **Saturation (S):** ``[0.0, 1.0]``, corresponding to ``[0%, 100%]``.
    - **Lightness (L):** ``[0.0, 1.0]``, corresponding to ``[0%, 100%]``.

    The resulting RGB components are rounded to the nearest integer and constrained to the range ``[0, 255]``.

    The function is declared ``inline`` for efficient execution and can be called without holding the Python GIL.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import rgb_pixel_to_hsl, hsl_to_rgb_pixel

        # Convert an RGB color into HSL.
        r, g, b = 255, 128, 64
        h, s, l = rgb_pixel_to_hsl(r, g, b)

        # Normalize HSL components and convert back to RGB.
        rgb = hsl_to_rgb_pixel(
            h / 360.0,
            s / 100.0,
            l / 100.0
        )

        print("RGB:", rgb)

    **Parameters:**

    :param float h: Normalized hue value in the range ``[0.0, 1.0]``, where ``0.0`` represents ``0°`` and ``1.0`` represents ``360°``.
    :param float s: Normalized saturation value in the range ``[0.0, 1.0]``, where ``0.0`` represents no saturation and ``1.0`` represents full saturation.
    :param float l: Normalized lightness value in the range ``[0.0, 1.0]``, where ``0.0`` represents black, ``1.0`` represents white, and ``0.5`` represents the midpoint of the lightness range.

    **Returns:**

    :rtype: tuple

    A tuple containing three unsigned 8-bit RGB components:

    - ``r``: Red channel value in the range ``[0, 255]``.
    - ``g``: Green channel value in the range ``[0, 255]``.
    - ``b``: Blue channel value in the range ``[0, 255]``.

    The output RGB values are rounded to the nearest integer.

    **Raises:**

    :raises ValueError: If any input component (``h``, ``s``, or ``l``) is outside the normalized range ``[0.0, 1.0]``.

    **Notes:**

    - All three input components must be normalized before calling the function.
    - Hue is normalized by dividing the degree value by ``360.0``.
    - Saturation and lightness are normalized by dividing their percentage values by ``100.0``.
    - The output consists of unsigned 8-bit RGB values suitable for pixel operations.
    - The function is declared ``inline`` and ``nogil``, allowing it to execute without holding the Python GIL.

|

.. py:function:: rgb_pixel_to_hsv(const unsigned char r, const unsigned char g, const unsigned char b)

    Converts RGB pixel color components into their equivalent HSV (Hue, Saturation, Value) representation.

    The function accepts three unsigned 8-bit RGB components in the range ``[0, 255]`` and converts them into floating-point HSV values. The output components are scaled as follows:

    - **Hue (H):** ``[0.0, 360.0]`` degrees.
    - **Saturation (S):** ``[0.0, 100.0]`` percent.
    - **Value (V):** ``[0.0, 100.0]`` percent.

    The function is declared ``inline`` for efficient execution and can be called without holding the Python GIL.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import rgb_pixel_to_hsv

        # Convert pure red from RGB to HSV.
        r, g, b = 255, 0, 0

        h, s, v = rgb_pixel_to_hsv(r, g, b)

        print(h, s, v)  # (0.0, 100.0, 100.0)

        # Convert another RGB color.
        h, s, v = rgb_pixel_to_hsv(0, 255, 0)

    **Parameters:**

    :param unsigned char r: Red component of the pixel, in the range ``[0, 255]``.
    :param unsigned char g: Green component of the pixel, in the range ``[0, 255]``.
    :param unsigned char b: Blue component of the pixel, in the range ``[0, 255]``.

    **Returns:**

    :rtype: tuple

    A tuple containing three floating-point HSV components:

    - ``h``: Hue angle in degrees, in the range ``[0.0, 360.0]``.
    - ``s``: Saturation percentage, in the range ``[0.0, 100.0]``.
    - ``v``: Value (brightness) percentage, in the range ``[0.0, 100.0]``.

    **Notes:**

    - Input RGB components use the unsigned 8-bit range ``[0, 255]``.
    - Output HSV components use degree and percentage scales rather than normalized ``[0.0, 1.0]`` values.
    - The function is declared ``inline`` and ``nogil``, allowing it to execute without holding the Python GIL.


|


.. py:function:: hsv_to_rgb_pixel(const float h, const float s, const float v)

    Converts normalized HSV (Hue, Saturation, Value) components into their equivalent RGB pixel values.

    The function accepts normalized floating-point HSV values and converts them into three unsigned 8-bit RGB components. The expected input ranges are:

    - **Hue (H):** ``[0.0, 1.0]``, corresponding to ``[0°, 360°]``.
    - **Saturation (S):** ``[0.0, 1.0]``, corresponding to ``[0%, 100%]``.
    - **Value (V):** ``[0.0, 1.0]``, corresponding to ``[0%, 100%]`` brightness.

    The resulting RGB components are rounded to the nearest integer and fall within the range ``[0, 255]``.

    The function is declared ``inline`` for efficient execution and can be called without holding the Python GIL.

    **Example Usage:**

    .. code-block:: python

        from PygameShader import hsv_to_rgb_pixel

        # Convert pure red from HSV to RGB.
        h, s, v = 0.0, 1.0, 1.0

        r, g, b = hsv_to_rgb_pixel(h, s, v)

        print(r, g, b)  # (255, 0, 0)

        # Convert another normalized HSV color.
        r, g, b = hsv_to_rgb_pixel(0.5, 0.8, 0.9)

    **Parameters:**

    :param float h: Normalized hue value in the range ``[0.0, 1.0]``, where ``0.0`` represents ``0°`` and ``1.0`` represents ``360°``.
    :param float s: Normalized saturation value in the range ``[0.0, 1.0]``, where ``0.0`` represents no saturation and ``1.0`` represents full saturation.
    :param float v: Normalized value (brightness) in the range ``[0.0, 1.0]``, where ``0.0`` represents black and ``1.0`` represents full brightness.

    **Returns:**

    :rtype: tuple

    A tuple containing three unsigned 8-bit RGB components:

    - ``r``: Red channel value in the range ``[0, 255]``.
    - ``g``: Green channel value in the range ``[0, 255]``.
    - ``b``: Blue channel value in the range ``[0, 255]``.

    The output RGB components are rounded to the nearest integer.

    **Raises:**

    :raises ValueError: If any input component (``h``, ``s``, or ``v``) is outside the normalized range ``[0.0, 1.0]``.

    **Notes:**

    - All three input components must be normalized before calling the function.
    - Hue is normalized by dividing the degree value by ``360.0``.
    - Saturation and value are normalized by dividing their percentage values by ``100.0``.
    - The output consists of unsigned 8-bit RGB values suitable for pixel operations.
    - The function is declared ``inline`` and ``nogil``, allowing it to execute without holding the Python GIL.


