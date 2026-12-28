Heal
====

.. image:: ./picture.png
   :alt: Heal in its spellbook slot.

Heals the caster or another nonhostile unit with natural life regeneration,
including undead units. The amount is capped at the target's missing
life. A downed unit at −9 to 0 life gets back up once its life rises
above zero.

Characteristics
---------------

.. list-table::
   :header-rows: 1

   * - Characteristic
     - Value
   * - Identifier
     - 24
   * - Magic school
     - Astral
   * - Target
     - One unit
   * - Mana cost
     - 5
   * - Base range
     - 6
   * - Base healing
     - 9–16

For a cast from the spellbook, spell power is Astral skill plus Mind
minus 30, clamped to 0–255.

.. math::

   \text{power} = \min(\max(\text{Astral skill} + \text{Mind} - 30, 0), 255)

Power increases the range and the amount of life restored. The game
rolls a whole number between the two healing bounds, inclusive.

.. math::

   \text{range} = \text{base range} + \left\lfloor \frac{\text{power}}{30} \right\rfloor

.. math::

   \text{minimum healing} = \left\lfloor 8 \cdot \left(1 + \frac{\text{power}}{30}\right) \right\rfloor + 1

.. math::

   \text{maximum healing} = \left\lfloor 16 \cdot \left(1 + \frac{\text{power}}{30}\right) \right\rfloor

See also
--------

- `Scroll of Heal <~:/items/scroll-heal/>`_
- `Elven Scroll of Heal <~:/items/superscroll-heal/>`_
- `Heal in Seal of Mystery <!:./>`_
