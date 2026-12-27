Protection from Fire
====================

.. image:: ./picture.png
   :alt: Protection from Fire in its spellbook slot.

Raises a unit's resistance to fire magic. Casting the spell again keeps
the larger resistance bonus and the longer remaining duration, each
compared separately.

Characteristics
---------------

.. list-table::
   :header-rows: 1

   * - Characteristic
     - Value
   * - Identifier
     - 4
   * - Magic school
     - Fire
   * - Target
     - One unit
   * - Mana cost
     - 40
   * - Base range
     - 5
   * - Base duration
     - 15 game seconds (240 ticks)

For a cast from the spellbook, spell power is Fire skill plus Mind minus 30,
clamped to 0–255.

.. math::

   \text{power} = \min(\max(\text{Fire skill} + \text{Mind} - 30, 0), 255)

Power increases range, the resistance bonus in percentage points, and
the calculated duration in ticks. Each game second lasts 16 ticks.

.. math::

   \text{range} = \text{base range} + \left\lfloor \frac{\text{power}}{30} \right\rfloor

.. math::

   \text{resistance bonus} = \left\lfloor \frac{\text{power}}{2} \right\rfloor

.. math::

   \text{duration} = \left\lfloor 240 \cdot 1.025^{\text{power}} \right\rfloor \bmod 65\,536

In theory, increasing power can shorten the duration when the calculated
number of ticks crosses 65,536 and the timer wraps around.

The countdown runs only when this remainder is at most 9,600 ticks.
At power 150, for example, the effect has no timed expiry.

See also
--------

- `Scroll of Protection from Fire <~:/items/scroll-protection-from-fire/>`_
- `Elven Scroll of Protection from Fire <~:/items/superscroll-protection-from-fire/>`_
- `Protection from Fire in Seal of Mystery <!:./>`_
