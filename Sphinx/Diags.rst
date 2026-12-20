Diags
========================================

:mod:`diags.pyx`

=====================

.. currentmodule:: diags

.. py:function:: diagnostics3d(const unsigned char[:, :, :] view3d, bint show=True, bint analyze_colors=False)

    Diagnoses the memory layout, address characteristics, traversal efficiency, and color properties of a three-dimensional ``uint8`` NumPy array or Cython memoryview.

    The function analyses the array's dimensions, element count, logical memory size, data address, physical address range, and address-space efficiency. It also examines strides, stride directions, negative or zero strides, C/F contiguity, memory alignment, and possible memory aliasing.

    For image data, it identifies RGB or RGBA channel layouts, calculates the expected C-contiguous strides, determines the fastest, middle, and slowest axes, and evaluates recommended traversal order and cache friendliness. It also reports SIMD and AVX2 suitability, verifies memory addresses, and displays relevant NumPy array flags.

    When ``analyze_colors=True``, the function additionally calculates the exact number of unique RGB or RGBA colors. This analysis is optional because it can be considerably more expensive than examining the memory layout.

    The ``show`` parameter controls whether the diagnostic report is printed. Color analysis is controlled independently by ``analyze_colors``.

    **Example Usage:**

    .. code-block:: python

        import numpy as np
        from PygameShader import diagnostics3d

        # Create a C-contiguous RGB image array.
        image = np.random.randint(
            0, 256,
            size=(480, 640, 3),
            dtype=np.uint8
        )

        # Print the memory-layout diagnostic report.
        is_contiguous = diagnostics3d(
            image,
            show=True,
            analyze_colors=False
        )

        print("C-contiguous:", is_contiguous)

        # Include exact unique-color analysis.
        diagnostics3d(
            image,
            show=True,
            analyze_colors=True
        )

    **Parameters:**

    :param const unsigned char[:, :, :] view3d: Three-dimensional, read-only ``uint8`` memoryview representing image data. Typical layouts are ``(height, width, 3)`` for RGB and ``(height, width, 4)`` for RGBA.
    :param bint show: If ``True``, prints the diagnostic report. Defaults to ``True``.
    :param bint analyze_colors: If ``True``, calculates the exact number of unique RGB or RGBA colors. This operation is independent of ``show`` and is disabled by default.

    **Returns:**

    :rtype: bint

    Returns ``True`` if the input array is C-contiguous; otherwise, returns ``False``.

    **Notes:**

    - ``logical_bytes`` represents the logical size of the array:

      .. math::

        \mathrm{logical\_bytes}
        =
        \mathrm{height}
        \times
        \mathrm{width}
        \times
        \mathrm{channels}
        \times
        \mathrm{itemsize}

    - ``address_span`` represents the inclusive physical address range covered by the array:

      .. math::

        \operatorname{address\_span}
        =
        \operatorname{maximum\_physical\_address}
        -
        \operatorname{minimum\_physical\_address}
        + 1

    - For a normal C-contiguous image, ``logical_bytes`` and ``address_span`` are equal.
    - For strided views, ``address_span`` can be larger than ``logical_bytes`` because of gaps between addressed elements.
    - ``address_span`` is not the size of the underlying NumPy allocation.
    - For broadcasted or overlapping arrays, ``address_span`` does not represent the number of unique physical bytes accessed.
    - Unique RGB and RGBA colors are represented internally using packed ``uint32`` values:

      - RGB: ``0x00BBGGRR``
      - RGBA: ``0xAABBGGRR``
    - Unique-color analysis is optional because it can be significantly more expensive than memory-layout diagnostics.
    - The function is declared ``inline`` in Cython.
