Shader
======

:mod:`Shader.pyx`

=====================

.. currentmodule:: Shader


CPU Library
-----------

This library is a Cython-based module designed for high-performance image processing and manipulation.
By leveraging Cython’s ability to combine Python’s ease of use with C-like performance, it is optimized
for computationally intensive tasks such as real-time image processing, game development, computer vision,
and artistic effects.

|

.. py:function:: bgr(surface_)

   Convert a Pygame surface from RGB(A) to BGR(A) format in place by
   swapping the red and blue channels. The surface pixel buffer is accessed
   through ``surface_.get_view('3')`` and processed by the optimized
   ``bgr_c`` routine.

   The supported channel layouts are RGB to BGR and RGBA to BGRA. For
   32-bit surfaces, the alpha channel is preserved.

   **Example Usage:**

   .. code-block:: python

      image = pygame.image.load("image.png").convert_alpha()
      bgr(image)

   **Parameters:**

   **surface_** (pygame.Surface)
      Writable 24-bit RGB or 32-bit RGBA Pygame surface. The function
      modifies this surface directly.

   **Returns:**

   **None**
      The source surface is modified in place.

   **Raises:**

   **TypeError**
      If ``surface_`` is not a ``pygame.Surface``.

   **ValueError**
      If the surface pixels cannot be exposed as a compatible 3D memoryview.


.. py:function:: bgr_copy(surface_)

   Create and return a surface from the source surface's contiguous pixel
   buffer using ``pygame.image.frombuffer``. The function is intended to
   provide the BGR/BGRA interpretation described by its source docstring;
   it does not call the ``bgr_c`` channel-swapping routine.

   The implementation accepts 24-bit or 32-bit surfaces and chooses the
   RGB or RGBA buffer format according to the surface byte size. Note that
   the implementation subsequently calls ``convert()`` or
   ``convert_alpha()`` on the surface returned by ``frombuffer``. These
   calls may create a converted surface, so shared-buffer behavior should
   not be assumed without testing the target Pygame display format.

   **Example Usage:**

   .. code-block:: python

      rgb_surface = pygame.image.load("background.jpg").convert(24)
      result = bgr_copy(rgb_surface)

      rgba_surface = pygame.image.load("sprite.png").convert_alpha()
      result_alpha = bgr_copy(rgba_surface)

   **Parameters:**

   **surface_** (pygame.Surface)
      Source Pygame surface. The documented supported inputs are 24-bit
      RGB and 32-bit RGBA surfaces with a contiguous pixel buffer.

   **Returns:**

   **pygame.Surface**
      A newly constructed Pygame surface based on the source pixel buffer.

   **Raises:**

   **TypeError**
      If ``surface_`` is not a ``pygame.Surface``.

   **ValueError**
      If the bit depth is unsupported or the pixel buffer cannot be exposed
      as a contiguous one-dimensional memoryview.


.. py:function:: bgr_3d(rgb_array)

   Convert a writable three-dimensional RGB(A) image buffer to BGR(A)
   in place. The function validates that the final dimension contains
   either three or four channels, then delegates the channel operation
   to ``bgr_c``.

   The expected layout is ``(height, width, channels)`` with ``uint8``
   channel values. The alpha channel is preserved when present.

   **Example Usage:**

   .. code-block:: python

      bgr_3d(rgb_array)
      bgr_3d(rgba_array)

   **Parameters:**

   **rgb_array** (unsigned char[:, :, :])
      Writable 3D uint8 memoryview or compatible array. Expected shapes
      are ``(height, width, 3)`` for RGB and
      ``(height, width, 4)`` for RGBA.

   **Returns:**

   **None**
      The supplied image buffer is modified in place.

   **Raises:**

   **ValueError**
      If the channel count is not three or four.


.. py:function:: bgr_1d(rgb_array, format_32=False)

   Convert a contiguous one-dimensional RGB(A) byte buffer to BGR(A)
   in place. The operation is delegated to ``bgr_1d_c`` and does not
   allocate a separate output buffer.

   The source docstring describes ``format_32=False`` as the four-channel
   RGBA layout and ``format_32=True`` as the three-channel RGB layout.
   This flag description is inconsistent with the corresponding
   ``bgr_1d_copy`` documentation, so verify the expected stride against
   the low-level ``bgr_1d_c`` implementation before relying on it.

   **Example Usage:**

   .. code-block:: python

      # As documented for this function:
      bgr_1d(rgba_buffer, format_32=False)
      bgr_1d(rgb_buffer, format_32=True)

   **Parameters:**

   **rgb_array** (unsigned char[::1])
      Writable contiguous one-dimensional buffer containing uint8 pixel
      data in RGB or RGBA order.

   **format_32** (bool, optional)
      Pixel-layout selector passed unchanged to ``bgr_1d_c``.
      The function docstring specifies ``False`` for RGBA and ``True``
      for RGB. Default is ``False``.

   **Returns:**

   **None**
      The input buffer is modified in place.


.. py:function:: bgr_1d_copy(rgb_array, format_32=False)

   Allocate and return a new one-dimensional NumPy uint8 array containing
   BGR(A) channel data. The source buffer is not modified. The conversion
   is performed by ``bgr_1d_copy_c``.

   The source docstring specifies ``format_32=False`` for RGB (three bytes
   per pixel) and ``format_32=True`` for RGBA (four bytes per pixel).
   This differs from the flag description in ``bgr_1d``; check the
   low-level implementation if the two functions must use identical
   format selection.

   **Example Usage:**

   .. code-block:: python

      bgr_buffer = bgr_1d_copy(rgb_buffer, format_32=False)
      bgra_buffer = bgr_1d_copy(rgba_buffer, format_32=True)

   **Parameters:**

   **rgb_array** (unsigned char[::1])
      Contiguous one-dimensional uint8 buffer containing RGB or RGBA
      pixel data. The source is read but not modified.

   **format_32** (bool, optional)
      Selects the input layout as documented for this function:
      ``False`` for RGB and ``True`` for RGBA. Default is ``False``.

   **Returns:**

   **numpy.ndarray[ numpy.uint8, ndim=1 ]**
      Newly allocated one-dimensional NumPy array containing BGR or
      BGRA pixel data. The alpha component is preserved for RGBA input.

|

.. py:function:: brg(surface_)

   Convert a Pygame surface from RGB(A) to BRG(A) in place. The function
   obtains a 3D view of the surface pixels with ``surface_.get_view('3')``
   and delegates the channel reordering to ``brg_c``.

   The documented channel mapping is RGB to BRG and RGBA to BRGA:
   the output channel sequence is blue, red, green, with alpha retained
   as the fourth component when present.

   **Example Usage:**

   .. code-block:: python

      brg(surface)
      brg(surface_alpha)

   **Parameters:**

   **surface_** (pygame.Surface)
      Writable 24-bit RGB or 32-bit RGBA Pygame surface.

   **Returns:**

   **None**
      The source surface is modified in place.

   **Raises:**

   **TypeError**
      If ``surface_`` is not a ``pygame.Surface``.

   **ValueError**
      If the surface pixels cannot be exposed as a 3D memoryview.


.. py:function:: brg_copy(surface_)

   Create and return a new Pygame surface containing reordered pixel data.
   The function obtains the source surface's one-dimensional pixel buffer,
   passes it to ``brg_1d_copy_c``, and constructs the result with
   ``pygame.image.frombuffer``.

   The implementation selects a three-byte or four-byte pixel stride from
   ``surface_.get_bytesize()``. The function's docstring describes the
   output as BGR/BGRA, while the helper name and the related BRG routines
   describe BRG/BRGA ordering. This naming/mapping discrepancy should be
   checked against ``brg_1d_copy_c`` before treating the output channel
   order as definitive.

   **Example Usage:**

   .. code-block:: python

      result = brg_copy(surface)

   **Parameters:**

   **surface_** (pygame.Surface)
      Source Pygame surface. The implementation reads its dimensions,
      byte size and contiguous pixel buffer.

   **Returns:**

   **pygame.Surface**
      Newly constructed Pygame surface containing the converted pixel
      buffer. The source surface is not modified.

   **Raises:**

   **TypeError**
      If ``surface_`` is not a ``pygame.Surface``.

   **ValueError**
      If the source pixel buffer cannot be exposed as a contiguous
      one-dimensional memoryview.


.. py:function:: brg_3d(rgb_array)

   Convert a writable three-dimensional RGB(A) image buffer to BRG(A)
   in place. The function checks that the final dimension contains three
   or four channels and then calls ``brg_c``.

   The documented channel mapping is RGB to BRG and RGBA to BRGA.
   The alpha channel is preserved unchanged.

   **Example Usage:**

   .. code-block:: python

      brg_3d(rgb_array)
      brg_3d(rgba_array)

   **Parameters:**

   **rgb_array** (unsigned char[:, :, :])
      Writable 3D uint8 memoryview or compatible array with shape
      ``(height, width, 3)`` for RGB or
      ``(height, width, 4)`` for RGBA.

   **Returns:**

   **None**
      The original image buffer is modified in place.

   **Raises:**

   **ValueError**
      If the channel count is not three or four.


.. py:function:: brg_1d(rgb_array, format_32=False)

   Convert a contiguous one-dimensional RGB(A) byte buffer to BRG(A)
   in place. The function delegates the operation to ``brg_1d_c``.
   The documented output order is BRG for three-channel pixels and
   BRGA for four-channel pixels.

   **Example Usage:**

   .. code-block:: python

      brg_1d(rgb_buffer, format_32=False)
      brg_1d(rgba_buffer, format_32=True)

   **Parameters:**

   **rgb_array** (unsigned char[::1])
      Writable contiguous one-dimensional uint8 buffer containing
      RGB or RGBA pixel data.

   **format_32** (bool, optional)
      Selects the pixel stride. ``False`` (default) selects three-byte
      RGB pixels; ``True`` selects four-byte RGBA pixels.

   **Returns:**

   **None**
      The supplied buffer is modified in place.


.. py:function:: brg_1d_copy(rgb_array, format_32=False)

   Allocate and return a new contiguous one-dimensional NumPy uint8 array
   containing BRG(A) pixel data. The source buffer is declared read-only
   and is not modified. The conversion is performed by
   ``brg_1d_copy_c``.

   **Example Usage:**

   .. code-block:: python

      brg_buffer = brg_1d_copy(rgb_buffer, format_32=False)
      brga_buffer = brg_1d_copy(rgba_buffer, format_32=True)

   **Parameters:**

   **rgb_array** (const unsigned char[::1])
      Read-only contiguous one-dimensional uint8 buffer containing
      RGB or RGBA pixels.

   **format_32** (bool, optional)
      Selects the pixel stride. ``False`` (default) selects three-byte
      RGB pixels; ``True`` selects four-byte RGBA pixels.

   **Returns:**

   **numpy.ndarray[ numpy.uint8, ndim=1 ]**
      Newly allocated contiguous NumPy array containing BRG or BRGA
      pixel data. The alpha component is preserved for four-channel input.


|

.. py:function:: grey_copy(surface_)

   Create and return a grayscale copy of a Pygame surface. The source
   surface is read through its contiguous one-dimensional pixel buffer,
   and grayscale pixel data is generated by ``grey_1d_cp_c``. The result
   is constructed with ``pygame.image.frombuffer`` using the source
   dimensions and an RGB or RGBA format selected from the source byte size.

   The source surface is not modified. The per-pixel-alpha flag passed to
   the conversion routine is determined from ``pygame.SRCALPHA``.

   **Example Usage:**

   .. code-block:: python

      image = pygame.image.load("image.png").convert_alpha()
      grayscale_image = grey_copy(image)

      background = pygame.image.load("background.jpg").convert(24)
      grayscale_background = grey_copy(background)

   **Parameters:**

   **surface_** (pygame.Surface)
      Source Pygame surface. The documented formats are 24-bit RGB and
      32-bit RGBA. The function reads its pixel buffer without modifying
      the source surface.

   **Returns:**

   **pygame.Surface**
      Newly constructed grayscale surface with the source dimensions.
      The output format is ``"RGB"`` for three-byte pixels or ``"RGBA"``
      for four-byte pixels.

   **Raises:**

   **ValueError**
      If ``surface_`` is not a ``pygame.Surface`` or if its pixel buffer
      cannot be exposed as a contiguous one-dimensional memoryview.

   **Notes:**

   - The documented grayscale calculation is
     ``Y = (54R + 183G + 19B) >> 8``.
   - The source surface is never modified.
   - The alpha mode passed to the conversion routine is determined from
     the ``pygame.SRCALPHA`` surface flag.
   - The returned surface is constructed from the buffer returned by
     ``grey_1d_cp_c``.


|

.. py:function:: grey_2d(surface_)

   Convert a Pygame surface into a two-dimensional grayscale NumPy array.
   The function obtains a three-dimensional pixel view using
   ``surface_.get_view('3')`` and passes that view to ``grey_2d_c``.
   The result is exposed as a NumPy array using ``numpy.asarray`` with
   ``copy=False``.

   The documented output shape is ``(height, width)`` and its dtype is
   ``uint8``. The output contains one intensity value per pixel; any
   alpha component in the source is not represented.

   **Example Usage:**

   .. code-block:: python

      grayscale_array = grey_2d(surface)
      intensity = grayscale_array[10, 20]

   **Parameters:**

   **surface_** (pygame.Surface)
      Source Pygame surface. The documented supported layouts are
      24-bit RGB/BGR and 32-bit RGBA/BGRA. Pixels are accessed through
      a three-dimensional view.

   **Returns:**

   **numpy.ndarray**
      Two-dimensional NumPy array with dtype ``uint8`` and shape
      ``(height, width)``. Each element stores a grayscale intensity
      between 0 (black) and 255 (white).

   **Raises:**

   **ValueError**
      If ``surface_`` is not a ``pygame.Surface`` or if its pixels
      cannot be exposed as a three-dimensional memoryview.

   **Notes:**

   - The source surface is not modified.
   - The output contains grayscale intensity only; alpha is ignored.
   - The conversion is delegated to ``grey_2d_c``.
   - The documented integer formula is
     ``Y = (54R + 183G + 19B) >> 8``.

|

.. py:function:: grey_3d(rgb_array)

   Convert a writable three-dimensional RGB(A) image buffer to grayscale
   in place. The function checks that the final array dimension contains
   either three or four channels, then delegates the conversion to
   ``grey_c``.

   The documented input layout is ``(height, width, channels)``.
   Three-channel input represents RGB data; four-channel input represents
   RGBA data. The alpha channel is intended to remain unchanged while
   the color channels are converted to grayscale.

   **Example Usage:**

   .. code-block:: python

      grey_3d(rgb_array)
      grey_3d(rgba_array)

   **Parameters:**

   **rgb_array** (unsigned char[:, :, :])
      Writable three-dimensional unsigned-byte memoryview containing
      image data. The documented shapes are
      ``(height, width, 3)`` for RGB and
      ``(height, width, 4)`` for RGBA. Pixel components are expected
      to be in the range 0 to 255.

   **Returns:**

   **None**
      The input image buffer is modified in place. No separate output
      array is returned.

   **Raises:**

   **ValueError**
      If the final dimension does not contain three or four channels.

   **Notes:**

   - The documented grayscale calculation is
     ``Y = (54R + 183G + 19B) >> 8``.
   - The conversion is delegated to the low-level ``grey_c`` routine.
   - The function operates directly on the supplied memoryview.

|

.. py:function:: grey_1d(rgb_array, format_32=False)

   Convert a flat RGB or RGBA image buffer to grayscale in place.

   This function is a Python-accessible wrapper around ``grey_1d_c()``.
   It processes a contiguous one-dimensional buffer and overwrites the
   red, green, and blue components with grayscale intensity values.
   When the buffer is interpreted as RGBA, the alpha component is left
   unchanged.

   **Example Usage:**

   .. code-block:: python

      # Convert a writable, contiguous RGB buffer in place.
      grey_1d(rgb_buffer, False)

      # Convert a writable, contiguous RGBA buffer in place.
      grey_1d(rgba_buffer, True)

   **Parameters:**

   - ``rgb_array`` (*unsigned char[::1]*): Writable, contiguous one-dimensional
     image buffer containing 8-bit pixel data.

     Supported layouts:

     - RGB: ``[R, G, B, R, G, B, ...]``
     - RGBA: ``[R, G, B, A, R, G, B, A, ...]``

   - ``format_32`` (*bool*, optional): Selects the pixel layout. Defaults to
     ``False``. Use ``False`` for three-byte RGB pixels and ``True`` for
     four-byte RGBA pixels.

   **Returns:**

   ``None``. The input buffer is modified directly; no new image buffer is
   returned.

   **Notes:**

   - RGB components are replaced with grayscale values.
   - Alpha bytes are intended to remain unchanged in RGBA mode.
   - The wrapper delegates the actual conversion to ``grey_1d_c()``.
   - The low-level implementation was not included in the supplied code, so
     its exact arithmetic, GIL handling, and OpenMP behavior cannot be
     independently confirmed from this wrapper alone.

|

.. py:function:: grey_1d_cp(bgr_array, bytesize, format_32=False)

   Convert a flat RGB(A) or BGR(A) image buffer to grayscale and return a
   newly allocated NumPy array.

   Unlike :func:`grey_1d`, this function does not modify the source buffer.
   It delegates the conversion to ``grey_1d_cp_c()``, which writes the result
   into a destination buffer, and exposes the returned data as a NumPy array
   without an additional conversion copy.

   **Example Usage:**

   .. code-block:: python

      # Three bytes per pixel: RGB or BGR.
      gray_buffer = grey_1d_cp(image_buffer, 3, False)

      # Four bytes per pixel: RGBA or BGRA.
      gray_alpha_buffer = grey_1d_cp(image_buffer, 4, True)

   **Parameters:**

   - ``bgr_array`` (*const unsigned char[::1]*): Read-only, contiguous
     one-dimensional source buffer containing 8-bit pixel data.

     Supported layouts:

     - RGB/BGR: ``[C1, C2, C3, C1, C2, C3, ...]``
     - RGBA/BGRA: ``[C1, C2, C3, A, C1, C2, C3, A, ...]``

   - ``bytesize`` (*unsigned short int*): Number of bytes per pixel.
     Normally ``3`` for RGB/BGR data or ``4`` for RGBA/BGRA data.

   - ``format_32`` (*bool*, optional): Indicates whether the buffer is
     interpreted as four-byte pixels with an alpha channel. Defaults to
     ``False``.

   **Returns:**

   ``numpy.ndarray[np.uint8]``. A newly allocated one-dimensional NumPy array
   containing the grayscale result. The output has the same number of bytes
   as the input. In four-byte mode, the documented output layout retains an
   alpha byte for each pixel.

   **Raises:**

   - ``ValueError``: The low-level implementation may raise this when the
     buffer size is incompatible with the selected pixel format. The supplied
     wrapper does not perform this validation itself.

   **Notes:**

   - The source buffer is declared ``const`` and is not modified by this
     wrapper.
   - ``numpy.asarray(..., copy=False)`` exposes the low-level result without
     requesting an additional copy; it does not itself perform the grayscale
     conversion.
   - The supplied wrapper does not reveal the low-level implementation's
     exact grayscale coefficients, alpha handling, GIL behavior, or
     parallelization details. These should be confirmed in
     ``grey_1d_cp_c()`` before being documented as implementation guarantees.

|

.. py:function:: sepia(surface_)

   Apply a sepia-tone transformation to a Pygame surface in place.

   This function transforms the pixel data of a ``pygame.Surface`` into a
   warm, reddish-brown palette. It obtains a writable view of the surface's
   pixel buffer and passes that buffer to ``sepia_1d_c()`` for processing.
   The original surface is modified directly.

   **Example Usage:**

   .. code-block:: python

      image = pygame.image.load("image.png").convert()
      sepia(image)

      # For an image with per-pixel alpha:
      sprite = pygame.image.load("sprite.png").convert_alpha()
      sepia(sprite)

   **Parameters:**

   - ``surface_`` (*pygame.Surface*): Surface whose pixels are to be
     transformed. The wrapper obtains the bytes per pixel using
     ``get_bytesize()`` and selects the 32-bit processing flag from the
     ``pygame.SRCALPHA`` surface flag.

   **Returns:**

   ``None``. The source surface is modified in place.

   **Raises:**

   - ``ValueError``: If ``surface_`` is not a ``pygame.Surface`` instance.
   - ``BufferError``: May be raised if Pygame cannot export the surface
     buffer as the requested writable memoryview. The wrapper does not
     explicitly catch or translate this error.

   **Notes:**

   - The wrapper calls ``sepia_1d_c()`` with the surface buffer, its
     bytes-per-pixel value, and the selected format flag.
   - No destination surface is created by this function.
   - The supplied wrapper does not independently establish the exact sepia
     coefficients or whether the low-level kernel preserves alpha values.
     Confirm those details in ``sepia_1d_c()`` if they are required as API
     guarantees.
   - The input type check raises ``ValueError``, despite the original
     docstring listing ``AssertionError``.


.. py:function:: sepia_copy(surface_)

   Create and return a sepia-transformed surface without modifying the source.

   This function allocates a destination byte buffer, passes the source and
   destination buffers to ``sepia_1d_cp_c()``, and constructs a new
   ``pygame.Surface`` with ``pygame.image.frombuffer()``. The source surface
   remains unchanged.

   **Example Usage:**

   .. code-block:: python

      original = pygame.image.load("image.png").convert()
      sepia_image = sepia_copy(original)

      screen.blit(sepia_image, (0, 0))

   **Parameters:**

   - ``surface_`` (*pygame.Surface*): Source surface to transform. The
     wrapper obtains its dimensions, bytes per pixel, surface buffer, and
     ``pygame.SRCALPHA`` flag.

   **Returns:**

   ``pygame.Surface``. A new surface created from the transformed destination
   buffer. The buffer format passed to ``frombuffer()`` is ``"RGB"`` when
   ``bytesize`` is 3 and ``"RGBA"`` when ``bytesize`` is 4.

   **Raises:**

   - ``ValueError``: If ``surface_`` is not a ``pygame.Surface`` instance,
     or if the source buffer cannot be accessed.
   - ``MemoryError``: May be raised if allocation of the destination NumPy
     buffer fails.

   **Notes:**

   - The source surface is not modified by the wrapper.
   - A destination NumPy buffer of ``width * height * bytesize`` bytes is
     allocated.
   - The low-level conversion is performed by ``sepia_1d_cp_c()``.
   - The wrapper catches exceptions while acquiring the source buffer and
     re-raises them as ``ValueError``.
   - The wrapper uses the surface's actual byte size to select the output
     buffer format. For unusual surface formats, verify that the low-level
     kernel's channel interpretation matches the surface's pixel layout.


.. py:function:: sepia3d(rgb_array)

   Apply a sepia-tone transformation to a three-dimensional RGB or RGBA
   image array in place.

   The function validates that the final array dimension contains either
   three or four channels, then delegates the pixel transformation to
   ``sepia_c()``. The input array is modified directly.

   **Example Usage:**

   .. code-block:: python

      # RGB array with shape (height, width, 3).
      sepia3d(rgb_array)

      # RGBA array with shape (height, width, 4).
      sepia3d(rgba_array)

   **Parameters:**

   - ``rgb_array`` (*unsigned char[:, :, :]*): Writable three-dimensional
     image memoryview. The expected layout is
     ``(height, width, channels)``, with three channels for RGB or four
     channels for RGBA.

   **Returns:**

   ``None``. The input array is transformed in place.

   **Raises:**

   - ``ValueError``: If the array shape cannot be unpacked into three
     dimensions, or if the channel count is not ``3`` or ``4``.

   **Notes:**

   - The wrapper checks the channel count before calling ``sepia_c()``.
   - It does not allocate a destination array.
   - The low-level ``sepia_c()`` implementation was not supplied, so exact
     sepia coefficients, alpha-channel handling, and parallelization cannot
     be independently verified here.
   - The memoryview must be writable and compatible with the declared
     three-dimensional unsigned-byte layout.


.. py:function:: sepia_1d(rgb_array, bytesize, format_32=False)

   Apply a sepia-tone transformation to a contiguous one-dimensional image
   buffer in place.

   This function is a wrapper around ``sepia_1d_c()``. It forwards the
   writable image buffer and pixel-format information to the low-level
   implementation. The original buffer is modified directly.

   **Example Usage:**

   .. code-block:: python

      # RGB/BGR buffer: three bytes per pixel.
      sepia_1d(rgb_buffer, 3, False)

      # RGBA/BGRA buffer: four bytes per pixel.
      sepia_1d(rgba_buffer, 4, True)

   **Parameters:**

   - ``rgb_array`` (*unsigned char[::1]*): Writable, contiguous,
     one-dimensional image buffer containing 8-bit pixel data.
   - ``bytesize`` (*unsigned short int*): Number of bytes per pixel.
     Use ``3`` for 24-bit RGB/BGR data or ``4`` for 32-bit RGBA/BGRA data.
   - ``format_32`` (*bool*, optional): Indicates whether pixels are treated
     as four-byte pixels with an alpha channel. Defaults to ``False``.

   **Returns:**

   ``None``. The source buffer is modified in place.

   **Notes:**

   - The wrapper delegates all pixel processing to ``sepia_1d_c()``.
   - No destination buffer is allocated by this wrapper.
   - The original docstring describes ``bytesize`` as the total buffer
     length in one section and uses total-image byte counts in its examples.
     However, the other supplied wrappers pass ``surface_.get_bytesize()``
     to the same low-level argument, which is the number of bytes per pixel.
     The examples above therefore document ``bytesize`` as bytes per pixel;
     confirm the low-level ``sepia_1d_c()`` signature and implementation.
   - The supplied wrapper does not establish the exact sepia coefficients,
     alpha handling, GIL behavior, or OpenMP behavior.


.. py:function:: sepia_1d_cp(bgr_array, bytesize, format_32=False)

   Apply a sepia-tone transformation to a contiguous one-dimensional image
   buffer and return a new NumPy array.

   Unlike :func:`sepia_1d`, this function preserves the source buffer. It
   allocates a destination buffer with the same length as the input, then
   calls ``sepia_1d_cp_c()`` to write the transformed pixel data. The result
   is exposed as a NumPy array without an additional copy.

   **Example Usage:**

   .. code-block:: python

      # Three bytes per pixel: RGB or BGR.
      sepia_buffer = sepia_1d_cp(image_buffer, 3, False)

      # Four bytes per pixel: RGBA or BGRA.
      sepia_alpha_buffer = sepia_1d_cp(image_buffer, 4, True)

   **Parameters:**

   - ``bgr_array`` (*const unsigned char[::1]*): Read-only, contiguous
     one-dimensional source buffer containing 8-bit pixel data. The
     documented layouts are RGB/BGR for three-byte pixels and RGBA/BGRA
     for four-byte pixels.
   - ``bytesize`` (*unsigned short int*): Number of bytes per pixel:
     normally ``3`` for RGB/BGR or ``4`` for RGBA/BGRA.
   - ``format_32`` (*bool*, optional): Indicates whether the input is
     interpreted as four-byte pixels with an alpha channel. Defaults to
     ``False``.

   **Returns:**

   ``numpy.ndarray[np.uint8]``. A newly allocated, contiguous, one-dimensional
   NumPy array containing the sepia-transformed data. Its length matches
   the source buffer length.

   **Raises:**

   - ``ValueError``: If the input buffer length cannot be determined.
   - ``MemoryError``: May be raised if allocation of the destination array
     fails.

   **Notes:**

   - The source buffer is declared ``const`` and is not modified by this
     wrapper.
   - The destination buffer is allocated using ``numpy.empty()``.
   - ``numpy.asarray(..., copy=False)`` exposes the low-level result without
     requesting another copy.
   - The low-level implementation ``sepia_1d_cp_c()`` was not supplied.
     Consequently, exact sepia coefficients, alpha handling, and any
     parallel execution details should be verified against that function.

|

.. py:function:: median(surface_, kernel_size=3, fast=True, reduce_factor=1, mode=0)

   Apply an in-place one-dimensional median filter to a Pygame Surface.

   This function removes local noise and small image details by replacing
   each pixel component with the median value of its one-dimensional
   neighborhood.

   The filtering operation is applied independently to the first three
   color components of each pixel (B, G, and R). For 4-byte pixel formats,
   the fourth component, typically alpha, is preserved by the low-level
   filtering implementations.

   Two processing paths are available:

   **Accelerated filtering (`fast=True`)**

   Delegates the operation to :func:`median_fast`. This implementation
   supports spatial reduction through ``reduce_factor``, reducing the
   amount of image data processed to improve performance. A larger
   reduction factor can increase speed but may reduce filtering precision.

   **Full-resolution filtering (`fast=False`)**

   Processes the complete surface pixel buffer directly as a contiguous
   one-dimensional ``uint8`` memory buffer. Two median-extraction
   algorithms are available through ``mode``:

   - ``mode=0``: Comparison-based median extraction. Neighborhood samples
     are copied into temporary channel buffers, sorted using
     ``new_quickSort()``, and the middle value is selected.
   - ``mode=1``: Histogram-based median extraction. A 256-bin histogram
     is constructed for each color channel, allowing the median to be
     determined without explicitly sorting the samples.

   The operation modifies the original surface in-place and does not
   create a separate output Surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import median

      pygame.init()

      surface = pygame.image.load("image.png").convert_alpha()

      # Apply the default accelerated median filter.
      median(surface)

      # Apply a full-resolution median filter using sorting.
      median(
          surface,
          kernel_size=5,
          fast=False,
          mode=0
      )

      # Apply a full-resolution median filter using histograms.
      median(
          surface,
          kernel_size=7,
          fast=False,
          mode=1
      )

      # Use the accelerated implementation with spatial reduction.
      median(
          surface,
          kernel_size=5,
          fast=True,
          reduce_factor=2
      )

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Pygame Surface containing the image to be filtered.

      The surface must use either a 3-byte or 4-byte pixel format:

      - 3 bytes per pixel: RGB/BGR-style surface.
      - 4 bytes per pixel: RGBA/BGRA-style surface.

      The pixel buffer must be accessible as a contiguous one-dimensional
      ``uint8`` buffer through ``surface_.get_buffer()``.

   :param kernel_size: ``unsigned short int``, optional
      Size of the one-dimensional median-filter kernel.

      Must be an odd integer between 3 and 255 inclusive. Valid values
      are::

         3, 5, 7, ..., 253, 255

      Larger kernel sizes remove progressively larger local structures
      and provide stronger smoothing, but require more computation.

      Default is ``3``.

   :param fast: ``bint``, optional
      Selects the filtering implementation.

      - ``True``: Use the accelerated :func:`median_fast` implementation.
        The image may be processed at a reduced spatial resolution.
      - ``False``: Process the complete surface buffer at full resolution
        using the algorithm selected by ``mode``.

      Default is ``True``.

   :param reduce_factor: ``unsigned short int``, optional
      Spatial reduction factor used by the accelerated implementation.

      Must be an integer between 1 and 7 inclusive.

      A value of ``1`` disables spatial reduction. Larger values reduce
      the amount of data processed and can improve performance at the
      cost of reduced filtering precision.

      This parameter is only used when ``fast=True``.

      Default is ``1``.

   :param mode: ``unsigned short int``, optional
      Selects the median-extraction algorithm used by the full-resolution
      implementation when ``fast=False``.

      - ``0``: Use the comparison-based sorting implementation
        ``median_inplace_1d_sort_c()``.
      - ``1``: Use the histogram-based implementation
        ``median_inplace_1d_hist_c()``.

      This parameter has no effect when ``fast=True``.

      Default is ``0``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the surface pixel size is not 3 or 4 bytes per pixel.

   :raises ValueError:
      If ``kernel_size`` is not an odd integer between 3 and 255 inclusive.

   :raises ValueError:
      If ``reduce_factor`` is outside the range 1 through 7 when
      ``fast=True``.

   :raises ValueError:
      If the surface pixel buffer cannot be accessed as a one-dimensional
      memory buffer.

   :raises ValueError:
      If ``mode`` is neither ``0`` nor ``1`` when ``fast=False``.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - No separate output Surface is allocated.
   - Only 3-byte and 4-byte pixel formats are supported.
   - The low-level implementations operate directly on the surface pixel
     buffer.
   - The first three pixel components are processed as B, G, and R.
   - For 4-byte surfaces, the alpha component is preserved by the
     full-resolution implementations.
   - ``mode=0`` performs explicit neighborhood sorting.
   - ``mode=1`` uses 256-bin histograms optimized for 8-bit channel data.
   - ``fast=True`` delegates processing to :func:`median_fast` and
     ignores ``mode``.
   - ``reduce_factor`` is only relevant to the accelerated processing path.
   - The underlying low-level filtering functions are declared ``nogil``
     and perform their computational work without holding the Python GIL.
   - The filter uses a one-dimensional neighborhood; it is not a
     conventional two-dimensional square median filter.

|

.. py:function:: painting(surface_)

   Apply a painting-like effect to a Pygame Surface in-place.

   This function produces a stylized painting effect by applying a
   histogram-based median filter using a fixed 7×7 kernel.

   The median filter smooths local color variations while preserving
   strong edges and important image structures. This reduces small
   details and color noise, creating an appearance similar to a painted
   artwork.

   The operation modifies the original surface directly without
   allocating a separate output Surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import painting

      pygame.init()

      # Load an image and convert it to a compatible pixel format.
      image = pygame.image.load("background.png").convert()

      # Apply the painting effect in-place.
      painting(image)

      # The original image Surface now contains the processed result.

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Source Pygame Surface to process.

      Supports the following pixel formats:

      - 24-bit RGB surfaces (3 bytes per pixel).
      - 32-bit RGBA surfaces (4 bytes per pixel).

      The surface must provide an accessible pixel buffer compatible
      with the underlying median-filter implementation.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the surface pixel format is not supported by the underlying
      filtering implementation.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - Uses a histogram-based median-filtering algorithm.
   - The median-filter kernel size is fixed at 7×7.
   - Smooths local color variations while preserving strong edges.
   - Supports 24-bit RGB and 32-bit RGBA surfaces.
   - The alpha channel is preserved when present.
   - No separate output Surface is created.
   - Intended primarily for image post-processing rather than
     real-time rendering.

|

.. py:function:: pixels(surface_, kernel_size=3, reduce_factor=3)

   Apply an in-place pixelation effect to a Pygame Surface.

   This function creates a pixelated, low-resolution appearance by reducing
   the image's spatial detail and emphasizing visible block-like pixel
   structures.

   Pixelation is a visual effect in which an image is represented using
   larger, clearly distinguishable square regions of color. It is commonly
   used to create retro video game graphics, artistic effects, low-resolution
   visual styles, or to obscure image details.

   The function modifies the original surface in-place, without returning
   a separate output Surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import pixels

      pygame.init()

      # Load an image and convert it to a compatible pixel format.
      image = pygame.image.load("../Assets/background.jpg").convert()

      # Resize the image.
      image = pygame.transform.scale(image, (800, 600))

      # Apply the pixelation effect in-place.
      pixels(image)

      # Apply stronger pixelation using custom parameters.
      pixels(
          image,
          kernel_size=5,
          reduce_factor=4
      )

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Source Pygame Surface to process.

      Supports 24-bit RGB and 32-bit RGBA surfaces, with or without
      per-pixel transparency.

   :param kernel_size: ``unsigned char``, optional
      Kernel size controlling the pixelation processing.

      Default is ``3``.

   :param reduce_factor: ``unsigned char``, optional
      Spatial reduction factor controlling the degree of image reduction
      used to produce the pixelated appearance.

      Default is ``3``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the surface pixel format is not supported by the underlying
      pixelation implementation.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - Supports 24-bit RGB and 32-bit RGBA surfaces.
   - Supports surfaces with or without per-pixel transparency.
   - The effect reduces fine image details and emphasizes larger
     pixel structures.
   - Larger visible pixel blocks produce a more pronounced pixelation
     effect.
   - Useful for retro graphics, stylized image processing, and
     low-resolution visual effects.
   - No separate output Surface is returned.

|

.. py:function:: median_fast(texture, kernel_size=3, reduce_factor=1)

   Apply an accelerated approximate one-dimensional median filter to a
   Pygame Surface.

   This function performs median filtering at a reduced spatial resolution
   to decrease computational cost and improve processing performance.

   Instead of filtering every pixel at the original resolution, the
   function creates an independent copy of the input Surface, reduces
   its dimensions, applies a histogram-based one-dimensional median
   filter, and reconstructs the filtered image at the original dimensions.

   The processing pipeline consists of the following steps:

   1. Validate the median-filter parameters and Surface pixel format.
   2. Obtain direct access to the original Surface pixel buffer.
   3. Create an independent copy of the original Surface.
   4. Reduce the copied Surface by ``2 ** reduce_factor`` in both
      dimensions.
   5. Apply a histogram-based one-dimensional median filter to the
      reduced image.
   6. Restore the filtered image to the original dimensions using
      ``pygame.transform.smoothscale()``.
   7. Copy the reconstructed pixel data back into the original Surface.

   The original Surface is modified in-place after the reduced-resolution
   filtering and reconstruction have completed.

   This implementation provides an approximation of full-resolution
   median filtering. Since the image is reduced before filtering, fine
   spatial details may be lost during downscaling and cannot necessarily
   be recovered during reconstruction.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import median_fast

      pygame.init()

      # Load an image and convert it to a compatible pixel format.
      texture = pygame.image.load("background.png").convert_alpha()

      # Apply the default accelerated median filter.
      median_fast(texture)

      # Apply a larger median kernel.
      median_fast(
          texture,
          kernel_size=5,
          reduce_factor=1
      )

      # Increase spatial reduction for faster processing.
      median_fast(
          texture,
          kernel_size=7,
          reduce_factor=3
      )

      # The original texture Surface has been modified in-place.

   **Parameters:**

   :param texture: ``pygame.Surface``
      Surface containing the image to be filtered.

      The Surface must use either a 3-byte or 4-byte pixel format:

      - 3 bytes per pixel: RGB-style surface.
      - 4 bytes per pixel: RGBA-style surface.

      The pixel data must be accessible through ``texture.get_buffer()``.

   :param kernel_size: ``unsigned short int``, optional
      Size of the one-dimensional median-filter kernel.

      Supported values are:

      - ``3``
      - ``5``
      - ``7``

      Larger kernel sizes increase the size of the neighborhood considered
      during median extraction, producing stronger smoothing at the cost
      of additional computation.

      Default is ``3``.

   :param reduce_factor: ``unsigned short int``, optional
      Spatial reduction factor applied to the copied Surface before
      median filtering.

      Supported values are:

      - ``1``: Reduce each dimension by approximately 2.
      - ``2``: Reduce each dimension by approximately 4.
      - ``3``: Reduce each dimension by approximately 8.
      - ``4``: Reduce each dimension by approximately 16.

      The reduced dimensions are calculated as follows::

         reduced_width  = width  >> reduce_factor
         reduced_height = height >> reduce_factor

      A larger reduction factor processes fewer pixels and generally
      improves performance, but removes more spatial detail.

      Default is ``1``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The original ``texture``
      Surface is modified directly.

   **Raises:**

   :raises ValueError:
      If ``kernel_size`` is not one of the supported values: ``3``,
      ``5``, or ``7``.

   :raises ValueError:
      If ``reduce_factor`` is not one of the supported values: ``1``,
      ``2``, ``3``, or ``4``.

   :raises ValueError:
      If the Surface uses a pixel format other than 3 or 4 bytes
      per pixel.

   :raises ValueError:
      If the original Surface pixel buffer cannot be accessed.

   :raises ValueError:
      If the reduced Surface pixel buffer cannot be accessed.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - An independent copy of the original Surface is created before
     filtering.
   - Median filtering is performed on the reduced-resolution copy.
   - The histogram-based implementation is used for median extraction.
   - The histogram implementation operates on 8-bit channel values
     (``uint8``).
   - The filtered reduced image is reconstructed to the original
     dimensions using ``smoothscale()``.
   - The reconstructed pixel data is copied back into the original
     Surface.
   - The original Surface is not modified until the filtering and
     reconstruction stages have completed.
   - No manually allocated temporary pixel buffer is required.
   - ``get_buffer()`` provides direct access to the Surface pixel data.
   - Increasing ``reduce_factor`` can significantly reduce the number
     of pixels processed, making this implementation suitable for
     performance-oriented image processing.
   - Because filtering occurs at reduced resolution, the result is an
     approximation rather than an equivalent replacement for
     full-resolution median filtering.

|

.. py:function:: median_grayscale(surface_, kernel_size_=3)

   Apply an in-place median filter to the grayscale representation of a
   Pygame Surface.

   This function applies a non-linear median-filtering operation to the
   grayscale representation of an RGB image. Median filtering is commonly
   used to reduce impulse noise (such as salt-and-pepper noise) while
   preserving image edges more effectively than conventional averaging
   filters.

   The underlying Cython implementation processes the image as grayscale
   and writes the filtered grayscale result directly into the original
   Surface.

   The computationally intensive filtering operation is delegated to
   ``median_grayscale_inplace_c()``, where the processing is performed
   at C level.

   The operation modifies the input Surface in-place and does not create
   a separate output Surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import median_grayscale

      pygame.init()

      # Load an image and convert it to a compatible pixel format.
      surface = pygame.image.load("image.png").convert()

      # Apply a standard 3x3 median filter.
      median_grayscale(
          surface,
          kernel_size_=3
      )

      # Apply a stronger 5x5 median filter.
      median_grayscale(
          surface,
          kernel_size_=5
      )

      # The original Surface now contains the filtered grayscale image.

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Source and destination Pygame Surface.

      Supports 24-bit and 32-bit surfaces that provide a three-dimensional
      RGB pixel view through ``surface_.get_view('3')``.

      The Surface is modified directly.

   :param kernel_size_: ``unsigned char``, optional
      Odd size of the median-filter kernel.

      The value must be greater than or equal to ``1`` and must be odd.

      Typical values are:

      - ``1``: No effective filtering.
      - ``3``: Small neighborhood.
      - ``5``: Medium neighborhood.
      - ``7``: Larger neighborhood.

      Increasing the kernel size strengthens the noise-removal effect
      but also increases computational cost.

      Default is ``3``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If ``kernel_size_`` is an even number.

   :raises ValueError:
      If the Surface pixel buffer cannot be exposed as a three-dimensional
      RGB memory view through ``get_view('3')``.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - The input RGB image is processed as grayscale.
   - The filtered grayscale result is written directly back into the
     original Surface.
   - Supports 24-bit and 32-bit surfaces compatible with the required
     three-dimensional RGB pixel view.
   - The kernel size must be odd to provide a well-defined central pixel
     in each filtering neighborhood.
   - A kernel size of ``1`` produces no effective median filtering.
   - The actual filtering operation is delegated to
     ``median_grayscale_inplace_c()``.
   - Computationally intensive processing is performed at C level.
   - No separate output Surface is returned or allocated.

|

.. py:function:: posterize(surface_, color_number=8)

   Reduce the number of colors in a Pygame Surface in-place.

   This function decreases the number of unique colors in an image,
   producing a posterization effect by reducing the available color
   variations.

   Posterization is a color-processing technique commonly used to create
   artistic effects, stylized graphics, and images with a limited color
   palette. It can also be useful as a preprocessing step for certain
   image-processing workflows.

   The lower the number of available colors, the more pronounced the
   posterization effect becomes.

   The operation modifies the original Surface directly without creating
   a separate output Surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import posterize

      pygame.init()

      # Load an image and convert it to a compatible pixel format.
      surface = pygame.image.load("background.png").convert()

      # Reduce the image color variations to 8.
      posterize(surface, color_number=8)

      # Apply stronger posterization.
      posterize(surface, color_number=4)

      # The original Surface now contains the posterized image.

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Source and destination Pygame Surface.

      Supports 24-bit and 32-bit surfaces, with or without an alpha
      channel.

      For 32-bit surfaces, the alpha component is disregarded. The
      posterization effect is applied only to the RGB color components.

   :param color_number: ``unsigned char``, optional
      Number of colors used to reduce the image's color variations.

      Must be greater than ``0``.

      Lower values produce a more pronounced posterization effect,
      while higher values preserve more of the original color variations.

      Default is ``8``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the Surface pixel format is not supported by the underlying
      posterization implementation.

   :raises ValueError:
      If ``color_number`` is not greater than ``0``.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - Supports 24-bit and 32-bit surfaces.
   - Works with surfaces with or without an alpha channel.
   - For 32-bit surfaces, the alpha component is disregarded.
   - Only RGB color components are processed.
   - Reduces the number of unique color variations in the image.
   - Smaller ``color_number`` values produce stronger posterization.
   - Useful for artistic effects, stylized graphics, and limited-palette
     image processing.
   - No separate output Surface is returned.

|

.. py:function:: sobel(surface_, threshold=64, greyscale=False)

   Apply Sobel edge detection to a Pygame Surface in-place.

   This function detects image edges by calculating horizontal and vertical
   intensity gradients using the standard 3×3 Sobel convolution operators.

   The Sobel operator identifies regions where image intensity changes
   significantly. The magnitude of the combined horizontal and vertical
   gradients determines the strength of each detected edge. Pixels whose
   gradient magnitude reaches the specified ``threshold`` are retained
   as edges, while weaker responses are suppressed.

   The horizontal and vertical Sobel convolution kernels are::

      Gx = [-1   0   1]
           [-2   0   2]
           [-1   0   1]

      Gy = [-1  -2  -1]
           [ 0   0   0]
           [ 1   2   1]

   This high-level function validates the input Surface, obtains direct
   access to its pixel buffer, creates a temporary copy of the source
   pixels, and delegates the actual edge-detection calculations to the
   optimized low-level ``sobel_1d_c()`` kernel.

   A separate source copy is required because the destination pixels are
   modified during processing. Using the original pixel data as the
   read-only source prevents previously processed pixels from affecting
   neighbouring Sobel calculations.

   Supported pixel formats are 24-bit BGR and 32-bit BGRA surfaces.
   For 32-bit surfaces, the alpha component is preserved by the low-level
   Sobel implementation.

   When ``greyscale=True``, the input is assumed to already contain
   grayscale data. The Sobel calculation then processes only the required
   color channel, reducing computational overhead.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import sobel

      pygame.init()

      # Load an image using a compatible 24-bit pixel format.
      surface = pygame.image.load("background.png").convert()

      # Apply standard Sobel edge detection.
      sobel(
          surface,
          threshold=64,
          greyscale=False
      )

      # Apply a higher threshold to detect stronger edges.
      sobel(
          surface,
          threshold=128
      )

      # Process an image that is already grayscale.
      grayscale_surface = pygame.image.load(
          "grayscale.png"
      ).convert()

      sobel(
          grayscale_surface,
          threshold=64,
          greyscale=True
      )

      # The original surfaces are modified in-place.

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Source and destination Pygame Surface.

      Supports the following pixel formats:

      - 24-bit BGR surfaces (3 bytes per pixel).
      - 32-bit BGRA surfaces (4 bytes per pixel).

      The pixel data must be accessible as a contiguous one-dimensional
      buffer.

      The Surface is modified directly.

   :param threshold: ``unsigned char``, optional
      Edge-detection threshold controlling the sensitivity of the Sobel
      operator.

      Valid values range from ``0`` to ``255`` inclusive.

      Higher threshold values generally produce fewer detected edges
      because only stronger gradient responses are retained.

      Lower threshold values detect weaker intensity transitions and
      therefore produce more visible edges.

      Default is ``64``.

   :param greyscale: ``bint``, optional
      Specifies whether the input image is already grayscale.

      - ``False``: Process the color channels using the standard Sobel
        implementation.
      - ``True``: Assume the input contains grayscale data and process
        only the required color channel to reduce computational cost.

      Default is ``False``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the Surface uses an unsupported pixel format.

   :raises ValueError:
      If the Surface pixel buffer cannot be accessed as a contiguous
      one-dimensional memory buffer.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - Uses the standard 3×3 Sobel convolution operators to calculate
     horizontal and vertical image gradients.
   - Edge strength is determined from the combined horizontal and
     vertical gradient responses.
   - The ``threshold`` parameter controls edge sensitivity.
   - A higher threshold generally produces fewer detected edges.
   - A lower threshold detects weaker intensity transitions.
   - Supports 24-bit BGR and 32-bit BGRA pixel formats.
   - The alpha component is preserved for 32-bit surfaces.
   - A temporary copy of the source pixel data is used during convolution
     to prevent destination modifications from affecting neighbouring
     calculations.
   - When ``greyscale=True``, only the required color channel is processed,
     improving performance for grayscale images.
   - The actual edge-detection calculations are delegated to the
     optimized low-level ``sobel_1d_c()`` kernel.
   - No separate output Surface is returned.

|

.. py:function:: sobel_1d(w, h, bgr_array, bytesize, tmp_array=None, threshold=64, has_alpha=False, greyscale=False)

   Apply Sobel edge detection to a one-dimensional BGR/BGRA image buffer
   in-place.

   This function applies the Sobel edge-detection operator directly to a
   one-dimensional, C-contiguous ``uint8`` pixel buffer.

   The Sobel operator calculates horizontal and vertical image gradients
   to identify areas where pixel intensity changes significantly. The
   resulting gradient magnitude is compared against ``threshold`` to
   determine which pixels are considered edges.

   The horizontal and vertical Sobel convolution kernels are::

      Gx = [-1   0   1]
           [-2   0   2]
           [-1   0   1]

      Gy = [-1  -2  -1]
           [ 0   0   0]
           [ 1   2   1]

   The filtering operation modifies ``bgr_array`` directly. Since the
   destination buffer is modified during convolution, a separate stable
   source buffer is required to preserve the original neighbouring pixel
   values throughout processing.

   If ``tmp_array`` is not supplied, the function automatically creates
   an internal C-contiguous copy of ``bgr_array``. If a temporary buffer
   is supplied, it is used directly as the read-only source for the
   Sobel calculations.

   The temporary buffer can be provided by any compatible Python object
   supporting the buffer protocol, including NumPy arrays and Pygame
   ``BufferProxy`` objects, provided that they expose the required
   one-dimensional, C-contiguous ``uint8`` buffer.

   Two pixel formats are supported:

   - 24-bit BGR: ``bytesize=3``.
   - 32-bit BGRA: ``bytesize=4``.

   When ``has_alpha=True``, the image is interpreted as BGRA and the
   alpha component is preserved by the low-level Sobel implementation.

   When ``greyscale=True``, the input is assumed to already contain
   grayscale data. Only the required color channel is processed,
   reducing the computational cost.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader import sobel_1d

      # Image dimensions.
      width = 800
      height = 600
      bytesize = 3

      # Create a contiguous one-dimensional BGR image buffer.
      image = np.zeros(
          width * height * bytesize,
          dtype=np.uint8
      )

      # Apply Sobel edge detection.
      sobel_1d(
          width,
          height,
          image,
          bytesize,
          threshold=64
      )

      # Apply Sobel using an explicitly supplied source buffer.
      source = image.copy()

      sobel_1d(
          width,
          height,
          image,
          bytesize,
          tmp_array=source,
          threshold=100
      )

      # The image buffer is modified in-place.

   **Parameters:**

   :param w: ``Py_ssize_t``
      Image width in pixels.

      Must be greater than zero.

   :param h: ``Py_ssize_t``
      Image height in pixels.

      Must be greater than zero.

   :param bgr_array: ``unsigned char[::1]``
      One-dimensional, C-contiguous ``uint8`` pixel buffer containing
      the image data in BGR or BGRA format.

      The buffer is modified directly by the Sobel filtering operation.

   :param bytesize: ``unsigned char``
      Number of bytes per pixel.

      Supported values are:

      - ``3``: 24-bit BGR.
      - ``4``: 32-bit BGRA.

   :param tmp_array: buffer object, optional
      Temporary source buffer used during Sobel processing.

      The object must expose a compatible writable, one-dimensional,
      C-contiguous ``uint8`` buffer containing exactly the same number
      of bytes as ``bgr_array``.

      Compatible objects may include NumPy arrays and Pygame
      ``BufferProxy`` instances, provided they satisfy the required
      buffer protocol.

      If omitted, an internal copy of ``bgr_array`` is created
      automatically.

      Default is ``None``.

   :param threshold: ``unsigned char``, optional
      Sobel gradient threshold controlling edge-detection sensitivity.

      Valid values range from ``0`` to ``255`` inclusive.

      Higher values generally detect fewer edges because only stronger
      gradient responses are retained.

      Lower values detect weaker intensity transitions.

      Default is ``64``.

   :param has_alpha: ``bint``, optional
      Specifies whether the input buffer contains an alpha component.

      - ``False``: Interpret the buffer as 24-bit BGR.
      - ``True``: Interpret the buffer as 32-bit BGRA and preserve the
        alpha component.

      When ``True``, ``bytesize`` must be ``4``.

      Default is ``False``.

   :param greyscale: ``bint``, optional
      Specifies whether the input image is already grayscale.

      - ``False``: Process the image using the standard color-buffer
        Sobel implementation.
      - ``True``: Assume grayscale input and process only the required
        color channel to improve performance.

      Default is ``False``.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``bgr_array`` is
      modified directly.

   **Raises:**

   :raises TypeError:
      If ``tmp_array`` does not expose a compatible buffer or cannot be
      assigned to the required C-contiguous ``uint8`` memoryview.

   :raises ValueError:
      If ``w`` or ``h`` is less than ``1``.

   :raises ValueError:
      If ``bytesize`` is neither ``3`` nor ``4``.

   :raises ValueError:
      If ``has_alpha=True`` is specified with a pixel size other than
      ``4`` bytes.

   :raises ValueError:
      If the source buffer size does not match the expected image size::

         w * h * bytesize

   **Notes:**

   - The operation modifies ``bgr_array`` in-place.
   - The input buffer must be one-dimensional and C-contiguous.
   - Pixel components are interpreted in BGR or BGRA order.
   - A separate source buffer is required to prevent destination
     modifications from contaminating neighbouring Sobel calculations.
   - If ``tmp_array`` is omitted, an internal copy of the input buffer
     is created.
   - Supplying ``tmp_array`` allows the caller to control the source
     buffer and potentially reuse an existing compatible allocation.
   - The temporary source buffer must contain exactly
     ``w * h * bytesize`` bytes.
   - Supports 24-bit BGR and 32-bit BGRA pixel formats.
   - When ``has_alpha=True``, the alpha component is preserved.
   - When ``greyscale=True``, only one color channel is processed,
     reducing computational overhead.
   - The ``threshold`` parameter controls the sensitivity of edge
     detection.
   - No separate output image buffer is returned.

|

.. py:function:: sobel_fast(surface_, threshold=64, factor=2, greyscale=False)

   Apply fast Sobel edge detection to a Pygame Surface using reduced
   spatial resolution.

   This function accelerates Sobel edge detection by reducing the
   resolution of the input image before applying the Sobel convolution.
   The processed image is then scaled back to the original dimensions.

   The source Surface is not modified. Instead, the function creates
   and returns a new Surface containing the edge-detection result.

   The Sobel convolution is performed directly on the reduced-resolution
   pixel buffer using the optimized, GIL-free ``sobel_1d_c()`` kernel.

   Reducing the image dimensions significantly decreases the number
   of pixels processed by the convolution. For example:

   - ``factor=1``: Full-resolution processing.
   - ``factor=2``: Approximately four times fewer pixels.
   - ``factor=4``: Approximately sixteen times fewer pixels.

   **Processing Pipeline:**

   .. code-block:: text

      Original Surface
             |
             v
      Downscaled Surface
             |
             v
      Reduced Pixel Buffer
             |
             v
         sobel_1d_c()
             |
             v
       Edge Detection
             |
             v
      Upscaled Result
             |
             v
      New Surface at Original Dimensions

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import sobel_fast

      pygame.init()

      # Load the source image.
      surface = pygame.image.load("background.png").convert()

      # Apply fast Sobel edge detection.
      edge_surface = sobel_fast(
          surface,
          threshold=64,
          factor=2
      )

      # Apply stronger edge detection with a higher threshold.
      edge_surface = sobel_fast(
          surface,
          threshold=128,
          factor=2
      )

      # Use a larger reduction factor for faster processing.
      edge_surface = sobel_fast(
          surface,
          threshold=64,
          factor=4
      )

      # Process an image that is already grayscale.
      grayscale_edges = sobel_fast(
          surface,
          threshold=64,
          factor=2,
          greyscale=True
      )

      # The original Surface remains unchanged.
      # edge_surface contains the processed result.

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Source Pygame Surface to process.

      The original Surface is not modified. A new Surface containing
      the Sobel edge-detection result is returned.

      The input must use a pixel format supported by the underlying
      Sobel implementation.

   :param threshold: ``unsigned char``, optional
      Sobel gradient threshold controlling edge-detection sensitivity.

      Valid values range from ``0`` to ``255`` inclusive.

      Pixels with gradient magnitudes below the threshold are suppressed
      and set to zero. Pixels meeting or exceeding the threshold retain
      their calculated gradient magnitude.

      Higher values generally produce fewer detected edges, while lower
      values detect weaker intensity transitions.

      Default is ``64``.

   :param factor: ``unsigned char``, optional
      Spatial resolution reduction factor applied before Sobel filtering.

      Must be greater than zero.

      Typical values are:

      - ``1``: Process at full resolution.
      - ``2``: Reduce width and height by approximately half.
      - ``4``: Reduce width and height by approximately one quarter.

      Larger values reduce the number of pixels processed and generally
      improve performance, but can remove fine image details.

      Default is ``2``.

   :param greyscale: ``bint``, optional
      Specifies whether the source image is already grayscale.

      - ``False``: Process the image using the standard color-buffer
        Sobel implementation.
      - ``True``: Process only the required color channel, reducing
        computational overhead for grayscale images.

      Default is ``False``.

   **Returns:**

   :rtype: ``pygame.Surface``

      Returns a new Pygame Surface containing the Sobel edge-detection
      result.

      The returned Surface has the same dimensions and pixel format
      as the input Surface.

      The original ``surface_`` remains unchanged.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the source Surface dimensions are invalid.

   :raises ValueError:
      If ``factor`` is not greater than zero.

   :raises ValueError:
      If the Surface uses an unsupported pixel format.

   **Notes:**

   - The original Pygame Surface is not modified.
   - A new Surface containing the processed image is returned.
   - The source image is downscaled before Sobel convolution.
   - The Sobel operation is performed on the reduced-resolution pixel
     buffer.
   - The optimized ``sobel_1d_c()`` kernel performs the edge-detection
     calculations without holding the Python GIL.
   - The processed image is upscaled to the original dimensions.
   - ``factor=1`` disables spatial reduction and processes the image
     at full resolution.
   - A factor of ``2`` reduces the approximate number of processed
     pixels by four.
   - A factor of ``4`` reduces the approximate number of processed
     pixels by sixteen.
   - Increasing ``factor`` generally improves performance but reduces
     spatial detail and edge precision.
   - The ``threshold`` parameter determines which gradient responses
     are retained as edges.
   - When ``greyscale=True``, only one color channel is processed.
   - Particularly useful for fast edge detection on large images
     where full-resolution Sobel processing would be more expensive.

|

.. py:function:: invert(surface_)

   Apply an in-place color inversion to a Pygame Surface.

   This function inverts the color values of every pixel, producing a
   photographic negative effect.

   Each color channel is inverted independently using the following
   formula::

      channel = 255 - channel

   In RGB color space, this produces the following transformations::

      Red       (255,   0,   0) -> (  0, 255, 255)
      White     (255, 255, 255) -> (  0,   0,   0)
      Black     (  0,   0,   0) -> (255, 255, 255)

   The operation is performed directly on the Surface pixel memory.
   No additional output Surface is created.

   The function supports 24-bit RGB and 32-bit RGBA surfaces. For
   surfaces containing an alpha channel, alpha preservation depends
   on the underlying low-level implementation.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader import invert

      pygame.init()

      # Load an image using a compatible pixel format.
      surface = pygame.image.load("background.png").convert()

      # Apply color inversion in-place.
      invert(surface)

      # The original Surface now contains the photographic negative.

      # Invert a 32-bit image.
      surface_alpha = pygame.image.load(
          "image_with_alpha.png"
      ).convert_alpha()

      invert(surface_alpha)

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Input Pygame Surface containing the pixel data to be inverted.

      Supports the following pixel formats:

      - 24-bit RGB surfaces (3 bytes per pixel).
      - 32-bit RGBA surfaces (4 bytes per pixel).

      The Surface is modified directly.

   **Returns:**

   :rtype: ``None``

      The function does not return a value. The input ``surface_`` is
      modified in-place.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not an instance of ``pygame.Surface``.

   :raises ValueError:
      If the Surface uses an unsupported pixel format or its pixel
      buffer cannot be accessed by the underlying implementation.

   **Notes:**

   - The operation modifies the original Pygame Surface in-place.
   - Each RGB color component is inverted independently using
     ``255 - channel``.
   - Supports 24-bit RGB and 32-bit RGBA surfaces.
   - For 32-bit surfaces, alpha preservation depends on the underlying
     low-level implementation.
   - No separate output Surface is created.
   - The operation produces a photographic negative effect.
   - Useful for image manipulation, visual effects, and real-time
     color transformations.


|

.. py:function:: invert_copy(surface_)

   Create and return a new inverted copy of a Pygame surface without modifying the
   original surface.

   This function applies a negative-image effect by inverting each RGB color
   channel independently. The inversion is calculated using:

   .. math::

      channel_{new} = 255 - channel_{original}

   Each pixel is transformed by subtracting its red, green, and blue components
   from 255. This produces the complementary color of the original pixel.

   Examples of the inversion operation:

   - ``(255, 0, 0)`` -> ``(0, 255, 255)``
   - ``(255, 255, 255)`` -> ``(0, 0, 0)``
   - ``(0, 0, 0)`` -> ``(255, 255, 255)``

   The function is compatible with 24-bit RGB and 32-bit RGBA Pygame surfaces.
   Unlike :func:`invert`, which modifies the input surface directly,
   ``invert_copy`` creates a separate surface containing the processed pixels.
   The original surface remains unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import invert_copy

      pygame.init()

      surface = pygame.image.load("image.png").convert()
      inverted_surface = invert_copy(surface)

      # The original surface remains unchanged.
      screen = pygame.display.set_mode(surface.get_size())
      screen.blit(inverted_surface, (0, 0))

      pygame.display.flip()

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Input surface containing the pixel data to invert.
      Compatible with 24-bit RGB and 32-bit RGBA surfaces.

   **Returns:**

   :rtype: ``pygame.Surface``

       A new Pygame surface containing the inverted RGB pixel data.
       The input surface is not modified.

   **Raises:**

   :raises TypeError: If the input is not a valid Pygame surface.
   :raises ValueError: If the surface format is not supported.

   **Notes:**

   - The inversion is applied independently to the red, green, and blue channels.
   - The operation produces a photographic negative effect.
   - A new surface is returned, making this function suitable when the original
     image must be preserved.
   - Compatible with 24-bit RGB and 32-bit RGBA surfaces.

|

.. py:function:: invert3d(rgb_array)

   Invert the RGB color channels of a three-dimensional image array in-place.

   This function applies a negative-image effect by subtracting each RGB channel
   value from 255:

   .. math::

      channel_{new} = 255 - channel_{original}

   The input array must have the shape ``(width, height, channels)``, where
   ``channels`` must be either 3 (RGB) or 4 (RGBA). Each pixel is processed
   directly in the original array, without creating a separate output buffer.

   For RGBA arrays, the RGB components are inverted while the alpha component
   is not modified.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import invert3d

      # Create a 3D RGB image array.
      rgb_array = np.array(
          [
              [[255, 0, 0], [0, 255, 0]],
              [[0, 0, 255], [255, 255, 255]]
          ],
          dtype=np.uint8
      )

      # Invert the RGB channels in-place.
      invert3d(rgb_array)

   **Parameters:**

   :param rgb_array: ``unsigned char[:, :, :]``
      Three-dimensional image buffer containing 8-bit RGB or RGBA pixel data.
      Expected shape is ``(width, height, channels)``, with 3 or 4 channels.

   **Returns:**

   :rtype: ``void``

   This function does not return a value. The input array is modified directly.

   **Raises:**

   :raises ValueError: If the array does not contain exactly 3 or 4 channels.

   **Notes:**

   - The operation is performed in-place; the original pixel data is overwritten.
   - RGB channels are inverted independently using ``255 - channel``.
   - For RGBA arrays, the alpha channel is preserved.
   - The input must use 8-bit unsigned integer values (``numpy.uint8``).
   - No additional output image array is created.

|

.. py:function:: invert1d(rgb_array, format_32=False)

   Invert the RGB color components of a packed one-dimensional pixel buffer
   in-place, producing a negative-image effect.

   This function processes a contiguous 1D buffer containing 8-bit unsigned
   integer pixel data. It supports both 24-bit (3 bytes per pixel) and
   32-bit (4 bytes per pixel) formats.

   Each of the first three color components of every pixel is inverted using:

   .. math::

      channel_{new} = 255 - channel_{original}

   The function works with RGB and RGBA data, as well as equivalent packed
   formats such as BGR and BGRA, because it operates on the first three
   components without depending on their channel ordering.

   For 32-bit buffers, the fourth component (alpha) is preserved.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import invert1d

      # Invert a 24-bit RGB surface.
      image = pygame.image.load("image.png").convert()
      invert1d(image.get_buffer(), False)

      # Invert a 32-bit RGBA surface.
      image_alpha = pygame.image.load("image.png").convert_alpha()
      invert1d(image_alpha.get_buffer(), True)

   **Parameters:**

   :param rgb_array: ``unsigned char[::1]``
      Contiguous one-dimensional buffer containing packed 8-bit pixel data.
      Each pixel must occupy either 3 or 4 bytes, depending on ``format_32``.

   :param format_32: ``bool``, optional
      Selects the pixel format. Defaults to ``False``.

      - ``False``: 24-bit RGB/BGR format (3 bytes per pixel).
      - ``True``: 32-bit RGBA/BGRA format (4 bytes per pixel).

   **Returns:**

   :rtype: ``void``

   This function does not return a value. The input buffer is modified directly.

   **Raises:**

   No explicit exceptions are documented for this function.

   **Notes:**

   - The operation is performed in-place; the original buffer is overwritten.
   - Only the first three components of each pixel are inverted.
   - For 32-bit buffers, the alpha component is preserved.
   - The function supports RGB, BGR, RGBA, and BGRA packed layouts.
   - The input buffer must be contiguous and contain 8-bit unsigned integer data.
   - Example color transformations:

     - ``(255, 0, 0)`` -> ``(0, 255, 255)``
     - ``(255, 255, 255)`` -> ``(0, 0, 0)``
     - ``(0, 0, 0)`` -> ``(255, 255, 255)``

|

.. py:function:: invert1d_cp(rgb_array, format_32)

   Create and return an inverted copy of a packed one-dimensional RGB(A) or
   BGR(A) pixel buffer without modifying the source buffer.

   This function processes a contiguous one-dimensional buffer containing
   8-bit unsigned integer pixel data. It supports both 24-bit formats
   (3 bytes per pixel) and 32-bit formats (4 bytes per pixel).

   Each of the first three color components of every pixel is inverted using:

   .. math::

      channel_{new} = 255 - channel_{original}

   The function supports RGB, BGR, RGBA, and BGRA layouts because the inversion
   is applied to the first three components of each pixel, independently of
   their channel ordering.

   For 32-bit buffers, the fourth component (alpha) is copied unchanged to
   the output buffer.

   Unlike :func:`invert1d`, which modifies the input buffer directly,
   ``invert1d_cp`` allocates and returns a new NumPy array. The original
   pixel data remains unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import invert1d_cp

      # Invert a 24-bit RGB surface.
      image = pygame.image.load("image.png").convert()
      width, height = image.get_size()

      buffer = invert1d_cp(image.get_buffer(), False)

      inverted_image = pygame.image.frombuffer(
          buffer, (width, height), "RGB"
      )

      # Invert a 32-bit RGBA surface.
      image_alpha = pygame.image.load("image.png").convert_alpha()
      width, height = image_alpha.get_size()

      buffer_alpha = invert1d_cp(image_alpha.get_buffer(), True)

      inverted_image_alpha = pygame.image.frombuffer(
          buffer_alpha, (width, height), "RGBA"
      )

   **Parameters:**

   :param rgb_array: ``const unsigned char[::1]``
      Contiguous one-dimensional buffer containing packed 8-bit pixel data.
      The source buffer is read-only and is not modified.

   :param format_32: ``bool``
      Selects the pixel format:

      - ``False``: 24-bit RGB/BGR format (3 bytes per pixel).
      - ``True``: 32-bit RGBA/BGRA format (4 bytes per pixel).

   **Returns:**

   :rtype: ``numpy.ndarray[np.uint8]``

   A newly allocated, contiguous, one-dimensional NumPy array containing the
   inverted pixel data. For 32-bit formats, the alpha component is preserved.

   **Raises:**

   No explicit exceptions are documented for this function.

   **Notes:**

   - The source buffer is never modified.
   - Only the first three components of each pixel are inverted.
   - The alpha component is preserved for 32-bit buffers.
   - The returned array has dtype ``numpy.uint8`` and is contiguous.
   - Supported packed formats are RGB, BGR, RGBA, and BGRA.
   - The function is useful when the original pixel buffer must remain intact
     or when a separate processed buffer is required.

|

.. py:function:: hsl_effect(surface_, shift)

   Apply an in-place hue rotation to a Pygame surface using the HSL
   (Hue, Saturation, Lightness) color model.

   This function modifies the surface pixel buffer directly. Each
   non-achromatic pixel is converted from RGB to HSL, its hue component is
   adjusted by the requested normalized shift, and the resulting color is
   converted back to RGB.

   The hue shift is added directly to the normalized HSL hue value, where
   one complete rotation corresponds to 360 degrees:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The operation is performed in-place without allocating a destination
   image or copying the original pixel buffer.

   Both 24-bit RGB and 32-bit RGBA surfaces are supported. For 32-bit
   surfaces, the alpha component is preserved unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import hsl_effect

      pygame.init()

      surface = pygame.image.load("image.png").convert_alpha()

      # Rotate the hue by 180 degrees.
      hsl_effect(surface, 0.5)

      screen = pygame.display.set_mode(surface.get_size())
      screen.blit(surface, (0, 0))
      pygame.display.flip()

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.25``: 90 degrees.
   - ``0.5``:  180 degrees.
   - ``0.75``: 270 degrees.
   - ``1.0``:  360 degrees (full rotation).

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Pygame surface whose pixel buffer is modified in-place.
      The surface must expose a compatible three-dimensional pixel view
      through ``Surface.get_view("3")``.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added to the pixel's normalized HSL hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   **Returns:**

   :rtype: ``None``

   No value is returned. The input surface is modified directly.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.
   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If the surface pixel buffer cannot be exposed as a
      compatible three-dimensional RGB/RGBA memoryview.

   **Notes:**

   - The operation is performed in-place; the original surface is overwritten.
   - No intermediate image copy or destination surface is allocated.
   - Pixels satisfying ``R == G == B`` are skipped because they are
     achromatic and have zero HSL saturation. Changing their hue has no
     visible effect.
   - A zero hue shift is handled immediately without accessing the pixel buffer.
   - For 32-bit surfaces, the alpha channel is preserved unchanged.
   - Both 24-bit RGB and 32-bit RGBA surfaces are supported.
   - For best performance, use surfaces created or converted with
     ``Surface.convert()`` or ``Surface.convert_alpha()``.

|

.. py:function:: hsl3d(rgb_array, shift)

   Apply an in-place hue rotation to a three-dimensional RGB/RGBA image array
   using the HSL (Hue, Saturation, Lightness) color model.

   This function modifies the input array directly. Each non-achromatic pixel
   is converted from RGB to HSL, its hue component is adjusted by the requested
   normalized shift, and the resulting color is converted back to RGB.

   The hue rotation is calculated by adding ``shift`` to the normalized HSL
   hue component:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The input array must have the shape ``(width, height, channels)``, with
   either three or four channels:

   - ``(width, height, 3)``: RGB/BGR.
   - ``(width, height, 4)``: RGBA/BGRA.

   Both contiguous and non-contiguous memory layouts are supported. The
   underlying C-level implementation uses the memoryview stride information
   to access pixel components correctly without creating an intermediate copy.

   The actual pixel transformation is delegated to ``hsl_c()``.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import hsl3d

      # Create a three-dimensional RGB image array.
      rgb_array = np.zeros((320, 240, 3), dtype=np.uint8)

      # Apply a 180-degree hue rotation in-place.
      hsl3d(rgb_array, 0.5)

      # Apply a 90-degree hue rotation.
      hsl3d(rgb_array, 0.25)

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.25``: 90 degrees.
   - ``0.5``:  180 degrees.
   - ``0.75``: 270 degrees.
   - ``1.0``:  360 degrees (full rotation).

   **Parameters:**

   :param rgb_array: ``unsigned char[:, :, :]``
      Three-dimensional 8-bit unsigned integer image array with shape
      ``(width, height, channels)``.

      The array must contain exactly 3 or 4 channels:

      - 3 channels: RGB/BGR color data.
      - 4 channels: RGBA/BGRA color data, with the fourth channel treated
        as alpha and preserved unchanged.

      Both contiguous and non-contiguous arrays are supported.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added directly to the normalized HSL hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   **Returns:**

   :rtype: ``void``

   No value is returned. The input array is modified directly.

   **Raises:**

   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If the third dimension of the array does not contain
      exactly 3 or 4 channels.

   **Notes:**

   - The operation is performed in-place; the original array is overwritten.
   - No intermediate image copy or destination array is created.
   - Pixels satisfying ``R == G == B`` are skipped because they are
     achromatic and have zero HSL saturation. This includes black, white,
     and all intermediate gray values.
   - For four-channel arrays, the alpha component is preserved unchanged.
   - A zero hue shift is handled immediately without accessing or processing
     the pixel buffer.
   - Both contiguous and non-contiguous memory layouts are supported through
     memoryview stride information.
   - The function is declared ``nogil``, allowing the C-level pixel processing
     to run without holding the Python Global Interpreter Lock (GIL).

|

.. py:function:: hsl1d(bgr_array, shift, bytesize, has_alpha=False)

   Apply an in-place hue rotation to a packed one-dimensional RGB/BGR or
   RGBA/BGRA pixel buffer using the HSL (Hue, Saturation, Lightness) color
   model.

   This function processes a contiguous one-dimensional buffer containing
   packed 8-bit pixel data. Each non-achromatic pixel is converted from RGB
   to HSL, its hue component is adjusted by the requested normalized shift,
   and the resulting color is converted back to RGB.

   The hue rotation is calculated by adding ``shift`` to the normalized
   HSL hue component:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The pixel format is determined by ``bytesize``:

   - ``bytesize = 3``: 24-bit RGB/BGR (3 bytes per pixel).
   - ``bytesize = 4``: 32-bit RGBA/BGRA (4 bytes per pixel).

   For four-byte pixels, the fourth byte is treated as the alpha component
   when ``has_alpha=True`` and is preserved unchanged.

   The actual pixel transformation is delegated to ``hsl1d_c()``.
   The input buffer is modified directly, without allocating a destination
   buffer.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import hsl1d

      # Load a 24-bit RGB surface.
      image = pygame.image.load("image.png").convert()

      # Obtain the packed pixel buffer.
      buffer = image.get_buffer()

      # Apply a 180-degree hue rotation in-place.
      hsl1d(buffer, 0.5, 3, False)

      # Load a 32-bit RGBA surface.
      image_alpha = pygame.image.load("image.png").convert_alpha()
      buffer_alpha = image_alpha.get_buffer()

      # Apply a 90-degree hue rotation, preserving alpha.
      hsl1d(buffer_alpha, 0.25, 4, True)

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.25``: 90 degrees.
   - ``0.5``:  180 degrees.
   - ``0.75``: 270 degrees.
   - ``1.0``:  360 degrees (full rotation).

   **Parameters:**

   :param bgr_array: ``unsigned char[::1]``
      One-dimensional C-contiguous buffer containing packed 8-bit RGB/BGR
      or RGBA/BGRA pixel data. The first three bytes of each pixel contain
      the color components. The fourth byte, when present, is preserved
      as alpha when ``has_alpha=True``.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added directly to the normalized HSL hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   :param bytesize: ``unsigned char``
      Number of bytes per pixel:

      - ``3``: 24-bit RGB/BGR format.
      - ``4``: 32-bit RGBA/BGRA format.

      Only values ``3`` and ``4`` are supported.

   :param has_alpha: ``bool``, optional
      Indicates whether the fourth byte of each pixel represents an alpha
      channel. Defaults to ``False``.

      - ``False``: No alpha channel.
      - ``True``: Alpha channel present and preserved unchanged.

   **Returns:**

   :rtype: ``void``

   No value is returned. The input buffer is modified directly.

   **Raises:**

   :raises ValueError: If ``bytesize`` is not ``3`` or ``4``.
   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If the buffer length is not an exact multiple of
      ``bytesize``.

   **Notes:**

   - The operation is performed in-place; the original buffer is overwritten.
   - No destination buffer or intermediate image is allocated.
   - Pixels satisfying ``R == G == B`` are skipped because they are
     achromatic and have zero HSL saturation.
   - A zero hue shift is handled immediately without processing the buffer.
   - For four-byte pixels, the alpha component is preserved when
     ``has_alpha=True``.
   - The actual pixel transformation is performed by ``hsl1d_c()``.
   - The function is declared ``nogil``, allowing the C-level processing
     to run without holding the Python Global Interpreter Lock (GIL).

|

.. py:function:: hsl1d_cp(bgr_array, shift, bytesize, has_alpha=False)

   Create and return a hue-rotated copy of a packed one-dimensional RGB/BGR
   or RGBA/BGRA pixel buffer using the HSL (Hue, Saturation, Lightness)
   color model.

   This function processes a contiguous one-dimensional buffer containing
   packed 8-bit pixel data. Each non-achromatic pixel is converted from RGB
   to HSL, its hue component is adjusted by the requested normalized shift,
   and the resulting color is converted back to RGB.

   The hue rotation is calculated by adding ``shift`` to the normalized
   HSL hue component:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The function supports both 24-bit (3 bytes per pixel) and 32-bit
   (4 bytes per pixel) formats. When ``has_alpha=True``, the fourth byte
   of each pixel is treated as the alpha component and copied unchanged.

   Unlike :func:`hsl1d`, which modifies the input buffer directly,
   ``hsl1d_cp`` preserves the source buffer and returns a newly allocated
   NumPy array containing the processed pixel data.

   The destination array is allocated by NumPy and passed to
   ``hsl1d_cp_c()`` for in-place processing. No additional output copy
   is required.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import hsl1d_cp

      # Load a 24-bit RGB surface.
      image = pygame.image.load("image.png").convert()
      width, height = image.get_size()

      # Create a hue-rotated copy (180 degrees).
      buffer = hsl1d_cp(
          image.get_buffer(),
          0.5,
          3,
          False
      )

      inverted_image = pygame.image.frombuffer(
          buffer, (width, height), "RGB"
      )

      # The original image remains unchanged.

      # Process a 32-bit RGBA surface.
      image_alpha = pygame.image.load("image.png").convert_alpha()
      width, height = image_alpha.get_size()

      buffer_alpha = hsl1d_cp(
          image_alpha.get_buffer(),
          0.25,
          4,
          True
      )

      rotated_image = pygame.image.frombuffer(
          buffer_alpha, (width, height), "RGBA"
      )

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.25``: 90 degrees.
   - ``0.5``:  180 degrees.
   - ``0.75``: 270 degrees.
   - ``1.0``:  360 degrees (full rotation).

   **Parameters:**

   :param bgr_array: ``const unsigned char[::1]``
      One-dimensional C-contiguous buffer containing packed 8-bit RGB/BGR
      or RGBA/BGRA pixel data. The buffer must contain complete pixels
      according to ``bytesize``. The source buffer is never modified.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added directly to the normalized HSL hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   :param bytesize: ``unsigned char``
      Number of bytes per pixel:

      - ``3``: 24-bit BGR/RGB format.
      - ``4``: 32-bit BGRA/RGBA format.

      Only values ``3`` and ``4`` are supported.

   :param has_alpha: ``bool``, optional
      Indicates whether the buffer contains an alpha channel.
      Defaults to ``False``.

      - ``False``: 3-byte pixel format.
      - ``True``: 4-byte pixel format; the fourth byte is preserved unchanged.

   **Returns:**

   :rtype: ``numpy.ndarray[np.uint8]``

   A newly allocated, one-dimensional, C-contiguous NumPy array containing
   the hue-rotated pixel data. The original input buffer remains unchanged.

   **Raises:**

   :raises ValueError: If ``bytesize`` is not ``3`` or ``4``.
   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If the input buffer length is not divisible by
      ``bytesize``.

   **Notes:**

   - The source buffer is never modified.
   - The returned array is newly allocated by NumPy and is C-contiguous.
   - Pixels satisfying ``R == G == B`` are copied unchanged because they
     are achromatic and have zero HSL saturation.
   - When ``has_alpha=True``, the fourth byte of each pixel is preserved.
   - If ``shift`` is ``0.0``, the function returns a copy of the input
     without performing HSL conversion.
   - The actual pixel transformation is delegated to ``hsl1d_cp_c()``.
   - No additional output copy is required after the C-level processing.

|

.. py:function:: hsv_effect(surface_, shift)

   Apply an in-place hue rotation to a Pygame surface using the HSV
   (Hue, Saturation, Value) color model.

   This function modifies the surface pixel buffer directly by rotating
   the hue component of its pixels according to the specified normalized
   shift. The operation changes the colors while preserving their
   saturation and value components.

   The hue rotation is applied in the HSV color space, where one complete
   rotation corresponds to 360 degrees:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The ``shift`` parameter must be in the range ``[0.0, 1.0]``:

   - ``0.0``: No hue rotation.
   - ``0.2``: 72-degree rotation.
   - ``0.5``: 180-degree rotation.
   - ``0.75``: 270-degree rotation.
   - ``1.0``: Full 360-degree rotation.

   The function supports 24-bit and 32-bit Pygame surfaces, with or without
   an alpha channel. When an alpha channel is present, it should remain
   unaffected by the hue transformation.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import hsv_effect

      pygame.init()

      surface = pygame.image.load("../Assets/px.png").convert_alpha()

      # Rotate the hue by 72 degrees.
      hsv_effect(surface, 0.2)

      screen = pygame.display.set_mode(surface.get_size())
      screen.blit(surface, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param surface_: ``pygame.Surface``
      Pygame surface whose pixel colors are modified in-place.
      Compatible with 24-bit and 32-bit color formats, with or without
      an alpha channel.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value specifies the amount added to the normalized HSV hue.
      A value of ``1.0`` represents a complete 360-degree rotation.

   **Returns:**

   :rtype: ``None``

   No value is returned. The input surface is modified directly.

   **Raises:**

   No explicit exceptions are documented for this function.

   **Notes:**

   - The operation is performed in-place; the original surface is overwritten.
   - Hue rotation is performed using the HSV color model.
   - Saturation and value are retained during the hue transformation.
   - Both 24-bit and 32-bit Pygame surfaces are supported.
   - Surfaces with or without an alpha channel are supported.
   - A hue shift of ``0.0`` produces no color rotation.
   - A hue shift of ``1.0`` represents a complete rotation and returns
     the hue to its original position.

|

.. py:function:: hsv3d(rgb_array, shift)

   Apply an in-place hue rotation to a three-dimensional RGB/RGBA image array
   using the HSV (Hue, Saturation, Value) color model.

   This function modifies the input array directly. Each non-achromatic pixel
   is converted from RGB to HSV, its hue component is adjusted by the requested
   normalized shift, and the resulting HSV color is converted back to RGB.

   The hue rotation is calculated by adding ``shift`` to the normalized HSV
   hue component:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The input array must have the shape ``(width, height, channels)``, with
   exactly three or four channels:

   - ``(width, height, 3)``: RGB/BGR.
   - ``(width, height, 4)``: RGBA/BGRA.

   Both contiguous and non-contiguous memory layouts are supported. The
   underlying C-level implementation uses memoryview strides and pointer
   arithmetic to access pixel data without creating an intermediate copy.

   The actual pixel processing is delegated to ``hsv3d_c()``, which processes
   independent rows in parallel using OpenMP ``prange()``.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import hsv3d

      # Create a three-dimensional RGB image array.
      rgb_array = np.zeros((320, 240, 3), dtype=np.uint8)

      # Apply a 72-degree hue rotation in-place.
      hsv3d(rgb_array, 0.2)

      # Apply a 180-degree hue rotation.
      hsv3d(rgb_array, 0.5)

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.2``:  72 degrees.
   - ``0.5``: 180 degrees.
   - ``1.0``: 360 degrees (full rotation).

   **Parameters:**

   :param rgb_array: ``unsigned char[:, :, :]``
      Three-dimensional 8-bit unsigned integer image array with shape
      ``(width, height, channels)``.

      The third dimension must contain exactly 3 or 4 channels:

      - 3 channels: RGB/BGR color data.
      - 4 channels: RGBA/BGRA color data, with the fourth channel treated
        as alpha and preserved unchanged.

      Both contiguous and non-contiguous arrays are supported.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added directly to the normalized HSV hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   **Returns:**

   :rtype: ``void``

   No value is returned. The input array is modified directly.

   **Raises:**

   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If the input array does not contain exactly 3 or
      4 channels.

   **Notes:**

   - The operation is performed in-place; the original array is overwritten.
   - No destination array or intermediate image copy is allocated.
   - Pixels satisfying ``R == G == B`` are skipped because they are
     achromatic and have zero HSV saturation. This includes black, white,
     and intermediate gray pixels.
   - For four-channel arrays, the alpha component is preserved unchanged.
   - Both contiguous and non-contiguous memory layouts are supported through
     memoryview strides and pointer arithmetic.
   - The actual pixel processing is delegated to ``hsv3d_c()``.
   - Independent rows are processed in parallel using OpenMP ``prange()``,
     allowing the implementation to take advantage of multiple CPU cores.
   - The function is declared ``nogil``, allowing the C-level processing
     to run without holding the Python Global Interpreter Lock (GIL).

|

.. py:function:: hsv1d(bgr_array, shift, bytesize, has_alpha=False)

   Apply an in-place hue rotation to a packed one-dimensional RGB/BGR or
   RGBA/BGRA pixel buffer using the HSV (Hue, Saturation, Value) color model.

   This function processes a contiguous one-dimensional buffer containing
   packed 8-bit pixel data. Each non-achromatic pixel is converted from RGB
   to HSV, its hue component is adjusted by the requested normalized shift,
   and the resulting HSV color is converted back to RGB.

   The hue rotation is calculated by adding ``shift`` to the normalized HSV
   hue component:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The pixel format is determined by ``bytesize``:

   - ``bytesize = 3``: 24-bit RGB/BGR (3 bytes per pixel).
   - ``bytesize = 4``: 32-bit RGBA/BGRA (4 bytes per pixel).

   When ``has_alpha=True``, the fourth byte of each pixel is treated as the
   alpha component and preserved unchanged. This option requires
   ``bytesize == 4``.

   The actual pixel processing is delegated to ``hsv1d_c()``. The input
   buffer is modified directly, without allocating a destination buffer.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import hsv1d

      # Load a 32-bit PNG surface.
      surf = pygame.image.load("../Assets/px.png").convert_alpha()

      # Obtain the native pixel buffer and surface dimensions.
      buff = surf.get_buffer()
      width = surf.get_width()
      height = surf.get_height()

      has_alpha = bool(surf.get_flags() & pygame.SRCALPHA)
      bytesize = surf.get_bytesize()

      # Rotate the hue directly in the surface pixel buffer.
      hsv1d(
          buff,
          0.052,
          bytesize,
          has_alpha
      )

      # Reconstruct a surface from the modified buffer.
      pixel_format = "BGRA" if bytesize == 4 else "BGR"

      surf = pygame.image.frombuffer(
          buff,
          (width, height),
          pixel_format
      )

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.25``: 90 degrees.
   - ``0.5``:  180 degrees.
   - ``0.75``: 270 degrees.
   - ``1.0``:  360 degrees (full rotation).

   **Parameters:**

   :param bgr_array: ``unsigned char[::1]``
      One-dimensional C-contiguous buffer containing packed 8-bit RGB/BGR
      or RGBA/BGRA pixel data. The buffer must contain complete pixels
      according to ``bytesize``.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added directly to the normalized HSV hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   :param bytesize: ``unsigned char``
      Number of bytes per pixel:

      - ``3``: 24-bit RGB/BGR format.
      - ``4``: 32-bit RGBA/BGRA format.

      Only values ``3`` and ``4`` are supported.

   :param has_alpha: ``bool``, optional
      Indicates whether the fourth byte of a four-byte pixel represents
      an alpha channel. Defaults to ``False``.

      - ``False``: Alpha is not processed.
      - ``True``: Alpha is preserved unchanged. Requires ``bytesize == 4``.

   **Returns:**

   :rtype: ``void``

   No value is returned. The input buffer is modified directly.

   **Raises:**

   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If ``bytesize`` is not ``3`` or ``4``.
   :raises ValueError: If ``has_alpha=True`` while ``bytesize`` is not ``4``.
   :raises ValueError: If the buffer length is not an exact multiple of
      ``bytesize``.

   **Notes:**

   - The operation is performed in-place; the original buffer is overwritten.
   - No destination buffer or intermediate image array is allocated.
   - Pixels satisfying ``R == G == B`` are skipped because they are
     achromatic and have zero HSV saturation.
   - A zero hue shift is handled immediately without processing the buffer.
   - When ``has_alpha=True``, the fourth byte of each pixel is preserved.
   - The actual pixel transformation is delegated to ``hsv1d_c()``.
   - The function is declared ``nogil``, allowing the C-level processing
     to run without holding the Python Global Interpreter Lock (GIL).
   - Pygame surface buffers can be accessed through
     ``Surface.get_buffer()`` and modified directly by this function.

|

.. py:function:: hsv1d_cp(bgr_array, shift, bytesize, has_alpha=False)

   Create and return a hue-rotated copy of a packed one-dimensional RGB/BGR
   or RGBA/BGRA pixel buffer using the HSV (Hue, Saturation, Value) color
   model.

   This function processes a contiguous one-dimensional buffer containing
   packed 8-bit pixel data. Each non-achromatic pixel is converted from RGB
   to HSV, its hue component is adjusted by the requested normalized shift,
   and the resulting HSV color is converted back to RGB.

   The hue rotation is calculated by adding ``shift`` to the normalized HSV
   hue component:

   .. math::

      H_{new} = (H_{original} + shift) \bmod 1

   The function supports both 24-bit (3 bytes per pixel) and 32-bit
   (4 bytes per pixel) formats. When ``has_alpha=True``, the fourth byte
   of each pixel is preserved as the alpha component.

   Unlike :func:`hsv1d`, which modifies the input buffer directly,
   ``hsv1d_cp`` leaves the source buffer unchanged and returns a newly
   allocated NumPy array containing the processed pixel data.

   The destination array is C-contiguous and allocated by NumPy. The actual
   hue transformation is performed by ``hsv1d_cp_c()``.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import hsv1d_cp

      # Load a Pygame surface.
      surf = pygame.image.load("../Assets/px.png").convert_alpha()

      # Obtain the native pixel buffer and dimensions.
      buff = surf.get_buffer()
      width = surf.get_width()
      height = surf.get_height()

      has_alpha = bool(surf.get_flags() & pygame.SRCALPHA)
      bytesize = surf.get_bytesize()

      # Create a new buffer with a rotated hue.
      arr = hsv1d_cp(
          buff,
          0.052,
          bytesize,
          has_alpha
      )

      # Reconstruct a surface from the processed buffer.
      pixel_format = "BGRA" if bytesize == 4 else "BGR"

      rotated_surface = pygame.image.frombuffer(
          arr,
          (width, height),
          pixel_format
      )

      # The original surface remains unchanged.

   Hue shift examples:

   - ``0.0``:   0 degrees (no hue rotation).
   - ``0.25``: 90 degrees.
   - ``0.5``:  180 degrees.
   - ``0.75``: 270 degrees.
   - ``1.0``:  360 degrees (full rotation).

   **Parameters:**

   :param bgr_array: ``const unsigned char[::1]``
      One-dimensional C-contiguous buffer containing packed 8-bit RGB/BGR
      or RGBA/BGRA pixel data. The first three bytes of each pixel contain
      the color components. For four-byte pixels, the fourth byte contains
      the alpha component.

   :param shift: ``float``
      Normalized hue rotation value in the range ``[0.0, 1.0]``.
      The value is added directly to the normalized HSV hue component.
      A value of ``1.0`` represents a complete 360-degree rotation.

   :param bytesize: ``unsigned char``
      Number of bytes per pixel:

      - ``3``: 24-bit RGB/BGR format.
      - ``4``: 32-bit RGBA/BGRA format.

      Only values ``3`` and ``4`` are supported.

   :param has_alpha: ``bool``, optional
      Indicates whether the alpha channel of a four-byte pixel should be
      preserved during processing. Defaults to ``False``.

      - ``False``: Alpha is not processed.
      - ``True``: Alpha is preserved unchanged and requires
        ``bytesize == 4``.

   **Returns:**

   :rtype: ``numpy.ndarray[np.uint8]``

   A newly allocated, one-dimensional, C-contiguous NumPy array containing
   the hue-rotated pixel data. The original input buffer remains unchanged.

   **Raises:**

   :raises ValueError: If ``shift`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If ``bytesize`` is not ``3`` or ``4``.
   :raises ValueError: If ``has_alpha=True`` while ``bytesize`` is not ``4``.
   :raises ValueError: If the input buffer length is not an exact multiple
      of ``bytesize``.

   **Notes:**

   - The source buffer is never modified.
   - The output is a newly allocated, C-contiguous NumPy array.
   - Pixels satisfying ``R == G == B`` are copied unchanged because they
     are achromatic and have zero HSV saturation.
   - When ``has_alpha=True``, the fourth byte of each pixel is preserved.
   - If ``shift`` is ``0.0``, the function returns a copy of the input
     without performing HSV conversion.
   - The actual hue transformation is delegated to ``hsv1d_cp_c()``.
   - When used with Pygame, ``Surface.get_buffer()`` exposes the native
     pixel layout. The returned array can be used to construct a separate
     surface with ``pygame.image.frombuffer()``.

|

.. py:function:: wave32(texture, phase_rad, block_size)

   Apply a sine-wave distortion effect to a Pygame surface.

   The image is divided into square processing blocks of
   ``block_size × block_size`` pixels. Each block is displaced horizontally
   and vertically according to a sine function, creating a wave or ripple
   distortion effect.

   The ``phase_rad`` parameter controls the phase of the wave in radians.
   Changing this value over time produces an animated wave effect, while
   ``block_size`` controls the size of the processing blocks and the
   intensity of the displacement.

   The transformation is performed **in-place**. A temporary contiguous
   copy of the original image is created before processing, ensuring that
   modified pixels are never reused as source pixels during the operation.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import wave32

      pygame.init()

      surface = pygame.image.load("image.png").convert_alpha()

      phase = 0.0
      block_size = 16

      wave32(surface, phase, block_size)

   **Parameters:**

   :param pygame.Surface texture:
      Pygame surface to transform in-place. The surface must use either
      a 24-bit RGB or a 32-bit RGBA pixel format.

   :param float phase_rad:
      Wave phase expressed in radians. Increasing this value over time
      changes the wave displacement and can be used to animate the effect.

   :param int block_size:
      Width and height, in pixels, of each square processing block.
      This parameter also controls the maximum displacement and the
      intensity of the distortion. Must be greater than zero.

   **Returns:**

   :rtype: None

   This function modifies the supplied surface directly and does not
   return a new surface.

   **Raises:**

   :raises TypeError:
      If ``texture`` is not a ``pygame.Surface`` instance.

   :raises ValueError:
      If ``block_size`` is less than or equal to zero.

   :raises ValueError:
      If the surface pixel format is neither 24-bit RGB nor 32-bit RGBA.

   **Notes:**

   * The input surface is modified **in-place**.
   * Supports both 24-bit RGB and 32-bit RGBA surfaces.
   * For surfaces with a valid per-pixel alpha channel, transparency is
     preserved during the transformation.
   * For 32-bit surfaces without meaningful per-pixel alpha, the output
     alpha channel is forced to ``255`` (fully opaque).
   * A temporary contiguous copy of the original image is created before
     processing. This prevents already transformed pixels from being
     reused as source pixels.
   * The phase can be incremented on successive frames to create an
     animated wave or ripple effect.

|

.. py:function:: wave_static(texture, src_pixels, phase_rad, block_size)

   Apply a sine-wave distortion effect to a static image or background.

   The image is processed in square blocks of
   ``block_size × block_size`` pixels. Each block is displaced horizontally
   and vertically according to a sine function, producing a wave or ripple
   distortion effect.

   Unlike :func:`wave32`, this function does not create a temporary copy
   of the original image on every call. Instead, it uses the precomputed
   source pixel array supplied through ``src_pixels``. This allows the same
   original image data to be reused across successive frames, reducing
   memory allocations and avoiding repeated image-copy operations.

   The destination surface is modified **in-place**, while the source array
   remains unchanged. Changing ``phase_rad`` between calls produces an
   animated wave effect.

   **Example Usage:**

   .. code-block:: python

      import pygame
      import numpy as np
      from PygameShader.shader import wave_static

      pygame.init()

      texture = pygame.image.load("background.png").convert()
      src_pixels = pygame.surfarray.array3d(texture)

      phase = 0.0
      block_size = 16

      wave_static(texture, src_pixels, phase, block_size)

   **Parameters:**

   :param pygame.Surface texture:
      Destination surface to modify in-place. The surface must provide
      a compatible three-dimensional RGB pixel buffer.

   :param numpy.ndarray src_pixels:
      Read-only source image containing the original RGB pixel data.
      The array must have shape ``(w, h, 3)`` and data type ``uint8``.
      It should contain an unchanged copy of the original image and can
      be reused across successive calls.

   :param float phase_rad:
      Wave phase expressed in radians. Changing this value between
      successive calls animates the wave distortion.

   :param int block_size:
      Width and height, in pixels, of each square processing block.
      Controls the scale and maximum displacement of the wave effect.
      Must be greater than zero.

   **Returns:**

   :rtype: None

   This function modifies ``texture`` directly and does not return a
   new surface. The source array ``src_pixels`` is used as the reference
   image and should remain unchanged.

   **Raises:**

   :raises TypeError:
      If ``texture`` is not a ``pygame.Surface`` instance.

   :raises TypeError:
      If ``src_pixels`` is not a ``numpy.ndarray``.

   :raises ValueError:
      If ``block_size`` is less than or equal to zero.

   :raises ValueError:
      If a three-dimensional RGB pixel view cannot be obtained from
      ``texture``.

   **Notes:**

   * The destination surface is modified **in-place**.
   * ``src_pixels`` should contain an unchanged copy of the original
     image. Do not use the already distorted destination as the source
     for subsequent calls.
   * Reusing the source array avoids creating a new image copy on every
     frame, reducing memory allocations and improving efficiency.
   * The function is particularly suitable for static images and
     backgrounds that require continuous wave animation.
   * The destination surface must provide a compatible three-dimensional
     RGB pixel buffer.

|

.. py:function:: swirl(surface_, degrees, precision=False)

   Apply a swirl distortion effect to a Pygame surface.

   The swirl effect rotates pixels around the center of the image. The
   rotation angle varies according to each pixel's normalized distance
   from the image center, producing a spiral or twisting appearance.
   Pixels farther from the center receive a larger rotation.

   The transformation is performed **in-place** on the supplied surface.
   A temporary copy of the original pixel data is created before
   processing. This ensures that pixels already transformed are never
   reused as source pixels during the operation.

   Two calculation modes are available through the ``precision``
   parameter:

   * ``precision=False`` uses precomputed ``SIN_TABLE`` and ``COS_TABLE``
     lookup tables. This is the fastest mode and is recommended for
     performance-critical applications.
   * ``precision=True`` calculates sine and cosine values directly using
     floating-point arithmetic for each pixel. This provides higher
     angular precision at the cost of additional computation.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import swirl

      pygame.init()

      image = pygame.image.load("image.png").convert_alpha()

      # Apply a fast, lookup-table-based swirl.
      swirl(image, 30.0)

      # Apply a higher-precision swirl.
      swirl(image, 30.0, precision=True)

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface to transform in-place. Supports both 24-bit RGB
      and 32-bit RGBA pixel formats.

      For 24-bit surfaces, three bytes per pixel are transformed.
      For 32-bit surfaces, all four bytes per pixel, including the
      alpha channel, are transformed.

   :param float degrees:
      Maximum swirl rotation angle, expressed in degrees. The rotation
      applied to each pixel depends on its normalized distance from
      the image center. A value of ``0.0`` produces no visible
      distortion.

   :param bool precision:
      Selects the method used to calculate the rotation angles.

      * ``False``: Uses the precomputed sine and cosine lookup tables
        for maximum performance.
      * ``True``: Calculates sine and cosine directly using
        floating-point arithmetic for higher angular precision.

      Defaults to ``False``.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The input surface is modified **in-place**.
   * Supports 24-bit RGB and 32-bit RGBA Pygame surfaces.
   * For 32-bit surfaces, the alpha channel is transformed together
     with the corresponding RGB pixel data.
   * A temporary copy of the original pixel data is created before
     processing. This prevents previously transformed pixels from
     being reused as source pixels.
   * The underlying ``swirl_c()`` function uses ``bytesize`` to process
     either three or four bytes per pixel.
   * The default lookup-table mode is recommended for real-time
     applications where processing speed is important.
   * Enable ``precision=True`` when higher angular precision is more
     important than execution speed.

|

.. py:function:: plasma_config(surface_, frame, hue_=1.0 / 6.0, sat_=1.0 / 6.0, value_=1.0 / 8.0, a_=1.0 / 255.0, b_=1.0 / 12.0, c_=1.0 / 12.0)

   Apply a configurable animated plasma effect directly to a Pygame surface.

   The plasma effect generates color variations using a time-dependent
   mathematical equation. The ``frame`` parameter controls the animation
   state. Changing its value over successive calls produces an animated
   plasma pattern.

   The color appearance and spatial characteristics of the effect can be
   adjusted through the ``hue_``, ``sat_``, ``value_``, ``a_``, ``b_``,
   and ``c_`` parameters. These coefficients control the plasma color
   calculation and the components of the underlying plasma equation.

   The transformation is performed **in-place**. The function obtains
   a three-dimensional pixel view using ``surface_.get_view('3')``,
   allowing the underlying ``plasma_inplace_c()`` implementation to
   modify the surface's existing pixel memory directly. No destination
   surface or full intermediate image array is allocated.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import plasma_config

      pygame.init()

      surface = pygame.display.set_mode((800, 600))

      clock = pygame.time.Clock()
      frame = 0

      running = True
      while running:
          for event in pygame.event.get():
              if event.type == pygame.QUIT:
                  running = False

          plasma_config(surface, frame)
          pygame.display.flip()

          frame += 1
          clock.tick(60)

      pygame.quit()

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface on which the plasma effect is applied. Supports
      24-bit and 32-bit pixel formats, with or without an alpha channel.

   :param int frame:
      Animation frame or time-dependent value used by the plasma
      equation. Changing this value over successive calls produces
      the animated plasma effect.

   :param float hue_:
      Hue scaling factor used during the plasma color calculation.
      Defaults to ``1.0 / 6.0``.

   :param float sat_:
      Saturation scaling factor used by the plasma color calculation.
      Defaults to ``1.0 / 6.0``.

   :param float value_:
      Value or brightness scaling factor used by the plasma color
      calculation. Defaults to ``1.0 / 8.0``.

   :param float a_:
      Scaling coefficient controlling a spatial component of the
      plasma equation. Defaults to ``1.0 / 255.0``.

   :param float b_:
      Scaling coefficient controlling one component of the plasma
      equation. Defaults to ``1.0 / 12.0``.

   :param float c_:
      Scaling coefficient controlling another component of the plasma
      equation. Defaults to ``1.0 / 12.0``.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is returned.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not a ``pygame.Surface`` instance.

   :raises ValueError:
      If a three-dimensional pixel view cannot be obtained from the
      supplied surface.

   **Notes:**

   * The input surface is modified **in-place**.
   * Supports 24-bit and 32-bit Pygame surfaces, with or without an
     alpha channel.
   * The pixel buffer is accessed through ``surface_.get_view('3')``.
   * The pixel view references the surface's existing memory, avoiding
     a full image copy or destination surface allocation.
   * The underlying ``plasma_inplace_c()`` function performs the
     pixel-level plasma transformation.
   * Increment or otherwise vary ``frame`` between successive calls
     to animate the plasma effect.

|

.. py:function:: plasma(surface_, frame, palette_)

   Apply an animated palette-based plasma effect directly to a Pygame
   surface.

   The function generates a dynamic plasma pattern using a supplied color
   palette. The visual pattern evolves over time according to the
   ``frame`` parameter, producing fluid, shifting color variations and
   a glowing appearance.

   Palette colors are applied cyclically to generate the plasma effect.
   The transformation is performed **in-place**, directly modifying the
   pixel data of the supplied surface.

   Both 24-bit RGB and 32-bit RGBA Pygame surfaces are supported, with
   or without an alpha channel.

   **Example Usage:**

   .. code-block:: python

      import pygame
      import numpy as np
      from PygameShader.shader import plasma

      pygame.init()

      surface = pygame.display.set_mode((800, 600))

      # Example color palette stored as unsigned integers.
      palette = np.array(
          [0x0000FF, 0x00FFFF, 0xFF00FF, 0xFF0000],
          dtype=np.uint32
      )

      clock = pygame.time.Clock()
      frame = 0.0

      running = True
      while running:
          for event in pygame.event.get():
              if event.type == pygame.QUIT:
                  running = False

          plasma(surface, frame, palette)

          pygame.display.flip()
          frame += 0.1
          clock.tick(60)

      pygame.quit()

   **Parameters:**

   :param pygame.Surface surface_:
      Destination Pygame surface on which the plasma effect is applied.
      Supports 24-bit RGB and 32-bit RGBA pixel formats, with or without
      an alpha channel.

   :param float frame:
      Animation frame or time-dependent value controlling the evolution
      of the plasma pattern. Changing this value between successive
      calls produces the animated effect.

   :param numpy.ndarray palette_:
      One-dimensional contiguous array of unsigned integers
      (``uint32``) containing the color palette used to generate the
      plasma effect. Palette colors are applied cyclically to produce
      the changing color pattern.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The input surface is modified **in-place**.
   * Supports both 24-bit RGB and 32-bit RGBA surfaces, with or without
     an alpha channel.
   * The palette must be supplied as a one-dimensional contiguous
     unsigned integer memoryview compatible with ``const unsigned int
     [::1]``.
   * The ``frame`` parameter controls the temporal evolution of the
     plasma pattern.
   * Repeatedly calling the function with changing frame values creates
     an animated plasma effect.

|

.. py:function:: brightness_scale(rgb_array, shift)

   Adjust the brightness of an RGB image in-place using proportional
   RGB scaling.

   For each pixel, the maximum RGB component is used as the reference
   intensity. This intensity is adjusted according to ``shift``, and
   all three RGB components are multiplied by the same scaling factor.

   Because the same factor is applied to every color component, their
   relative proportions are preserved. This maintains the pixel's
   original hue and saturation while increasing or decreasing its
   overall brightness.

   The operation is performed directly in RGB color space without
   converting the image to HSL or HSV. It operates on the supplied
   three-dimensional memoryview and modifies the original image data
   without allocating an additional image buffer.

   **Example Usage:**

   .. code-block:: python

      import pygame
      import pygame.surfarray
      from PygameShader.shader import brightness_scale

      pygame.init()

      surface = pygame.image.load("image.png").convert()
      rgb_array = pygame.surfarray.pixels3d(surface)

      # Increase brightness by 50%.
      brightness_scale(rgb_array, 0.5)

      # Release the surface pixel lock.
      del rgb_array

   **Parameters:**

   :param unsigned char[:, :, :] rgb_array:
      Writable three-dimensional memoryview containing RGB pixel data.
      Expected shape is ``(width, height, 3)``. The image data is
      modified directly, and the memoryview's existing strides are
      preserved during pixel access.

   :param float shift:
      Brightness adjustment factor in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Produces black.
      * ``0.0``: Leaves the image unchanged.
      * ``1.0``: Produces white.

   **Returns:**

   :rtype: None

   The supplied RGB memoryview is modified directly. No new image
   array is returned.

   **Raises:**

   :raises ValueError:
      If ``shift`` is outside the valid range ``[-1.0, 1.0]``.

   **Notes:**

   * The operation is performed entirely in RGB color space.
   * No HSL or HSV conversion is required.
   * The maximum RGB component of each pixel is used as the reference
     intensity.
   * All three RGB components are multiplied by the same scaling
     factor, preserving their relative proportions and therefore
     maintaining hue and saturation.
   * Black pixels remain black.
   * Pixels reaching the maximum intensity are set directly to white.
   * Pixels reaching the minimum intensity are set directly to black.
   * The image is modified **in-place**, without allocating an
     additional image buffer.
   * The underlying memoryview strides are preserved and used for
     pixel access.
   * Image rows are processed in parallel using OpenMP through
     ``cython.parallel.prange``.
   * The function is declared ``nogil``, allowing execution without
     holding the Python Global Interpreter Lock.

|

.. py:function:: brightness(surface_, shift)

   Adjust the HSL lightness of a Pygame surface in-place.

   The function modifies the lightness component of each pixel by
   converting its RGB color values to the HSL (Hue, Saturation,
   Lightness) color space. The lightness is adjusted according to
   ``shift``, and the resulting colors are converted back to RGB.

   Since the adjustment is applied exclusively to the HSL lightness
   component, the original hue and saturation are preserved. This
   allows the image to be brightened or darkened without directly
   changing its color characteristics.

   The transformation is performed **in-place** using a
   three-dimensional pixel memoryview. No additional surface or full
   image copy is created.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import brightness

      pygame.init()

      surface = pygame.image.load("image.png").convert_alpha()

      # Increase HSL lightness.
      brightness(surface, 0.3)

      # Decrease HSL lightness.
      brightness(surface, -0.3)

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface to modify in-place. The surface must provide a
      compatible three-dimensional pixel view representing its RGB
      image data.

   :param float shift:
      Lightness adjustment factor in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Applies the maximum negative lightness adjustment.
      * ``0.0``: Leaves the surface unchanged.
      * ``1.0``: Applies the maximum positive lightness adjustment.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is returned.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not a ``pygame.Surface`` instance.

   :raises ValueError:
      If ``shift`` is outside the valid range ``[-1.0, 1.0]`` or if a
      compatible three-dimensional pixel view cannot be obtained from
      the surface.

   **Notes:**

   * The operation is performed **in-place**; no additional surface
     is created.
   * The alpha channel, if present, is not modified.
   * Pixel data is accessed through a three-dimensional memoryview.
   * The low-level implementation supports arbitrary memoryview strides,
     allowing compatible non-contiguous pixel views.
   * Image rows are processed in parallel using OpenMP when configured.
   * A ``shift`` value of ``0.0`` returns immediately without accessing
     the surface pixel data.

|

.. py:function:: brightness3d(rgb_array, shift)

   Adjust the brightness of a three-dimensional RGB or RGBA pixel array
   in-place.

   The function applies a brightness adjustment directly to the supplied
   pixel array using the underlying ``brightness_c()`` implementation.
   Both RGB and RGBA image arrays are supported.

   The operation modifies the color components of each pixel according
   to the ``shift`` parameter. For RGBA arrays, the alpha component is
   preserved and is not affected by the brightness adjustment.

   The function operates directly on the supplied memoryview without
   allocating an additional image buffer. It is declared ``nogil``,
   allowing the pixel-processing operation to execute without holding
   the Python Global Interpreter Lock.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import brightness3d

      # Create an RGB image array.
      rgb_array = np.zeros((800, 600, 3), dtype=np.uint8)

      # Increase brightness by 50%.
      brightness3d(rgb_array, 0.5)

      # Decrease brightness by 30%.
      brightness3d(rgb_array, -0.3)

   **Parameters:**

   :param unsigned char[:, :, :] rgb_array:
      Writable three-dimensional ``uint8`` memoryview containing image
      pixel data. Expected shape is ``(width, height, channels)``, where
      ``channels`` must be either:

      * ``3`` for RGB images.
      * ``4`` for RGBA images.

   :param float shift:
      Brightness adjustment factor in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Produces maximum darkening.
      * ``0.0``: Leaves the image unchanged.
      * ``1.0``: Produces maximum brightening.

   **Returns:**

   :rtype: None

   The supplied array is modified directly. No new image array is
   returned.

   **Raises:**

   :raises ValueError:
      If the array does not contain exactly three or four channels.

   **Notes:**

   * The operation is performed **in-place**.
   * Supports RGB arrays with three channels and RGBA arrays with
     four channels.
   * The alpha channel is preserved by the underlying
     ``brightness_c()`` implementation.
   * The input must use unsigned 8-bit integer elements
     (``numpy.uint8``).
   * A ``shift`` value of ``0.0`` returns immediately without
     processing the pixel data.
   * The function is declared ``nogil``, allowing execution without
     holding the Python Global Interpreter Lock.

|

.. py:function:: brightness1d(bgr_array, shift, bytesize, has_alpha=False)

   Adjust the brightness of a one-dimensional RGB/BGR or RGBA/BGRA
   image buffer in-place using HSL lightness adjustment.

   Each pixel is converted from RGB/BGR to the HSL (Hue, Saturation,
   Lightness) color space. The lightness component is adjusted according
   to ``shift``, and the resulting color is converted back to the
   original RGB/BGR representation.

   Since only the HSL lightness component is modified, the original
   hue and saturation are preserved. For four-byte pixel formats,
   the alpha component is left unchanged.

   The operation is performed directly on the supplied contiguous
   buffer without allocating an additional image array. Pixel
   processing is delegated to the optimized ``brightness1d_c()``
   kernel.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import brightness1d

      # Create a packed RGB image buffer.
      bgr_array = np.zeros(800 * 600 * 3, dtype=np.uint8)

      # Increase HSL lightness.
      brightness1d(bgr_array, 0.4, 3)

      # Process an RGBA buffer while preserving alpha.
      rgba_array = np.zeros(800 * 600 * 4, dtype=np.uint8)
      brightness1d(rgba_array, -0.2, 4, has_alpha=True)

   **Parameters:**

   :param unsigned char[::1] bgr_array:
      Writable, contiguous one-dimensional memoryview containing tightly
      packed RGB/BGR or RGBA/BGRA pixel data. The buffer must use
      unsigned 8-bit integer elements (``uint8``).

   :param float shift:
      Brightness adjustment applied to the HSL lightness component.
      Must be in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Applies the maximum negative lightness adjustment.
      * ``0.0``: Leaves the image unchanged.
      * ``1.0``: Applies the maximum positive lightness adjustment.

   :param unsigned short int bytesize:
      Number of bytes occupied by each pixel. Must be either ``3``
      or ``4``.

      * ``3``: RGB/BGR format.
      * ``4``: RGBA/BGRA format.

   :param bool has_alpha:
      Indicates whether the fourth byte of each pixel represents an
      alpha channel. When ``True``, ``bytesize`` must be ``4``.
      The alpha component is preserved unchanged.

      Defaults to ``False``.

   **Returns:**

   :rtype: None

   The supplied buffer is modified directly. No new image buffer is
   returned.

   **Raises:**

   :raises ValueError:
      If ``bytesize`` is neither ``3`` nor ``4``.

   :raises ValueError:
      If ``has_alpha`` is ``True`` while ``bytesize`` is ``3``.

   :raises ValueError:
      If ``shift`` is outside the valid range ``[-1.0, 1.0]``.

   **Notes:**

   * The operation is performed **in-place**.
   * The input buffer must be contiguous and tightly packed.
   * Supports three-byte RGB/BGR and four-byte RGBA/BGRA pixel formats.
   * No additional image buffer is allocated.
   * Accepts objects exposing a compatible writable contiguous buffer,
     such as a Python memoryview or NumPy array.
   * The alpha component, when present, is preserved unchanged.
   * Pixel processing is delegated to the optimized
     ``brightness1d_c()`` kernel.
   * The function is declared ``nogil``, allowing execution without
     holding the Python Global Interpreter Lock.

|

.. py:function:: brightness1d_copy(bgr_array, shift, bytesize, has_alpha=False)

   Return a brightness-adjusted copy of a one-dimensional BGR or BGRA
   pixel buffer.

   This function applies a brightness adjustment to the color components
   of each pixel and returns the resulting data as a new contiguous
   one-dimensional NumPy array.

   Unlike :func:`brightness1d`, the original input buffer is **never
   modified**. The adjusted pixel data is stored in a newly allocated
   output array.

   The brightness adjustment is controlled by ``shift``, expressed as
   a normalized value between ``-1.0`` and ``1.0``. Negative values
   decrease brightness, positive values increase brightness, and
   ``0.0`` leaves the pixel colors unchanged.

   Both three-byte BGR and four-byte BGRA pixel formats are supported.
   When ``has_alpha`` is enabled, the alpha component is preserved
   unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import brightness1d_copy

      # Process a 24-bit BGR surface.
      array_bck = brightness1d_copy(
          background.get_buffer(),
          0.1,
          3
      )

      background = pygame.image.frombuffer(
          array_bck,
          (800, 600),
          'BGR'
      )

      # Process a 32-bit BGRA surface.
      array_bck = brightness1d_copy(
          background.get_buffer(),
          0.1,
          4,
          True
      )

      background = pygame.image.frombuffer(
          array_bck,
          (800, 600),
          'BGRA'
      )

   **Parameters:**

   :param unsigned char[::1] bgr_array:
      One-dimensional C-contiguous buffer containing packed BGR or
      BGRA pixel data. Each color component must be an unsigned
      8-bit integer in the range ``0..255``. The input buffer remains
      unchanged.

   :param float shift:
      Normalized brightness adjustment factor in the range
      ``[-1.0, 1.0]``.

      * ``-1.0``: Maximum decrease in brightness.
      * ``0.0``: No brightness adjustment.
      * ``1.0``: Maximum increase in brightness.

   :param unsigned short int bytesize:
      Number of bytes occupied by each pixel. Must be either ``3``
      for BGR or ``4`` for BGRA.

   :param bool has_alpha:
      Indicates whether the input buffer contains an alpha component.
      Set to ``True`` for BGRA data. When enabled, the alpha channel
      is preserved unchanged. Defaults to ``False``.

   **Returns:**

   :rtype: numpy.ndarray

   Returns a newly allocated, one-dimensional, contiguous NumPy array
   with data type ``uint8`` containing the brightness-adjusted pixel
   data. The original input buffer is not modified.

   **Raises:**

   :raises ValueError:
      If ``shift`` is outside the valid range ``[-1.0, 1.0]``.

   :raises ValueError:
      If ``bytesize`` is neither ``3`` nor ``4``.

   :raises ValueError:
      If ``has_alpha`` is ``True`` while ``bytesize`` is ``3``.

   **Notes:**

   * The original input buffer is never modified.
   * A new one-dimensional NumPy ``uint8`` array is allocated for
     the processed pixel data.
   * Supports packed BGR (3 bytes per pixel) and BGRA
     (4 bytes per pixel) formats.
   * When ``has_alpha=True``, the alpha component is copied unchanged.
   * The returned array can be used to construct a new Pygame surface
     with ``pygame.image.frombuffer()``.
   * Use :func:`brightness1d` when the original buffer should be
     modified directly instead of creating a separate output array.

|

.. py:function:: brightness_copy(surface_, shift)

   Return a brightness-adjusted copy of a Pygame surface.

   This function creates a new surface with its RGB color components
   adjusted according to the specified brightness ``shift``. The
   original surface remains completely unchanged.

   The brightness adjustment is applied to the source image's RGB pixel
   data. The resulting image is returned as a new **24-bit RGB surface**,
   regardless of whether the source surface uses a 24-bit or 32-bit
   pixel format.

   The ``shift`` parameter controls the brightness adjustment using
   a normalized value between ``-1.0`` and ``1.0``:

   * ``-1.0`` produces minimum brightness (black).
   * ``0.0`` leaves the original brightness unchanged.
   * ``1.0`` produces maximum brightness.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import brightness_copy

      pygame.init()

      surface = pygame.image.load("image.png").convert_alpha()

      # Create a brighter copy without modifying the source.
      new_surface = brightness_copy(surface, 0.2)

      # Display the resulting RGB surface.
      screen = pygame.display.set_mode(new_surface.get_size())
      screen.blit(new_surface, (0, 0))

      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_:
      Source Pygame surface in either 24-bit RGB or 32-bit RGBA format.
      The original surface is not modified.

   :param float shift:
      Brightness adjustment factor in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Produces minimum brightness (black).
      * ``0.0``: Leaves the brightness unchanged.
      * ``1.0``: Produces maximum brightness.

   **Returns:**

   :rtype: pygame.Surface

   Returns a newly created **24-bit RGB surface** containing the
   brightness-adjusted image. The returned surface does not contain
   an alpha channel, even when the source surface is 32-bit RGBA.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not a ``pygame.Surface`` instance.

   :raises ValueError:
      If ``shift`` is outside the valid range ``[-1.0, 1.0]`` or if
      the source surface pixels cannot be exposed as a compatible
      three-dimensional RGB array.

   **Notes:**

   * The source surface remains unchanged.
   * A new surface is created to store the adjusted image.
   * Supports 24-bit RGB and 32-bit RGBA source surfaces.
   * The returned surface is always 24-bit RGB, without an alpha channel.
   * The brightness adjustment is controlled by ``shift``.
   * Use :func:`brightness` when the original surface should be
     modified in-place instead of creating a separate surface.

|

.. py:function:: brightness_exclude(surface_, shift_, color_=(0, 0, 0))

   Adjust the brightness of a Pygame surface in-place while excluding
   a specific RGB color from the transformation.

   The function modifies the HSL lightness component of each pixel,
   increasing or decreasing its brightness according to ``shift_``.
   However, pixels whose RGB components exactly match the specified
   ``color_`` are excluded from the transformation and remain unchanged.

   This selective brightness adjustment is useful when modifying an
   image while preserving a particular color, such as a black
   background, a specific object color, or a color used as a visual
   mask.

   The transformation is performed **in-place** using a three-dimensional
   memoryview of the surface pixel data. No new surface is returned.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import brightness_exclude

      pygame.init()

      surface = pygame.image.load("image.png").convert()

      # Increase brightness while preserving pure black pixels.
      brightness_exclude(surface, 0.3, (0, 0, 0))

      # Decrease brightness while preserving white pixels.
      brightness_exclude(surface, -0.2, (255, 255, 255))

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface whose pixel data is modified in-place.
      Supports compatible 24-bit RGB and 32-bit RGBA pixel formats.

   :param float shift_:
      Brightness adjustment applied to the HSL lightness component.
      Must be in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Applies the maximum negative brightness adjustment.
      * ``0.0``: Leaves the image unchanged.
      * ``1.0``: Applies the maximum positive brightness adjustment.

   :param tuple color_:
      RGB color to exclude from the brightness transformation.
      Pixels whose three RGB components exactly match this color
      remain unchanged.

      Defaults to ``(0, 0, 0)`` (black).

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The operation is performed **in-place**. The original pixel data
     is permanently modified.
   * Pixels matching ``color_`` exactly are excluded from the
     brightness adjustment.
   * Color exclusion is based on exact RGB component matching, not
     approximate color similarity.
   * Brightness adjustment is performed by modifying the HSL lightness
     component.
   * The function obtains a three-dimensional memoryview of the
     surface's pixel data and passes it to the low-level brightness
     transformation function.
   * The alpha channel, if present, is not specified as part of the
     color-exclusion comparison.

|

.. py:function:: brightness_bpf(surface_, shift_, bpf_threshold=64)

   Adjust the brightness of a Pygame surface in-place using a
   Bright Pass Filter (BPF) threshold.

   The function selectively applies a brightness adjustment to pixels
   according to the sum of their RGB components. Pixels whose RGB
   component sum is below ``bpf_threshold`` are excluded from the
   transformation and remain unchanged. Pixels meeting or exceeding
   the threshold are processed normally.

   The brightness adjustment is performed by modifying the HSL
   (Hue, Saturation, Lightness) lightness component of each selected
   pixel. Hue and saturation are therefore preserved during the
   adjustment.

   This selective processing is useful for brightening or darkening
   highlights while leaving darker image regions unaffected. It can
   also be used as a preprocessing step for glow, bloom, and other
   brightness-dependent visual effects.

   The transformation is performed **in-place** through a three-dimensional
   pixel view of the surface. No new surface or intermediate pixel
   buffer is allocated.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import brightness_bpf

      pygame.init()

      # Load a 24-bit RGB image.
      image = pygame.image.load("image.png").convert()

      # Adjust bright pixels while preserving darker regions.
      brightness_bpf(
          image,
          0.5,
          bpf_threshold=200
      )

      # Alternatively, use a 32-bit RGBA image.
      image_alpha = pygame.image.load("image.png").convert_alpha()

      brightness_bpf(
          image_alpha,
          0.5,
          bpf_threshold=200
      )

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface whose pixel data is modified in-place.
      Supports compatible 24-bit RGB and 32-bit RGBA pixel formats.
      The surface must provide a compatible three-dimensional RGB
      pixel view.

   :param float shift_:
      Brightness adjustment applied to pixels passing the bright-pass
      threshold. The value must be in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Produces the darkest possible result.
      * ``0.0``: Leaves the brightness unchanged.
      * ``1.0``: Produces the brightest possible result.

   :param unsigned char bpf_threshold:
      Bright Pass Filter threshold in the range ``[0, 255]``.
      For each pixel, the three RGB components are summed:

      .. math::

         brightness = R + G + B

      Pixels satisfying ``R + G + B < bpf_threshold`` are excluded
      from the brightness transformation. Pixels whose component sum
      is greater than or equal to the threshold are processed.

      Defaults to ``64``.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface or pixel
   buffer is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * BPF stands for **Bright Pass Filter**.
   * The operation is performed **in-place**.
   * Darker pixels below the specified RGB sum threshold remain
     unchanged.
   * Pixels meeting or exceeding the threshold receive the HSL
     lightness adjustment.
   * The threshold is based on the sum of the three RGB components,
     not their average or maximum value.
   * The function obtains a three-dimensional view of the surface's
     RGB pixel data and passes it to the low-level
     ``brightness_bpf_c()`` implementation.
   * No new surface or intermediate pixel buffer is allocated.
   * Supports both 24-bit RGB and 32-bit RGBA surfaces.


|

.. py:function:: saturation(surface_, shift_)

   Adjust the color saturation of a Pygame surface in-place.

   The function obtains a three-dimensional RGB view of the surface's
   pixel data and modifies the saturation of each pixel directly in
   the original surface.

   Positive ``shift_`` values increase color saturation, making colors
   more vivid and intense. Negative values decrease saturation, moving
   colors progressively toward grayscale. A value of ``-1.0`` produces
   maximum desaturation, while ``0.0`` leaves the image unchanged.

   The operation is performed **in-place**, directly on the surface's
   pixel buffer. No new surface or intermediate pixel buffer is created.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import saturation

      pygame.init()

      # Load a 24-bit RGB image.
      image = pygame.image.load("image.png").convert()

      # Increase color saturation.
      saturation(image, 0.5)

      # Reduce saturation toward grayscale.
      saturation(image, -0.5)

      # Completely desaturate the image.
      saturation(image, -1.0)

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface whose pixel data is modified in-place.
      Supports compatible 24-bit and 32-bit surfaces, provided
      a three-dimensional RGB pixel view can be obtained.

   :param float shift_:
      Saturation adjustment value in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Maximum desaturation, producing grayscale.
      * ``0.0``: No saturation modification.
      * Positive values: Increase color saturation.
      * Negative values: Decrease color saturation toward grayscale.
      * ``1.0``: Maximum positive saturation adjustment.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is
   created or returned.

   **Raises:**

   :raises TypeError:
      If ``surface_`` is not a ``pygame.Surface`` instance.

   :raises ValueError:
      If ``shift_`` is outside the range ``[-1.0, 1.0]``, or if a
      compatible three-dimensional RGB pixel view cannot be obtained
      from the surface.

   **Notes:**

   * The operation modifies the original surface **in-place**.
   * Both 24-bit and 32-bit surfaces are supported when a compatible
     three-dimensional RGB pixel view is available.
   * The underlying three-dimensional memory view may be
     non-contiguous. The internal Cython implementation handles
     the memory layout using the view's strides.
   * No additional surface or pixel buffer is allocated.
   * Negative values progressively remove color saturation, while
     positive values increase color intensity.

|

.. py:function:: saturation3d(rgb_array, shift)

   Adjust the color saturation of a three-dimensional uint8 image
   array in-place.

   The function modifies the RGB color saturation directly in the
   supplied array without creating a copy of the image data.

   The input must be a three-dimensional array with the layout
   ``(height, width, channels)``. Three-channel arrays are interpreted
   as RGB, while four-channel arrays are interpreted as RGBA.

   When an alpha channel is present, it is preserved and remains
   unchanged during the saturation adjustment.

   The ``shift`` parameter controls the intensity of the saturation
   transformation. Positive values increase color saturation, while
   negative values decrease saturation toward grayscale. Values
   outside the supported range are automatically clamped to
   ``[-1.0, 1.0]``.

   The operation is performed **in-place**, directly on the supplied
   memoryview. No additional image buffer is allocated.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import saturation3d

      # Create an RGB image array.
      rgb_array = np.zeros((480, 640, 3), dtype=np.uint8)

      # Increase color saturation.
      saturation3d(rgb_array, 0.2)

      # Decrease saturation toward grayscale.
      saturation3d(rgb_array, -0.5)

      # The same operation also supports RGBA arrays.
      rgba_array = np.zeros((480, 640, 4), dtype=np.uint8)
      saturation3d(rgba_array, 0.4)

   **Parameters:**

   :param unsigned char[:, :, :] rgb_array:
      Three-dimensional uint8 memoryview containing RGB or RGBA
      pixel data, with the layout ``(height, width, channels)``.

      * 3 channels: RGB format.
      * 4 channels: RGBA format.

      The supplied array is modified directly. When four channels
      are present, the alpha component is preserved.

   :param float shift:
      Saturation adjustment factor. Values are automatically clamped
      to the range ``[-1.0, 1.0]``.

      * ``-1.0``: Maximum desaturation, producing grayscale.
      * ``0.0``: No modification.
      * Positive values: Increase color saturation.
      * Negative values: Decrease color saturation toward grayscale.
      * ``1.0``: Maximum positive saturation adjustment.

   **Returns:**

   :rtype: None

   The input array is modified in-place. No value is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The operation modifies the original array **in-place**.
   * The expected array layout is ``(height, width, channels)``.
   * Supports both RGB and RGBA image data.
   * The alpha channel is preserved and is not modified.
   * Saturation values outside ``[-1.0, 1.0]`` are clamped
     automatically rather than rejected.
   * No copy of the image data is created.

|

.. py:function:: saturation1d(buffer, shift, bytesize, has_alpha=False)

   Adjust the color saturation of a one-dimensional interleaved uint8
   image buffer in-place.

   The function processes contiguous, interleaved RGB/BGR or RGBA/BGRA
   pixel data directly in the supplied buffer. The three color
   components of each pixel are modified to increase or decrease
   saturation, while the alpha component is preserved when present.

   The ``shift`` parameter controls the intensity of the saturation
   adjustment. Negative values reduce saturation toward grayscale,
   while positive values increase color saturation. A value of
   ``-1.0`` produces complete desaturation, and ``0.0`` leaves the
   original image unchanged.

   The operation is performed **in-place** by the low-level
   ``saturation1d_c()`` implementation. No destination buffer or
   temporary image is allocated.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import saturation1d

      # Create a contiguous 24-bit RGB buffer.
      rgb_buffer = np.zeros(640 * 480 * 3, dtype=np.uint8)

      # Increase saturation.
      saturation1d(
          rgb_buffer,
          0.5,
          bytesize=3
      )

      # Reduce saturation toward grayscale.
      saturation1d(
          rgb_buffer,
          -0.5,
          bytesize=3
      )

      # Create a contiguous 32-bit RGBA buffer.
      rgba_buffer = np.zeros(640 * 480 * 4, dtype=np.uint8)

      # Increase saturation while preserving alpha.
      saturation1d(
          rgba_buffer,
          0.5,
          bytesize=4,
          has_alpha=True
      )

   **Parameters:**

   :param unsigned char[::1] buffer:
      One-dimensional, contiguous uint8 buffer containing interleaved
      RGB/BGR or RGBA/BGRA pixel data.

      The buffer is modified directly in-place. Its pixel data must
      use three bytes per pixel for RGB/BGR or four bytes per pixel
      for RGBA/BGRA.

   :param float shift:
      Saturation adjustment factor in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Completely desaturates the image to grayscale.
      * ``0.0``: Leaves the original saturation unchanged.
      * Positive values: Increase color saturation.
      * Negative values: Decrease color saturation toward grayscale.
      * ``1.0``: Applies the maximum supported saturation increase.

   :param unsigned char bytesize:
      Number of bytes occupied by each pixel.

      * ``3``: RGB/BGR data (24-bit).
      * ``4``: RGBA/BGRA data (32-bit).

   :param bool has_alpha:
      Indicates whether the buffer contains an alpha component.

      * ``False``: RGB/BGR pixel data.
      * ``True``: RGBA/BGRA pixel data. The fourth byte of each pixel
        is preserved and is not modified.

      Defaults to ``False``.

   **Returns:**

   :rtype: None

   The saturation adjustment is applied directly to ``buffer``.
   No new buffer is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The operation modifies the original buffer **in-place**.
   * The input must be a one-dimensional, contiguous uint8 buffer.
   * Supports 24-bit RGB/BGR and 32-bit RGBA/BGRA pixel layouts.
   * When ``has_alpha=True``, ``bytesize`` must be ``4``.
   * The alpha component is preserved and excluded from the saturation
     transformation.
   * RGB/BGR channel ordering is handled internally by
     ``saturation1d_c()``.
   * This wrapper passes the buffer and pixel-format parameters to
     the low-level Cython implementation.
   * No destination buffer or temporary image is allocated.

|

.. py:function:: saturation1d_cp(buffer, shift, bytesize, has_alpha=False)

   Return a saturation-adjusted copy of a one-dimensional interleaved
   image buffer.

   This function adjusts the color saturation of a contiguous uint8
   image buffer containing interleaved pixel data. Unlike
   :func:`saturation1d`, which modifies the supplied buffer directly,
   this function **always returns a new NumPy array** and never
   modifies the original input.

   The function supports both 24-bit and 32-bit pixel formats:

   * 24-bit: three bytes per pixel, such as RGB or BGR.
   * 32-bit: four bytes per pixel, such as RGBA or BGRA.

   The first three bytes of each pixel contain the color components.
   When ``has_alpha`` is ``True``, the fourth byte is treated as the
   alpha component and preserved. Fully transparent pixels are
   excluded from saturation processing.

   The ``shift`` parameter controls the intensity of the adjustment.
   Negative values decrease saturation toward grayscale, while
   positive values increase color saturation. A value of ``0.0``
   returns an unchanged but independent copy of the input buffer.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import saturation1d_cp

      # Load a 32-bit RGBA image.
      image = pygame.image.load("../Assets/px.png").convert_alpha()

      # Return a new buffer with reduced saturation.
      new_buffer = saturation1d_cp(
          image.get_view("0"),
          -0.5,
          4,
          True
      )

      # Load a 24-bit RGB image.
      image = pygame.image.load("../Assets/px.png").convert(24)

      # Return a new buffer with increased saturation.
      new_buffer = saturation1d_cp(
          image.get_view("0"),
          0.5,
          3,
          False
      )

   **Parameters:**

   :param unsigned char[::1] buffer:
      One-dimensional, contiguous uint8 buffer containing interleaved
      RGB/BGR or RGBA/BGRA pixel data.

      The original buffer is never modified.

   :param float shift:
      Saturation adjustment factor in the range ``[-1.0, 1.0]``.

      * ``-1.0``: Maximum desaturation, producing grayscale.
      * ``0.0``: Returns an unchanged copy of the input.
      * Positive values: Increase color saturation.
      * Negative values: Decrease color saturation toward grayscale.
      * ``1.0``: Maximum supported saturation increase.

   :param unsigned char bytesize:
      Number of bytes occupied by each pixel.

      * ``3``: 24-bit RGB/BGR data.
      * ``4``: 32-bit RGBA/BGRA data.

   :param bool has_alpha:
      Indicates whether the fourth byte of each four-byte pixel
      represents an alpha component.

      * ``False``: The fourth byte is not treated as an alpha channel.
      * ``True``: Requires four-byte pixels. The fourth byte is treated
        as alpha and fully transparent pixels are preserved without
        saturation processing.

      Defaults to ``False``.

   **Returns:**

   :rtype: numpy.ndarray

   A new one-dimensional uint8 NumPy array containing the
   saturation-adjusted pixel data in the same format as the input
   buffer.

   An independent copy is also returned when ``shift`` is ``0.0``.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The original input buffer is never modified.
   * A new NumPy array is always allocated and returned.
   * Supports 24-bit RGB/BGR and 32-bit RGBA/BGRA pixel formats.
   * The first three bytes of each pixel are processed as color
     components.
   * When ``has_alpha=True``, the fourth byte is preserved as alpha.
   * Fully transparent pixels are excluded from saturation processing.
   * RGB/BGR channel ordering does not affect the operation, provided
     the color components occupy the first three bytes.
   * When ``shift=0.0``, the function returns an independent copy
     without changing the pixel colors.

|

.. py:function:: heatconvection(surface_, amplitude, center=0.0, sigma=2.0, mu=0.0)

   Apply a heat convection distortion effect to a Pygame surface
   in-place.

   This effect simulates heat flow, thermal turbulence, and atmospheric
   distortion by applying a Gaussian-based vertical displacement to
   the image pixels.

   Convection, or convective heat transfer, describes the transfer
   of heat through the movement of a fluid. In visual effects,
   this phenomenon can be approximated by distorting image coordinates
   to simulate the movement of hot air, rising heat, or thermal
   turbulence.

   The function uses a Gaussian distribution to control the intensity
   and spatial distribution of the distortion. The displacement is
   primarily vertical (along the Y-axis), with the Gaussian parameters
   controlling the position, width, and horizontal movement of the
   effect.

   The ``amplitude`` parameter controls the maximum vertical pixel
   displacement. Setting it to ``0.0`` disables the transformation.
   The ``sigma`` parameter controls the width of the Gaussian effect,
   while ``center`` and ``mu`` control its positioning.

   This effect is particularly useful for fire animations, heat haze,
   rising hot air, and animated atmospheric distortion.

   The transformation modifies the supplied surface **in-place**.

   **Example Usage:**

   .. code-block:: python

      import pygame
      import math
      import random

      from PygameShader.shader import heatconvection

      pygame.init()

      # Load a 24-bit or 32-bit image.
      image = pygame.image.load("../Assets/fire.jpg").convert()

      # Preserve the original image for subsequent frames.
      image_copy = image.copy()

      # Generate a variable convection displacement.
      angle = 45.0
      b = math.cos(angle * math.pi / 180.0) * random.uniform(0.0, 2.0)

      # Apply the heat convection effect.
      heatconvection(
          image,
          abs(b) * random.uniform(20.0, 80.0),
          center=0.0,
          sigma=random.uniform(0.8, 4.0),
          mu=b
      )

      # Restore the original image before the next frame.
      image.blit(image_copy, (0, 0))

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface whose pixel data is modified in-place.
      Supports compatible 24-bit and 32-bit surface formats.

   :param float amplitude:
      Controls the maximum vertical displacement of the pixels,
      expressed in pixels.

      Larger values produce a stronger convection distortion.
      A value of ``0.0`` disables the transformation.

      This parameter can be varied over time using a periodic
      function to create animated heat turbulence.

   :param float center:
      Controls the center position of the Gaussian distribution.
      A value of ``0.0`` centers the Gaussian distribution at its
      default position.

      Defaults to ``0.0``.

   :param float sigma:
      Standard deviation of the Gaussian distribution, controlling
      the width of the convection effect.

      * Small values produce a narrower, more concentrated effect.
      * Larger values produce a wider, more diffuse effect.

      Defaults to ``2.0``.

   :param float mu:
      Controls the horizontal displacement or positioning of the
      Gaussian effect along the X-axis.

      Varying this parameter periodically, for example with a cosine
      function, can produce animated horizontal movement of the
      convection pattern.

      Defaults to ``0.0``.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is
   returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The operation modifies the original surface **in-place**.
   * Supports compatible 24-bit and 32-bit Pygame surfaces.
   * The distortion is based on a Gaussian distribution.
   * The primary displacement is vertical, along the Y-axis.
   * ``amplitude`` controls the maximum displacement intensity.
   * ``sigma`` controls the spatial width of the Gaussian effect.
   * ``center`` controls the Gaussian center position.
   * ``mu`` can be varied over time to animate the horizontal
     positioning of the effect.
   * For continuous animation, vary ``amplitude`` and ``mu`` using
     periodic functions such as sine or cosine.
   * Restore the original image between animation frames when
     repeatedly applying the effect, to avoid accumulating
     distortions on already modified pixels.

|

.. py:function:: horizontal_glitch(surface_, deformation, frequency, amplitude)

   Apply a horizontal glitch distortion to a Pygame surface in-place.

   This function produces a horizontal deformation effect by shifting
   image pixels along the horizontal axis. The displacement is
   controlled by a cosine-based signal, creating variations in the
   horizontal position of image regions.

   The ``deformation`` parameter controls the angular variation of
   the distortion, while ``frequency`` determines the frequency of
   the signal. The ``amplitude`` parameter controls the magnitude
   of the horizontal displacement.

   By varying these parameters over successive frames, the function
   can produce animated glitch effects, horizontal image instability,
   signal interference, and digital distortion.

   The operation modifies the supplied surface **in-place**, without
   returning a new surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import horizontal_glitch

      pygame.init()

      # Load a compatible 24-bit or 32-bit image.
      background = pygame.image.load("background.png").convert()

      FRAME = 0

      # Apply an animated horizontal glitch effect.
      horizontal_glitch(
          background,
          deformation=0.5,
          frequency=0.08,
          amplitude=FRAME % 20
      )

   **Parameters:**

   :param pygame.Surface surface_:
      Pygame surface whose pixel data is modified in-place.
      Supports compatible 24-bit and 32-bit surface formats.

   :param float deformation:
      Angular variation parameter, expressed in radians.
      Controls the variation of the horizontal deformation signal
      over time.

   :param float frequency:
      Frequency factor of the deformation signal.
      Controls how frequently the horizontal displacement varies
      across the image.

   :param float amplitude:
      Amplitude of the cosine-based deformation signal.
      Controls the magnitude of the horizontal pixel displacement.
      Larger values produce stronger horizontal distortion.

   **Returns:**

   :rtype: None

   The supplied surface is modified directly. No new surface is
   returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The operation modifies the original surface **in-place**.
   * Supports compatible 24-bit and 32-bit Pygame surfaces.
   * The distortion is applied horizontally.
   * The deformation is controlled by a cosine-based signal.
   * ``deformation``, ``frequency``, and ``amplitude`` control
     different aspects of the distortion.
   * Varying ``amplitude`` or ``deformation`` over successive frames
     can produce an animated digital glitch effect.
   * For continuous animation, restore the original image before
     applying the effect to the next frame to avoid cumulative
     distortion.

|

.. py:function:: horizontal_sglitch(surface_, array_, deformation, frequency, amplitude)

   Apply a horizontal glitch distortion to a Pygame surface using
   a pre-existing pixel array as the source image.

   This function produces a horizontal deformation effect by shifting
   image pixels along the horizontal axis according to a cosine-based
   distortion signal.

   Unlike :func:`horizontal_glitch`, which operates directly on the
   current surface contents, this function uses a supplied pixel
   array as the source of the image data. This allows the effect to
   be applied repeatedly to a static background without using an
   already distorted image as the source for subsequent frames.

   The ``deformation`` parameter controls the angular variation of
   the distortion signal, while ``frequency`` determines its
   frequency. The ``amplitude`` parameter controls the magnitude
   of the horizontal displacement.

   By varying these parameters over successive frames, the function
   can produce animated digital glitch effects, horizontal image
   instability, and signal interference.

   The destination surface is modified **in-place** using the
   supplied pixel array as the reference image.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import horizontal_sglitch

      pygame.init()

      # Load a compatible 24-bit or 32-bit image.
      background = pygame.image.load("background.png").convert()

      # Preserve the original pixel data.
      bgr_array = pygame.surfarray.array3d(background)

      FRAME = 0

      # Apply horizontal glitch distortion.
      horizontal_sglitch(
          background,
          bgr_array,
          deformation=0.5,
          frequency=0.08,
          amplitude=FRAME % 20
      )

   **Parameters:**

   :param pygame.Surface surface_:
      Destination Pygame surface whose pixel data is modified
      in-place. Supports compatible 24-bit and 32-bit surface formats.

   :param numpy.ndarray array_:
      NumPy array containing a copy of the original image pixel data.
      It is used as the source for the distortion rather than relying
      on the current contents of ``surface_``.

   :param float deformation:
      Angular variation parameter, expressed in radians.
      Controls the variation of the horizontal deformation signal
      over time.

   :param float frequency:
      Frequency factor of the deformation signal.
      Controls how frequently the horizontal displacement varies
      across the image.

   :param float amplitude:
      Amplitude of the cosine-based deformation signal.
      Controls the magnitude of the horizontal pixel displacement.
      Larger values produce stronger horizontal distortion.

   **Returns:**

   :rtype: None

   The destination surface is modified directly. No new surface
   is returned.

   **Raises:**

   No specific exceptions are documented for this function.

   **Notes:**

   * The destination surface is modified **in-place**.
   * Supports compatible 24-bit and 32-bit Pygame surfaces.
   * The supplied ``array_`` provides the reference pixel data
     for the distortion.
   * Using a static source array prevents the distortion from
     accumulating on previously modified surface pixels when the
     same original array is reused.
   * The distortion is applied horizontally using a cosine-based
     signal.
   * ``deformation``, ``frequency``, and ``amplitude`` control
     different aspects of the distortion.
   * Varying the parameters over successive frames can produce
     an animated glitch effect.
   * The source array should remain unchanged between frames if
     the intention is to repeatedly distort the same original image.

|

.. py:function:: bpf(surface_, threshold=128)

   Apply a Bright Pass Filter (BPF) to a Pygame surface in-place.

   The Bright Pass Filter extracts the bright regions of an image
   while suppressing darker areas. It evaluates the luminance of
   each pixel and removes pixels whose luminance is less than or
   equal to the specified threshold by setting them to black.

   Pixels with luminance above the threshold are retained and
   attenuated proportionally to the amount of brightness exceeding
   the threshold. This produces an image containing primarily
   highlights and bright details.

   Luminance is calculated using an integer approximation of the
   ITU-R BT.601 color conversion coefficients:

   .. math::

      Y = (77R + 150G + 29B) >> 8

   The operation is performed **in-place**, directly on the source
   surface. No new surface is returned.

   This filter is particularly useful as a preprocessing step for
   bloom, glow, light scattering, and other brightness-dependent
   post-processing effects.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import bpf

      pygame.init()

      # Load an image.
      image = pygame.image.load("image.png").convert()

      # Extract bright regions using the default threshold.
      bpf(image)

      # Use a higher threshold to retain only stronger highlights.
      bpf(image, threshold=200)

   **Parameters:**

   :param pygame.Surface surface_:
      Source Pygame surface whose pixel data is modified in-place.

   :param unsigned char threshold:
      Brightness threshold in the range ``[0, 255]``.

      * Pixels with luminance less than or equal to the threshold
        are set to black.
      * Pixels with luminance above the threshold are retained
        and attenuated according to the amount by which their
        luminance exceeds the threshold.

      Defaults to ``128``.

   **Returns:**

   :rtype: None

   The source surface is modified directly. No new surface is
   returned.

   **Raises:**

   :raises ValueError:
      If ``surface_`` is not a ``pygame.Surface`` instance.

   :raises ValueError:
      If the surface pixel buffer cannot be exposed as a compatible
      three-dimensional RGB view.

   **Notes:**

   * The operation modifies the original surface **in-place**.
   * The filter extracts bright image regions while suppressing
     pixels below the specified luminance threshold.
   * Luminance is calculated using an integer approximation of
     the ITU-R BT.601 coefficients.
   * The threshold comparison is inclusive: pixels with
     ``Y <= threshold`` are set to black.
   * Pixels above the threshold are attenuated proportionally
     to their brightness excess.
   * The filter is useful for preparing highlight information
     for bloom, glow, and other post-processing effects.

|

.. py:function:: bloom(surface_, threshold_, fast_=False, mask_=None)

   Apply an in-place bloom effect to a Pygame Surface.

   The bloom effect enhances bright regions of an image by detecting pixels
   whose brightness exceeds the specified threshold, extracting those bright
   regions, blurring them, and combining the blurred result with the original
   image.

   The function modifies the input Surface directly. It does not create or
   return a new Surface.

   Two processing modes are available:

   - ``fast_=False``: Processes the image at its original resolution, providing
     the highest visual quality at the cost of increased processing time.
   - ``fast_=True``: Uses an accelerated approximation by processing a
     reduced-resolution representation of the image and reconstructing the
     bloom result at the original resolution. Depending on image dimensions
     and configuration, this can provide approximately 10x to 80x faster
     processing, with some loss of visual precision.

   An optional spatial mask can control where the bloom effect is applied.
   Each uint8 mask value determines the contribution of the bloom effect at
   the corresponding pixel:

   - ``0``: Bloom completely disabled.
   - ``255``: Bloom fully enabled.
   - ``1..254``: Partially enabled bloom.

   If no mask is supplied, the bloom effect can be applied across the
   complete image.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import bloom

      pygame.init()

      screen = pygame.display.set_mode((800, 600))
      image = pygame.image.load("image.png").convert()

      # Apply full-quality bloom in-place.
      bloom(image, threshold_=128)

      # Apply the accelerated bloom approximation.
      bloom(image, threshold_=128, fast_=True)

      # Apply bloom using a spatial mask.
      # Mask values range from 0 (disabled) to 255 (fully enabled).
      import numpy as np

      mask = np.full((image.get_height(), image.get_width()), 255,
                     dtype=np.uint8)

      bloom(image, threshold_=128, mask_=mask)

      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source image or display Surface to which
      the bloom effect is applied. The Surface must use a compatible 24-bit
      or 32-bit SDL pixel format. It is modified in-place.
   :param unsigned char threshold_: Brightness threshold used by the
      bright-pass stage. Pixels whose brightness exceeds this threshold are
      selected as bright regions and contribute to the bloom effect.
      Valid range: ``0..255``. Lower values generally select more pixels and
      produce a stronger bloom effect, while higher values restrict the
      effect to brighter regions.
   :param bint fast_: Selects the bloom processing mode. ``False`` processes
      the image at full resolution for maximum visual quality. ``True`` uses
      an approximate reduced-resolution processing pipeline for improved
      performance. Default is ``False``.
   :param object mask_: Optional two-dimensional uint8 mask controlling the
      spatial contribution of the bloom effect. Its dimensions must
      correspond to the Surface dimensions, and its values must be in the
      range ``0..255``. Supported representations include a NumPy array or
      compatible Cython memoryview. A value of ``0`` disables bloom, ``255``
      enables it fully, and intermediate values provide partial
      contribution. If ``None``, no spatial mask is applied.

   **Returns:**

   :rtype: None

   The function does not return a new Surface. The input Surface is modified
   directly.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance.

   **Notes:**

   - The operation is performed in-place.
   - The bloom effect uses a bright-pass filtering stage to extract bright
     image regions before blurring and combining them with the original
     image.
   - ``threshold_`` controls which pixels contribute to the bright component.
   - ``fast_=False`` prioritizes visual quality by processing at full
     resolution.
   - ``fast_=True`` prioritizes speed through an approximate
     reduced-resolution bloom pipeline.
   - ``mask_`` allows localized or selective bloom effects.
   - The underlying implementation is provided by ``bloom_c()``.

|

.. py:function:: fisheye_footprint(w, h, centre_x, centre_y)

   Generate a fisheye lookup table containing the source coordinates required
   to apply a fisheye transformation.

   The function builds a three-dimensional NumPy array with shape
   ``(w, h, 2)``. Each output pixel is associated with a pair of source
   coordinates identifying the corresponding pixel location after the
   fisheye transformation.

   The generated lookup table can be reused to apply the same fisheye
   transformation to multiple images with identical dimensions and lens
   centre. Precomputing the coordinates avoids recalculating the
   transformation for every image.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import fisheye_footprint

      width = 800
      height = 600

      # Define the centre of the fisheye lens.
      centre_x = width // 2
      centre_y = height // 2

      # Generate the lookup table.
      footprint = fisheye_footprint(
          width,
          height,
          centre_x,
          centre_y
      )

      print(footprint.shape)  # (800, 600, 2)
      print(footprint.dtype)  # uint32

   **Parameters:**

   :param int w: Width of the lookup table, corresponding to the output
      image width.
   :param int h: Height of the lookup table, corresponding to the output
      image height.
   :param unsigned int centre_x: Horizontal coordinate of the fisheye lens
      centre.
   :param unsigned int centre_y: Vertical coordinate of the fisheye lens
      centre.

   **Returns:**

   :rtype: numpy.ndarray

   A three-dimensional NumPy array with shape ``(w, h, 2)`` and dtype
   ``numpy.uint32``. The final dimension stores the source pixel coordinates
   used by the fisheye transformation.

   **Notes:**

   - The function generates a lookup table; it does not modify an input
     Surface or image.
   - The returned array stores source coordinates for each output pixel.
   - The lookup table can be reused for multiple images having the same
     dimensions and fisheye lens centre.
   - The returned array uses ``numpy.uint32`` elements.

|

.. py:function:: generate_fisheye_map(coordinate_map, center_x, center_y, distortion_factor, lens_strength)

   Precompute a fisheye coordinate lookup table for image remapping.

   The function generates a mapping between destination image coordinates
   and their corresponding source coordinates after applying a fisheye lens
   distortion. For each destination pixel, the lookup table stores the source
   ``(x, y)`` coordinates from which the pixel should be sampled.

   The resulting map can be reused to apply the same fisheye transformation
   to multiple images without recalculating the geometric distortion for
   every image. It is designed to work with image-remapping functions such
   as ``fisheye_inplace_c()``.

   The lookup table is provided by the caller and populated directly by
   the function. Allocate it once and reuse it whenever possible to avoid
   unnecessary memory allocations.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import generate_fisheye_map

      width = 400
      height = 400

      # Allocate the coordinate lookup table.
      coordinate_map = np.empty(
          (height, width, 2),
          dtype=np.uint32
      )

      # Generate the fisheye mapping.
      generate_fisheye_map(
          coordinate_map,
          center_x=width * 0.5,
          center_y=height * 0.5,
          distortion_factor=1.0,
          lens_strength=0.6
      )

      # Reuse coordinate_map with compatible image-remapping operations.

   **Parameters:**

   :param unsigned int[:, :, ::1] coordinate_map: Output lookup table with
      shape ``(height, width, 2)`` and unsigned 32-bit integer elements.
      Each entry stores the source ``(x, y)`` coordinates corresponding to
      a destination pixel. The array must be allocated before calling the
      function and is populated in-place.
   :param float center_x: Horizontal coordinate of the fisheye lens centre,
      typically half the lookup table width.
   :param float center_y: Vertical coordinate of the fisheye lens centre,
      typically half the lookup table height.
   :param float distortion_factor: Controls the strength of the radial
      distortion. A value of ``1.0`` produces the default distortion.
      Values greater than ``1.0`` increase the magnification toward the
      image centre, while values below ``1.0`` reduce the distortion.
   :param float lens_strength: Controls the lens projection model.
      Positive values produce a diverging (convex) lens effect, negative
      values produce a converging (concave) lens effect, and values close
      to zero produce a subtler distortion.

   **Returns:**

   :rtype: None

   The function does not return a new array. The generated coordinate map
   is written directly into ``coordinate_map``.

   **Notes:**

   - The function precomputes the geometric mapping for a fisheye
     transformation.
   - The lookup table has the layout ``(height, width, 2)``.
   - The final dimension stores the source horizontal and vertical
     coordinates, respectively.
   - The coordinate map can be reused for multiple images with the same
     dimensions and fisheye parameters.
   - The lookup table is intended for use with image-remapping functions
     such as ``fisheye_inplace_c()``.
   - The function modifies ``coordinate_map`` in-place; it does not allocate
     or return the lookup table.

|

.. py:function:: fisheye(image, fisheye_model)

   Apply a precomputed fisheye transformation to a 24-bit Pygame Surface
   in-place.

   The function remaps the pixels of ``image`` using a coordinate lookup
   table previously generated by ``fisheye_footprint()``. For each
   destination pixel, the lookup table specifies the corresponding source
   pixel coordinates ``(x', y')``.

   Because the geometric transformation is precomputed, the function avoids
   recalculating the fisheye coordinates each time the effect is applied.
   This makes it suitable for efficiently applying the same fisheye effect
   to multiple frames or images with compatible dimensions.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import fisheye_footprint, fisheye

      pygame.init()

      image = pygame.image.load("image.png").convert()
      width, height = image.get_size()

      # Generate the fisheye lookup table.
      fisheye_model = fisheye_footprint(
          width,
          height,
          width // 2,
          height // 2
      )

      # Apply the precomputed fisheye effect in-place.
      fisheye(image, fisheye_model)

   **Parameters:**

   :param pygame.Surface image: 24-bit RGB Pygame Surface to transform.
      The Surface pixels are modified directly.
   :param unsigned int[:, :, ::1] fisheye_model: Precomputed fisheye
      coordinate lookup table with shape ``(width, height, 2)``.
      Each entry contains the source pixel coordinates ``(x', y')``
      corresponding to a destination pixel. The table must be generated
      using ``fisheye_footprint()`` and must match the dimensions of
      ``image``.

   **Returns:**

   :rtype: None

   The function does not return a new Surface. The input ``image`` is
   modified in-place.

   **Raises:**

   :raises TypeError: If ``image`` is not a ``pygame.Surface`` instance.
   :raises ValueError: If the Surface pixels cannot be accessed as a
      compatible 24-bit RGB array.

   **Notes:**

   - The function operates directly on the Surface pixel data.
   - No additional output image is created.
   - The fisheye transformation is precomputed and stored in
     ``fisheye_model``.
   - The lookup table must have the same dimensions as the input Surface.
   - Reusing the same lookup table avoids recomputing the geometric
     transformation for each application.

|

.. py:function:: tv_scan(surface_, space=5, frame=0, interlaced=False)

   Apply a CRT television scanline effect to a Pygame Surface in-place.

   The function darkens horizontal scanlines to reproduce the characteristic
   appearance of a CRT (Cathode Ray Tube) display. The vertical spacing
   between consecutive scanlines can be adjusted using ``space``.

   An optional interlaced mode simulates the alternating even and odd fields
   used by analog television standards such as PAL and NTSC. When enabled,
   the scanline pattern alternates between frames according to the parity
   of ``frame``, producing a subtle flickering effect similar to an
   interlaced CRT display.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import tv_scan

      pygame.init()

      screen = pygame.display.set_mode((800, 600))
      image = pygame.image.load("image.png").convert()

      clock = pygame.time.Clock()
      frame = 0
      running = True

      while running:
          for event in pygame.event.get():
              if event.type == pygame.QUIT:
                  running = False

          # Apply a CRT scanline effect.
          tv_scan(image, space=5)

          # Alternatively, enable interlaced scanlines.
          # tv_scan(image, space=5, frame=frame, interlaced=True)

          screen.blit(image, (0, 0))
          pygame.display.flip()

          frame += 1
          clock.tick(60)

      pygame.quit()

   **Parameters:**

   :param pygame.Surface surface_: Input 24-bit or 32-bit Pygame Surface.
      The image is modified directly, in-place.
   :param int space: Vertical spacing, in pixels, between consecutive
      scanlines. Must be greater than zero. Default is ``5``.
   :param unsigned int frame: Current frame index used when
      ``interlaced=True``. Its parity determines whether even or odd
      scanlines are processed. Ignored when interlacing is disabled.
      Default is ``0``.
   :param bint interlaced: Enables or disables interlaced scanline
      processing. If ``True``, alternating scanlines are processed on
      successive frames. If ``False``, the same scanline pattern is
      applied every frame. Default is ``False``.

   **Returns:**

   :rtype: None

   The function does not return a new Surface. The input Surface is modified
   in-place.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` instance
      or if ``space`` is not greater than zero.
   :raises ValueError: If the Surface pixels cannot be accessed through a
      compatible three-dimensional RGB memoryview.

   **Notes:**

   - The effect is applied directly to the source Surface.
   - No additional image buffer is created; pixel access uses an RGB
     memoryview.
   - ``space`` controls the vertical frequency of the scanline pattern.
   - ``interlaced=True`` alternates the processed scanlines according to
     the frame index, creating a CRT-like interlacing effect.
   - The function is a thin Python wrapper around the optimized Cython
     implementation ``tv_scanline_c()``.

|

.. py:function:: ripple(rows, cols, previous, current, rgb_array, dispersion=0.008)

   Run one iteration of a two-dimensional ripple simulation.

   This function acts as a Python-facing wrapper around the optimized
   C-level ripple kernel ``ripple_c()``. It validates the dimensions and
   memory layout of the wave-state buffers and RGB image array before
   forwarding them to the underlying implementation.

   The simulation uses two floating-point buffers to maintain the wave
   state between iterations:

   - ``previous`` contains the wave state from the previous iteration.
   - ``current`` receives the newly calculated wave state.

   The RGB array provides the image data used by the rendering stage.
   Its pixels are modified according to the simulated wave displacement.

   All three arrays must describe the same two-dimensional image domain.
   The wave-state buffers must have identical dimensions, and their
   dimensions must match the first two dimensions of ``rgb_array``.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import ripple

      rows = 600
      cols = 800

      # Allocate the two wave-state buffers.
      previous = np.zeros((rows, cols), dtype=np.float32)
      current = np.zeros((rows, cols), dtype=np.float32)

      # Create an RGB image array.
      rgb_array = np.zeros((rows, cols, 3), dtype=np.uint8)

      # Run one iteration of the ripple simulation.
      result = ripple(
          rows,
          cols,
          previous,
          current,
          rgb_array,
          dispersion=0.008
      )

      # Prepare the buffers for the next iteration.
      previous, current = current, previous

   **Parameters:**

   :param Py_ssize_t rows: Number of rows in the ripple simulation.
      Must match the first dimension of both wave-state buffers and
      ``rgb_array``.
   :param Py_ssize_t cols: Number of columns in the ripple simulation.
      Must match the second dimension of both wave-state buffers and
      ``rgb_array``.
   :param float[:, ::1] previous: Read-only wave-state buffer containing
      the result of the previous simulation iteration. Its shape must be
      ``(rows, cols)``. The second dimension must be contiguous.
   :param float[:, ::1] current: Writable wave-state buffer used to store
      the newly calculated ripple state. Its shape must be
      ``(rows, cols)``. The second dimension must be contiguous.
   :param unsigned char[:, :, :] rgb_array: RGB image array used by the
      rendering stage. Its first two dimensions must be ``(rows, cols)``,
      and its final dimension must contain exactly three RGB components.
   :param float dispersion: Controls the propagation behavior of the
      simulated wave. Smaller values generally produce weaker, more slowly
      changing displacement, while larger values produce stronger wave
      propagation. Default is ``0.008``.

   **Returns:**

   :rtype: tuple

   Returns the tuple produced by the underlying ``ripple_c()`` kernel.
   The exact contents depend on the implementation of the C-level
   function.

   **Raises:**

   :raises ValueError: If ``rows`` or ``cols`` do not match the supplied
      arrays, or if the arrays do not have compatible dimensions.

   **Notes:**

   - The function performs lightweight validation before delegating the
     computationally intensive work to ``ripple_c()``.
   - ``previous`` is used as the input wave-state buffer, while
     ``current`` receives the newly calculated state.
   - ``current`` must be writable; ``previous`` is only read by the
     wrapper.
   - The RGB image array is modified by the ripple rendering stage.
   - The ``float[:, ::1]`` memoryview declaration requires the last
     dimension of each wave-state buffer to be contiguous, allowing
     efficient row-wise access in the C-level implementation.
   - For successive simulation iterations, the roles of ``previous`` and
     ``current`` are typically exchanged.

|

.. py:function:: ripple_seabed(cols, rows, previous, current, texture, background, dispersion=0.008)

   Run a two-dimensional seabed ripple simulation and render the resulting
   wave displacement onto an RGB background buffer.

   This function acts as a high-level wrapper around the optimized C-level
   kernel ``ripple_seabed_c()``. It validates the input buffers before
   forwarding them to the underlying implementation.

   The simulation combines several processing stages:

   - **Wave simulation:** Calculates the wave propagation using a
     four-neighbour stencil.
   - **Damping:** Applies energy dissipation to control the propagation
     and gradual attenuation of the waves.
   - **Texture displacement:** Uses radial displacement mapping to simulate
     the distortion of a seabed texture.
   - **Background rendering:** Writes the resulting displaced texture into
     the RGB background buffer.

   Two floating-point buffers are used to maintain the wave state between
   iterations. ``previous`` contains the previous wave state, while
   ``current`` receives the newly calculated state.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import ripple_seabed

      cols = 800
      rows = 600

      # Allocate the wave-state buffers.
      previous = np.zeros((rows, cols), dtype=np.float32)
      current = np.zeros((rows, cols), dtype=np.float32)

      # Create a static RGB seabed texture.
      texture = np.zeros((rows, cols, 3), dtype=np.uint8)

      # Allocate the RGB output background.
      background = np.zeros((rows, cols, 3), dtype=np.uint8)

      # Run one iteration of the seabed ripple simulation.
      result = ripple_seabed(
          cols,
          rows,
          previous,
          current,
          texture,
          background,
          dispersion=0.008
      )

      # Unpack the returned buffers.
      current, previous, background = result

   **Parameters:**

   :param int cols: Width of the simulation grid, in pixels. Must correspond
      to the second dimension of the wave-state buffers and the image arrays.
   :param int rows: Height of the simulation grid, in pixels. Must correspond
      to the first dimension of the wave-state buffers and the image arrays.
   :param float[:, ::1] previous: Read-only two-dimensional floating-point
      buffer containing the previous wave state. Its shape must be
      ``(rows, cols)``. The second dimension must be contiguous.
   :param float[:, ::1] current: Writable two-dimensional floating-point
      buffer used to store the updated wave state. Its shape must be
      ``(rows, cols)``. The second dimension must be contiguous.
   :param unsigned char[:, :, ::1] texture: Read-only three-dimensional
      uint8 RGB texture used as the source for displacement mapping.
      Its expected layout is ``(rows, cols, 3)``. The final dimension
      must be contiguous.
   :param unsigned char[:, :, :] background: Writable three-dimensional
      uint8 RGB buffer receiving the rendered, displaced texture.
      Its expected layout is ``(rows, cols, 3)``.
   :param float dispersion: Energy dissipation factor controlling the
      damping strength of the simulated waves. Default is ``0.008``.

   **Returns:**

   :rtype: tuple

   Returns a tuple containing the updated buffers:

   ``(current, previous, background)``

   The tuple provides the wave-state buffers and the rendered RGB background
   for subsequent simulation iterations or display.

   **Notes:**

   - The computationally intensive operations are delegated to
     ``ripple_seabed_c()``.
   - ``previous`` and ``current`` are used as alternating wave-state
     buffers across simulation iterations.
   - ``texture`` provides the static source image used for radial
     displacement mapping.
   - ``background`` receives the rendered RGB result.
   - The wave-state buffers must have matching dimensions, and the image
     buffers must describe the same simulation grid.
   - The function uses memoryviews to pass image and simulation data
     efficiently to the C-level implementation.

|

.. py:function:: ripple_seabed1d(cols, rows, previous, current, texture, background, bytesize, dispersion=0.008)

   Run a one-dimensional seabed ripple simulation using flattened image
   and wave-state buffers.

   This function is a lightweight wrapper around the optimized C-level
   kernel ``ripple_seabed1d_c()``. It validates the input dimensions,
   buffer sizes, and simulation parameters before forwarding the
   memoryviews to the underlying implementation.

   Unlike ``ripple_seabed()``, which uses two-dimensional wave-state
   buffers and three-dimensional image arrays, this implementation uses
   contiguous one-dimensional buffers. The wave-state arrays contain
   ``rows * cols`` floating-point elements, while the texture and
   background buffers contain flattened RGB or RGBA pixel data.

   The simulation updates the wave state and uses the resulting
   displacement to render the seabed texture into the output background.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import ripple_seabed1d

      cols = 800
      rows = 600
      bytesize = 3

      # Allocate flattened wave-state buffers.
      previous = np.zeros(rows * cols, dtype=np.float32)
      current = np.zeros(rows * cols, dtype=np.float32)

      # Allocate flattened RGB image buffers.
      texture = np.zeros(rows * cols * bytesize, dtype=np.uint8)
      background = np.zeros(rows * cols * bytesize, dtype=np.uint8)

      # Run one iteration of the seabed ripple simulation.
      result = ripple_seabed1d(
          cols,
          rows,
          previous,
          current,
          texture,
          background,
          bytesize,
          dispersion=0.008
      )

      # Retrieve the updated buffers.
      current, previous, background = result

   **Parameters:**

   :param int cols: Width of the simulation grid, in pixels.
   :param int rows: Height of the simulation grid, in pixels.
   :param const float[::1] previous: Read-only flattened floating-point
      buffer containing the previous wave-height state. It must contain
      exactly ``rows * cols`` elements.
   :param float[::1] current: Writable flattened floating-point buffer
      receiving the updated wave-height state. It must contain
      ``rows * cols`` elements and is modified in-place.
   :param const unsigned char[::1] texture: Read-only flattened source
      image buffer containing RGB or RGBA pixel data. Its expected size
      is ``rows * cols * bytesize`` bytes.
   :param unsigned char[::1] background: Writable flattened output image
      buffer receiving the rendered seabed texture. Its expected size
      is ``rows * cols * bytesize`` bytes.
   :param unsigned short int bytesize: Number of bytes per pixel.
      Supported values are:

      - ``3``: RGB format.
      - ``4``: RGBA format.
   :param float dispersion: Wave damping coefficient controlling energy
      dissipation during the simulation. Must be non-negative.
      Default is ``0.008``.

   **Returns:**

   :rtype: tuple

   Returns a tuple containing the updated buffers:

   ``(current, previous, background)``

   The returned buffers can be reused in subsequent simulation iterations.

   **Raises:**

   :raises ValueError: If the dimensions, buffer sizes, pixel format, or
      simulation parameters are invalid.

   **Notes:**

   - The computationally intensive simulation is delegated to
     ``ripple_seabed1d_c()``.
   - All input image buffers use a flattened, contiguous memory layout.
   - The wave-state buffers contain one floating-point value per
     simulation pixel.
   - ``texture`` is read-only and provides the source image data.
   - ``current`` and ``background`` are writable output buffers.
   - ``bytesize`` determines the pixel format and the expected image
     buffer sizes.
   - The flattened buffer layout avoids the indexing overhead associated
     with multidimensional memoryviews.

|

.. py:function:: heatmap(surface_, rgb_=True)

   Apply an in-place wavelength-based heatmap transformation to a Pygame
   Surface.

   The function converts the input image into a false-color spectral
   representation based on visible light wavelengths, approximately
   ``380 nm`` to ``749 nm``.

   The transformation uses the combined RGB intensity
   (``R + G + B``) of each pixel to select a corresponding color from a
   precomputed wavelength spectrum lookup table.

   The resulting heatmap provides a visual representation of pixel
   intensity using spectral colors:

   - Dark pixels are mapped to violet and blue wavelengths.
   - Bright pixels are mapped to yellow and red wavelengths.

   The transformation modifies the original Surface directly. No new
   image or Surface is returned.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import heatmap

      pygame.init()

      # Load an image with an alpha channel.
      image = pygame.image.load("../Assets/px.png").convert_alpha()

      # Apply the heatmap using RGB channel ordering.
      heatmap(image, rgb_=True)

      # Alternatively, use BGR ordering for OpenCV compatibility.
      # heatmap(image, rgb_=False)

      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Input 24-bit or 32-bit Pygame Surface
      to transform. Supported formats include 24-bit RGB/BGR and 32-bit
      RGBA/BGRA surfaces. The Surface is modified in-place.
   :param bint rgb_: Selects the output color channel ordering:

      - ``True``: RGB output format.
      - ``False``: BGR output format, useful for compatibility with
        OpenCV image processing.

      Default is ``True``.

   **Returns:**

   :rtype: None

   The function does not return a new image. The input Surface is modified
   directly.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a valid ``pygame.Surface``
      instance.

   **Notes:**

   - The transformation is based on the combined RGB intensity of each
     pixel rather than its individual color components.
   - A precomputed wavelength spectrum lookup table is used to convert
     pixel intensity into spectral colors.
   - The visible wavelength range is approximately ``380 nm`` to
     ``749 nm``.
   - Both 24-bit and 32-bit compatible Surface formats are supported.
   - For 32-bit surfaces, the alpha channel is preserved; only the RGB
     color components are modified.
   - Setting ``rgb_=False`` produces BGR channel ordering for
     applications such as OpenCV.
   - The operation is performed in-place without creating an additional
     output Surface.

|

.. py:function:: predator_vision(surface_, sobel_threshold=12, bpf_threshold=50, bloom_threshold=50, inv_colormap=False, fast=False, blend=pygame.BLEND_RGB_ADD)

   Apply a Predator Vision effect to a Pygame Surface using a combination
   of image-processing filters.

   This function simulates a stylized predator-vision display by combining
   several visual processing stages, including Sobel edge detection,
   Bright Pass Filtering (BPF), bloom effects, and colormap transformation.

   The processing pipeline enhances image edges, extracts bright regions,
   adds a glow around those regions, and applies a spectral color mapping.
   The colormap can optionally be inverted to produce an alternative
   visual appearance.

   An optional fast mode provides an accelerated approximation of the
   processing pipeline, trading some visual quality for improved
   performance. A Pygame blending mode can also be specified to control
   how the processed result is combined with the original image.

   Unlike in-place effects, this function returns a new 24-bit Pygame
   Surface containing the processed image. The original input Surface
   is not used as the output object.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import predator_vision

      pygame.init()

      image = pygame.image.load("image.png").convert()

      # Apply Predator Vision with default settings.
      result = predator_vision(image)

      # Use custom thresholds and inverted colormap.
      result = predator_vision(
          image,
          sobel_threshold=80,
          bpf_threshold=0,
          bloom_threshold=0,
          inv_colormap=True,
          fast=True
      )

      # Display the processed image.
      screen = pygame.display.set_mode(result.get_size())
      screen.blit(result, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source image to process. Must be a
      compatible 24-bit or 32-bit Pygame Surface.
   :param unsigned int sobel_threshold: Threshold used by Sobel edge
      detection to determine which image gradients are considered edges.
      Default is ``12``.
   :param unsigned int bpf_threshold: Brightness threshold used by the
      Bright Pass Filter (BPF) to select bright image regions.
      Default is ``50``.
   :param unsigned int bloom_threshold: Threshold controlling which
      bright regions contribute to the bloom effect. Default is ``50``.
   :param bint inv_colormap: Controls whether the colormap is inverted.
      If ``True``, the alternative inverted color mapping is applied.
      Default is ``False``.
   :param bint fast: Enables or disables accelerated processing.
      If ``True``, an approximate processing mode is used to improve
      performance at the expense of some visual quality. Default is
      ``False``.
   :param int blend: Pygame blending mode applied after the image
      processing stages. Accepts a compatible ``pygame.BLEND_*`` mode.
      Default is ``pygame.BLEND_RGB_ADD``.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new 24-bit Pygame Surface containing the Predator Vision
   effect. The returned Surface is separate from the input Surface.

   **Notes:**

   - The effect combines Sobel edge detection, Bright Pass Filtering,
     bloom processing, and colormap transformation.
   - ``sobel_threshold`` controls edge detection sensitivity.
   - ``bpf_threshold`` controls the extraction of bright image regions.
   - ``bloom_threshold`` controls the bright regions used by the bloom
     stage.
   - ``inv_colormap=True`` selects the inverted colormap.
   - ``fast=True`` prioritizes processing speed over visual precision.
   - ``blend`` determines the Pygame blending operation applied after
     the processing stages.
   - The result is returned as a new 24-bit Surface; the input Surface
     is not returned as the processed output.

|

.. py:function:: blood(image, blood_mask, intensity)

   Apply a blood overlay effect to a Pygame Surface in-place.

   The function applies a blood effect to an existing Pygame Surface using
   a normalized floating-point mask. The mask defines the shape and spatial
   distribution of the effect, while ``intensity`` controls its overall
   strength.

   The input Surface is modified directly. No additional image or Surface
   is created.

   The blood mask is typically generated from the alpha channel of an
   image, allowing blood splatters, vignettes, and damage overlays to be
   applied selectively. Each mask value determines the local contribution
   of the effect:

   - ``0.0``: No blood effect.
   - ``1.0``: Maximum mask contribution.
   - Intermediate values: Proportional mask contribution.

   **Example Usage:**

   .. code-block:: python

      import pygame
      import numpy as np
      from PygameShader.shader import blood

      pygame.init()

      # Load and prepare the background image.
      background = pygame.image.load(
          "../Assets/Aliens.jpg"
      ).convert()

      background = pygame.transform.smoothscale(
          background,
          (800, 600)
      )

      image = background.copy()

      # Load the blood overlay and extract its alpha channel.
      blood_surface = pygame.image.load(
          "../Assets/redvignette.png"
      ).convert_alpha()

      blood_surface = pygame.transform.smoothscale(
          blood_surface,
          (800, 600)
      )

      blood_mask = np.asarray(
          pygame.surfarray.pixels_alpha(blood_surface) / 255.0,
          dtype=np.float32
      )

      # Apply the blood effect in-place.
      blood(image, blood_mask, intensity=0.8)

   **Parameters:**

   :param pygame.Surface image: Target Surface to modify. Must use a
      compatible 24-bit or 32-bit pixel format. The Surface is modified
      in-place.
   :param float[:, :] blood_mask: Two-dimensional normalized floating-point
      mask with shape ``(width, height)``. Each value must be in the range
      ``[0.0, 1.0]``, where ``0.0`` represents no effect and ``1.0``
      represents maximum mask contribution. The mask dimensions must match
      the target Surface.
   :param float intensity: Overall intensity of the blood overlay.
      Valid range is ``[0.0, 1.0]``. A value of ``0.0`` disables the effect,
      while ``1.0`` applies the maximum intensity.

   **Returns:**

   :rtype: None

   The function does not return a new Surface. The input ``image`` is
   modified directly.

   **Raises:**

   :raises ValueError: If ``image`` is not a valid ``pygame.Surface``
      instance.
   :raises ValueError: If ``intensity`` is outside the range ``[0.0, 1.0]``.
   :raises ValueError: If the Surface dimensions do not match the
      dimensions of ``blood_mask``.
   :raises ValueError: If the Surface pixels cannot be accessed as a
      compatible three-dimensional RGB array.

   **Notes:**

   - The operation is performed in-place without creating an image copy.
   - ``blood_mask`` controls the spatial distribution of the overlay.
   - The mask is typically derived from the alpha channel of a separate
     overlay image and normalized to the range ``[0.0, 1.0]``.
   - The ``intensity`` parameter controls the overall strength of the
     effect independently of the mask values.
   - Both 24-bit and 32-bit compatible Pygame Surface formats are supported.
   - The computationally intensive pixel processing is delegated to the
     optimized Cython routine ``blood_inplace_c()``.

|

.. py:function:: mirroring_array(rgb_array)

   Generate a mirrored copy of a three-dimensional NumPy image array.

   The function mirrors the pixel data of the input array and returns the
   resulting image as a new NumPy array. The original input array remains
   unchanged.

   The input is expected to have the shape ``(width, height, 3)`` and
   contain unsigned 8-bit pixel components. The function is not restricted
   to RGB channel ordering; arrays using other three-channel formats, such
   as BGR, can also be supplied.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import mirroring_array, make_surface

      pygame.init()

      image = pygame.image.load("image.png").convert()

      # Obtain the RGB pixel array.
      rgb_array = pygame.surfarray.pixels3d(image)

      # Generate a mirrored copy.
      mirrored_array = mirroring_array(rgb_array)

      # Release the Surface pixel view before further Surface operations.
      del rgb_array

      # Create a new Surface from the mirrored array.
      mirrored_surface = make_surface(mirrored_array)

   **Parameters:**

   :param unsigned char[:, :, :] rgb_array: Three-dimensional image array
      with shape ``(width, height, 3)`` and ``numpy.uint8`` elements.
      The array contains three pixel components per pixel and may use
      RGB, BGR, or another three-channel ordering. The input array is
      read-only from the perspective of this function.

   **Returns:**

   :rtype: numpy.ndarray

   Returns a new three-dimensional NumPy array with shape
   ``(width, height, 3)`` and dtype ``numpy.uint8``, containing the
   mirrored pixel data.

   **Notes:**

   - The function returns a new array rather than modifying the input.
   - The original ``rgb_array`` remains unchanged.
   - The returned array uses the same three-channel pixel representation
     as the input.
   - The resulting array can be passed to ``make_surface()`` to create
     a new Pygame Surface.

|

.. py:function:: mirroring(surface_)

   Apply a horizontal mirroring effect to a Pygame Surface.

   The function reflects the image horizontally, reversing the pixel
   positions along the horizontal axis. The transformation is performed
   directly on the original surface (in-place), without creating or
   returning a new Surface.

   The function supports Pygame surfaces using compatible 24-bit or
   32-bit pixel formats.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import mirroring

      pygame.init()

      image = pygame.image.load("../Assets/px.png").convert()

      # Apply horizontal mirroring directly to the image.
      mirroring(image)

      # Display the mirrored image.
      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: The Pygame Surface to be mirrored.
      Must use a compatible 24-bit or 32-bit pixel format. The original
      surface is modified directly.

   **Returns:**

   :rtype: None

   The function returns ``None``. The horizontal mirroring effect is
   applied directly to ``surface_``.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a valid Pygame Surface.
   :raises ValueError: If the surface pixel format is incompatible with
      the mirroring operation.

   **Notes:**

   - The transformation is performed in-place.
   - The original surface is modified; no new Surface is returned.
   - The effect reflects the image horizontally, not vertically.
   - Compatible 24-bit and 32-bit surfaces are supported.

|

.. py:function:: sharpen(surface_)

   Apply a 3×3 sharpening convolution filter to a Pygame Surface.

   The function increases local contrast around edges, making fine details
   and contours more pronounced. The sharpening operation is performed
   directly on the supplied surface (in-place).

   Internally, the function obtains direct access to the surface pixel
   buffer and creates a temporary copy of the original pixel data. Both
   buffers are passed to the optimized C implementation
   ``sharpen_1d_c``. Using the original pixel data as the convolution
   source prevents modified pixels from affecting subsequent calculations
   during the filtering process.

   The function supports compatible 24-bit RGB and 32-bit RGBA surfaces.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import sharpen

      pygame.init()

      # Load and sharpen a 24-bit image.
      image = pygame.image.load("image.png").convert()
      sharpen(image)

      # Load and sharpen a 32-bit image with per-pixel alpha.
      image_alpha = pygame.image.load("image.png").convert_alpha()
      sharpen(image_alpha)

   **Parameters:**

   :param pygame.Surface surface_: The Pygame Surface to sharpen.
      Must use a compatible 24-bit RGB or 32-bit RGBA pixel format.
      The original surface is modified directly.

   **Returns:**

   :rtype: None

   The function returns ``None``. The sharpening filter is applied
   directly to ``surface_``.

   **Raises:**

   :raises AssertionError: If ``surface_`` is not a ``pygame.Surface``
      instance.
   :raises ValueError: If the surface pixel buffer cannot be accessed
      or if the surface uses an unsupported pixel format.

   **Notes:**

   - The operation modifies the original surface in-place.
   - Supports compatible 24-bit RGB and 32-bit RGBA surfaces.
   - A temporary copy of the original pixel buffer is created to ensure
     correct convolution calculations.
   - Pixel processing is delegated to the optimized C function
     ``sharpen_1d_c``.

|

.. py:function:: sharpen_1d(w, h, bgr_array, format_32=False)

   Apply a 3×3 sharpening convolution filter to a flattened image buffer.

   The function sharpens an image stored in a contiguous one-dimensional
   ``uint8`` buffer. It applies the following convolution kernel to each
   color channel:

   .. code-block:: text

      [  0, -1,  0 ]
      [ -1,  5, -1 ]
      [  0, -1,  0 ]

   This kernel increases local contrast around edges, making image details
   and contours more pronounced. Border pixels are processed using edge
   clamping: coordinates outside the image boundaries are replaced by the
   nearest valid edge coordinates.

   The operation is performed in-place. Internally, a temporary copy of
   the original buffer is created so that convolution calculations always
   read the unmodified source pixels.

   The function supports packed 24-bit (3 bytes per pixel) and 32-bit
   (4 bytes per pixel) image formats. It is independent of channel
   ordering and can process RGB, BGR, RGBA, BGRA, or equivalent formats.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import sharpen_1d

      image = pygame.image.load("image.png").convert()

      width, height = image.get_size()

      # Obtain a contiguous buffer containing the image pixels.
      pixel_buffer = image.get_buffer()

      # Apply sharpening to a 24-bit image.
      sharpen_1d(width, height, pixel_buffer, False)

      # For a 32-bit image, use convert_alpha() and format_32=True.
      image_rgba = pygame.image.load("image.png").convert_alpha()
      width, height = image_rgba.get_size()
      pixel_buffer = image_rgba.get_buffer()

      sharpen_1d(width, height, pixel_buffer, True)

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels. Must be greater than zero.

   :param Py_ssize_t h: Image height in pixels. Must be greater than zero.

   :param unsigned char[::1] bgr_array: Contiguous one-dimensional
      ``uint8`` image buffer containing packed pixel data. The expected
      buffer length is ``w * h * 3`` for 24-bit images or
      ``w * h * 4`` for 32-bit images.

   :param bool format_32: Selects the pixel format. If ``False`` (default),
      the buffer is interpreted as a 24-bit image with 3 bytes per pixel.
      If ``True``, it is interpreted as a 32-bit image with 4 bytes per
      pixel.

   **Returns:**

   :rtype: None

   The function returns ``None``. The supplied buffer is modified
   directly.

   **Raises:**

   :raises ValueError: If the image dimensions are invalid or if the
      buffer length does not match the specified dimensions and pixel
      format.

   **Notes:**

   - The operation modifies ``bgr_array`` in-place.
   - Supports 24-bit and 32-bit packed pixel buffers.
   - Channel ordering does not affect the sharpening calculation.
   - Border handling uses edge clamping.
   - A temporary copy of the source buffer is created internally to
     prevent already-modified pixels from affecting convolution results.

|

.. py:function:: sharpen_1d_cp(w, h, bgr_array, format_32=False)

   Apply a 3×3 sharpening convolution filter to a flattened image buffer
   and return the result as a new NumPy array.

   The function sharpens an image represented by a contiguous,
   one-dimensional ``uint8`` buffer. It applies the following cross-shaped
   convolution kernel independently to each color channel:

   .. code-block:: text

      [  0, -1,  0 ]
      [ -1,  5, -1 ]
      [  0, -1,  0 ]

   The filter enhances edges and fine details by increasing local contrast
   around each pixel.

   Unlike ``sharpen_1d``, this function does not modify the source buffer.
   It allocates and returns a new contiguous NumPy array containing the
   sharpened image data.

   Both 24-bit (3 bytes per pixel) and 32-bit (4 bytes per pixel) formats
   are supported. The algorithm is independent of channel ordering and
   works with RGB, BGR, RGBA, and BGRA layouts. For 32-bit images, the
   alpha channel is preserved unchanged.

   Edge pixels are copied directly from the source buffer because the
   convolution kernel cannot be fully evaluated at image boundaries.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import sharpen_1d_cp

      # Load a 32-bit RGBA image.
      image = pygame.image.load("image.png").convert_alpha()
      width, height = image.get_size()

      # Obtain the source pixel buffer.
      source_buffer = image.get_buffer()

      # Generate a sharpened copy.
      sharpened_array = sharpen_1d_cp(
          width,
          height,
          source_buffer,
          True
      )

      # Create a new Surface from the resulting RGBA data.
      sharpened_image = pygame.image.frombuffer(
          sharpened_array,
          (width, height),
          "RGBA"
      ).convert_alpha()

      # The original image remains unchanged.

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels. Must be greater than zero.

   :param Py_ssize_t h: Image height in pixels. Must be greater than zero.

   :param unsigned char[::1] bgr_array: Contiguous one-dimensional
      ``uint8`` image buffer containing packed pixel data. The expected
      buffer length is ``w * h * 3`` for 24-bit images or
      ``w * h * 4`` for 32-bit images.

   :param bool format_32: Specifies the pixel format. If ``False``
      (default), the buffer is interpreted as a 24-bit image with
      3 bytes per pixel. If ``True``, it is interpreted as a 32-bit
      image with 4 bytes per pixel.

   **Returns:**

   :rtype: numpy.ndarray

   Returns a newly allocated, contiguous, one-dimensional NumPy array
   with dtype ``numpy.uint8``. The output contains the sharpened image
   data and has the same size and pixel format as the input buffer.

   **Raises:**

   :raises ValueError: If ``w`` or ``h`` is less than or equal to zero,
      or if the input buffer length does not match the specified image
      dimensions and pixel format.

   **Notes:**

   - The source buffer is never modified.
   - A new contiguous NumPy array is allocated for the output.
   - Supports 24-bit RGB/BGR and 32-bit RGBA/BGRA layouts.
   - Channel ordering does not affect the sharpening calculation.
   - The alpha channel is preserved unchanged for 32-bit images.
   - Edge pixels are copied unchanged rather than processed by the
     convolution kernel.
   - Unlike ``sharpen_1d``, this function returns a new array instead
     of modifying the input buffer in-place.

|

.. py:function:: dirt_lens(surface_, lens_model_, flag_=BLEND_RGB_ADD, light_=0.0)

   Apply a dirt-lens overlay effect to a Pygame Surface in-place.

   The function simulates optical artifacts caused by dust, dirt,
   fingerprints, smudges, and other contamination on a camera lens.
   It blends a lens contamination texture with the destination surface
   using the specified Pygame RGB blending mode.

   Before blending, the intensity of the lens texture is adjusted
   according to ``light_``. Negative values reduce the intensity of
   the overlay, positive values increase it, and ``0.0`` leaves the
   texture intensity unchanged.

   The blending operation is delegated to the optimized lower-level
   implementation ``dirt_lens_c``.

   The lens texture must have the same dimensions as the destination
   surface.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import dirt_lens

      pygame.init()

      # Load the destination image.
      image = pygame.image.load("image.png").convert()

      # Load the lens contamination texture.
      lens_texture = pygame.image.load("lens_dirt.png").convert()

      # Apply the dirt-lens effect using additive blending.
      dirt_lens(
          image,
          lens_texture,
          pygame.BLEND_RGB_ADD,
          0.25
      )

      # The original image is modified directly.

   **Parameters:**

   :param pygame.Surface surface_: Destination Pygame Surface to modify.
      The surface is modified directly (in-place).

   :param pygame.Surface lens_model_: Lens contamination texture used
      as the overlay. It must have the same dimensions as ``surface_``.
      This source texture is not modified.

   :param unsigned char flag_: Pygame RGB blending mode used to combine
      the lens texture with the destination surface.
      Defaults to ``BLEND_RGB_ADD``.

   :param float light_: Brightness adjustment applied to the lens
      texture before blending. Must be in the range ``[-1.0, 1.0]``.
      Negative values decrease the overlay intensity, ``0.0`` leaves
      it unchanged, and positive values increase its intensity.

   **Returns:**

   :rtype: None

   The function returns ``None``. The blending effect is applied
   directly to ``surface_``.

   **Raises:**

   :raises TypeError: If ``surface_`` or ``lens_model_`` is not a
      ``pygame.Surface`` instance.

   :raises ValueError: If ``light_`` is outside the valid range
      ``[-1.0, 1.0]``.

   **Notes:**

   - The destination surface is modified in-place.
   - The lens texture is used as the source overlay and remains unchanged.
   - Both surfaces must have matching dimensions before the function
     is called.
   - The ``flag_`` parameter controls the Pygame RGB blending mode.
   - The blending operation is performed by ``dirt_lens_c``.

|

.. py:function:: dithering(surface_)

   Apply Floyd-Steinberg error-diffusion dithering to a Pygame Surface.

   The function converts a 24-bit or 32-bit image into an 8-color image
   by independently quantizing the red, green, and blue channels to
   one bit per channel (either ``0`` or ``255``).

   To preserve visual detail despite the reduced color depth, the
   quantization error produced at each pixel is distributed to
   neighboring pixels using the Floyd-Steinberg error-diffusion
   algorithm.

   The source surface is first converted into a contiguous RGB NumPy
   array before processing. The original surface remains unchanged,
   and the function creates and returns a new 24-bit Pygame Surface.
   Any alpha channel in the source image is discarded.

   The resulting image is restricted to the following eight colors:

   - Black
   - Red
   - Green
   - Blue
   - Yellow
   - Magenta
   - Cyan
   - White

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import dithering

      pygame.init()

      # Load the original image.
      image = pygame.image.load("image.png").convert()

      # Generate a new 8-color dithered image.
      dithered_image = dithering(image)

      # Display or save the resulting image.
      pygame.image.save(dithered_image, "dithered_image.png")

   **Parameters:**

   :param pygame.Surface surface_: Input Pygame Surface to process.
      Supports compatible 24-bit RGB and 32-bit RGBA formats.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new 24-bit Pygame Surface containing the dithered image.
   The output uses an RGB format and contains only the eight colors
   produced by the one-bit-per-channel quantization.

   **Raises:**

   :raises ValueError: If ``surface_`` is not a ``pygame.Surface``
      instance or if its pixel data cannot be accessed as a contiguous
      RGB array.

   **Notes:**

   - The original surface is never modified.
   - A new 24-bit Pygame Surface is returned.
   - The output contains at most eight possible RGB colors.
   - Floyd-Steinberg error diffusion helps preserve apparent detail
     when reducing the color depth.
   - The alpha channel is discarded, if present in the input.

|

.. py:function:: dithering_inplace(surface_)

   Apply Floyd-Steinberg error-diffusion dithering directly to a Pygame
   Surface.

   The function reduces the image color depth by applying the
   Floyd-Steinberg dithering algorithm to the surface's RGB pixel data.
   Unlike ``dithering()``, which returns a new surface, this function
   modifies the original surface in-place.

   The surface pixels are accessed through a three-dimensional memoryview
   and copied into a temporary signed 16-bit working buffer. This
   intermediate representation is necessary because error diffusion
   can produce temporary pixel values below ``0`` or above ``255``.
   A signed 16-bit buffer can safely accommodate these intermediate
   values, unlike an unsigned 8-bit buffer.

   The optimized C implementation ``dithering_inplace_c()`` performs
   the error-diffusion processing using integer arithmetic.

   Quantization errors are distributed to neighboring pixels according
   to the standard Floyd-Steinberg diffusion matrix:

   .. code-block:: text

          X   7/16
      3/16 5/16 1/16

   Here, ``X`` represents the current pixel being processed. The
   neighboring pixels receive fractions of its quantization error,
   helping preserve apparent image detail despite the reduced color
   depth.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import dithering_inplace

      pygame.init()

      # Load a 24-bit image.
      image = pygame.image.load("image.png").convert()

      # Apply dithering directly to the original surface.
      dithering_inplace(image)

      # The image now contains the dithered pixel data.
      pygame.image.save(image, "dithered_image.png")

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame Surface to process.
      Must use a compatible 24-bit RGB or 32-bit RGBA pixel format.
      Its pixel data is modified directly.

   **Returns:**

   :rtype: None

   The function returns ``None``. The dithered pixel data is written
   back to the original surface.

   **Raises:**

   :raises ValueError: If ``surface_`` is not a valid Pygame Surface.
   :raises ValueError: If the surface pixels cannot be exposed as a
      three-dimensional memoryview.

   **Notes:**

   - The original surface is modified in-place.
   - Supports compatible 24-bit RGB and 32-bit RGBA surfaces.
   - A temporary signed 16-bit working buffer is allocated to store
     intermediate values generated during error diffusion.
   - The final dithered pixel data is written back to the original
     surface.
   - The optimized implementation ``dithering_inplace_c()`` uses
     integer arithmetic for pixel processing.
   - Unlike ``dithering()``, this function does not return a new Surface.

|

.. py:function:: dithering1d(w, h, bgr_array, bytesize, has_alpha=False)

   Apply Floyd-Steinberg error-diffusion dithering to a flattened image
   buffer in-place.

   The function processes an image stored in a contiguous one-dimensional
   ``uint8`` buffer. Each color channel is independently quantized to
   either ``0`` or ``255``. The resulting quantization error is
   distributed to neighboring pixels using the Floyd-Steinberg
   error-diffusion algorithm.

   A temporary working buffer is used during processing so that
   accumulated quantization errors do not modify pixels that have
   not yet been processed.

   The function supports 24-bit BGR and 32-bit BGRA pixel formats.
   When alpha processing is enabled, fully transparent pixels
   (``alpha == 0``) are excluded from dithering.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import dithering1d

      pygame.init()

      # Load a 24-bit image.
      image = pygame.image.load("image.png").convert()

      width, height = image.get_size()
      pixel_buffer = image.get_buffer()

      # Apply dithering to the BGR pixel buffer.
      dithering1d(
          width,
          height,
          pixel_buffer,
          3,
          False
      )

      # For a 32-bit BGRA image with per-pixel alpha:
      image_alpha = pygame.image.load("image.png").convert_alpha()
      width, height = image_alpha.get_size()
      pixel_buffer = image_alpha.get_buffer()

      dithering1d(
          width,
          height,
          pixel_buffer,
          4,
          True
      )

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels. Must be greater than zero.

   :param Py_ssize_t h: Image height in pixels. Must be greater than zero.

   :param unsigned char[::1] bgr_array: Contiguous one-dimensional
      ``uint8`` image buffer containing packed BGR or BGRA pixel data.
      The expected buffer length is ``w * h * bytesize``.

   :param unsigned short int bytesize: Number of bytes per pixel.
      Supported values are ``3`` for 24-bit BGR and ``4`` for 32-bit
      BGRA. For 3-byte pixels, ``has_alpha`` must be ``False``.

   :param bool has_alpha: Indicates whether the fourth byte of each
      pixel contains valid alpha information. Defaults to ``False``.
      When ``True``, fully transparent pixels (``alpha == 0``) are
      excluded from dithering. This option is applicable to 4-byte
      pixels.

   **Returns:**

   :rtype: None

   The function returns ``None``. The supplied image buffer is modified
   directly.

   **Raises:**

   :raises ValueError: If the image dimensions are invalid or the input
      buffer is empty.

   **Notes:**

   - The operation modifies ``bgr_array`` in-place.
   - Supports 24-bit BGR and 32-bit BGRA buffers.
   - Each color channel is quantized to either ``0`` or ``255``.
   - Floyd-Steinberg error diffusion distributes quantization errors
     to neighboring pixels.
   - A temporary working buffer is used during error propagation.
   - When ``has_alpha=True``, fully transparent pixels are excluded
     from dithering.
   - For Pygame surfaces, enable ``has_alpha`` when the surface uses
     per-pixel alpha, for example when
     ``surface.get_flags() & pygame.SRCALPHA`` is nonzero.

|

.. py:function:: dithering1d_cp(w, h, rgb_array, has_per_pixel_alpha=False)

   Apply Floyd-Steinberg error-diffusion dithering to a packed 24-bit or
   32-bit image stored in a contiguous one-dimensional buffer.

   The function prepares the temporary buffers required by the dithering
   algorithm before delegating the pixel processing to the optimized
   Cython implementation ``dithering1d_cp_c()``.

   The source image is converted into a signed 16-bit working buffer.
   This allows quantization errors to be accumulated and propagated
   between neighboring pixels without overflowing the 8-bit pixel range.

   The final dithered image is stored in a newly allocated NumPy
   ``uint8`` array. The original input buffer remains unchanged.

   **Example Usage:**

   .. code-block:: python

      import numpy as np
      from PygameShader.shader import dithering1d_cp

      width = 640
      height = 480

      # Example packed 24-bit RGB image buffer.
      rgb_array = np.random.randint(
          0, 256,
          size=width * height * 3,
          dtype=np.uint8
      )

      # Apply dithering and retrieve the new image buffer.
      dithered = dithering1d_cp(
          width,
          height,
          rgb_array,
          False
      )

      # The returned array has the same size as the input.
      print(dithered.shape)
      print(dithered.dtype)

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels. Must be greater than zero.

   :param Py_ssize_t h: Image height in pixels. Must be greater than zero.

   :param unsigned char[::1] rgb_array: Contiguous one-dimensional
      ``uint8`` buffer containing interleaved RGB (24-bit) or RGBA
      (32-bit) pixel data. The expected buffer size is
      ``w * h * 3`` for RGB or ``w * h * 4`` for RGBA.

   :param bool has_per_pixel_alpha: Indicates whether the input buffer
      contains a per-pixel alpha channel. Defaults to ``False``.
      When ``False``, the buffer is interpreted as RGB. When ``True``,
      it is interpreted as RGBA and the alpha channel is preserved.

   **Returns:**

   :rtype: numpy.ndarray[np.uint8_t, ndim=1]

   A newly allocated, one-dimensional NumPy array with dtype
   ``uint8`` containing the dithered image. Its layout and size match
   the input buffer.

   The original ``rgb_array`` is not modified.

   **Raises:**

   :raises ValueError: If the image width or height is less than or
      equal to zero.

   :raises ValueError: If the input image buffer is empty.

   **Notes:**

   - The function returns a new array rather than modifying the
     input buffer in-place.
   - The working image uses signed 16-bit integers because
     Floyd-Steinberg error diffusion can temporarily produce values
     outside the unsigned 8-bit range of ``0`` to ``255``.
   - A temporary ``uint8`` buffer is allocated for the final
     quantized image.
   - The computationally intensive dithering operation is performed
     by ``dithering1d_cp_c()``.
   - When ``has_per_pixel_alpha=True``, the input must contain four
     bytes per pixel, and the alpha channel is preserved.

|

.. py:function:: dithering_atkinson(surface_)

   Apply Atkinson error-diffusion dithering to a copy of a Pygame
   surface.

   Atkinson dithering is an error-diffusion algorithm developed by
   Bill Atkinson for the original Apple Macintosh. It reduces the
   number of displayable colours while preserving visual detail by
   distributing quantization errors to neighbouring pixels.

   The algorithm produces an image that can appear to contain more
   colours than are actually present in the reduced palette.

   The source surface is converted into a temporary signed 16-bit
   image buffer. This allows positive and negative quantization errors
   to accumulate during diffusion without overflowing the 8-bit
   pixel range. After processing, the pixel values are clamped to the
   valid range of ``[0, 255]`` and used to create a new 24-bit RGB
   Pygame surface.

   Compatible with both 24-bit and 32-bit Pygame surfaces. If the
   source surface contains an alpha channel, only its RGB components
   are processed.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import dithering_atkinson

      pygame.init()

      # Load an image.
      image = pygame.image.load("image.png").convert_alpha()

      # Apply Atkinson dithering.
      dithered_image = dithering_atkinson(image)

      # Display the resulting 24-bit RGB surface.
      screen = pygame.display.set_mode(dithered_image.get_size())
      screen.blit(dithered_image, (0, 0))

      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source image to process.
      The surface must be compatible with
      ``pygame.surfarray.pixels3d()``. Both 24-bit and 32-bit
      surfaces are supported.

   **Returns:**

   :rtype: pygame.Surface

   A newly allocated 24-bit RGB Pygame surface containing the
   Atkinson-dithered image. The original surface remains unchanged.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a valid
      ``pygame.Surface`` instance.

   :raises ValueError: If the surface pixel data cannot be exposed
      as a three-dimensional RGB array.

   **Notes:**

   - The operation does not modify the source surface.
   - The returned surface is always 24-bit RGB, even when the
     input surface is 32-bit RGBA.
   - The alpha channel, if present in the source, is not processed
     or preserved in the returned surface.
   - A signed 16-bit temporary buffer is used to accumulate
     quantization errors without 8-bit overflow.
   - Final pixel values are clamped to the range ``[0, 255]``.

|

.. py:function:: dithering_atkinson1d(w, h, c_buffer, format_32=False)

   Apply Atkinson error-diffusion dithering to a contiguous one-dimensional
   image buffer in-place.

   Atkinson dithering is an error-diffusion algorithm created by Bill
   Atkinson at Apple Computer and originally used in the Macintosh
   operating system.

   The algorithm reduces colour depth by quantizing pixel values and
   distributing the resulting quantization error to neighbouring pixels.
   This creates the visual illusion of additional colour depth when
   displaying an image with a limited colour palette.

   The function operates directly on the supplied pixel buffer and uses
   an intermediate signed buffer to store propagated quantization errors
   during processing.

   Supports both 24-bit and 32-bit image formats. For 32-bit images,
   fully transparent pixels are skipped during dithering and the alpha
   channel is preserved.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import dithering_atkinson1d

      pygame.init()

      # Apply Atkinson dithering to a 24-bit surface.
      image = pygame.image.load("image.png").convert()

      width, height = image.get_size()

      dithering_atkinson1d(
          width,
          height,
          image.get_buffer(),
          False
      )

      # Apply Atkinson dithering to a 32-bit surface.
      image_alpha = pygame.image.load("image.png").convert_alpha()

      width, height = image_alpha.get_size()

      dithering_atkinson1d(
          width,
          height,
          image_alpha.get_buffer(),
          True
      )

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels. Must be greater than zero.

   :param Py_ssize_t h: Image height in pixels. Must be greater than zero.

   :param unsigned char[::1] c_buffer: Contiguous one-dimensional
      ``uint8`` buffer containing packed image pixel data. The buffer
      must contain three bytes per pixel for 24-bit images or four
      bytes per pixel for 32-bit images.

   :param bool format_32: Selects the pixel format. Defaults to
      ``False``.

      - ``False``: 24-bit image (3 bytes per pixel, BGR/RGB).
      - ``True``: 32-bit image (4 bytes per pixel, BGRA/RGBA).

   **Returns:**

   :rtype: None

   The function returns ``None``. The supplied ``c_buffer`` is
   modified directly.

   **Raises:**

   :raises ValueError: If the image dimensions are invalid or the
      input buffer is empty.

   **Notes:**

   - The operation modifies the input buffer in-place; no new image
     buffer is returned.
   - Supports 24-bit BGR/RGB and 32-bit BGRA/RGBA pixel layouts.
   - For 32-bit images, the alpha channel is preserved.
   - Fully transparent pixels are skipped when ``format_32=True``.
   - An intermediate signed buffer is used to accumulate propagated
     quantization errors during error diffusion.
   - The expected buffer size is ``w * h * 3`` for 24-bit images
     and ``w * h * 4`` for 32-bit images.

|

.. py:function:: pixelation(surface_, target_resolution=64)

   Apply a pixelation effect to a Pygame surface and return the
   resulting image as a new surface.

   The pixelation effect is produced by scaling the source image down
   to a lower resolution and then enlarging it back to its original
   dimensions. This creates large square pixel blocks, giving the
   image a retro, mosaic-like appearance.

   The ``target_resolution`` parameter controls the resolution used
   during the downscaling step. Smaller values produce larger visible
   pixel blocks and a more pronounced pixelation effect, while larger
   values preserve more image detail.

   Compatible with both 24-bit and 32-bit Pygame surfaces.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import pixelation

      pygame.init()

      # Load a source image.
      image = pygame.image.load("image.png").convert_alpha()

      # Apply pixelation using the default target resolution.
      pixelated = pixelation(image)

      # Apply a stronger pixelation effect.
      pixelated_coarse = pixelation(image, target_resolution=32)

      # Display the result.
      screen = pygame.display.set_mode(pixelated.get_size())
      screen.blit(pixelated, (0, 0))

      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source image to pixelate.
      Compatible with 24-bit and 32-bit Pygame surfaces.

   :param unsigned int target_resolution: Resolution used during
      the downscaling step. Must be greater than ``4``.
      Defaults to ``64``. Smaller values produce larger visible
      pixel blocks, while larger values retain more detail.

   **Returns:**

   :rtype: pygame.Surface

   A newly allocated Pygame surface containing the pixelated image.
   The returned surface has the same dimensions as the source surface.
   The original surface remains unchanged.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a
      ``pygame.Surface`` instance.

   :raises ValueError: If ``target_resolution`` is less than or
      equal to ``4``.

   **Notes:**

   - The original surface is never modified.
   - The effect is created by downscaling the image and then
     enlarging it to its original dimensions.
   - Compatible with both 24-bit and 32-bit Pygame surfaces.
   - Smaller ``target_resolution`` values create coarser pixelation.
   - Larger ``target_resolution`` values preserve more image detail.

|

.. py:function:: blend(source, destination, percentage)

   Blend two Pygame surfaces using linear interpolation and return
   the result as a new surface.

   The function combines the pixel colours of the source and
   destination surfaces according to the specified blend percentage.
   The ``percentage`` parameter controls the contribution of each
   image:

   - ``0.0``: The result corresponds entirely to the source image.
   - ``100.0``: The result corresponds entirely to the destination image.
   - Values between ``0.0`` and ``100.0`` produce a linear
     interpolation between the two images.

   Both input surfaces must have identical dimensions and use
   a compatible 24-bit or 32-bit pixel format.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import blend

      pygame.init()

      # Load two images with identical dimensions.
      source = pygame.image.load("source.png").convert()
      destination = pygame.image.load("destination.png").convert()

      # Blend both images equally.
      result = blend(source, destination, 50.0)

      # Display the blended result.
      screen = pygame.display.set_mode(result.get_size())
      screen.blit(result, (0, 0))

      pygame.display.flip()

      # Select either input image completely.
      source_result = blend(source, destination, 0.0)
      destination_result = blend(source, destination, 100.0)

   **Parameters:**

   :param pygame.Surface source: Source image. Must be a compatible
      24-bit or 32-bit Pygame surface.

   :param pygame.Surface destination: Destination image to blend
      with ``source``. Must have the same dimensions as the source
      surface.

   :param float percentage: Blend factor expressed as a percentage
      in the range ``[0.0, 100.0]``.

      - ``0.0``: Source image only.
      - ``100.0``: Destination image only.
      - Intermediate values: Linear interpolation between both images.

   **Returns:**

   :rtype: pygame.Surface

   A newly allocated Pygame surface containing the blended image.
   Neither input surface is modified.

   **Raises:**

   :raises TypeError: If ``source`` or ``destination`` is not a
      ``pygame.Surface`` instance.

   :raises ValueError: If ``percentage`` is outside the range
      ``[0.0, 100.0]`` or if the dimensions of the two surfaces
      do not match.

   **Notes:**

   - The function does not modify either input surface.
   - Both surfaces must have identical width and height.
   - The blend factor is expressed as a percentage, not a value
     between ``0.0`` and ``1.0``.
   - A value of ``0.0`` selects the source image, while ``100.0``
     selects the destination image.
   - The result is returned as a new Pygame surface.

|

.. py:function:: blend1d(w, h, source, destination, percentage, modes, format_32=False)

   Blend two flattened image buffers using linear interpolation and
   return the result as a new Pygame surface.

   The function combines corresponding pixels from the source and
   destination buffers using a percentage-based blending factor.
   Each output colour component is calculated using linear
   interpolation:

   .. math::

      output = source \times (1 - a) + destination \times a

   where:

   .. math::

      a = \frac{percentage}{100}

   The function supports packed 24-bit RGB/BGR and 32-bit
   RGBA/BGRA pixel buffers. The ``modes`` parameter specifies
   the channel ordering, while ``format_32`` selects whether
   each pixel contains three or four bytes.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import blend1d

      pygame.init()

      # Load two images with identical dimensions and pixel formats.
      source = pygame.image.load("source.png").convert()
      destination = pygame.image.load("destination.png").convert()

      width, height = source.get_size()

      # Blend the two 24-bit image buffers.
      result = blend1d(
          width,
          height,
          source.get_buffer(),
          destination.get_buffer(),
          25.0,
          "BGR(X)",
          False
      )

      # Display the resulting surface.
      screen = pygame.display.set_mode(result.get_size())
      screen.blit(result, (0, 0))

      pygame.display.flip()

      # For 32-bit images:
      source_alpha = pygame.image.load("source.png").convert_alpha()
      destination_alpha = pygame.image.load("destination.png").convert_alpha()

      result_alpha = blend1d(
          width,
          height,
          source_alpha.get_buffer(),
          destination_alpha.get_buffer(),
          50.0,
          "BGR(X)",
          True
      )

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels.

   :param Py_ssize_t h: Image height in pixels.

   :param const unsigned char[::1] source: Contiguous one-dimensional
      ``uint8`` buffer containing the source image's packed pixel data.

   :param const unsigned char[::1] destination: Contiguous
      one-dimensional ``uint8`` buffer containing the destination
      image's packed pixel data. It must have the same size and
      pixel format as ``source``.

   :param float percentage: Blend factor expressed as a percentage
      in the range ``[0.0, 100.0]``.

      - ``0.0``: Source image only.
      - ``100.0``: Destination image only.
      - Intermediate values: Linear interpolation between both images.

   :param object modes: Pixel channel ordering. Accepted values are
      ``"RGB(X)"`` and ``"BGR(X)"``. The selected ordering must match
      the layout of the supplied buffers.

   :param bool format_32: Selects the pixel format. Defaults to
      ``False``.

      - ``False``: 24-bit image data, with three bytes per pixel.
      - ``True``: 32-bit image data, with four bytes per pixel,
        including an alpha channel.

   **Returns:**

   :rtype: pygame.Surface

   A newly allocated Pygame surface containing the blended image.
   The source and destination buffers are not modified.

   **Raises:**

   The supplied documentation does not specify explicit exception
   types or validation conditions for this function.

   **Notes:**

   - Both input buffers must have identical lengths and compatible
     dimensions.
   - The expected buffer size is ``w * h * 3`` for 24-bit images
     and ``w * h * 4`` for 32-bit images.
   - Both buffers must contain contiguous ``uint8`` pixel data.
   - The function assumes tightly packed pixel buffers.
   - The channel ordering specified by ``modes`` must match the
     actual buffer layout.
   - The function returns a new Pygame surface; the input buffers
     remain unchanged.

|

.. py:function:: blend_inplace(destination, source, percentage)

   Blend a source Pygame surface into a destination surface in-place
   using linear interpolation.

   The function combines corresponding pixels from both surfaces
   according to the specified blending percentage. Each destination
   pixel is replaced by a weighted combination of its original colour
   and the corresponding source pixel.

   The blending factor controls the contribution of each surface:

   - ``0.0``: The destination remains unchanged.
   - ``100.0``: The destination becomes identical to the source.
   - Intermediate values: The destination is progressively blended
     with the source.

   Both surfaces must have identical dimensions and be compatible
   with Pygame's 24-bit or 32-bit pixel formats.

   Pixel processing is performed directly on the underlying surface
   buffers, avoiding the allocation of a new image.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import blend_inplace

      pygame.init()

      # Load two images with identical dimensions.
      destination = pygame.image.load("background.png").convert()
      source = pygame.image.load("foreground.png").convert()

      # Blend both images equally.
      blend_inplace(destination, source, 50.0)

      # Apply a subtle source contribution.
      blend_inplace(destination, source, 25.0)

      # Replace the destination with the source completely.
      blend_inplace(destination, source, 100.0)

      # Display the modified destination surface.
      screen = pygame.display.set_mode(destination.get_size())
      screen.blit(destination, (0, 0))

      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface destination: Destination surface to modify.
      Its pixel data is overwritten with the blended result.

   :param pygame.Surface source: Source surface used for blending.
      Must have the same dimensions as ``destination``.

   :param float percentage: Blend factor expressed as a percentage
      in the range ``[0.0, 100.0]``.

      - ``0.0``: Destination remains unchanged.
      - ``100.0``: Destination becomes identical to source.
      - Intermediate values: Linear interpolation between both images.

   **Returns:**

   :rtype: None

   The function returns ``None``. The destination surface is modified
   directly; no new surface is allocated.

   **Raises:**

   :raises TypeError: If ``source`` or ``destination`` is not a
      ``pygame.Surface`` instance.

   :raises ValueError: If ``percentage`` is outside the range
      ``[0.0, 100.0]``.

   :raises ValueError: If the source and destination surfaces do not
      have identical dimensions.

   :raises ValueError: If a compatible three-dimensional pixel view
      cannot be obtained from either surface.

   **Notes:**

   - The operation modifies ``destination`` in-place.
   - The source surface remains unchanged.
   - Both surfaces must have identical width and height.
   - Compatible with 24-bit and 32-bit Pygame surface formats.
   - Direct pixel-buffer access avoids allocating a separate output
     surface.
   - A percentage of ``0.0`` leaves the destination unchanged,
     whereas ``100.0`` replaces its pixel colours with those of
     the source.

|

.. py:function:: cartoon(surface_, sobel_threshold=128, median_kernel=3, color=8, flag=BLEND_RGB_ADD, emboss_image=False, emboss_flag=False)

   Create a cartoon-style image effect by combining Sobel edge detection,
   median filtering, colour quantization, and optional embossing.

   The processing pipeline uses Sobel edge detection to identify image
   contours, median filtering to smooth local variations, and colour
   quantization to produce a simplified, posterized appearance.

   An optional embossing stage can be applied after the cartoon effect
   has been generated.

   The input surface is modified in-place. The function returns the
   processed surface, which is the same surface object supplied as input.

   The main processing is delegated to the internal ``cartoon_c``
   implementation.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import cartoon

      pygame.init()

      # Load an image.
      image = pygame.image.load("image.png").convert()

      # Apply the default cartoon effect.
      result = cartoon(image)

      # Apply stronger edge detection and colour reduction.
      cartoon(
          image,
          sobel_threshold=160,
          median_kernel=5,
          color=6
      )

      # Apply the cartoon effect with optional embossing.
      cartoon(
          image,
          sobel_threshold=128,
          median_kernel=3,
          color=8,
          emboss_image=True
      )

      # Display the modified image.
      screen = pygame.display.set_mode(image.get_size())
      screen.blit(result, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame surface to process.
      The surface is modified in-place. Compatible with 24-bit and
      32-bit pixel formats.

   :param unsigned char sobel_threshold: Edge-detection threshold
      used by the Sobel operator. Valid range: ``[0, 255]``.
      Higher values retain only stronger edges. Default is ``128``.

   :param unsigned char median_kernel: Odd kernel size used by the
      median filter. Must be greater than zero and odd.

      - ``3``: Small neighbourhood and light smoothing.
      - ``5``: Stronger smoothing.
      - ``7``: More extensive smoothing.

      Larger kernels increase smoothing and computational cost.
      Default is ``3``.

   :param unsigned char color: Number of colour quantization levels.
      Lower values produce stronger colour reduction and a more
      pronounced posterized appearance. Default is ``8``.

   :param unsigned char flag: Pygame RGB blend mode used to combine
      the processed image with the original surface. Supported modes
      include ``BLEND_RGB_ADD``, ``BLEND_RGB_SUB``,
      ``BLEND_RGB_MULT``, ``BLEND_RGB_MAX``, and ``BLEND_RGB_MIN``.
      Default is ``BLEND_RGB_ADD``.

   :param bool emboss_image: If ``True``, applies an emboss effect
      after the cartoon processing stage. Default is ``False``.

   :param unsigned char emboss_flag: Flag or mode passed to the
      emboss operation. Used only when ``emboss_image`` is ``True``.
      Default is ``False``.

   **Returns:**

   :rtype: pygame.Surface

   Returns the processed input surface. The original surface is
   modified in-place; no separate output surface is created.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface``
      instance.

   :raises ValueError: If ``median_kernel`` is zero or an even number.

   :raises ValueError: If ``flag`` is not one of the supported Pygame
      RGB blend modes.

   **Notes:**

   - The operation modifies ``surface_`` in-place.
   - Median filtering uses odd-sized kernels to provide a well-defined
     central pixel in each neighbourhood.
   - Increasing ``median_kernel`` produces stronger smoothing but
     increases computational cost.
   - Lower ``color`` values produce more pronounced colour
     quantization.
   - The optional emboss stage is applied after cartoon processing
     when ``emboss_image=True``.
   - The main processing is delegated to ``cartoon_c``.

|

.. py:function:: convert_27(surface_)

   Quantize a Pygame surface to a 27-colour RGB palette in-place.

   Each RGB component is independently reduced to one of three intensity
   levels: ``0``, ``128`` or ``255``. This produces a maximum of
   ``3 × 3 × 3 = 27`` possible RGB colour combinations.

   The conversion is performed directly on the supplied surface, making
   the function suitable for retro-style rendering, palette reduction,
   and images intended for displays with limited colour depth.

   The function supports compatible 24-bit and 32-bit Pygame surfaces.
   If the surface contains an alpha channel, its values are preserved.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import convert_27

      pygame.init()

      # Load an image.
      image = pygame.image.load("image.png").convert_alpha()

      # Reduce the image to a maximum of 27 RGB colours.
      convert_27(image)

      # Display the modified image.
      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame surface to quantize.
      The surface must support ``surface_.get_view('3')`` so that its
      pixel data can be accessed through a three-dimensional RGB view.
      Compatible with 24-bit and 32-bit surfaces.

   **Returns:**

   :rtype: None

   The function does not return a value. The supplied surface is
   modified directly.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface``
      instance.

   :raises ValueError: If the surface does not support a three-dimensional
      RGB pixel view.

   **Notes:**

   - Each RGB channel is quantized independently to ``0``, ``128``
     or ``255``.
   - The resulting image contains at most 27 unique RGB colours.
   - The alpha channel, when present, is preserved without modification.
   - The original surface is modified in-place.
   - No temporary surface is created.

|

.. py:function:: bilateral(image, sigma_s, sigma_i, kernel_size=3)

   Apply a bilateral filter to a Pygame surface.

   The bilateral filter is a non-linear smoothing technique that reduces
   image noise while preserving important edges. Unlike a conventional
   Gaussian blur, it determines the contribution of neighbouring pixels
   using both their spatial distance and their colour similarity.

   Spatially close pixels with similar colours contribute more strongly
   to the filtered result. This smooths relatively uniform regions while
   helping to retain sharp transitions and object boundaries.

   The filter is controlled by two standard deviation parameters:
   ``sigma_s`` determines the spatial influence of neighbouring pixels,
   while ``sigma_i`` determines how strongly colour differences affect
   their contribution.

   The function creates and returns a new 24-bit RGB surface. The source
   image remains unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import bilateral

      pygame.init()

      # Load the source image.
      image = pygame.image.load("image.png").convert()

      # Apply the bilateral filter with default kernel size.
      filtered = bilateral(
          image,
          sigma_s=16.0,
          sigma_i=18.0
      )

      # Apply stronger spatial filtering with a larger kernel.
      filtered = bilateral(
          image,
          sigma_s=8.0,
          sigma_i=12.0,
          kernel_size=5
      )

      # Display the filtered image.
      screen = pygame.display.set_mode(filtered.get_size())
      screen.blit(filtered, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface image: Source Pygame surface to filter.
      The surface must support ``image.get_view('3')`` so that its
      pixel data can be accessed as a three-dimensional RGB buffer.
      Typically compatible with 24-bit and 32-bit RGB surfaces.
      The alpha channel, if present, is ignored.

   :param float sigma_s: Spatial standard deviation controlling the
      spatial extent of the filter. Larger values increase the spatial
      influence of neighbouring pixels and produce stronger smoothing.

   :param float sigma_i: Intensity (range) standard deviation controlling
      the influence of colour differences between neighbouring pixels.
      Smaller values preserve edges more aggressively, while larger
      values allow more dissimilar colours to contribute to the result,
      progressively approaching Gaussian-like smoothing behaviour.

   :param unsigned int kernel_size: Size parameter for the filtering
      window. Larger values include more neighbouring pixels in the
      calculation, increasing computational cost. Must be a positive
      odd integer in the range ``[1, 31]``. Default is ``3``.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new 24-bit RGB Pygame surface containing the filtered image.
   The original input surface is not modified.

   **Raises:**

   :raises TypeError: If ``image`` is not a ``pygame.Surface`` instance,
      or if ``sigma_s`` or ``sigma_i`` are not floating-point values.

   :raises ValueError: If the source surface cannot be accessed through
      a three-dimensional RGB pixel buffer.

   :raises ValueError: If ``kernel_size`` is not a positive odd integer
      within the supported range ``[1, 31]``.

   **Notes:**

   - The bilateral filter smooths image regions while preserving edges
     more effectively than a conventional Gaussian blur.
   - ``sigma_s`` controls spatial influence; ``sigma_i`` controls colour
     similarity.
   - Increasing ``kernel_size`` expands the filtering neighbourhood and
     increases computational cost.
   - The alpha channel is ignored during filtering.
   - The original surface is never modified.
   - The returned surface uses a 24-bit RGB format.

|

.. py:function:: emboss(surface_, flag)

   Apply a 3×3 emboss convolution filter to a Pygame surface.

   The emboss filter enhances image edges using a 3×3 convolution kernel,
   creating a raised or engraved relief appearance.

   The function first generates an embossed intermediate image. The
   ``flag`` parameter determines how this result is returned:

   - If ``flag`` is ``0``, a new 24-bit RGB surface containing the
     embossed image is returned. The original surface remains unchanged.
   - If ``flag`` is non-zero, the embossed image is blended onto the
     original surface using the specified Pygame special blit mode.
     The modified original surface is then returned.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import emboss

      pygame.init()

      # Load the source image.
      image = pygame.image.load("image.png").convert()

      # Generate a new embossed surface.
      embossed = emboss(image, 0)

      # Blend the embossed result onto the original surface.
      # The original image is modified in this case.
      emboss(image, pygame.BLEND_RGB_ADD)

      # Display the separately generated embossed image.
      screen = pygame.display.set_mode(embossed.get_size())
      screen.blit(embossed, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame surface to process.
      The surface must support ``surface_.get_view('3')`` so that its
      pixel data can be accessed as a three-dimensional RGB buffer.
      Typically compatible with 24-bit and 32-bit RGB surfaces.

   :param unsigned short int flag: Pygame special blending flag used
      to combine the embossed image with the original surface.

      - ``0``: Disables blending and returns a new embossed surface.
      - Non-zero: Uses the specified Pygame special blit mode to blend
        the embossed image onto the original surface.

   **Returns:**

   :rtype: pygame.Surface

   Returns a Pygame surface containing the embossed result.

   - When ``flag`` is ``0``, returns a new 24-bit RGB surface. The
     original surface is unchanged.
   - When ``flag`` is non-zero, returns the original surface after
     blending the embossed image onto it.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface``
      instance.

   :raises ValueError: If the surface cannot be accessed through a
      three-dimensional RGB pixel buffer.

   :raises ValueError: If ``flag`` is not a supported Pygame special
      blending flag.

   **Notes:**

   - The emboss operation always generates a new intermediate image.
   - The original surface is modified only when a non-zero blending
     flag is specified.
   - With ``flag=0``, the returned image is a separate 24-bit RGB
     surface.
   - With a non-zero flag, the embossed intermediate image is blended
     onto the original surface using Pygame's special blitting operation.

|

.. py:function:: emboss_inplace(surface_, tmp_array=None)

   Apply an emboss convolution filter directly to a Pygame surface.

   The emboss filter produces a raised or engraved relief appearance by
   emphasizing local intensity differences between neighbouring pixels.

   The operation modifies the supplied surface in-place. Because the
   destination pixels are overwritten during processing, the original
   pixel values must remain available throughout the computation. The
   filter therefore reads from a temporary copy of the source image
   while writing the processed pixels back to the original surface.

   If ``tmp_array`` is not provided, an internal copy of the source
   pixels is created automatically. When processing multiple surfaces
   with identical dimensions, a reusable temporary array can avoid
   repeated memory allocations and improve performance.

   **Example Usage:**

   .. code-block:: python

      import pygame
      import numpy as np
      from PygameShader.shader import emboss_inplace

      pygame.init()

      # Load a 24-bit RGB image.
      image = pygame.image.load("image.png").convert()

      # Create a contiguous copy of the source RGB pixels.
      tmp = np.ascontiguousarray(
          pygame.surfarray.array3d(image).transpose(1, 0, 2)
      )

      # Apply the emboss filter in-place.
      emboss_inplace(image, tmp)

      # The same temporary array can be reused for another image
      # with identical dimensions.
      another_image = pygame.image.load("another_image.png").convert()

      tmp_another = np.ascontiguousarray(
          pygame.surfarray.array3d(another_image).transpose(1, 0, 2)
      )

      emboss_inplace(another_image, tmp_another)

   **Parameters:**

   :param pygame.Surface surface_: Pygame surface to be modified.
      The emboss filter is applied directly to its pixel data.

   :param numpy.ndarray tmp_array: Optional temporary array containing
      an unmodified copy of the source RGB pixels.

      When supplied, the array must satisfy the following requirements:

      - Shape: ``(height, width, 3)``.
      - Data type: ``numpy.uint8``.
      - Memory layout: C-contiguous.
      - Dimensions: Must match the dimensions of ``surface_``.

      If omitted or set to ``None``, an internal copy of the source
      pixels is created automatically.

   **Returns:**

   :rtype: None

   The function does not return a value. The supplied Pygame surface
   is modified directly.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface``
      instance, or if ``tmp_array`` is not a ``numpy.ndarray`` with
      the required ``numpy.uint8`` data type.

   :raises ValueError: If the surface dimensions are invalid, if
      ``tmp_array`` has an incorrect shape, or if the surface does
      not expose a writable three-dimensional pixel view.

   **Notes:**

   - The operation modifies the original surface in-place.
   - A temporary copy is required to preserve the original pixel
     values while the emboss convolution is being applied.
   - Supplying ``tmp_array`` allows the temporary storage to be reused
     across calls, provided the processed surfaces have identical
     dimensions.
   - The temporary array must contain the original RGB pixels before
     each processing call. Reusing an array containing previously
     processed pixel data will produce incorrect results.
   - The expected array layout is ``(height, width, 3)``, whereas
     ``pygame.surfarray.array3d()`` returns an array with dimensions
     ``(width, height, 3)``. The transpose and contiguous conversion
     in the example produce the required layout.

|

.. py:function:: emboss1d(w, h, bgr_array, tmp_array=None, format_32=False)

   Apply an emboss convolution filter directly to a one-dimensional image
   pixel buffer.

   The emboss filter produces a raised or engraved relief appearance by
   emphasizing intensity transitions between neighbouring pixels.

   The operation modifies the input buffer in-place. Since the original
   pixel values must remain available while the convolution is being
   computed, the function reads from a temporary copy of the source buffer
   and writes the filtered pixels back into ``bgr_array``.

   If ``tmp_array`` is not provided, an internal copy of ``bgr_array`` is
   created automatically. Supplying a reusable temporary buffer when
   processing multiple images with identical dimensions avoids repeated
   memory allocations and can improve performance.

   The input buffer must use one of the following pixel formats:

   - **24-bit BGR:** ``format_32=False`` (3 bytes per pixel).
   - **32-bit BGRA:** ``format_32=True`` (4 bytes per pixel).

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import emboss1d

      pygame.init()

      # Load a 24-bit image.
      image = pygame.image.load("image.png").convert()

      # Create a separate copy for temporary pixel storage.
      temp = image.copy()

      # Apply the emboss filter directly to the image buffer.
      emboss1d(
          image.get_width(),
          image.get_height(),
          image.get_view("0"),
          temp.get_buffer(),
          False
      )

      # The image buffer has been modified in-place.

   **32-bit Example:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import emboss1d

      pygame.init()

      # Load a 32-bit image with per-pixel alpha.
      image = pygame.image.load("image.png").convert_alpha()

      # Create temporary storage.
      temp = image.copy()

      # Apply the emboss filter using the BGRA pixel format.
      emboss1d(
          image.get_width(),
          image.get_height(),
          image.get_view("0"),
          temp.get_buffer(),
          True
      )

   **Parameters:**

   :param Py_ssize_t w: Image width in pixels. Must be a valid positive
      dimension.

   :param Py_ssize_t h: Image height in pixels. Must be a valid positive
      dimension.

   :param unsigned char[::1] bgr_array: Writable, contiguous,
      one-dimensional pixel buffer containing the source image.
      The expected layout is BGR for 24-bit images or BGRA for
      32-bit images, depending on ``format_32``. The buffer contents
      are modified in-place.

   :param tmp_array: Optional temporary buffer containing an unmodified
      copy of ``bgr_array``. If omitted or set to ``None``, an internal
      copy is created automatically. A supplied buffer must have the
      appropriate size for the image and pixel format.

   :param bool format_32: Selects the pixel format of the input buffer.

      - ``False``: 24-bit BGR, 3 bytes per pixel.
      - ``True``: 32-bit BGRA, 4 bytes per pixel.

      Default is ``False``.

   **Returns:**

   :rtype: None

   The function does not return a value. The supplied ``bgr_array``
   buffer is modified directly.

   **Raises:**

   :raises TypeError: If ``tmp_array`` is not a supported one-dimensional
      array-like object.

   :raises ValueError: If the image dimensions are invalid, if the input
      and temporary buffers have incompatible lengths, or if the input
      buffer size does not match the specified dimensions and pixel
      format.

   **Notes:**

   - The operation modifies ``bgr_array`` in-place.
   - A temporary copy is required to preserve the original pixel values
     during convolution.
   - Providing a reusable ``tmp_array`` can reduce memory allocations
     when processing multiple images of identical dimensions.
   - The temporary buffer must contain the original, unmodified pixel
     data before each call.
   - ``format_32`` determines the number of bytes per pixel and must
     match the actual layout of the input buffer.

|

.. py:function:: emboss_gray(surface_)

   Apply a grayscale emboss filter to a Pygame surface.

   This function combines grayscale conversion with a 3×3 emboss
   convolution filter to produce a monochrome relief effect. The
   convolution emphasizes intensity transitions between neighbouring
   pixels, highlighting image edges and surface details.

   The function creates and returns a new 24-bit RGB surface containing
   the processed image. The original input surface remains unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import emboss_gray

      pygame.init()

      # Load the source image.
      image = pygame.image.load("image.png").convert()

      # Generate a grayscale embossed image.
      embossed = emboss_gray(image)

      # Display the resulting image.
      screen = pygame.display.set_mode(embossed.get_size())
      screen.blit(embossed, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame surface to process.
      The surface must support ``surface_.get_view('3')`` so that its
      pixel data can be accessed through a three-dimensional RGB view.
      Typically compatible with 24-bit and 32-bit RGB surfaces.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new 24-bit RGB Pygame surface containing the grayscale
   embossed image. The original surface is not modified.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a valid ``pygame.Surface``
      instance.

   :raises ValueError: If the surface cannot be accessed as a
      three-dimensional RGB pixel buffer.

   **Notes:**

   - The grayscale conversion and emboss operation are applied to the
     generated output image.
   - The 3×3 emboss convolution emphasizes local intensity differences
     to create a monochrome relief appearance.
   - The original input surface remains unchanged.
   - The returned surface uses a 24-bit RGB format.

|

.. py:function:: bilinear(surface_, size, fx=None, fy=None)

   Resize a Pygame surface using bilinear interpolation.

   Bilinear interpolation calculates each output pixel using the four
   nearest neighbouring pixels from the source image. Their contributions
   are weighted according to their relative positions, producing smoother
   resizing results than nearest-neighbour interpolation.

   The function accepts compatible 24-bit and 32-bit Pygame surfaces
   and creates a new 24-bit RGB surface containing the resized image.
   The original surface remains unchanged. Any source alpha channel is
   discarded.

   The output dimensions can be specified directly through ``size`` or
   adjusted independently using the optional horizontal and vertical
   scaling factors ``fx`` and ``fy``.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import bilinear

      pygame.init()

      # Load the source image.
      image = pygame.image.load("image.png").convert()

      # Resize to an explicit output size.
      resized = bilinear(image, (600, 600))

      # Resize using horizontal and vertical scaling factors.
      scaled = bilinear(
          image,
          (600, 600),
          fx=2.0,
          fy=2.0
      )

      # Display the resized image.
      screen = pygame.display.set_mode(resized.get_size())
      screen.blit(resized, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame surface to resize.
      The surface must support ``surface_.get_view('3')`` so that its
      pixel data can be accessed through a three-dimensional RGB view.
      Compatible with 24-bit and 32-bit surfaces.

   :param tuple size: Requested output dimensions in pixels, specified
      as ``(width, height)``. The horizontal and vertical dimensions
      may be overridden independently by ``fx`` and ``fy``.

   :param float fx: Optional horizontal scaling factor. When specified,
      it overrides the output width derived from ``size``.

   :param float fy: Optional vertical scaling factor. When specified,
      it overrides the output height derived from ``size``.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new 24-bit RGB Pygame surface containing the resized image.
   The original surface is not modified, and the alpha channel is
   discarded.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a valid ``pygame.Surface``
      instance.

   :raises ValueError: If the source surface is incompatible with
      ``surface_.get_view('3')``.

   **Notes:**

   - Bilinear interpolation uses the four nearest source pixels to
     calculate each output pixel.
   - It generally produces smoother resizing results than
     nearest-neighbour interpolation.
   - ``fx`` and ``fy`` independently override the output width and
     height specified by ``size``.
   - Both 24-bit and 32-bit source surfaces are supported.
   - The returned surface is always 24-bit RGB; source alpha information
     is discarded.
   - The original surface remains unchanged.

|

.. py:function:: precompute_tunnel_tables(width, height, surface_)

   Precompute lookup tables for a classic texture-mapped tunnel effect.

   This function generates lookup tables that transform Cartesian screen
   coordinates into polar coordinates centred on the screen. These tables
   allow the tunnel renderer to retrieve texture coordinates and lighting
   information without repeatedly calculating distances, angles, and
   trigonometric functions for every pixel during rendering.

   Three lookup tables are generated:

   - ``distances``: Stores radial distance values used to determine the
     texture's vertical coordinate (V).
   - ``angles``: Stores polar angle values used to determine the
     texture's horizontal coordinate (U).
   - ``shades``: Stores distance-based lighting attenuation values
     used to create depth and shading across the tunnel.

   The source texture is converted to the display pixel format and resized
   to a fixed resolution of ``512 × 512`` pixels. Its raw pixel buffer is
   returned alongside the lookup tables for direct access by the tunnel
   rendering routine.

   The lookup tables cover an area of ``(2 × width) × (2 × height)``.
   This extended coverage allows camera movement and scrolling without
   requiring the lookup tables to be regenerated.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import precompute_tunnel_tables

      pygame.init()

      # Define the output resolution.
      width, height = 800, 600

      # Load the tunnel texture.
      texture = pygame.image.load("tunnel_texture.png").convert()

      # Precompute the tunnel lookup tables.
      distances, angles, shades, texture_buffer = (
          precompute_tunnel_tables(width, height, texture)
      )

      # The resulting tables and texture buffer can now be
      # passed to the corresponding tunnel rendering routine.

   **Parameters:**

   :param Py_ssize_t width: Width of the output image in pixels.
      Must be greater than zero.

   :param Py_ssize_t height: Height of the output image in pixels.
      Must be greater than zero.

   :param pygame.Surface surface_: Source texture used for the tunnel
      walls. The texture is converted to the display pixel format and
      resized to ``512 × 512`` pixels before its raw pixel buffer is
      generated.

   **Returns:**

   :rtype: tuple

   Returns a tuple containing four elements:

   - ``distances``: Integer lookup table containing radial distance
     values used for texture-coordinate calculation.
   - ``angles``: Integer lookup table containing polar angle values
     used for texture-coordinate calculation.
   - ``shades``: Integer lookup table containing distance-based lighting
     attenuation values.
   - ``texture_buffer``: Unsigned 8-bit pixel buffer containing the
     converted and resized ``512 × 512`` texture.

   **Notes:**

   - The lookup tables cover an extended area of
     ``(2 × width) × (2 × height)`` to support camera movement and
     scrolling.
   - The texture is resized to a fixed resolution of ``512 × 512``.
   - The returned texture buffer is intended for direct pixel sampling
     by the tunnel renderer.
   - Precomputation avoids repeating expensive distance and angle
     calculations during each rendering frame.
   - The computation is performed without holding the Python GIL and
     parallelized using Cython's ``prange``.
   - These lookup tables can be reused across frames while the output
     dimensions and tunnel mapping remain unchanged.

|

.. py:function:: tunnel_render24(t, width, height, w2, h2, distances, angles, shades, scr_data, dest_array)

   Render a single frame of a 24-bit texture-mapped tunnel effect using
   precomputed lookup tables.

   This function transforms Cartesian screen coordinates into polar texture
   coordinates using the radial distance and angle lookup tables. By using
   precomputed values, it avoids performing expensive trigonometric and
   distance calculations for every pixel during rendering.

   The tunnel animation is generated through several combined operations:

   - **Texture scrolling:** Moves the texture along the tunnel axis over time.
   - **Texture rotation:** Rotates the texture around the tunnel.
   - **Tunnel centre movement:** Changes the apparent position of the
     tunnel centre over time.
   - **Distance-based shading:** Applies lighting attenuation according
     to the radial shading lookup table to create depth.

   The rendered pixels are written directly into the supplied destination
   buffer. The function returns a Pygame surface containing the resulting
   frame.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import (
          precompute_tunnel_tables,
          tunnel_render24
      )

      pygame.init()

      width, height = 800, 600
      screen = pygame.display.set_mode((width, height))

      # Load the tunnel texture.
      texture = pygame.image.load("tunnel_texture.png").convert()

      # Generate the lookup tables and texture pixel buffer.
      distances, angles, shades, scr_data = (
          precompute_tunnel_tables(width, height, texture)
      )

      # Allocate the destination pixel buffer.
      dest_array = bytearray(width * height * 4)

      # Dimensions of the extended lookup-table area.
      w2 = width * 2
      h2 = height * 2

      clock = pygame.time.Clock()
      running = True

      while running:
          for event in pygame.event.get():
              if event.type == pygame.QUIT:
                  running = False

          # Animation time in milliseconds.
          t = pygame.time.get_ticks()

          # Render the tunnel frame.
          frame = tunnel_render24(
              t,
              width,
              height,
              w2,
              h2,
              distances,
              angles,
              shades,
              scr_data,
              dest_array
          )

          screen.blit(frame, (0, 0))
          pygame.display.flip()
          clock.tick(60)

      pygame.quit()

   **Parameters:**

   :param float t: Animation time in milliseconds. Controls the time-dependent
      tunnel animation, including texture scrolling, rotation, and centre
      movement.

   :param Py_ssize_t width: Width of the destination image in pixels.

   :param Py_ssize_t height: Height of the destination image in pixels.

   :param Py_ssize_t w2: Extended lookup-table width, corresponding to twice
      the destination image width.

   :param Py_ssize_t h2: Extended lookup-table height, corresponding to twice
      the destination image height.

   :param int[:] distances: Precomputed radial distance lookup table used
      to calculate texture coordinates.

   :param int[:] angles: Precomputed polar angle lookup table used to
      calculate texture coordinates.

   :param int[:] shades: Precomputed radial shading lookup table used
      to apply distance-based lighting attenuation.

   :param unsigned char[:] scr_data: Raw pixel buffer of the
      ``512 × 512`` tunnel texture, supplied by the lookup-table
      preparation function.

   :param unsigned char[:] dest_array: Writable destination pixel buffer
      receiving the rendered image data. The buffer uses a four-byte
      BGRA pixel layout.

   **Returns:**

   :rtype: pygame.Surface

   Returns a Pygame surface containing the rendered tunnel frame.

   **Notes:**

   - The lookup tables should be generated before rendering, using
     ``precompute_tunnel_tables()`` or a compatible lookup-table builder.
   - The ``w2`` and ``h2`` parameters must correspond to the dimensions
     used when generating the lookup tables.
   - The source texture buffer and lookup tables can be reused across
     animation frames.
   - The destination buffer must be writable and large enough to hold
     the rendered image.
   - Rendering uses the precomputed lookup tables to reduce per-frame
     computational overhead.

|

.. py:function:: precompute_tunnel32_tables(width, height, surface_)

   Precompute the lookup tables required by the 32-bit texture-mapped tunnel
   renderer.

   This function converts screen-space Cartesian coordinates into polar
   texture coordinates. Since these conversions involve computationally
   expensive operations such as square roots and trigonometric functions,
   they are performed once during initialization rather than repeatedly
   for every rendered frame.

   Three lookup tables are generated:

   - ``distances``: Stores radial texture coordinates used to sample along
     the tunnel axis.
   - ``angles``: Stores angular texture coordinates used to wrap the
     texture around the tunnel walls.
   - ``shades``: Stores radial attenuation factors used to simulate depth
     and distance-based lighting.

   The supplied texture is converted to the display pixel format and resized
   to a fixed resolution of ``512 × 512`` pixels. Its raw BGRA pixel buffer
   is returned alongside the lookup tables for direct sampling by the
   tunnel renderer.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import precompute_tunnel32_tables

      pygame.init()

      width, height = 800, 600

      # Load the tunnel texture.
      texture = pygame.image.load("tunnel_texture.png").convert_alpha()

      # Precompute the lookup tables and texture buffer.
      distances, angles, shades, texture_buffer = (
          precompute_tunnel32_tables(width, height, texture)
      )

      # The resulting data can now be passed to the
      # corresponding 32-bit tunnel rendering function.

   **Parameters:**

   :param Py_ssize_t width: Width of the rendered image in pixels.

   :param Py_ssize_t height: Height of the rendered image in pixels.

   :param pygame.Surface surface_: Source texture mapped onto the tunnel
      walls. The texture is converted to the display pixel format and
      resized to ``512 × 512`` pixels before its BGRA pixel buffer
      is generated.

   **Returns:**

   :rtype: tuple

   Returns a tuple containing four elements:

   - ``distances``: Integer lookup table containing radial texture
     coordinates.
   - ``angles``: Integer lookup table containing angular texture
     coordinates.
   - ``shades``: Integer lookup table containing radial shading
     attenuation factors.
   - ``texture_buffer``: Contiguous unsigned 8-bit BGRA pixel buffer
     containing the converted and resized ``512 × 512`` texture.

   **Notes:**

   - The lookup tables cover an extended area of
     ``(2 × width) × (2 × height)``.
   - The additional lookup-table area allows the apparent tunnel centre
     to move without requiring the tables to be regenerated.
   - The texture buffer uses a BGRA pixel layout for direct sampling
     by the 32-bit tunnel renderer.
   - The lookup tables and texture buffer can be reused across frames
     while the rendering dimensions and tunnel mapping remain unchanged.
   - The computation is performed without holding the Python GIL and
     parallelized using Cython's ``prange``.

|

.. py:function:: tunnel_render32(t, width, height, w2, h2, distances, angles, shades, scr_data, dest_array)

   Render one frame of a 32-bit texture-mapped tunnel effect using
   precomputed lookup tables.

   The renderer converts screen-space Cartesian coordinates into polar
   texture coordinates using the supplied lookup tables. By replacing
   per-pixel trigonometric calculations with table lookups, the rendering
   loop primarily performs integer indexing, texture sampling, and
   distance-based shading. This reduces computational overhead and makes
   the function suitable for real-time tunnel animation.

   The tunnel animation combines four effects:

   - **Texture scrolling:** Moves the texture along the tunnel axis.
   - **Texture rotation:** Rotates the texture around the tunnel walls.
   - **Tunnel centre movement:** Moves the apparent tunnel centre using
     sinusoidal motion.
   - **Distance-based shading:** Attenuates pixel brightness according
     to radial distance to simulate depth.

   The rendered pixel data is written into the supplied destination BGRA
   buffer. The function returns a Pygame surface containing the rendered
   frame.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import (
          precompute_tunnel32_tables,
          tunnel_render32
      )

      pygame.init()

      width, height = 800, 600
      screen = pygame.display.set_mode((width, height))

      # Load the source texture.
      texture = pygame.image.load("tunnel_texture.png").convert_alpha()

      # Generate the lookup tables and BGRA texture buffer.
      distances, angles, shades, scr_data = (
          precompute_tunnel32_tables(width, height, texture)
      )

      # Allocate the destination BGRA buffer.
      dest_array = bytearray(width * height * 4)

      # Extended lookup-table dimensions.
      w2 = width * 2
      h2 = height * 2

      clock = pygame.time.Clock()
      running = True

      while running:
          for event in pygame.event.get():
              if event.type == pygame.QUIT:
                  running = False

          # Animation time in milliseconds.
          t = pygame.time.get_ticks()

          # Render one tunnel frame.
          frame = tunnel_render32(
              t,
              width,
              height,
              w2,
              h2,
              distances,
              angles,
              shades,
              scr_data,
              dest_array
          )

          screen.blit(frame, (0, 0))
          pygame.display.flip()
          clock.tick(60)

      pygame.quit()

   **Parameters:**

   :param float t: Animation time in milliseconds. Controls the
      time-dependent tunnel animation, including texture scrolling,
      rotation, and tunnel centre movement.

   :param Py_ssize_t width: Width of the destination image in pixels.

   :param Py_ssize_t height: Height of the destination image in pixels.

   :param Py_ssize_t w2: Width of the extended lookup tables. Typically
      twice the destination image width.

   :param Py_ssize_t h2: Height of the extended lookup tables. Typically
      twice the destination image height.

   :param int[:] distances: Precomputed radial texture-coordinate lookup
      table.

   :param int[:] angles: Precomputed angular texture-coordinate lookup
      table.

   :param int[:] shades: Precomputed radial lighting lookup table used
      for distance-based brightness attenuation.

   :param unsigned char[:] scr_data: Contiguous source texture buffer
      containing the ``512 × 512`` BGRA texture generated by
      ``precompute_tunnel32_tables()``.

   :param unsigned char[:] dest_array: Writable destination pixel buffer
      receiving the rendered image data in BGRA format.

   **Returns:**

   :rtype: pygame.Surface

   Returns a Pygame surface containing the rendered 32-bit tunnel frame.

   **Notes:**

   - The lookup tables should be generated before rendering using
     ``precompute_tunnel32_tables()`` or a compatible lookup-table builder.
   - The ``w2`` and ``h2`` parameters must match the dimensions used
     when generating the lookup tables.
   - The extended lookup-table area allows the tunnel centre to move
     without requiring the tables to be regenerated.
   - The source texture buffer and lookup tables can be reused across
     animation frames.
   - The source and destination pixel buffers use a four-byte BGRA layout.
   - Precomputed lookup tables reduce the amount of per-pixel computation
     required during rendering.

|

.. py:function:: median_hist1d(surf, kernel_size=3)

   Apply an in-place histogram-based median filter to a Pygame surface.

   The filter reduces image noise while preserving edges more effectively
   than conventional linear smoothing filters. For each pixel, it examines
   a square neighbourhood of size ``kernel_size × kernel_size`` and
   independently computes the median value of the red, green, and blue
   channels.

   The operation is performed directly on the surface pixel buffer using
   a histogram-based median calculation. This approach avoids sorting all
   neighbourhood pixel values individually and is particularly useful
   when processing larger neighbourhoods.

   The original surface is modified in place; no new Pygame surface is
   returned.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import median_hist1d

      pygame.init()

      # Load an image and convert it to a compatible pixel format.
      image = pygame.image.load("noisy_image.png").convert()

      # Apply a 3×3 histogram-based median filter.
      median_hist1d(image, kernel_size=3)

      # Apply a stronger 5×5 filter.
      # median_hist1d(image, kernel_size=5)

      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surf: Source surface to filter in place.
      The surface must expose a contiguous 24-bit RGB or 32-bit RGBA
      pixel buffer.

   :param unsigned short int kernel_size: Size of the square filtering
      neighbourhood, expressed in pixels. Must be an odd integer greater
      than or equal to ``3``. Larger values generally provide stronger
      noise reduction but require more processing time.

   **Returns:**

   :rtype: None

   The function modifies ``surf`` directly and does not return a new
   surface.

   **Raises:**

   :raises ValueError: If the surface pixel buffer cannot be accessed
      or if the surface uses an unsupported pixel format.

   **Notes:**

   - The median is calculated independently for the red, green, and blue
     channels.
   - The filter uses a square neighbourhood of
     ``kernel_size × kernel_size`` pixels.
   - Histogram-based median calculation avoids sorting every
     neighbourhood independently.
   - The operation is performed in place, so the original surface
     contents are replaced by the filtered image.
   - Increasing ``kernel_size`` can improve noise removal but also
     increases computational cost.

|

.. py:function:: bpf_c(surface_, threshold=128)

   Apply an in-place luminance threshold filter to a 24-bit or 32-bit
   RGB Pygame surface.

   The filter calculates the luminance of each pixel using an integer
   approximation of the ITU-R BT.601 luma formula. Pixels with luminance
   below ``threshold`` are set to black. Pixels above the threshold are
   dimmed proportionally, using the threshold as a black-level offset
   while preserving the original RGB colour ratios.

   The operation modifies the input surface directly without creating
   a new surface. For 32-bit surfaces, the alpha channel is ignored
   during processing and remains unchanged.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import bpf_c

      pygame.init()

      # Load and convert an image.
      image = pygame.image.load("image.png").convert_alpha()

      # Apply the Bright Pass Filter.
      # Pixels below luminance 128 become black.
      bpf_c(image, threshold=128)

      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Input surface to process. The surface
      must provide a compatible 3D RGB pixel view. Its pixel data is
      modified in place.

   :param unsigned char threshold: Luminance threshold in the range
      ``[0, 255]``. Pixels below this value are set to black, while
      pixels above it are attenuated proportionally. The default value
      is ``128``.

   **Returns:**

   :rtype: None

   The function modifies ``surface_`` directly and does not return
   a new surface.

   **Raises:**

   :raises ValueError: If ``threshold`` is outside the valid range
      or if a compatible 3D RGB pixel view cannot be obtained from
      the surface.

   **Notes:**

   - Luminance is calculated using an integer approximation of the
     ITU-R BT.601 luma formula.
   - Pixels below the threshold are completely black.
   - Pixels above the threshold retain their original RGB colour
     proportions while their brightness is reduced according to
     the threshold offset.
   - On 32-bit surfaces, the alpha channel is left unchanged.
   - The operation is performed in place, so the original surface
     is modified.

|


.. py:function:: shader_bloom_fast(surface_, threshold, fast=False, factor=2)

   Apply a fast bloom effect to a Pygame surface.

   The bloom effect extracts bright image regions using the specified
   brightness threshold, applies blur to these regions, and combines the
   resulting glow with the original image.

   To improve performance, this function uses a sequence of downscaling
   operations before applying the blur. The downscaled images are then
   combined to produce the final bloom effect.

   The ``fast`` parameter controls the balance between rendering speed
   and visual quality. When enabled, the algorithm applies the blur only
   to the lowest-resolution downscaled surface (S16), reducing the
   processing workload.

   The ``factor`` parameter controls the degree of downscaling. Higher
   values produce smaller intermediate images and can improve performance,
   at the expense of reduced detail in the bloom effect.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import shader_bloom_fast

      pygame.init()

      # Load an image in a compatible pixel format.
      image = pygame.image.load("image.png").convert()

      # Apply the bloom effect.
      result = shader_bloom_fast(
          image,
          threshold=60,
          fast=False,
          factor=2
      )

      screen = pygame.display.set_mode(result.get_size())
      screen.blit(result, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source image containing RGB pixel data.
      Supports 24-bit and 32-bit Pygame surfaces.

   :param int threshold: Brightness threshold used to extract the regions
      contributing to the bloom effect. Pixels above this threshold
      contribute to the glow. Lower values generally produce a stronger
      bloom effect.

   :param bint fast: Optional performance setting. When ``True``, the
      algorithm applies the blur only to the lowest-resolution downscaled
      surface (S16), prioritizing speed over visual quality.
      Default is ``False``.

   :param unsigned short int factor: Downscaling factor controlling the
      resolution of the intermediate bloom textures. Valid values are
      from ``0`` to ``4``. Higher values produce more aggressive
      downscaling. The default value is ``2``, corresponding to a
      division by four.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new Pygame surface containing the original image combined
   with the generated bloom effect. The resulting surface uses a
   24-bit colour format.

   **Raises:**

   :raises ValueError: If the input surface is too small to process,
      for example, when downscaling produces dimensions that are too
      small for the subsequent operations.

   **Notes:**

   - Bright regions are extracted according to ``threshold`` and used
     to generate the glow.
   - The downscaling stages reduce the amount of data processed by
     the blur operations.
   - Setting ``fast=True`` reduces processing by blurring only the
     lowest-resolution intermediate surface.
   - Increasing ``factor`` improves the potential processing speed
     but can reduce the detail and precision of the bloom effect.
   - The function returns a new surface rather than modifying the
     input surface in place.

|

.. py:function:: shader_bloom_fast1(surface_, smooth_=3, threshold_=0, flag_=BLEND_RGB_ADD, saturation_=False, mask_=None)

   Apply a fast in-place bloom effect to a Pygame surface.

   The bloom effect extracts bright regions from the source image, blurs
   them at reduced resolution, and blends the resulting light halo back
   onto the original surface.

   This implementation is a simplified and faster alternative to other
   bloom implementations, such as ``bloom`` and ``shader_bloom_fast``.
   Unlike those implementations, it avoids repeatedly rescaling the
   intermediate bloom image during the blur process. This reduces
   positional inaccuracies and helps prevent the bloom halo from becoming
   visibly offset from moving objects.

   **Processing Pipeline:**

   The bloom effect is generated through the following stages:

   1. Downscale the source surface to approximately one-sixteenth of its
      original width and height.
   2. Add the reduced image to itself using RGB additive blending.
   3. Apply a Bright Pass Filter (BPF) to isolate bright regions.
   4. Apply the requested number of Gaussian blur passes.
   5. Optionally increase the saturation of the bloom.
   6. Scale the blurred bloom back to the original surface dimensions.
   7. Blend the bloom with the original surface.
   8. Optionally apply a spatial mask to control where the bloom affects
      the image.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import shader_bloom_fast1

      pygame.init()

      # Load an image in a compatible pixel format.
      image = pygame.image.load("image.png").convert_alpha()

      # Apply the bloom effect directly to the image.
      shader_bloom_fast1(
          image,
          smooth_=3,
          threshold_=30,
          flag_=pygame.BLEND_RGB_ADD,
          saturation_=False
      )

      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Parameters:**

   :param pygame.Surface surface_: Source and destination surface.
      Supports compatible 24-bit and 32-bit Pygame surfaces. The surface
      is modified directly in place.

   :param unsigned char smooth_: Number of Gaussian blur passes applied
      to the extracted bright image. Must be greater than ``0``.
      Smaller values produce a sharper, more concentrated bloom, while
      larger values produce a wider and smoother halo. Values below
      approximately ``3`` may produce a slightly pixelated appearance.
      Default is ``3``.

   :param unsigned char threshold_: Brightness threshold used by the
      Bright Pass Filter. Pixels whose luminance is less than or equal
      to this value are excluded from the bloom source. Lower values
      allow more pixels to contribute to the effect, producing a
      stronger bloom. Valid range is ``[0, 255]``.
      Default is ``0``.

   :param unsigned char flag_: Pygame blend mode used to composite the
      bloom with the original surface. The default is
      ``BLEND_RGB_ADD``. A value of ``0`` performs a normal blit without
      a special blending mode. Other compatible Pygame blend modes can
      be used to produce different visual effects.

   :param bint saturation_: If ``True``, increases the saturation of
      the bloom after each Gaussian blur pass, producing more vivid
      colours in the light halo. Default is ``False``.

   :param object mask_: Optional spatial mask used to selectively
      control the application of the bloom effect. Mask values range
      from ``0`` to ``255``: ``0`` prevents the bloom from affecting
      the corresponding pixel, ``255`` allows the full effect, and
      intermediate values provide partial filtering. The mask can be
      supplied as a NumPy array or a compatible Cython memoryview.
      Default is ``None``, meaning no spatial mask is applied.

   **Returns:**

   :rtype: None

   The input surface is modified in place. No new Pygame surface is
   returned.

   **Raises:**

   :raises TypeError: If ``surface_`` is not a ``pygame.Surface``.

   :raises ValueError: If ``smooth_`` is zero or if the source surface
      is too small to create the reduced-resolution working surface.

   **Notes:**

   - The working surface is reduced by a factor of 16 along both
     dimensions:

     .. code-block:: python

        reduced_width = width >> 4
        reduced_height = height >> 4

   - Processing at reduced resolution substantially decreases the
     number of pixels handled by the Bright Pass Filter and Gaussian
     blur operations.
   - The Gaussian blur uses the separable 5×5 kernel:

     .. math::

        \frac{1}{16}
        \begin{bmatrix}
            1 & 4 & 6 & 4 & 1
        \end{bmatrix}

   - The bloom is scaled back to the original surface dimensions
     before being composited using ``flag_``.
   - The optional mask provides spatial control over where the bloom
     contributes to the final image.
   - The operation modifies the original surface directly and does
     not allocate a replacement output surface.

|

.. py:function:: init_crt_flicker(seed=0x12345678)

   Initialize the CRT flicker lookup table used to simulate brightness
   variations in a CRT display effect.

   This function generates a lookup table containing brightness
   multipliers in the range ``[162, 167]``, corresponding to attenuation
   factors of approximately 63.3% to 65.2%.

   Instead of generating independent random brightness values, the
   function uses a bounded random walk. Each value is therefore related
   to the preceding value, producing smoother frame-to-frame intensity
   variations that resemble the natural flickering behaviour of
   CRT displays.

   The generated lookup table can subsequently be used by the CRT
   rendering routines to apply time-dependent brightness attenuation.

   **Example Usage:**

   .. code-block:: python

      from PygameShader.shader import init_crt_flicker

      # Initialize the CRT flicker lookup table.
      init_crt_flicker()

      # Initialize with a custom random seed.
      init_crt_flicker(seed=12345)

   **Parameters:**

   :param unsigned int seed: Seed used to initialize the
      pseudo-random number generator. Using the same seed allows
      the lookup table generation to be reproduced.
      Default is ``0x12345678``.

   **Returns:**

   :rtype: None

   Initializes the CRT flicker lookup table internally. No value
   is returned.

   **Notes:**

   - Generated brightness multipliers are bounded between ``162``
     and ``167``.
   - These values correspond to attenuation factors of approximately
     ``63.3%`` to ``65.2%``.
   - A bounded random walk produces smoother brightness transitions
     than independently generated random values.
   - The seed controls the pseudo-random sequence used to generate
     the lookup table.
   - This function should be called before using CRT rendering
     routines that depend on the flicker lookup table.

|

.. py:function:: split_channels(surface_, offset_, array_=None)

   Apply an RGB channel-splitting effect to a Pygame surface and return
   a new surface containing the resulting image.

   The effect creates a visual separation between the colour channels
   by applying a horizontal offset to their display positions. This
   produces a chromatic aberration or RGB split effect, commonly used
   for glitch effects and stylized visual distortions.

   The direction of the channel separation depends on the sign of
   ``offset_``:

   - **Positive offset:** Displays the channels in BGR order.
   - **Negative offset:** Displays the channels in RGB order.

   An optional NumPy array can be supplied to accelerate processing.
   When provided, the array is used as the source pixel data instead
   of requiring the function to obtain the pixel data from the surface.

   The original surface is not modified. The function returns a
   separate Pygame surface containing the channel-splitting effect.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import split_channels

      pygame.init()

      # Load an image in a compatible pixel format.
      image = pygame.image.load("image.png").convert()

      # Apply an RGB split effect.
      result = split_channels(image, 10)

      screen = pygame.display.set_mode(result.get_size())
      screen.blit(result, (0, 0))
      pygame.display.flip()

   **Example with a NumPy array:**

   .. code-block:: python

      import pygame
      import numpy as np
      from PygameShader.shader import split_channels

      image = pygame.image.load("image.png").convert()

      # Obtain the RGB pixel array.
      rgb_array = pygame.surfarray.array3d(image)

      # Ensure the array has the expected uint8 format and layout.
      rgb_array = np.asarray(rgb_array, dtype=np.uint8)

      # Apply the effect using the supplied pixel array.
      result = split_channels(image, -10, rgb_array)

   **Parameters:**

   :param pygame.Surface surface_: Source Pygame surface.
      Supports compatible 24-bit and 32-bit image formats.
      The original surface remains unchanged.

   :param char offset_: Signed channel separation offset.
      Must be in the range ``[-128, 127]``.
      Positive values display the channels in BGR order,
      while negative values display them in RGB order.
      The absolute value controls the channel separation distance.

   :param array_:
      Optional NumPy array containing the source RGB pixel data.
      Expected shape is ``(width, height, 3)`` and data type is
      ``numpy.uint8``. Providing this array can accelerate processing
      by avoiding the extraction of pixel data from the surface.
      Default is ``None``.

   **Returns:**

   :rtype: pygame.Surface

   Returns a new Pygame surface containing the RGB channel-splitting
   effect. The original input surface is not modified.

   **Notes:**

   - The channel separation produces a chromatic aberration effect.
   - Positive and negative offsets determine the channel display order.
   - The offset is limited to the signed 8-bit range
     ``[-128, 127]``.
   - The optional NumPy array must contain three-channel RGB data
     with the expected dimensions and ``uint8`` data type.
   - Supplying a precomputed array can reduce pixel-access overhead.
   - The function returns a separate surface rather than modifying
     the source image in place.

|

.. py:function:: split_channels_inplace(surface_, offset, rgb_array=None)

   Apply an in-place RGB channel-splitting effect to a Pygame surface.

   This function creates a chromatic aberration effect by horizontally
   shifting the red, green, and blue channels relative to one another.
   The signed ``offset`` parameter controls the direction and strength
   of the channel separation.

   The transformation is performed directly on the surface pixel data.
   No new Pygame surface is created, and the original image is modified
   in place.

   An optional pre-existing NumPy RGB array can be supplied through
   ``rgb_array``. Providing a suitable array allows the underlying C
   implementation to access the pixel data directly without requiring
   an additional conversion to a contiguous array.

   When ``rgb_array`` is omitted, the function obtains a 3D RGB view
   from the surface using ``surface_.get_view('3')`` and converts the
   pixel data to a C-contiguous array when necessary.

   **Example Usage:**

   .. code-block:: python

      import pygame
      from PygameShader.shader import split_channels_inplace

      pygame.init()

      # Load an image in a compatible pixel format.
      image = pygame.image.load("image.png").convert()

      # Apply a positive horizontal channel offset.
      split_channels_inplace(image, 10)

      screen = pygame.display.set_mode(image.get_size())
      screen.blit(image, (0, 0))
      pygame.display.flip()

   **Example Using a NumPy Array:**

   .. code-block:: python

      import pygame
      import numpy as np
      from PygameShader.shader import split_channels_inplace

      image = pygame.image.load("image.png").convert()

      # Obtain the RGB pixel array.
      rgb_array = pygame.surfarray.pixels3d(image)

      # Ensure the array is C-contiguous before passing it.
      if rgb_array.flags["C_CONTIGUOUS"]:
          split_channels_inplace(
              image,
              10,
              rgb_array
          )

      # Release the surface pixel view before using the surface again.
      del rgb_array

   **Parameters:**

   :param pygame.Surface surface_: Pygame surface whose pixel data is
      modified in place. Supports compatible 24-bit and 32-bit pixel
      formats.

   :param char offset: Signed horizontal offset applied to the colour
      channels.

      - Positive values shift the channels in one direction.
      - Negative values shift the channels in the opposite direction.
      - Zero disables channel separation.

      Larger absolute values produce a stronger chromatic aberration
      effect.

   :param numpy.ndarray rgb_array: Optional C-contiguous three-dimensional
      NumPy array containing RGB pixel data. The expected shape is
      ``(width, height, 3)`` and the data type must be ``numpy.uint8``.
      Its dimensions must match the supplied surface.

      When provided, the array is passed directly to the underlying
      C implementation without an implicit contiguous copy.

      The following requirements must be satisfied:

      - The object must be a ``numpy.ndarray``.
      - The data type must be ``numpy.uint8``.
      - The array must have exactly three dimensions.
      - The third dimension must contain exactly three colour channels.
      - The width and height must match ``surface_.get_size()``.
      - The array must be C-contiguous.

      If ``None``, the RGB pixel data is obtained from the surface
      automatically. Default is ``None``.

   **Returns:**

   :rtype: None

   The function modifies the colour channels of ``surface_`` directly
   in place and does not return a new surface.

   **Notes:**

   - The effect produces chromatic aberration by separating the RGB
     colour channels horizontally.
   - The ``offset`` parameter determines the direction and magnitude
     of the channel displacement.
   - When supplying ``rgb_array``, it must be C-contiguous. Non-contiguous
     arrays are rejected rather than automatically copied.
   - The array must use the layout ``(width, height, 3)`` with
     ``numpy.uint8`` elements.
   - Reusing a suitable C-contiguous array can avoid repeated memory
     conversions and improve performance when processing multiple frames.
   - When the array is obtained using ``pygame.surfarray.pixels3d()``,
     it references the surface pixel data and keeps the surface locked
     while the view exists. Release the view when it is no longer needed.
   - If no array is supplied, the function obtains the RGB pixel data
     from the surface internally.
   - The original surface is modified directly; no replacement surface
     is allocated.

|

.. py:function:: wavelength2rgb(wavelength, gamma=1.0)

   Convert a visible-light wavelength into its corresponding RGB colour.

   This function converts a wavelength within the visible light spectrum
   into an 8-bit RGB colour using an optimized C implementation. It
   provides a lightweight Python-accessible wrapper around the low-level
   ``wavelength_to_rgb()`` routine.

   The conversion approximately covers the visible spectrum from
   ``380`` to ``780`` nanometres, producing colours corresponding to
   human visual perception:

   - **Violet:** 380–449 nm
   - **Blue:** 450–494 nm
   - **Green:** 495–569 nm
   - **Yellow:** 570–589 nm
   - **Orange:** 590–619 nm
   - **Red:** 620–750 nm

   Wavelengths outside the visible range are handled by the underlying
   conversion routine and generally produce black or attenuated colours.

   The optional ``gamma`` parameter controls gamma correction applied
   during the wavelength-to-RGB conversion.

   **Example Usage:**

   .. code-block:: python

      from PygameShader.shader import wavelength2rgb

      # Convert visible wavelengths into RGB colours.
      violet_blue = wavelength2rgb(450)
      green = wavelength2rgb(532)
      red = wavelength2rgb(650)

      print(violet_blue)
      print(green)
      print(red)

      # Apply gamma correction.
      corrected_colour = wavelength2rgb(532, gamma=2.2)

   **Parameters:**

   :param int wavelength: Light wavelength expressed in nanometres (nm).
      The visible spectrum is approximately between ``380`` and
      ``780`` nm.

   :param float gamma: Gamma correction factor applied during the
      conversion. Typical values range from ``0.8`` to ``2.2``.
      The default value is ``1.0``.

   **Returns:**

   :rtype: tuple[int, int, int]

   Returns an RGB colour represented by three integer components,
   each in the range ``[0, 255]``:

   .. code-block:: python

      (red, green, blue)

   **Raises:**

   No exceptions are explicitly documented by the function.

   **Notes:**

   - This function is a lightweight wrapper around the optimized
     ``wavelength_to_rgb()`` C routine.
   - The conversion uses a temporary C structure to calculate the
     RGB components.
   - Because this is a ``cpdef`` function returning a tuple, the
     RGB components are automatically converted into a Python tuple.
   - For performance-critical applications, consider using
     ``wavelength2rgb_inplace()``, which writes the RGB components
     directly into user-provided memory and avoids Python tuple creation.

   **Example Results:**

   .. code-block:: python

      wavelength2rgb(450)
      # (0, 70, 255)

      wavelength2rgb(532)
      # (73, 255, 0)

      wavelength2rgb(650)
      # (255, 0, 0)

|

.. py:function:: wavelength2rgb_inplace(wavelength, gamma, r, g, b)

   Convert a visible-light wavelength into its corresponding RGB colour
   and write the resulting components directly into user-provided memory.

   This function provides a high-performance wrapper around the low-level
   ``wavelength_to_rgb()`` conversion routine. Instead of returning an RGB
   tuple, it writes the red, green, and blue components directly into
   three output pointers.

   By avoiding Python tuple creation and temporary Python object
   allocations, this implementation is particularly suitable for
   performance-critical operations such as lookup-table generation,
   image processing, and inner Cython processing loops.

   The conversion covers the visible light spectrum, approximately
   ``380–780`` nanometres. Wavelengths outside this range are handled
   by the underlying conversion routine.

   **Example Usage:**

   .. code-block:: cython

      cdef unsigned char r
      cdef unsigned char g
      cdef unsigned char b

      # Convert a wavelength directly into RGB components.
      wavelength2rgb_inplace(
          532,
          1.0,
          &r,
          &g,
          &b
      )

      # The resulting components are stored in r, g and b.

   **Parameters:**

   :param int wavelength: Light wavelength expressed in nanometres (nm).
      The visible spectrum is approximately between ``380`` and
      ``780`` nm.

   :param float gamma: Gamma correction factor applied during the
      wavelength-to-RGB conversion. A typical value is ``1.0``.

   :param unsigned char* r: Writable pointer receiving the red
      component. The resulting value is in the range ``[0, 255]``.

   :param unsigned char* g: Writable pointer receiving the green
      component. The resulting value is in the range ``[0, 255]``.

   :param unsigned char* b: Writable pointer receiving the blue
      component. The resulting value is in the range ``[0, 255]``.

   **Returns:**

   :rtype: None

   The converted RGB components are written directly into the memory
   locations referenced by ``r``, ``g``, and ``b``. No Python tuple
   is returned.

   **Notes:**

   - The function wraps the optimized ``wavelength_to_rgb()`` C routine.
   - The output pointers must reference valid, writable memory locations.
   - No pointer validation or bounds checking is performed.
   - No Python objects are created by the conversion operation.
   - Suitable for tight processing loops and RGB lookup-table generation.
   - Can be called from ``nogil`` code, provided the underlying
     conversion routine is also safe to execute without the GIL.
   - Unlike ``wavelength2rgb()``, this function avoids Python tuple
     creation by writing the three colour components directly into
     the supplied memory locations.

|

.. py:function:: custom_map(wavelength, color_array, gamma=1.0)

    Convert a wavelength value into an RGB color using a user-defined
    wavelength-to-color mapping.

    Unlike :func:`wavelength2rgb`, which uses a predefined visible-spectrum
    mapping, this function allows the wavelength ranges assigned to each
    color to be customized. The mapping is defined by the minimum and maximum
    wavelength values supplied in ``color_array``.

    The resulting RGB components form a gradient within the configured
    wavelength ranges. This makes it possible to create custom color
    transitions, restrict the output to selected colors, or define a
    specialized heatmap palette.

    The function returns the RGB components as a tuple of unsigned integer
    values in the range ``[0, 255]``.

    **Example Usage:**

    The following example defines custom wavelength ranges for yellow,
    orange, and red. Violet, blue, and green are effectively excluded from
    the selected mapping.

    .. code-block:: python

        import numpy as np
        from PygameShader.shader import custom_map

        # Define the minimum and maximum wavelength for each color:
        # Red, Orange, Yellow, Green, Blue, Violet.
        color_array = np.array(
            [
                0,   1,       # Red range
                0,   1,       # Orange range
                570, 619,     # Yellow range
                0,   1,       # Green range
                0,   1,       # Blue range
                0,   1        # Violet range
            ],
            dtype=np.int32
        )

        # Generate a sequence of RGB colors using the custom mapping.
        heatmap = [
            custom_map(wavelength, color_array, 1.0)
            for wavelength in range(380, 800)
        ]

    **Parameters:**

    :param int wavelength:
        Wavelength value, expressed in nanometers (nm), to convert into
        an RGB color.

    :param int[::1] color_array:
        One-dimensional, contiguous integer array defining the minimum
        and maximum wavelength boundaries for each color range.

        The array contains six pairs of values, in the following order:

        * Red
        * Orange
        * Yellow
        * Green
        * Blue
        * Violet

        Each pair specifies the minimum and maximum wavelength assigned
        to that color. Use a NumPy array with a compatible integer dtype,
        such as ``numpy.int32``.

    :param float gamma:
        Gamma correction factor applied to the generated RGB components.
        The default value is ``1.0``.

    :returns:
        A tuple containing the red, green, and blue components, each
        represented by an integer in the range ``[0, 255]``.

    :rtype: tuple[int, int, int]

    **Notes:**

    * The wavelength ranges are user-defined and do not have to follow
      the conventional visible-spectrum boundaries.
    * Adjusting the boundaries in ``color_array`` changes the color
      transitions and the resulting gradient.
    * See the ``demo_fire`` example for a real-time demonstration of
      customized wavelength mapping.

|

.. py:function:: bluescale(surface_)

    Apply a spectral bluescale effect to a Pygame surface by converting
    its pixels into shades sampled from the blue region of the visible
    light spectrum (approximately 450–494 nm).

    The function discards the original pixel colours and replaces them
    with blue-spectrum RGB values while preserving the perceived
    brightness of each pixel.

    Pixel brightness is estimated using the sum of the three colour
    channels:

    .. math::

        I = R + G + B

    The resulting intensity, ranging from 0 to 765, is mapped to an index
    in a precomputed lookup table containing RGB values for wavelengths
    between 450 nm and 494 nm.

    Using a lookup table avoids repeatedly calculating wavelength-to-RGB
    conversions for every pixel. The intensity-to-index conversion uses
    fixed-point arithmetic instead of floating-point multiplication,
    making the operation suitable for high-performance, real-time image
    processing.

    The effect modifies the original surface directly. For 32-bit
    surfaces, the alpha channel is preserved because only the three
    colour components are modified.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader.shader import bluescale

        image = pygame.image.load("image.png").convert_alpha()

        # Apply the spectral bluescale effect in-place.
        bluescale(image)

        pygame.image.save(image, "bluescale.png")

    **Parameters:**

    :param pygame.Surface surface_:
        Pygame surface to transform.

        Supported pixel formats:

        * 24-bit RGB (3 bytes per pixel).
        * 32-bit RGBA (4 bytes per pixel).

    **Returns:**

    None. The input surface is modified in-place. No new surface is
    allocated.

    :rtype: None

    **Raises:**

    :raises ValueError:
        If ``surface_`` is not a ``pygame.Surface``.

    :raises ValueError:
        If the surface uses an unsupported pixel format.

    :raises ValueError:
        If the surface pixel buffer cannot be accessed.

    **Notes:**

    * The original RGB colour information is replaced by blue-spectrum
      colours.
    * Pixel brightness determines the corresponding wavelength within
      the approximate 450–494 nm range.
    * On 32-bit surfaces, the existing alpha channel is preserved.
    * The operation is performed directly on the surface pixel buffer,
      without allocating a replacement surface.

|

.. py:function:: rgb_from_wavelength(wavelength, gamma=1.0)

    Convert a visible-light wavelength into its corresponding RGB colour.

    This function approximates the perceived colour of monochromatic light
    within the visible spectrum (380–780 nm) and returns the resulting RGB
    components as 8-bit integer values.

    An optional gamma correction factor can be applied to adjust the
    perceived brightness of the generated colour. Gamma correction is
    performed during the wavelength-to-RGB conversion.

    **Example Usage:**

    .. code-block:: python

        from PygameShader.shader import rgb_from_wavelength

        # Convert a wavelength of 610 nm into RGB components.
        rgb = rgb_from_wavelength(610)

        print(rgb)
        # (255, 157, 0)

    **Parameters:**

    :param int wavelength:
        Visible-light wavelength expressed in nanometres (nm).
        Valid range: ``380`` to ``780``.

    :param float gamma:
        Gamma correction factor applied during the colour conversion.
        Must be strictly greater than zero.

        * Values below ``1.0`` brighten darker colours.
        * Values above ``1.0`` produce a darker output.
        * The default value is ``1.0``, which applies no additional
          gamma adjustment.

    **Returns:**

    A tuple containing the red, green and blue colour components.
    Each component is an integer in the range ``[0, 255]``.

    :rtype: tuple[int, int, int]

    **Raises:**

    :raises ValueError:
        If ``wavelength`` is outside the visible spectrum
        (380–780 nm).

    :raises ValueError:
        If ``gamma`` is less than or equal to zero.

|

.. py:function:: redscale(surface_)

    Apply a spectral redscale effect to a Pygame surface by mapping pixel
    brightness values to colours sampled from the red region of the visible
    light spectrum (approximately 620–750 nm).

    The algorithm preserves brightness variations while replacing the
    original colour information with red spectral tones.

    For each pixel, the RGB intensity is calculated by summing its three
    colour components:

    .. math::

        I = R + G + B

    The resulting intensity, ranging from 0 to 765, is converted into an
    index within a precomputed red-spectrum lookup table. This table
    contains RGB values corresponding to wavelengths in the approximate
    range of 620–750 nm.

    Fixed-point arithmetic is used to convert the intensity into a lookup
    table index, avoiding floating-point multiplication during pixel
    processing and improving performance.

    The effect modifies the original surface directly. For 32-bit
    surfaces, the alpha channel is preserved because only the three
    colour components are replaced.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader.shader import redscale

        image = pygame.image.load("image.png").convert_alpha()

        # Apply the spectral redscale effect in-place.
        redscale(image)

        pygame.image.save(image, "redscale.png")

    **Parameters:**

    :param pygame.Surface surface_:
        Pygame surface containing the image to transform.

        Supported pixel formats:

        * 24-bit RGB (3 bytes per pixel).
        * 32-bit RGBA (4 bytes per pixel).

    **Returns:**

    None. The input surface is modified in-place. No additional surface
    is created.

    :rtype: None

    **Raises:**

    :raises ValueError:
        If ``surface_`` is not a ``pygame.Surface``.

    :raises ValueError:
        If the surface format is unsupported or its pixel buffer cannot
        be accessed.

    **Notes:**

    * Original RGB colour information is replaced with red-spectrum
      colours.
    * Pixel intensity determines the corresponding lookup table entry.
    * On 32-bit surfaces, the existing alpha channel is preserved.
    * The operation is performed directly on the surface pixel buffer,
      without allocating a replacement surface.

|

.. py:function:: dampening(surface_, frame, display_width, display_height, amplitude=50.0, duration=30, freq=20.0)

    Apply an animated dampening effect to a Pygame surface.

    This effect simulates a gradual scaling or shrinking animation using a
    damped oscillation function. The surface repeatedly changes size while
    the oscillation progressively decreases in magnitude, producing a
    dampening effect.

    The total length of the animation is determined by the product of
    ``duration`` and ``freq``. The surface position is recalculated after
    scaling to keep it centered within the specified display area.

    The function returns a newly generated Pygame surface together with
    its top-left display coordinates. The original surface is not
    described as being modified in-place.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader.shader import dampening

        # BCK is the source surface.
        # SCREEN is the display surface.
        w, h = SCREEN.get_size()

        frame = 0

        # Inside the main animation loop:
        surf, xx, yy = dampening(
            BCK,
            frame,
            w,
            h,
            amplitude=100.0,
            duration=40,
            freq=15.0
        )

        SCREEN.blit(surf, (xx, yy))

        frame += 1

    **Parameters:**

    :param pygame.Surface surface_:
        Source Pygame surface to which the dampening effect is applied.
        Supports compatible 24-bit and 32-bit colour depths.

    :param int frame:
        Current frame number in the animation sequence. Increment this
        value on each frame update to advance the animation.

    :param int display_width:
        Width of the display area used to calculate the horizontal
        position of the scaled surface.

    :param int display_height:
        Height of the display area used to calculate the vertical
        position of the scaled surface.

    :param float amplitude:
        Amplitude of the dampening effect, controlling the maximum
        amount of scaling. Default is ``50.0``.

    :param int duration:
        Duration parameter controlling the length of the animation
        in frames. Default is ``30``.

    :param float freq:
        Frequency parameter controlling the oscillation speed and
        duration of the effect. Smaller values make the effect last
        longer, while larger values shorten it. Default is ``20.0``.

    **Returns:**

    A tuple containing three elements:

    * A newly generated Pygame surface with the dampening effect applied.
    * The horizontal position (``x``) of the surface's top-left corner.
    * The vertical position (``y``) of the surface's top-left corner.

    The returned surface is positioned so that it remains centered
    within the specified display area.

    :rtype: tuple[pygame.Surface, int, int]

    **Notes:**

    * Call the function repeatedly with an incremented ``frame`` value
      to animate the dampening effect.
    * Use the returned coordinates when blitting the generated surface.
    * The display dimensions determine the area in which the surface
      is centered.

|

.. py:function:: lateral_dampening(frame, amplitude=50.0, duration=30, freq=20.0)

    Calculate the horizontal displacement of an object using a damped
    oscillation function.

    This function produces a lateral dampening effect by calculating an
    oscillating displacement value that alternates between positive and
    negative positions while progressively decreasing in magnitude.

    The displacement is controlled by the initial amplitude, oscillation
    frequency and duration parameters. As the animation progresses, the
    oscillations gradually decay, producing a horizontal movement that
    eventually settles.

    Unlike :func:`dampening`, which returns a resized surface and its
    display coordinates, ``lateral_dampening`` returns only the horizontal
    displacement value. This makes it suitable for applying a shaking,
    bouncing or lateral movement effect without resizing the original
    surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader.shader import lateral_dampening

        frame = 0

        # Inside the main animation loop:
        tm = lateral_dampening(
            frame,
            amplitude=50.0,
            duration=35,
            freq=5.0
        )

        SCREEN.blit(BCK, (tm, 0))

        frame += 1

    **Parameters:**

    :param int frame:
        Current frame number in the animation sequence. Increment this
        value on each frame update to produce continuous animation.

    :param float amplitude:
        Initial amplitude of the lateral displacement. Controls the
        maximum horizontal movement.

        Higher values produce larger horizontal displacements.
        Default is ``50.0``.

    :param int duration:
        Duration parameter controlling how long the oscillations last,
        expressed in frames. Default is ``30``.

    :param float freq:
        Frequency parameter controlling the oscillation speed and
        dampening behaviour.

        Lower values make the effect take longer to complete, while
        higher values accelerate the oscillation. Default is ``20.0``.

    **Returns:**

    A floating-point value representing the horizontal displacement
    (x-coordinate offset). Use this value to shift an object or surface
    horizontally when rendering it.

    :rtype: float

    **Notes:**

    * The displacement alternates between positive and negative values.
    * The oscillation magnitude gradually decreases over time.
    * The displacement can be applied directly to a Pygame blit position.
    * The function does not modify the source surface or allocate a
      replacement surface.

|

.. py:function:: alpha_blending(source, destination, tmp_array=None)

    Alpha-blend two 32-bit Pygame surfaces using integer arithmetic.

    The function composites the source image over the destination using
    the standard source-over alpha-blending operation. The source alpha
    channel determines the contribution of the source RGB components,
    while the destination alpha contributes to the resulting output alpha.

    Both surfaces are accessed directly through their raw 4-byte-per-pixel
    buffers. Pixel processing uses integer arithmetic and is parallelized
    with OpenMP, allowing independent pixels to be processed concurrently.

    The blended pixel data is stored in a separate output buffer and used
    to create a new Pygame surface. Neither the source nor the destination
    surface is modified.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader.shader import alpha_blending

        source = pygame.image.load("foreground.png").convert_alpha()
        destination = pygame.image.load("background.png").convert_alpha()

        # Allocate a reusable output buffer.
        width, height = source.get_size()
        tmp_array = np.empty(width * height * 4, dtype=np.uint8)

        # Composite the source over the destination.
        result = alpha_blending(source, destination, tmp_array)

        SCREEN.blit(result, (0, 0))

    **Parameters:**

    :param pygame.Surface source:
        Source 32-bit Pygame surface composited over the destination.

        The pixel buffer must contain four bytes per pixel in BGRA order:

        * Byte 0: Blue
        * Byte 1: Green
        * Byte 2: Red
        * Byte 3: Alpha

    :param pygame.Surface destination:
        Destination 32-bit Pygame surface receiving the source image.
        It must have the same dimensions as ``source`` and use four
        bytes per pixel.

    :param numpy.ndarray tmp_array:
        Optional preallocated, one-dimensional, C-contiguous NumPy
        array with ``numpy.uint8`` dtype, used as the output pixel buffer.

        The array must contain exactly:

        .. code-block:: text

            width * height * 4

        elements.

        Reusing this buffer avoids allocating a new NumPy array on every
        call and can reduce memory-allocation overhead during repeated
        frame processing.

        If ``None``, a new C-contiguous NumPy array is allocated
        internally.

    **Returns:**

    A new Pygame surface containing the blended image. The original
    source and destination surfaces remain unchanged.

    :rtype: pygame.Surface

    **Raises:**

    :raises TypeError:
        If ``tmp_array`` is not a NumPy array or does not have
        ``numpy.uint8`` dtype.

    :raises ValueError:
        If the source and destination surfaces have different dimensions,
        if either surface is not 32-bit, or if ``tmp_array`` does not
        have the required shape and size.

    **Notes:**

    * Both input surfaces must use four bytes per pixel.
    * Pixel buffers are accessed directly in BGRA byte order.
    * RGB blending uses integer arithmetic rather than floating-point
      operations.
    * The source alpha channel determines the source contribution.
    * The complementary source alpha is calculated as
      ``255 - source_alpha``.
    * The output alpha accounts for both source and destination alpha.
    * Pixels are processed independently, making the operation suitable
      for parallel execution with OpenMP.
    * Providing a reusable ``tmp_array`` is recommended when performing
      alpha blending repeatedly, such as during real-time rendering.

|

.. py:function:: alpha_blending_inplace(source, destination)

    Alpha-blend a 32-bit source Pygame surface over a destination surface
    using standard source-over alpha compositing.

    Unlike :func:`alpha_blending`, which creates and returns a new blended
    surface, this function modifies the destination surface directly.
    No additional image buffer is allocated.

    Both surfaces must have identical dimensions and use 32-bit pixels
    stored in BGRA byte order.

    The RGB components are blended according to the source alpha value.
    For each colour channel, the source contribution is weighted by
    ``src_alpha``, while the destination contribution is weighted by
    its complementary value:

    .. math::

        C_{\text{out}} =
        \frac{
            C_{\text{src}} \cdot A_{\text{src}}
            + C_{\text{dst}} \cdot (255-A_{\text{src}})
        }{255}

    For performance, the implementation uses an integer approximation
    with rounding and a right shift by 8 bits:

    .. math::

        C_{\text{out}} =
        \left(
            C_{\text{src}} \cdot A_{\text{src}}
            + C_{\text{dst}} \cdot A_{\text{inv}}
            + 127
        \right) \gg 8

    where:

    .. math::
        A_{\text{inv}} = 255 - A_{\text{src}}

    The output alpha channel follows the standard source-over compositing
    calculation, accounting for both source and destination transparency.

    Pixel processing is performed without the Python GIL and can be
    parallelized using OpenMP.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader.shader import alpha_blending_inplace

        source = pygame.image.load("foreground.png").convert_alpha()
        destination = pygame.image.load("background.png").convert_alpha()

        # Composite source over destination.
        # The destination surface is modified directly.
        alpha_blending_inplace(source, destination)

        SCREEN.blit(destination, (0, 0))

    **Parameters:**

    :param pygame.Surface source:
        32-bit source surface containing the pixels to composite over
        the destination.

        Pixel data must use BGRA byte order (Blue, Green, Red, Alpha).

    :param pygame.Surface destination:
        32-bit destination surface that receives the blended pixels.
        Its pixel data is modified in-place.

        The surface must have the same dimensions as ``source`` and use
        BGRA byte order.

    **Returns:**

    None. The destination surface is modified in-place. The source
    surface remains unchanged.

    :rtype: None

    **Raises:**

    :raises ValueError:
        If the source and destination surfaces do not have identical
        dimensions.

    :raises ValueError:
        If either surface is not a 32-bit surface.

    **Notes:**

    * Both surfaces must use four bytes per pixel in BGRA order.
    * The source alpha channel controls the contribution of the source
      RGB components.
    * The destination alpha channel is included in the output alpha
      calculation.
    * Integer arithmetic is used throughout the pixel-processing loop;
      no floating-point operations are required.
    * Processing releases the Python GIL and supports OpenMP
      parallelization.
    * No additional image buffer or replacement surface is allocated.

|

.. py:function:: render_light_effect24(x, y, background_rgb, mask_alpha, intensity=1.0, color=numpy.asarray([128.0, 128.0, 128.0], dtype=numpy.float32), smooth=False, saturation=False, sat_value=0.2, bloom=False, threshold=110, heat=False, frequency=1.0)

    Render a 24-bit RGB lighting effect using a background texture and
    a grayscale light mask.

    The function extracts the region of the background covered by the
    light mask and modulates its RGB pixel values according to the mask
    intensity and global lighting intensity.

    The resulting lighting image can optionally be processed with
    additional visual effects, including blur, saturation adjustment,
    bloom and horizontal heatwave distortion.

    The ``color`` array provides an independent RGB multiplier for the
    three colour channels, allowing the generated light to be tinted.
    The optional post-processing parameters control the appearance and
    animation of the resulting lighting effect.

    The function returns a new 24-bit RGB Pygame surface together with
    its output width and height. The returned surface has no per-pixel
    alpha channel and is intended for additive blending with the
    destination image.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy as np
        from PygameShader.shader import render_light_effect24

        # Background RGB image and grayscale light mask.
        background_rgb = pygame.surfarray.array3d(background)

        mask_alpha = pygame.surfarray.array_alpha(light_mask)

        # RGB multiplier for the light colour.
        light_color = np.asarray(
            [128.0, 128.0, 128.0],
            dtype=np.float32
        )

        light_surface, width, height = render_light_effect24(
            mouse_x,
            mouse_y,
            background_rgb,
            mask_alpha,
            intensity=5.0,
            color=light_color,
            smooth=True,
            bloom=True,
            heat=False
        )

        # Add the generated lighting effect to the display.
        SCREEN.blit(
            light_surface,
            (mouse_x - width // 2, mouse_y - height // 2),
            special_flags=pygame.BLEND_RGB_ADD
        )

    **Parameters:**

    :param int x:
        Horizontal screen coordinate of the light centre.

    :param int y:
        Vertical screen coordinate of the light centre.

    :param numpy.ndarray background_rgb:
        Three-dimensional NumPy array containing the background RGB image.

        Expected layout: ``(width, height, 3)``.
        Data type: ``numpy.uint8``.

    :param numpy.ndarray mask_alpha:
        Two-dimensional NumPy array containing the grayscale light mask.

        Expected layout: ``(width, height)``.
        Data type: ``numpy.uint8``.

        The mask determines the spatial distribution of the lighting
        effect. A radial gradient is recommended for realistic light
        falloff.

    :param float intensity:
        Global light intensity multiplier. Values greater than ``1.0``
        increase the contribution of the light. Default is ``1.0``.

    :param float[::1] color:
        Contiguous one-dimensional floating-point array containing
        three RGB colour multipliers:

        * Index 0: Red multiplier.
        * Index 1: Green multiplier.
        * Index 2: Blue multiplier.

        The array must contain exactly three values.
        Default is ``[128.0, 128.0, 128.0]`` with ``numpy.float32`` dtype.

    :param bool smooth:
        If ``True``, applies a small blur to soften the lighting effect.
        Default is ``False``.

    :param bool saturation:
        If ``True``, applies a saturation adjustment to the generated
        lighting image. Default is ``False``.

    :param float sat_value:
        Saturation adjustment amount. Typical range is ``[-1.0, 1.0]``.
        Default is ``0.2``.

    :param bool bloom:
        If ``True``, applies a bloom post-processing effect to enhance
        bright regions. Default is ``False``.

    :param unsigned int threshold:
        Brightness threshold used by the bloom shader. Default is ``110``.

    :param bool heat:
        If ``True``, applies a horizontal heatwave distortion to the
        lighting image. Default is ``False``.

    :param float frequency:
        Animation phase passed to the heatwave effect. Increment this
        value on successive frames to animate the distortion.
        Default is ``1.0``.

    **Returns:**

    A tuple containing the generated lighting surface and its dimensions:

    * ``surface``: New 24-bit RGB Pygame surface containing the lighting
      effect.
    * ``width``: Width of the generated surface.
    * ``height``: Height of the generated surface.

    :rtype: tuple[pygame.Surface, int, int]

    **Notes:**

    * This function is retained for compatibility.
    * For new code, prefer :func:`render_radial_light_map`, which is
      significantly faster while producing the same type of lighting
      effect.
    * The returned surface has no per-pixel alpha channel.
    * For best visual results, use ``pygame.BLEND_RGB_ADD`` or
      ``pygame.BLEND_RGBA_ADD`` when blitting the returned surface.
    * The ``background_rgb`` and ``mask_alpha`` arrays must use the
      documented dimensions and data types.
    * The ``color`` parameter must be a contiguous floating-point array
      containing three RGB values.

|

.. py:function:: bloom_effect_array24_c2(surface_, threshold_, smooth_=1, mask_=None, fast_=False)

    Apply a multi-resolution bloom effect to a 24-bit RGB Pygame surface.

    Bloom is a post-processing effect that simulates the glow produced by
    bright light sources in cameras and the human eye. It enhances bright
    regions by extracting highlights, generating blurred versions at
    progressively smaller resolutions, and additively blending the
    resulting glow back onto the original image.

    The processing pipeline consists of the following steps:

    1. Apply a bright-pass filter to retain pixels whose luminance exceeds
       ``threshold_``.
    2. Generate progressively smaller versions of the filtered image at
       1/2, 1/4, 1/8 and 1/16 resolution.
    3. Apply Gaussian-like blur passes to each reduced image.
    4. Upscale the blurred images to the original surface dimensions.
    5. Blend the blurred images back onto the source using additive RGB
       blending.
    6. Optionally apply an alpha mask to control the spatial distribution
       of the bloom contribution.

    Combining several blur resolutions produces a broad glow around
    bright image regions, while retaining the original image detail.

    The operation modifies the input surface in-place and returns the
    same surface object.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader.shader import bloom_effect_array24_c2

        image = pygame.image.load("image.png").convert()

        # Apply bloom using the default settings.
        result = bloom_effect_array24_c2(image, 128)

        # Apply a stronger bloom with additional blur passes.
        bloom_effect_array24_c2(
            image,
            threshold_=180,
            smooth_=2
        )

        # Apply bloom using a mask and the faster processing mode.
        bloom_effect_array24_c2(
            image,
            threshold_=64,
            smooth_=1,
            mask_=mask,
            fast_=True
        )

    **Parameters:**

    :param pygame.Surface surface_:
        Source 24-bit RGB Pygame surface. The surface is modified directly.

    :param unsigned char threshold_:
        Bright-pass luminance threshold in the range ``[0, 255]``.
        Pixels with luminance above this threshold contribute to the
        bloom effect.

    :param int smooth_:
        Number of blur passes applied to each reduced-resolution image.
        Must be greater than zero. Increasing this value applies more
        blur passes and produces a smoother glow. Default is ``1``.

    :param pygame.Surface mask_:
        Optional alpha mask controlling where the bloom contribution
        is applied.

        If ``None``, the bloom effect is applied across the entire image.
        Default is ``None``.

    :param bool fast_:
        If ``True``, uses a faster processing path that performs the
        bright-pass filtering on a quarter-resolution copy before
        upscaling.

        This reduces processing time and memory usage at the expense
        of some image detail. Default is ``False``.

    **Returns:**

    The input Pygame surface with the bloom effect applied. The original
    surface is modified in-place.

    :rtype: pygame.Surface

    **Raises:**

    :raises ValueError:
        If ``smooth_`` is less than or equal to zero.

    :raises ValueError:
        If ``threshold_`` is outside the range ``[0, 255]``.

    **Notes:**

    * The function is designed for 24-bit RGB Pygame surfaces.
    * The bloom contribution is generated from progressively reduced
      images at 1/2, 1/4, 1/8 and 1/16 resolution.
    * Each reduced image is blurred, enlarged to the original dimensions
      and additively blended with the source.
    * The optional mask controls the spatial visibility of the bloom.
    * The ``fast_`` mode uses quarter-resolution bright-pass filtering,
      trading some detail for improved performance.
    * The operation is performed in-place; no replacement surface is
      returned.

|

.. py:function:: render_radial_light_map(x, y, background_rgb, mask_alpha, intensity=1.0, color=numpy.asarray([128.0, 128.0, 128.0], dtype=float32, order='C'), smooth=False, saturation=False, sat_value=0.2, bloom=False, bloom_threshold=64)

    Generates a dynamic 2D radial light map using a background RGB buffer and an alpha falloff mask. This CPU-based lighting shader is accelerated with Cython, typed memory views, and parallel pixel-processing loops.

    The function calculates the light contribution for each pixel by combining the background RGB values, the corresponding mask alpha value, the global intensity, and an RGB color tint.

    Conceptually, the lighting calculation follows:

    .. math::

        L(x,y) =
        B(x,y) \times \frac{M(x,y)}{255}
        \times I \times C

    where:

    - :math:`B(x,y)` represents the background RGB pixel.
    - :math:`M(x,y)` represents the mask alpha value.
    - :math:`I` represents the global light intensity.
    - :math:`C` represents the RGB color tint.

    **Rendering Pipeline:**

    The function performs the following operations:

    1. **Region of Interest (ROI) Extraction:** Computes a clipped rendering region around the light source to prevent out-of-bounds memory access.
    2. **Mask Application and Light Accumulation:** Applies the radial alpha mask and combines it with the background RGB values.
    3. **Color Tinting:** Applies the specified RGB scaling independently to each color channel.
    4. **Optional Post-processing:** Applies additional effects according to the supplied flags:

       - **Smoothing:** Applies a blur pass to soften the lighting output.
       - **Saturation:** Enhances color saturation in illuminated regions.
       - **Bloom:** Extracts bright regions using a threshold and expands their contribution to produce a glow effect.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import numpy
        from PygameShader import render_radial_light_map

        pygame.init()

        screen = pygame.display.set_mode((800, 600))

        # Obtain the background RGB pixel array.
        background_rgb = pygame.surfarray.array3d(screen)

        # Create or obtain a two-dimensional radial alpha mask.
        mask_alpha = numpy.zeros(
            (200, 200),
            dtype=numpy.uint8
        )

        # Example radial mask.
        for x in range(200):
            for y in range(200):
                dx = x - 100
                dy = y - 100
                distance = (dx * dx + dy * dy) ** 0.5

                if distance < 100:
                    mask_alpha[x, y] = int(
                        255 * (1.0 - distance / 100.0)
                    )

        # Generate the radial light map.
        light_surface, light_width, light_height = render_radial_light_map(
            400,
            300,
            background_rgb,
            mask_alpha,
            intensity=1.5,
            color=numpy.asarray(
                [128.0, 110.0, 90.0],
                dtype=numpy.float32
            ),
            smooth=True,
            saturation=True,
            sat_value=0.2,
            bloom=True,
            bloom_threshold=64
        )

        # Add the light map to the screen.
        screen.blit(
            light_surface,
            (
                400 - light_width // 2,
                300 - light_height // 2
            ),
            special_flags=pygame.BLEND_RGB_ADD
        )

    **Parameters:**

    :param int x: Horizontal screen-space coordinate of the light source.
    :param int y: Vertical screen-space coordinate of the light source.
    :param numpy.ndarray background_rgb: Three-dimensional NumPy array of type ``uint8`` containing the background RGB pixel data. Expected layout is ``(width, height, 3)``.
    :param numpy.ndarray mask_alpha: Two-dimensional NumPy array of type ``uint8`` containing the light's alpha falloff mask. Expected layout is ``(width, height)``.
    :param float intensity: Global light-strength multiplier. Must be greater than or equal to ``0``. The default value is ``1.0``.
    :param float[::1] color: Contiguous one-dimensional ``float32`` array containing three RGB tint values in the range ``0–255``. The default is ``[128.0, 128.0, 128.0]``.
    :param bool smooth: If ``True``, applies a blur pass to soften the lighting output. The default is ``False``.
    :param bool saturation: If ``True``, enhances saturation in illuminated regions. The default is ``False``.
    :param float sat_value: Controls the strength of the saturation adjustment. Typical values range from ``-1.0`` to ``1.0``. The default is ``0.2``.
    :param bool bloom: If ``True``, enables bloom processing to expand bright regions into a glow effect. The default is ``False``.
    :param unsigned char bloom_threshold: Brightness threshold used to select pixels for bloom processing. The default is ``64``.

    **Returns:**

    :rtype: tuple

    Returns a tuple containing three elements:

    - ``pygame.Surface``: A generated 24-bit RGB light map without an alpha channel.
    - ``int``: Width of the generated surface.
    - ``int``: Height of the generated surface.

    **Notes:**

    - The function performs lighting calculations on the CPU; it is not GPU-accelerated.
    - The generated surface is intended for additive blending or compositing into a lighting buffer. For example, use ``pygame.BLEND_RGB_ADD`` when applying it to an RGB destination surface.
    - The radial alpha mask controls the spatial falloff of the light, while ``background_rgb`` modulates the resulting lighting according to the background pixel values.
    - The function does not implement HDR processing, linear color-space lighting, physically based illumination, or shadow casting.
    - The ``color`` argument must provide three contiguous ``float32`` values.

|

.. py:function:: chromatic(surface_, delta_x, delta_y, zoom=0.9999, fx=0.02)

    Applies a chromatic aberration effect to a Pygame surface and returns a new surface containing the processed image.

    Chromatic aberration simulates an optical artifact commonly found in camera lenses, where the red, green, and blue color channels become slightly misaligned. This implementation produces the effect by sampling each color channel independently using a progressively different zoom factor around a specified center point.

    The resulting color separation increases with distance from the chromatic center, producing characteristic colored fringes around image details.

    **Algorithm:**

    The algorithm operates in normalized image coordinates relative to the specified chromatic center.

    For each destination pixel, it performs the following operations:

    1. Computes the pixel's normalized position relative to ``(delta_x, delta_y)``.
    2. Calculates independent sampling positions for the red, green, and blue channels.
    3. Samples each channel using its corresponding zoom factor.
    4. Combines the sampled channels into a new RGB image buffer.

    The channel-specific zoom factors are:

    .. math::

        Z_R = zoom - fx

        Z_G = zoom - 2fx

        Z_B = zoom - 3fx

    This progressive difference between channel zoom factors creates the chromatic separation effect.

    Processing is parallelized using Cython's ``prange`` and performed without holding the Python GIL, improving performance on large images.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import chromatic

        pygame.init()

        screen = pygame.display.set_mode((800, 600))

        # Load the source image.
        source = pygame.image.load("image.png")

        # Apply chromatic aberration around the image center.
        result = chromatic(
            source,
            400,
            300,
            zoom=0.999,
            fx=0.04
        )

        # Display the resulting RGB surface.
        screen.blit(result, (0, 0))

        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface. Must be a 24-bit or 32-bit RGB-compatible surface supporting a three-dimensional pixel view. For 32-bit surfaces, the alpha channel is ignored during processing.
    :param unsigned int delta_x: Horizontal coordinate of the chromatic effect center. Coordinates outside the image width are wrapped using modulo arithmetic.
    :param unsigned int delta_y: Vertical coordinate of the chromatic effect center. Coordinates outside the image height are wrapped using modulo arithmetic.
    :param float zoom: Global zoom factor applied to the image channels. Valid range is ``[0.0, 1.0)``. Values closer to ``1.0`` produce less distortion, while smaller values increase the radial distortion. Default is ``0.9999``.
    :param float fx: Chromatic channel separation factor controlling the strength of the aberration. Valid range is ``[0.0, 0.2]``. Larger values produce stronger color fringing. Default is ``0.02``.

    **Returns:**

    :rtype: pygame.Surface

    Returns a new 24-bit RGB Pygame surface containing the chromatic aberration effect. The source surface is not used as the output buffer.

    Any per-pixel alpha information in the source surface is discarded. The returned surface contains RGB data only.

    **Raises:**

    :raises TypeError: If ``surface_`` is not an instance of ``pygame.Surface``.
    :raises ValueError: If the surface dimensions are invalid, its pixel data cannot be accessed, or one or more parameters are outside their allowed ranges.

    **Notes:**

    - The effect operates exclusively on RGB color channels.
    - A 32-bit source surface can be processed, but its alpha channel is ignored and is not preserved in the output.
    - The chromatic center is defined by ``delta_x`` and ``delta_y``. Coordinates outside the image dimensions wrap around using modulo arithmetic.
    - The ``zoom`` parameter controls the overall radial distortion, while ``fx`` controls the separation between the individual color channels.
    - The returned surface is always a new 24-bit RGB surface.
    - Cython parallel processing with ``prange`` is used to accelerate pixel processing without holding the Python GIL.

|

.. py:function:: chromatic_inplace(surface_, delta_x, delta_y, zoom=0.9999, fx=0.02)

    Applies a chromatic aberration effect directly to a Pygame surface, modifying its pixel data in place.

    Each RGB channel is sampled from a slightly different position relative to a user-defined center point. The progressive displacement of the red, green, and blue channels produces color fringing similar to optical lens aberration. The displacement increases with distance from the specified center.

    **Algorithm:**

    The function applies radial scaling around the chromatic center and samples the RGB channels using progressively different zoom factors:

    .. math::

        Z_R = zoom - fx

        Z_G = zoom - 2fx

        Z_B = zoom - 3fx

    The difference between these sampling factors creates the characteristic separation of RGB edges.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import chromatic_inplace

        pygame.init()

        screen = pygame.display.set_mode((800, 600))
        background = pygame.image.load("image.png").convert()

        # Apply chromatic aberration around the mouse position.
        mouse_x, mouse_y = pygame.mouse.get_pos()

        chromatic_inplace(
            background,
            mouse_x,
            mouse_y,
            zoom=0.999,
            fx=0.04
        )

        screen.blit(background, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface to process. Supports 24-bit or 32-bit surfaces.
    :param unsigned int delta_x: Horizontal coordinate of the chromatic aberration center. Values outside the image width are wrapped around using modulo arithmetic.
    :param unsigned int delta_y: Vertical coordinate of the chromatic aberration center. Values outside the image height are wrapped around using modulo arithmetic.
    :param float zoom: Radial scaling factor applied before channel separation. Must satisfy ``0.0 <= zoom < 1.0``. Default is ``0.9999``.
    :param float fx: Chromatic separation strength. Higher values increase the displacement between RGB channels. Must satisfy ``0.0 <= fx <= 0.2``. Default is ``0.02``.

    **Returns:**

    :rtype: pygame.Surface

    Returns the same Pygame surface object after processing. The pixel data is modified directly; no separate output surface is returned.

    **Notes:**

    - The effect modifies the input surface in place.
    - Red, green, and blue channels are sampled using progressively different radial scaling factors.
    - The chromatic center is defined by ``delta_x`` and ``delta_y``. Coordinates outside the surface dimensions wrap around.
    - The ``zoom`` parameter controls the radial scaling, while ``fx`` determines the strength of the color separation.
    - The function returns the modified surface, allowing the result to be used directly or assigned to another variable
        referring to the same surface.

|

.. py:function:: zoom(surface_, delta_x, delta_y, zx=0.9999)

    Applies a radial zoom transformation to a Pygame surface around a specified center point and returns a new surface.

    The transformation uses inverse mapping: each destination pixel determines the corresponding sampling position in the source image. This produces a zoom effect centered on ``(delta_x, delta_y)`` while maintaining the original surface dimensions.

    **Algorithm:**

    1. Uses ``delta_x`` and ``delta_y`` to define the zoom center.
    2. Calculates the source sampling coordinates for each destination pixel according to the zoom factor.
    3. Retrieves the corresponding source pixel values.
    4. Writes the sampled pixels into a new surface.

    The pixel-processing operation is parallelized using Cython's ``prange()`` and accesses image data through memory views for efficient processing.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import zoom

        pygame.init()

        screen = pygame.display.set_mode((800, 600))

        # Load the source image.
        source = pygame.image.load("image.png").convert()

        # Apply a radial zoom around the image center.
        zoomed = zoom(
            source,
            400,
            300,
            zx=0.95
        )

        # Display the resulting surface.
        screen.blit(zoomed, (0, 0))

        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Source Pygame surface. Supports 24-bit RGB and 32-bit RGBA/BGRA-compatible surfaces.
    :param unsigned int delta_x: Horizontal coordinate of the zoom center.
    :param unsigned int delta_y: Vertical coordinate of the zoom center.
    :param float zx: Zoom factor in the range ``(0.0, 1.0)``. Values close to ``1.0`` produce a subtle zoom effect, while values closer to ``0.0`` produce a stronger effect. Default is ``0.9999``.

    **Returns:**

    :rtype: pygame.Surface

    Returns a new zoomed Pygame surface with the same dimensions and pixel format as the input surface. The source surface is not modified.

    **Notes:**

    - Supports both 24-bit RGB and 32-bit RGBA/BGRA-compatible surfaces.
    - The output surface retains the dimensions and pixel format of the source surface.
    - The transformation uses inverse mapping, with each destination pixel sampling a corresponding source pixel.
    - Pixel processing is parallelized using Cython's ``prange()``.
    - Image data is accessed through memory views for efficient pixel-level operations.
    - The source surface remains unchanged.

|

.. py:function:: zoom_inplace(surface_, delta_x, delta_y, zx=0.9999)

    Applies a radial zoom transformation directly to a Pygame surface, modifying its pixel data in place.

    The zoom operation is centered on the specified point ``(delta_x, delta_y)``. Each destination pixel is mapped back to a corresponding source pixel using an inverse coordinate transformation.

    Before processing, the original pixel data is copied into a temporary buffer. This snapshot ensures that pixel sampling always uses the original image data, preventing read/write interference while the destination pixels are being updated.

    **Algorithm:**

    1. Copies the original surface pixel data into a temporary buffer.
    2. Calculates the inverse source coordinates for each destination pixel relative to the zoom center.
    3. Samples the corresponding pixel from the temporary snapshot.
    4. Writes the sampled pixel into the original surface.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import zoom_inplace

        pygame.init()

        screen = pygame.display.set_mode((800, 600))

        # Load the image.
        image = pygame.image.load("image.png").convert_alpha()

        # Apply an in-place zoom around the image center.
        zoom_inplace(
            image,
            400,
            300,
            zx=0.95
        )

        # Display the modified surface.
        screen.blit(image, (0, 0))

        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Pygame surface to modify. Supports 24-bit RGB and 32-bit RGBA/BGRA-compatible surfaces.
    :param unsigned int delta_x: Horizontal coordinate of the zoom center.
    :param unsigned int delta_y: Vertical coordinate of the zoom center.
    :param float zx: Zoom factor in the range ``(0.0, 1.0)``. Values close to ``1.0`` produce a subtle zoom effect, while values closer to ``0.0`` produce a stronger effect. Default is ``0.9999``.

    **Returns:**

    :rtype: None

    The function modifies the supplied surface directly and does not return a new surface.

    **Notes:**

    - Supports 24-bit RGB and 32-bit RGBA/BGRA surfaces.
    - The original pixel data is copied into a temporary buffer before processing to prevent read/write interference.
    - Per-pixel alpha information is preserved when present.
    - The supplied surface is modified in place.
    - A temporary pixel buffer is allocated during processing, but no new ``pygame.Surface`` object is created.

|

.. py:function:: Luma_GreyScale(surface_)

    Converts a Pygame surface to greyscale in place using the luminance (Y) component of the YIQ color model.

    The YIQ color model separates image brightness (luminance) from chrominance (color information). This function extracts the luminance component to produce a greyscale representation based on the perceived brightness of the original RGB pixels.

    The actual pixel conversion is delegated to the C-level function ``Luma_GreyScale_c``, while a memory view provides efficient access to the surface pixel data.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import Luma_GreyScale

        pygame.init()

        image = pygame.image.load("image.png").convert()

        # Convert the image to greyscale in place.
        Luma_GreyScale(image)

        screen = pygame.display.set_mode(image.get_size())
        screen.blit(image, (0, 0))

        pygame.display.flip()

    **Parameters:**

    :param pygame.Surface surface_: Input Pygame surface to convert. The pixel data is modified directly to produce the greyscale image.

    **Returns:**

    :rtype: None

    The function does not return a value. The supplied surface is modified in place.

    **Notes:**

    - Uses the luminance component of the YIQ color model rather than a simple RGB channel average.
    - Uses a memory view for efficient pixel access.
    - Delegates the pixel conversion to the C-level function ``Luma_GreyScale_c``.
    - The original color information is replaced by greyscale values.


