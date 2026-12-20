

Fire and Cloud Effects
======================

:mod:`Fire.pyx`

=====================

.. currentmodule:: Fire

Purpose of the Library
----------------------

The library provides tools to generate dynamic fire and cloud effects that can be rendered
in real-time. These effects are highly customizable, allowing developers to control aspects such as:

Functions
---------

Fire Effect Functions
^^^^^^^^^^^^^^^^^^^^^

These functions generate procedural fire effects.

.. function:: fire_effect()

   The main Python-callable function for generating fire effects.

   Includes options for post-processing (bloom, blur, brightness adjustment) and
   performance optimization (``reduce_factor_``).

.. function:: fire_sub()

   A helper function for generating fire effects. It processes the fire intensity array and applies the color palette.


Cloud Effect Functions
^^^^^^^^^^^^^^^^^^^^^^

These functions generate procedural cloud or smoke effects.

.. function:: cloud_effect()

   The main Python-callable function for generating cloud effects.

   Includes options for post-processing (bloom, blur, brightness adjustment) and
   performance optimization (``reduce_factor_``).


Core Features
-------------

Customizable Effects
^^^^^^^^^^^^^^^^^^^^

- Control the size, intensity, and shape of fire and cloud effects using parameters
  like ``factor``, ``intensity``, ``low``, and ``high``.

Color Palettes
^^^^^^^^^^^^^^

- Use custom color palettes (``palette_``) to define the colors of the fire or cloud.

Post-Processing
^^^^^^^^^^^^^^^

- **Bloom**: Adds a glowing effect to bright areas.
- **Blur**: Softens the edges of the effect for a more realistic appearance.
- **Brightness Adjustment**: Increases or decreases the brightness of the effect.
- **Smoothing**: Applies bi-linear filtering for smoother textures.

Performance Optimization
^^^^^^^^^^^^^^^^^^^^^^^^

- **Reduce Factor**: Reduces the resolution of the texture for faster processing.
- **Fast Algorithms**: Options like ``fast_bloom_`` provide a balance between performance and visual quality.

Flexible Rendering
^^^^^^^^^^^^^^^^^^

- Supports optional Pygame surfaces (``surface_``) for reusing textures and improving performance.
- Allows transposing the effect (``transpose_``) to change its orientation.


Summary
-------

This library is a powerful tool for generating procedural fire and cloud effects
in real-time applications. It combines flexibility, performance, and ease of use,
making it suitable for game development, simulations, and artistic projects.
The functions are highly customizable, allowing developers to fine-tune the appearance
and behavior of the effects while maintaining optimal performance.


Video samples
-------------

.. video:: _static/Demo.mp4
   :width: 560
   :height: 315
