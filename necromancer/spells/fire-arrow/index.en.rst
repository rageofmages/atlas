Fire Arrow
==========

.. image:: ./picture.png
   :alt: Fire Arrow in its spellbook slot.

The arrow homes in on a single unit and deals fire damage.

Characteristics
---------------

.. list-table::
   :header-rows: 1

   * - Characteristic
     - Value
   * - Identifier
     - 1
   * - Magic school
     - Fire
   * - Target
     - One unit
   * - Mana cost
     - 3
   * - Base range
     - 7
   * - Base damage
     - 5–10

For a cast from the spellbook, spell power is Fire skill plus Mind minus 30,
clamped to 0–255:

.. math::

   \text{power} = \min(\max(\text{Fire skill} + \text{Mind} - 30, 0), 255)

Every 30 points of power add 1 to range. The game multiplies both damage
bounds by :math:`1 + \frac{\text{power}}{30}` and rounds them down:

.. math::

   \text{range} = \text{base range} + \left\lfloor \frac{\text{power}}{30} \right\rfloor

.. math::

   \text{damage} = \left\lfloor \text{base damage} \cdot \left(1 + \frac{\text{power}}{30}\right) \right\rfloor

See also
--------

- `Scroll of Fire Arrow <~:/items/scroll-fire-arrow/>`_
- `Elven Scroll of Fire Arrow <~:/items/superscroll-fire-arrow/>`_
- `Fire Arrow in Seal of Mystery <!:./>`_
