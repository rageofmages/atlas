Visual artifacts in “Astral travel”
===================================

``ROM-0004``
------------

About seven seconds into “Astral travel”, squares and streaks appear
across the image. They are most visible in the lower half of the frame.
The picture returns to normal after about 0.4 seconds.

**Russian copy, clean frame 105**

.. image:: ./teleport-frame-105-ru.png
   :alt: A purple flash with no distortion across the frame.

**English copy, glitched frame 105**

.. image:: ./teleport-frame-105-en.png
   :alt: A purple flash with squares and streaks across the lower half.

Why it happens
--------------

The English copy has corrupt compressed data in one frame, numbered 105
when counting from zero. Compared with the Russian copy, two pairs of
adjacent 16-bit words are reversed. Those eight bytes corrupt the decoded
image.

Offsets are relative to the start of ``teleport/01.smk``.

.. code-block:: text

   Offset     Russian copy   English copy
   003FA000   08 C6 06 53    06 53 08 C6
   003FCC00   17 15 2A E0    2A E0 17 15

The next five frames retain some of the affected areas until new image
blocks replace them.

The original U.S. retail disc contains the corrupt data. The raw track
reconstructed from the disc image matches `Redump’s verified SHA-1
<https://redump.info/disc/21791>`_.

Affected versions
-----------------

- `Rage of Mages II: Necromancer <atlas:/necromancer/>`_, English release 1.10
