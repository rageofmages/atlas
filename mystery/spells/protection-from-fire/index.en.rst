Protection from Fire
====================

.. image:: ./picture.png
   :alt: Protection from Fire in its spellbook slot.

Raises a character's resistance to fire magic. Casting the spell again
on the same target replaces the existing bonus and resets its duration.

Characteristics
---------------

.. list-table::
   :header-rows: 1

   * - Characteristic
     - Value
   * - Identifier
     - 5
   * - Magic school
     - Fire
   * - Target
     - One unit
   * - Mana cost
     - 40
   * - Base range
     - 5
   * - Base duration
     - 30 game seconds (480 ticks)

For a cast from the spellbook, spell power is Fire skill plus Mind minus 30,
clamped to 0–100.

.. math::

   \text{power} = \min(\max(\text{Fire skill} + \text{Mind} - 30, 0), 100)

Power increases range, the resistance bonus in percentage points, and
the duration in ticks. Each game second lasts 16 ticks.

.. math::

   \text{range} = \text{base range} + \left\lfloor \frac{\text{power}}{30} \right\rfloor

.. math::

   \text{resistance bonus} = \left\lfloor \frac{\text{power}}{2} \right\rfloor

.. math::

   \text{duration} = \left\lfloor 480 \cdot 1.025^{\text{power}} \right\rfloor \bmod 65\,536

A spellbook cast reaches 5,670 ticks at maximum power, below the point
where the timer wraps around.

See also
--------

- `Scroll of Protection from Fire <~:/magic-items/scroll-fire-29053263/>`_
- `Protection from Fire in Necromancer <!:./>`_
