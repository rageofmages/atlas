Fire Sacrifice
==============

.. image:: ./picture.png
   :alt: Fire Sacrifice in its spellbook slot.

The caster gives up all but 1 life and spends all remaining mana to
unleash a blast of fire. It first hits the eight neighboring cells,
then spreads to the outer ring of a 5 × 5 square, skipping the corners.
The caster's cell is spared. The blast can hit allies.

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
     - Caster

For a cast from the spellbook, spell power is Fire skill plus Mind minus 30,
clamped to 0–100.

.. math::

   \text{power} = \min(\max(\text{Fire skill} + \text{Mind} - 30, 0), 100)

The damage bounds use the caster's current life and mana before the spell.

.. math::

   \text{minimum damage} = \min(\text{life} + \text{mana}, 255)

.. math::

   \text{maximum damage} = \min(\text{life} + \text{mana} + \text{power}, 510)

See also
--------

- `Scroll of Fire Sacrifice <~:/magic-items/scroll-fire-2904320a/>`_
