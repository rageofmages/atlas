Fireball
========

.. image:: ./picture.png
   :alt: Fireball in its spellbook slot.

The fireball explodes on the selected cell and deals fire damage.
The blast can hit allies and the caster.

Characteristics
---------------

.. list-table::
   :header-rows: 1

   * - Characteristic
     - Value
   * - Identifier
     - 2
   * - Magic school
     - Fire
   * - Target
     - Map cell
   * - Blast area
     - 3 × 3 cells
   * - Mana cost
     - 30
   * - Base range
     - 10
   * - Base damage
     - 7–13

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

For a target covering several cells, the game divides the minimum damage
and random spread of one hit by the square of the target's width in cells
and rounds both down. Damage applies only to the cells hit. As a result,
calculated damage to a large target is no higher than to a one-cell target.
If the blast hits only part of a large target, it deals even less damage
than it would to a one-cell target.

See also
--------

- `Scroll of Fireball <~:/items/scroll-fire-ball/>`_
- `Elven Scroll of Fireball <~:/items/superscroll-fire-ball/>`_
- `Boulder Thrower <~:/shapes/boulder-thrower/>`_
- `Fire Ball in Seal of Mystery <!:./>`_
