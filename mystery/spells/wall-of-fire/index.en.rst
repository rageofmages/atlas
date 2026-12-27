Wall of Fire
============

.. image:: ./picture.png
   :alt: Wall of Fire in its spellbook slot.

Flames appear across the line from the caster to the selected cell. The
wall occupies a 5 × 2 strip along a map axis or two staggered rows of
five and four cells along a diagonal.

The wall deals fire damage every 16 ticks to units on its burning cells,
including allies. A unit that covers several burning cells takes damage
for each of them.

Characteristics
---------------

.. list-table::
   :header-rows: 1

   * - Characteristic
     - Value
   * - Identifier
     - 3
   * - Magic school
     - Fire
   * - Target
     - Map cell
   * - Mana cost
     - 30
   * - Base range
     - 6
   * - Base damage per pulse
     - 1–3
   * - Base duration
     - 15 game seconds (240 ticks)

For a cast from the spellbook, spell power is Fire skill plus Mind minus 30,
clamped to 0–100:

.. math::

   \text{power} = \min(\max(\text{Fire skill} + \text{Mind} - 30, 0), 100)

Power increases range, damage, and duration. The duration formula uses
ticks, at 16 ticks per game second.

.. math::

   \text{range} = \text{base range} + \left\lfloor \frac{\text{power}}{30} \right\rfloor

.. math::

   \text{damage} = \left\lfloor \text{base damage} \cdot \left(1 + \frac{\text{power}}{30}\right) \right\rfloor

.. math::

   \text{duration} = \text{base duration} + \left\lfloor \frac{16 \cdot \text{power}}{10} \right\rfloor

A Book of Fire Magic found in *Down with Orcs* teaches this spell.

See also
--------

- `Scroll of Wall of Fire <~:/magic-items/scroll-fire-2903320a/>`_
- `Wall of Fire in Necromancer <!:./>`_
