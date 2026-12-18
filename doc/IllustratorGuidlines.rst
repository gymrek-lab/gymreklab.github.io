==========================================
Adobe Illustrator Tips for Paper Figures
==========================================

A practical guide to assembling clean, consistent, and editable multi-panel
figures in Adobe Illustrator, with figures generated from Python/matplotlib.

.. contents:: Table of Contents
   :local:
   :depth: 2

Quick Reference
===============

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Task
     - macOS
     - Windows
   * - Place a file into the document
     - ``Shift`` + ``Cmd`` + ``P``
     - ``Shift`` + ``Ctrl`` + ``P``
   * - Show / hide rulers
     - ``Cmd`` + ``R``
     - ``Ctrl`` + ``R``
   * - Eyedropper tool
     - ``I``
     - ``I``
   * - Document color mode
     - ``File > Document Color Mode > RGB Color``
     - ``File > Document Color Mode > RGB Color``

.. note::

   On Windows the modifier is ``Ctrl``, not the Windows key. The menu route
   (``File > Place...``) works on both platforms.


1. Placing figures as linked files
==================================

Use **Place** to add each panel (PDF, JPEG, PNG, or any other supported image
format) to your figure document.

1. Press ``Shift`` + ``Cmd`` + ``P`` (macOS) or ``Shift`` + ``Ctrl`` + ``P``
   (Windows), or go to ``File > Place...``.
2. Select the image or PDF.
3. In the dialog, make sure the **Link** checkbox is **checked**.
4. Click **Place**, then click (or drag) on the artboard to position it.

**Why Link?**

With *Link* enabled, Illustrator keeps a reference to the original file on
disk instead of copying its contents into the ``.ai`` document. If you
regenerate or edit the source figure, the panel in Illustrator updates to
match. If *Link* is unchecked, the image is embedded as a static copy and will
**not** update when the original changes.

.. tip::

   Open ``Window > Links`` to see every linked file. Illustrator flags
   out-of-date links there, and you can update them in one click.

.. warning::

   Linked files must stay reachable at their original paths. If you move,
   rename, or share the ``.ai`` file without its source images, links will
   break. Keep the figure files in a stable folder (for example, a
   ``Paper_figures/`` directory in your project), or use ``File > Package``
   when sharing, which gathers the linked files alongside the document.


2. Set the document color mode to RGB
=====================================

Illustrator creates new documents in **CMYK** by default, which silently
shifts your hex-coded colors. To preserve the exact colors used in your plots:

1. Go to ``File > Document Color Mode > RGB Color``.
2. Do this at the start of the project, before placing or recoloring anything.

.. note::

   Some journals request CMYK for print. If so, keep your working file in RGB
   and convert a copy at the very end, checking colors after conversion.


3. Export editable text from matplotlib
=======================================

By default, matplotlib may export text in a form that Illustrator cannot edit
as live text. Add the following to the top of your script or notebook:

.. code-block:: python

   import matplotlib as mpl

   # Export text as TrueType (editable in Illustrator)
   mpl.rcParams["pdf.fonttype"] = 42
   mpl.rcParams["ps.fonttype"] = 42

This embeds fonts as TrueType (Type 42) so axis labels, titles, and legends
remain editable text in Illustrator rather than outlines or Type 3 glyphs.

.. tip::

   If you also export SVG, set ``mpl.rcParams["svg.fonttype"] = "none"`` to keep
   text as text. The font must be installed on your machine for it to render
   correctly.


4. Build a coherent color palette
=================================

Pick one palette and reuse it across every panel so the whole paper looks
consistent. Palette generators make this easy; generate a set of colors and
export the hex codes:

- Figma color palette generator: https://www.figma.com/color-palette-generator/
- Canva color palette generator: https://www.canva.com/colors/color-palette-generator/

Store the hex codes in one place (for example, a Python dictionary or a shared
config file) and import them into every plotting script, so the same category
always gets the same color:

.. code-block:: python

   PALETTE = {
       "category_a": "#1f77b4",
       "category_b": "#ff7f0e",
       "category_c": "#2ca02c",
   }

You can also save the colors as swatches in Illustrator's ``Swatches`` panel
for quick reuse.


5. Use rulers and guides for alignment
======================================

Rulers help keep panels aligned and symmetric, both horizontally and
vertically.

1. Go to ``View > Rulers > Show Rulers`` (``Cmd`` + ``R`` on macOS,
   ``Ctrl`` + ``R`` on Windows).
2. Click and drag from the top or left ruler to create guides.
3. Snap panel edges, axes, and labels to the guides.

.. tip::

   Use ``Window > Align`` to align or distribute multiple selected panels
   evenly. Turn on ``View > Smart Guides`` (``Cmd`` + ``U`` / ``Ctrl`` + ``U``)
   for live alignment hints while dragging.


6. Copy colors with the Eyedropper
==================================

The **Eyedropper tool** (press ``I``) samples fill and stroke attributes from
any object and applies them to another.

1. Select the object you want to recolor.
2. Press ``I`` and click the object whose color you want to copy.

This is the fastest way to keep colors, strokes, and text styling identical
across panels without retyping hex codes.


Suggested workflow
==================

1. Create the document and set ``File > Document Color Mode > RGB Color``.
2. Choose a palette and use its hex codes in all plotting scripts.
3. Add the matplotlib ``fonttype`` settings and export panels as PDF.
4. Place each panel with **Link** checked.
5. Align panels with rulers, guides, and the Align panel.
6. Use the Eyedropper to match colors and styles as needed.
7. When a plot changes, regenerate the source file and update links in
   ``Window > Links``.