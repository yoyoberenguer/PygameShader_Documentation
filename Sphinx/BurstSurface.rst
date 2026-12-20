BurstSurface
========================================

:mod:`BurstSurface.pyx`

=====================

.. currentmodule:: BurstSurface

.. py:function:: get_sprite(const unsigned char[:, :, ::1] src_array, const unsigned int start_x, const unsigned int start_y, unsigned char[:, :, ::1] dst_array, const unsigned char bytesize)

    Extracts an RGB or RGBA image block from a source image and copies it into a destination buffer formatted for direct use with Pygame.

    The source array follows the ``(width, height, channels)`` indexing convention, while the destination buffer intentionally uses ``(height, width, channels)``. This corresponds to swapping the first two source dimensions, allowing the destination buffer to be passed directly to ``pygame.frombuffer()`` without requiring an additional transpose or copy.

    The function copies either three bytes per pixel for RGB data or four bytes per pixel for RGBA data, preserving the alpha channel when using the four-channel format.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        import pygame
        from PygameShader import get_sprite

        # Create a source RGB image array.
        src_array = np.random.randint(
            0, 256,
            (640, 480, 3),
            dtype=np.uint8
        )

        # Define the dimensions of the extracted sprite.
        sprite_width = 64
        sprite_height = 64

        # Allocate the destination buffer using the required
        # (height, width, channels) layout.
        dst_array = np.empty(
            (sprite_height, sprite_width, 3),
            dtype=np.uint8
        )

        # Extract a 64x64 RGB block.
        sprite_buffer = get_sprite(
            src_array,
            100,
            50,
            dst_array,
            3
        )

        # Create a Pygame surface directly from the destination buffer.
        sprite_surface = pygame.image.frombuffer(
            sprite_buffer,
            (sprite_width, sprite_height),
            "RGB"
        )

    **Parameters:**

    :param const unsigned char[:, :, ::1] src_array: C-contiguous source image array with shape ``(width, height, channels)``. The channel count must correspond to ``bytesize``.
    :param const unsigned int start_x: X-coordinate of the source block's starting position.
    :param const unsigned int start_y: Y-coordinate of the source block's starting position.
    :param unsigned char[:, :, ::1] dst_array: Writable destination buffer with shape ``(height, width, channels)``. Its first two dimensions intentionally use the reversed order of the source array to support direct use with ``pygame.frombuffer()``.
    :param unsigned char bytesize: Number of bytes per pixel. Supported values are ``3`` for 24-bit RGB and ``4`` for 32-bit RGBA.

    **Returns:**

    :rtype: unsigned char[:, :, ::1]

    The destination buffer containing the extracted image block in the ``(height, width, channels)`` layout required for direct use with Pygame.

    **Raises:**

    :raises ValueError: If ``bytesize`` is not ``3`` or ``4``, if either array has an incompatible channel count, if ``src_array`` is not C-contiguous, or if the starting coordinates are outside the corresponding arrays.

    **Notes:**

    - The source array uses the ``(width, height, channels)`` layout.
    - The destination array must use the ``(height, width, channels)`` layout.
    - The destination layout is intentional and must not be changed to ``(width, height, channels)``.
    - The destination buffer can be passed directly to ``pygame.frombuffer()`` without an additional transpose or copy.
    - For ``bytesize=3``, RGB pixel data is extracted.
    - For ``bytesize=4``, RGBA pixel data is extracted and the alpha channel is preserved.
    - The function writes the extracted data into the supplied destination buffer.

.. py:function:: burst_surface(surface_, tuple block_size_, bint force_convert=False, bint has_alpha=False, bint verbose=False)

    Decomposes a Pygame surface into equally sized rectangular blocks and returns them as a list of independent Pygame surfaces.

    The source surface is divided into complete blocks according to the dimensions specified by ``block_size_``. The source width and height must be exactly divisible by the requested block width and height. Partial blocks are not generated.

    The function supports 24-bit RGB and 32-bit RGBA pixel formats. By default, image data is processed as RGB. When ``has_alpha=True``, the source must be a 32-bit surface with ``pygame.SRCALPHA`` enabled, allowing the per-pixel alpha information to be preserved.

    RGB pixel data is obtained through Pygame's ``get_view('3')`` interface. For alpha-enabled surfaces, the RGB and alpha data are combined using ``compose_rgba()`` to preserve all four channels.

    The source pixel data follows Pygame's ``[width, height, channels]`` memory layout. Each extracted block is stored in a C-contiguous array using the ``[height, width, channels]`` layout. This intentional permutation allows the resulting buffer to be passed directly to ``pygame.image.frombuffer()`` without requiring an additional transpose or copy.

    Blocks are extracted in row-major order: rows are processed from top to bottom, and blocks within each row are processed from left to right.

    If ``force_convert=True``, each generated surface is converted to the current Pygame display format. RGB surfaces use ``convert()``, while alpha-enabled surfaces use ``convert_alpha()``.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import burst_surface

        pygame.init()
        pygame.display.set_mode((800, 600))

        # Load and prepare the source image.
        surface = pygame.image.load("image.png").convert()

        # Decompose the image into 64x64 blocks.
        blocks = burst_surface(
            surface,
            (64, 64),
            force_convert=True,
            has_alpha=False,
            verbose=True
        )

        # Display the first extracted block.
        screen = pygame.display.get_surface()
        screen.blit(blocks[0], (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param object surface_: Source ``pygame.Surface`` to decompose. The surface must use a supported 24-bit or 32-bit pixel format.
    :param tuple block_size_: Block dimensions specified as ``(width, height)``. Both dimensions must be greater than zero, must not exceed the corresponding source dimensions, and must exactly divide the source dimensions.
    :param bint force_convert: If ``True``, converts each generated surface to the current Pygame display format. RGB surfaces use ``convert()``, while alpha-enabled surfaces use ``convert_alpha()``. Conversion can improve rendering performance. Defaults to ``False``.
    :param bint has_alpha: If ``True``, requires a 32-bit source surface with ``pygame.SRCALPHA`` enabled and preserves its per-pixel alpha information in the extracted blocks. Defaults to ``False``.
    :param bint verbose: If ``True``, displays diagnostic information about the source surface, pixel format, dimensions, pixel count, block size, and number of generated blocks. Defaults to ``False``.

    **Returns:**

    :rtype: list

    A list of Pygame surfaces containing the extracted image blocks. The returned surfaces use RGB or RGBA pixel data according to the source format and selected alpha-processing mode.

    **Raises:**

    :raises TypeError: If ``surface_`` is not a ``pygame.Surface`` or ``block_size_`` is not a two-element tuple.
    :raises ValueError: If the source surface uses an unsupported pixel format; if alpha processing is requested for a surface that is not 32-bit with ``pygame.SRCALPHA`` enabled; if a block dimension is zero or exceeds the corresponding source dimension; if the source dimensions are not exactly divisible by the block dimensions; if the Pygame display is not initialized when conversion is requested; or if the source pixels cannot be exposed as a contiguous array.

    **Notes:**

    - The source array uses the ``[width, height, channels]`` memory layout.
    - Each destination block uses the ``[height, width, channels]`` layout.
    - The destination axis permutation produces the C-contiguous memory layout required by ``pygame.image.frombuffer()``.
    - The returned list follows row-major extraction order: top to bottom, then left to right.
    - When a 32-bit surface does not have ``pygame.SRCALPHA`` enabled, its fourth byte is not treated as a valid alpha channel. The surface is converted to 24-bit RGB.
    - When a valid ``SRCALPHA`` surface is supplied with ``has_alpha=False``, it is converted to 24-bit RGB and its alpha channel is discarded.
    - When ``has_alpha=True``, the source must be a 32-bit surface with ``pygame.SRCALPHA`` enabled.
    - Setting ``force_convert=True`` requires an initialized Pygame display.

|

.. py:function:: burst_effect(image_, list vertex_array_, const unsigned int block_size_, unsigned int x_=0, unsigned int y_=0, int max_angle_=359, bint force_convert=True, bint has_alpha=False, bint verbose=False)

    Creates an explosion or burst animation by decomposing a Pygame surface into equally sized square blocks and assigning each block an independent movement direction and velocity.

    The source image is divided into square blocks according to ``block_size_``. Each extracted block is converted into a sprite and positioned relative to the specified origin coordinates ``(x_, y_)``.

    Every generated sprite receives a random movement direction and velocity, together with its original position and animation state. The resulting sprites are appended to ``vertex_array_``, which can subsequently be used by the burst and rebuild animation routines.

    The ``max_angle_`` parameter controls the maximum angular range used to generate the random movement directions. The angle is normalized to one complete revolution before the movement vectors are calculated.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import burst_effect

        pygame.init()
        screen = pygame.display.set_mode((800, 600))

        # Load the source image.
        image = pygame.image.load("image.png").convert_alpha()

        # Destination list for generated sprites.
        vertex_array = []

        # Generate the burst sprites.
        burst_effect(
            image,
            vertex_array,
            block_size_=8,
            x_=200,
            y_=150,
            max_angle_=359,
            force_convert=True,
            has_alpha=True,
            verbose=False
        )

        # vertex_array now contains the generated burst sprites.

    **Parameters:**

    :param object image_: Source ``pygame.Surface`` to decompose into square blocks.
    :param list vertex_array_: Destination list receiving the generated sprite objects. The list is modified in-place.
    :param unsigned int block_size_: Width and height of each square block in pixels. The source surface dimensions must be exactly divisible by this value. A value of ``1`` creates one sprite per pixel.
    :param unsigned int x_: X-coordinate of the top-left position where the source surface is placed. Defaults to ``0``.
    :param unsigned int y_: Y-coordinate of the top-left position where the source surface is placed. Defaults to ``0``.
    :param int max_angle_: Maximum angle in degrees used to determine the random movement direction of each block. The value is normalized to one complete revolution before movement vectors are generated. Defaults to ``359``.
    :param bint force_convert: If ``True``, forces conversion of the source surface when extracting individual blocks. Defaults to ``True``.
    :param bint has_alpha: If ``True``, preserves the alpha channel when extracting blocks from a 32-bit source surface. Defaults to ``False``.
    :param bint verbose: Enables diagnostic output during surface block extraction. Defaults to ``False``.

    **Returns:**

    :rtype: None

    The function does not return a value. Generated sprite objects are appended directly to ``vertex_array_``.

    **Raises:**

    :raises TypeError: If ``image_`` is not a ``pygame.Surface``.
    :raises ValueError: If the source surface uses an unsupported pixel format, has invalid dimensions, ``block_size_`` is invalid, or the surface dimensions are not exactly divisible by ``block_size_``.

    **Notes:**

    - The source surface is divided into square blocks.
    - Each block becomes an individual sprite with its own random movement direction and velocity.
    - Sprite positions are calculated relative to the supplied origin coordinates ``(x_, y_)``.
    - The original position and animation state of each sprite are initialized for subsequent burst and rebuild operations.
    - The generated sprites are appended to the existing ``vertex_array_`` list; the list is not described as being cleared or replaced.
    - A ``block_size_`` of ``1`` generates one sprite for every source pixel.
    - The source dimensions must be exactly divisible by ``block_size_``; partial blocks are not supported.

|

.. py:function:: display_burst(object screen_, list vertex_array_, unsigned char blend_=0)

    Displays an explosion or burst effect by rendering the individual sprites contained in ``vertex_array_`` onto the specified Pygame surface.

    The function iterates through the sprite list and draws each sprite onto ``screen_`` at its respective position. This allows the individual image fragments or pixels generated by a burst effect to be displayed as part of an animation.

    The ``blend_`` parameter specifies the blending mode applied during rendering. A value of ``0`` selects normal rendering without additional blending, while non-zero values may enable additive or other blending effects, depending on the implementation.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import display_burst

        pygame.init()

        screen = pygame.display.set_mode((800, 600))

        # Assume vertex_array contains sprites generated by a burst effect.
        vertex_array = []

        # Render the burst effect.
        display_burst(
            screen,
            vertex_array,
            blend_=0
        )

        pygame.display.flip()

    **Parameters:**

    :param object screen_: Destination ``pygame.Surface`` on which the explosion or burst effect is rendered.
    :param list vertex_array_: List of sprite objects representing the subsurfaces, image fragments, or pixels generated during the explosion effect. Each sprite is rendered onto the destination surface.
    :param unsigned char blend_: Blending mode applied when drawing the sprites. Defaults to ``0`` (normal rendering without additional blending). Non-zero values may specify additive or other blending modes, depending on the implementation.

    **Returns:**

    :rtype: None

    The function does not return a value. It renders the sprites from ``vertex_array_`` directly onto ``screen_``.

    **Notes:**

    - The function iterates through the supplied sprite list and renders its elements onto the destination surface.
    - Sprite positions determine where the individual image fragments are drawn.
    - The ``blend_`` parameter controls the blending mode used during rendering.
    - The destination surface is modified directly by the rendering operation.

|

.. py:function:: rebuild_from_frame(object screen_, const unsigned int current_frame_, const unsigned int start_frame_, list sprite_array_, unsigned char blend_=0)

    Rebuilds and renders an explosion animation by moving the generated sprites back toward their original positions.

    The rebuilding phase begins when ``current_frame_`` exceeds ``start_frame_``. Each sprite reverses its movement vector once and then moves toward its original position. The movement stops when the sprite is sufficiently close to its initial position.

    During the rebuilding process, each sprite is updated and rendered directly onto the destination Pygame surface. The optional ``blend_`` parameter specifies the blending mode used when drawing the sprites.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import burst_effect, display_burst, rebuild_from_frame

        pygame.init()
        screen = pygame.display.set_mode((800, 600))
        clock = pygame.time.Clock()

        image = pygame.image.load("image.png").convert_alpha()
        sprite_array = []

        # Generate the explosion sprites.
        burst_effect(
            image,
            sprite_array,
            block_size_=8,
            x_=200,
            y_=150,
            has_alpha=True
        )

        start_frame = 60
        current_frame = 0
        running = True

        while running:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    running = False

            screen.fill((0, 0, 0))

            if current_frame <= start_frame:
                display_burst(screen, sprite_array)
            else:
                rebuild_from_frame(
                    screen,
                    current_frame,
                    start_frame,
                    sprite_array,
                    blend_=0
                )

            pygame.display.flip()
            current_frame += 1
            clock.tick(60)

        pygame.quit()

    **Parameters:**

    :param object screen_: Destination ``pygame.Surface`` on which the sprites are rendered.
    :param unsigned int current_frame_: Current animation frame used to control the progression of the rebuild effect.
    :param unsigned int start_frame_: Frame at which the rebuilding phase begins. Rebuilding starts when ``current_frame_`` exceeds this value.
    :param list sprite_array_: List containing the sprites that make up the explosion. Each sprite is updated and rendered in place.
    :param unsigned char blend_: Pygame blending mode used when rendering the sprites. Defaults to ``0``, which performs a normal blit without an additional blending mode.

    **Returns:**

    :rtype: None

    The function updates the sprites in ``sprite_array_`` and renders them directly onto ``screen_``. It does not return a value.

    **Notes:**

    - The rebuilding phase starts when ``current_frame_ > start_frame_``.
    - Each sprite reverses its movement vector once during the rebuilding process.
    - Sprites move toward their original positions and stop when sufficiently close.
    - The sprite objects are updated in place; the list is not replaced.
    - The ``blend_`` parameter controls the Pygame blending mode used for rendering.
    - The function is intended to operate on sprite objects generated by the burst effect.

|

.. py:function:: burst_into_memory(unsigned int n_, object sg_, object screenrect, bint warn_=False, bint auto_n_=False)

    Processes a Pygame sprite group and prepares its contents for an explosion or burst effect.

    The function takes a ``pygame.sprite.Group`` and distributes its sprites or extracted image elements across the region defined by ``screenrect``. The ``n_`` parameter controls the number of elements to generate for the effect.

    Optional automatic configuration is available through ``auto_n_``, which determines the number of elements to process based on the sprite group's size. The ``warn_`` parameter enables warnings when certain processing conditions are encountered, such as a sprite group that may be too large to process efficiently.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import burst_into_memory

        pygame.init()

        screen = pygame.display.set_mode((800, 600))
        screenrect = screen.get_rect()

        # Create a sprite group.
        sprite_group = pygame.sprite.Group()

        # Add sprites to the group.
        # sprite_group.add(...)

        # Prepare the burst effect.
        burst_into_memory(
            100,
            sprite_group,
            screenrect,
            warn_=True,
            auto_n_=False
        )

    **Parameters:**

    :param unsigned int n_: Number of elements to burst into memory. Controls how many parts are generated for the explosion effect.
    :param object sg_: Pygame sprite group (``pygame.sprite.Group``) containing the sprites to be processed.
    :param object screenrect: ``pygame.Rect`` defining the screen region in which the explosion effect is distributed.
    :param bint warn_: If ``True``, enables warnings when certain processing conditions are encountered, such as a sprite group that may be too large to process efficiently. Defaults to ``False``.
    :param bint auto_n_: If ``True``, automatically determines the number of elements to process based on the size of the sprite group. Defaults to ``False``.

    **Returns:**

    :rtype: None

    The function prepares and stores the burst-effect data in memory. It does not return a value.

    **Notes:**

    - The function processes the sprites contained in ``sg_``.
    - The ``screenrect`` parameter defines the region used to position or distribute the generated elements.
    - The ``n_`` parameter controls the number of elements generated for the burst effect.
    - Setting ``auto_n_=True`` enables automatic element-count configuration based on the sprite group's size.
    - Setting ``warn_=True`` enables processing warnings.
    - The generated data is intended for subsequent use by the explosion-effect rendering routines.

|

.. py:function:: rebuild_from_memory(object screen_, list vertex_array_, unsigned char blend_=0)

    Reconstructs and renders an image or visual effect from previously stored memory data.

    The function processes the vertex data contained in ``vertex_array_`` and renders the stored image fragments, sprite blocks, or other visual elements onto the specified Pygame surface.

    The ``blend_`` parameter controls the blending mode used during rendering. A value of ``0`` selects normal rendering without additional blending, while other values may enable alternative blending effects, depending on the implementation.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import rebuild_from_memory

        pygame.init()
        screen = pygame.display.set_mode((800, 600))

        # Previously generated or stored vertex data.
        vertex_array = []

        # Reconstruct and render the image.
        rebuild_from_memory(
            screen,
            vertex_array,
            blend_=0
        )

        pygame.display.flip()

    **Parameters:**

    :param object screen_: Destination surface or screen on which the reconstructed image is rendered. Typically a ``pygame.Surface`` representing the display window.
    :param list vertex_array_: List containing the stored vertex data, such as pixels, sprite blocks, or fragmented image elements used to reconstruct the visual output.
    :param unsigned char blend_: Blending mode applied when rendering the image. A value of ``0`` selects normal rendering without additional blending. Other values may select alternative blending effects, depending on the implementation. Defaults to ``0``.

    **Returns:**

    :rtype: None

    The function renders the reconstructed image directly onto ``screen_`` and does not return a value.

    **Notes:**

    - The function uses previously stored data from ``vertex_array_`` to reconstruct the visual output.
    - The destination surface is modified by rendering the stored image elements.
    - The ``blend_`` parameter controls the blending mode used during rendering.
    - A value of ``0`` selects normal rendering without additional blending.
    - The function is intended for reconstructing visual effects or images that have previously been fragmented or stored in memory.

|

.. py:function:: burst_image_sdl(object render_, object image_, object group_, const unsigned int block_size_, const ssize_t x_, const ssize_t y_, int max_angle_=359)

    Creates an explosion or burst effect by decomposing a Pygame surface into equally sized square blocks and generating SDL2 texture-backed sprites with random projection directions and velocities.

    The source image is divided into square blocks according to ``block_size_``. Each extracted block is converted into an SDL2 texture-backed sprite and positioned at its original location relative to the specified coordinates ``(x_, y_)``.

    Each generated sprite receives a random projection angle and velocity. The resulting sprites are added to ``group_`` for subsequent animation and rendering through the SDL2 rendering context.

    Unlike the standard Pygame surface-based burst implementation, this function uses SDL2 textures and the supplied SDL2 rendering context to create and render the individual image blocks.

    A ``block_size_`` of ``1`` produces individual pixel-sized blocks.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import pygame._sdl2 as sdl2
        from PygameShader import burst_image_sdl

        pygame.init()

        # Create an SDL2 window and rendering context.
        window = sdl2.Window("SDL2 Burst Effect", size=(800, 600))
        renderer = sdl2.Renderer(window)

        # Load the source image.
        image = pygame.image.load("image.png").convert_alpha()

        # Create a sprite group.
        group = pygame.sprite.Group()

        # Generate the SDL2 burst sprites.
        burst_image_sdl(
            renderer,
            image,
            group,
            block_size_=8,
            x_=200,
            y_=150,
            max_angle_=359
        )

    **Parameters:**

    :param object render_: SDL2 rendering context used to create the texture-backed sprites from the extracted surface blocks.
    :param object image_: Source ``pygame.Surface`` containing the image to decompose into square blocks.
    :param object group_: ``pygame.sprite.Group`` receiving the generated SDL2 texture-backed sprites.
    :param unsigned int block_size_: Width and height of each square block in pixels. Must be a positive power of two. The source surface width and height must both be evenly divisible by this value.
    :param ssize_t x_: X-coordinate of the top-left corner of the original surface in the SDL2 rendering coordinate system.
    :param ssize_t y_: Y-coordinate of the top-left corner of the original surface in the SDL2 rendering coordinate system.
    :param int max_angle_: Maximum projection angle in degrees. Each block receives a random angle between ``0`` and ``max_angle_``. The value is normalized to the range ``[0, 359]``. Defaults to ``359``.

    **Returns:**

    :rtype: None

    The function does not return a value. Generated texture-backed sprites are added directly to ``group_``.

    **Notes:**

    - The source surface is decomposed into equally sized square blocks.
    - Each block becomes an SDL2 texture-backed sprite.
    - Sprite positions are initialized relative to the original surface coordinates ``(x_, y_)``.
    - Each sprite receives a random projection angle and velocity.
    - The generated sprites are added to the supplied ``group_``.
    - The supplied ``render_`` object is used as the SDL2 rendering context.
    - ``block_size_`` must be a positive power of two.
    - The source surface dimensions must be evenly divisible by ``block_size_``; partial blocks are not supported.
    - A block size of ``1`` generates one sprite per source pixel.

|

.. py:function:: rebuild_burst_sdl2(object render_, object screenrect_, const ssize_t current_frame_, const ssize_t start_frame, object group_, unsigned char blend_=0)

    Rebuilds an exploded image by moving its SDL2 texture-backed sprites toward their original positions and rendering them through an SDL2 rendering context.

    This function is the public wrapper for the C-level implementation ``rff_experimental_c``, which handles the sprite animation and rendering operations.

    Each sprite in ``group_`` represents a block or pixel from the original exploded image. When ``current_frame_`` exceeds ``start_frame``, the sprite movement vectors are reversed, causing the fragments to travel back toward their original positions.

    Sprites are submitted to the SDL2 renderer only when their rectangles are contained within ``screenrect_``. When a sprite reaches its original position, its movement is stopped and its original coordinates are restored.

    The function modifies sprite positions and animation states in place.

    **Example Usage:**

    .. code-block:: python

        import pygame
        import pygame._sdl2 as sdl2
        from PygameShader import rebuild_burst_sdl2

        pygame.init()

        window = sdl2.Window("SDL2 Rebuild Effect", size=(800, 600))
        renderer = sdl2.Renderer(window)

        screenrect = pygame.Rect(0, 0, 800, 600)

        # Assume group contains sprites previously created by burst_image_sdl.
        group = pygame.sprite.Group()

        current_frame = 120
        start_frame = 60

        # Rebuild the exploded image.
        rebuild_burst_sdl2(
            renderer,
            screenrect,
            current_frame,
            start_frame,
            group,
            blend_=0
        )

    **Parameters:**

    :param object render_: SDL2 rendering context used to submit the texture-backed sprite images. The context must provide the ``blit`` operation required by the rendering system.
    :param object screenrect_: ``pygame.Rect`` defining the visible screen boundaries. Sprites whose rectangles are outside this area are not submitted to the SDL2 renderer.
    :param ssize_t current_frame_: Current animation frame number. The rebuilding phase is activated when this value exceeds ``start_frame``.
    :param ssize_t start_frame: Frame number that triggers the rebuilding phase. Must not be zero.
    :param object group_: ``pygame.sprite.Group`` containing the exploded sprites. Each sprite is expected to provide the ``image``, ``rect``, ``org``, ``vector``, ``stop``, and ``rebuild_state`` attributes.
    :param unsigned char blend_: SDL2/Pygame blending mode passed to the rendering operation through ``special_flags``. Defaults to ``0``, corresponding to normal blending.

    **Returns:**

    :rtype: None

    The function does not return a value. Sprite positions and animation states are modified in place, and visible sprite textures are submitted to the SDL2 renderer.

    **Notes:**

    - This function delegates its animation and rendering operations to the C-level implementation ``rff_experimental_c``.
    - The rebuilding phase begins only when ``current_frame_`` exceeds ``start_frame``.
    - Each sprite's movement vector is reversed during the rebuilding phase.
    - Sprites are submitted to the renderer only when their rectangles are contained within ``screenrect_``.
    - When a sprite reaches its original position, its movement is stopped and its original coordinates are restored.
    - The sprite group must contain sprites with the attributes required by the rebuilding implementation.
    - Rendering uses the SDL2 texture-based path rather than direct rendering onto a standard Pygame display surface.

|

.. py:function:: rfm_experimental(object screenrect_, object render_, object group_, unsigned char blend_=0)

    Rebuilds an exploded image by processing sprites representing individual pixels or pixel blocks, including fragments located outside the screen boundaries.

    This function is a public wrapper around the C-level implementation ``rfm_experimental_c``, which performs the core rebuilding operations.

    The function processes the sprites contained in ``group_`` and renders them onto the supplied surface. The screen rectangle is used to determine whether sprites are within the visible display area. Sprite data and the rendering surface are modified during execution.

    The ``blend_`` parameter specifies the blending mode used when rendering the sprites.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import rfm_experimental

        pygame.init()

        screen = pygame.display.set_mode((800, 600))
        screenrect = screen.get_rect()

        # Assume group contains sprites from a previously generated
        # exploded-image effect.
        group = pygame.sprite.Group()

        # Rebuild the image from the sprite group.
        rfm_experimental(
            screenrect,
            screen,
            group,
            blend_=0
        )

        pygame.display.flip()

    **Parameters:**

    :param object screenrect_: ``pygame.Rect`` defining the screen or display boundaries. Used to check sprite positions relative to the visible area.
    :param object render_: ``pygame.Surface`` onto which the sprites are rendered. Typically the game display or another rendering surface.
    :param object group_: ``pygame.sprite.Group`` containing the sprites representing the pixels or image blocks used to rebuild the image.
    :param unsigned char blend_: Blending mode applied when rendering the sprites. Controls how sprite colors are combined with the existing surface colors. Defaults to ``0``.

    **Returns:**

    :rtype: None

    The function does not return a value. It modifies the rendering surface and the sprite group in place.

    **Notes:**

    - The core rebuilding operations are delegated to ``rfm_experimental_c``.
    - The sprite group contains the pixels or pixel blocks used to reconstruct the image.
    - The screen rectangle defines the display boundaries used during sprite processing.
    - The rendering surface and sprite group may both be modified by the operation.
    - The ``blend_`` parameter controls the blending mode used for sprite rendering.

|

.. py:function:: build_surface_inplace_fast(object surface_, object group_, unsigned int block_width, unsigned int block_height)

    Efficiently reconstructs a Pygame surface by blitting the images of individual sprites from a sprite group onto the destination surface.

    The function processes the sprites contained in ``group_`` and draws each sprite image onto ``surface_`` using the position specified by its ``rect`` attribute. The operation is performed in place, directly modifying the destination surface without creating a new surface.

    The actual reconstruction is delegated to the optimized C-level implementation ``build_surface_inplace_fast_c`` for improved execution performance.

    The ``block_width`` and ``block_height`` parameters specify the dimensions of the blocks used by the reconstruction process.

    **Example Usage:**

    .. code-block:: python

        import pygame
        from PygameShader import build_surface_inplace_fast

        pygame.init()

        screen = pygame.display.set_mode((800, 600))

        # Create a destination surface.
        surface = pygame.Surface((800, 600))

        # Create a sprite group.
        group = pygame.sprite.Group()

        # Add sprites to the group.
        # group.add(...)

        # Reconstruct the surface from the sprite images.
        build_surface_inplace_fast(
            surface,
            group,
            block_width=8,
            block_height=8
        )

        screen.blit(surface, (0, 0))
        pygame.display.flip()

    **Parameters:**

    :param object surface_: Destination ``pygame.Surface`` onto which the sprite images are blitted. The surface is modified directly.
    :param object group_: ``pygame.sprite.Group`` containing the sprites used to reconstruct the surface. Each sprite's position is obtained from its ``rect`` attribute.
    :param unsigned int block_width: Width of the blocks used during surface reconstruction. May affect the tiling logic and processing performance.
    :param unsigned int block_height: Height of the blocks used during surface reconstruction. May affect the tiling logic and processing performance.

    **Returns:**

    :rtype: None

    The function does not return a value. The destination surface is reconstructed directly in place.

    **Notes:**

    - The reconstruction is performed by the optimized C-level function ``build_surface_inplace_fast_c``.
    - Each sprite image is blitted onto the destination surface at the position specified by its ``rect`` attribute.
    - The original destination surface is modified; no replacement surface is returned.
    - ``block_width`` and ``block_height`` define the block dimensions used by the reconstruction process.