Goblin Pikeman
==============

The goblin fights with a pike in melee. It moves quickly and has little
health for its level. Its Attack rating rises sharply across levels 1–4.

Goblins are dim-witted and cowardly. They usually live near orc settlements.

.. container:: portrait-gallery

   * |goblin-1| 1
   * |goblin-2| 2
   * |goblin-3| 3
   * |goblin-4| 4

.. |goblin-1| image:: ./goblin-1.png
   :alt: Goblin Pikeman, level 1
.. |goblin-2| image:: ./goblin-2.png
   :alt: Goblin Pikeman, level 2
.. |goblin-3| image:: ./goblin-3.png
   :alt: Goblin Pikeman, level 3
.. |goblin-4| image:: ./goblin-4.png
   :alt: Goblin Pikeman, level 4

Characteristics
---------------

.. monster-characteristics:: ./characteristics.yaml

Hidden characteristics
----------------------

.. monster-characteristics:: ./characteristics.yaml
   :type: hidden

Behavior
--------

A goblin tries to flee from nearby enemies when it has 10 health or less.
At level 4, it sometimes casts Slow in place of a regular attack.

Rewards
-------

.. list-table::
   :header-rows: 1

   * - Level
     - 1
     - 2
     - 3
     - 4
   * - Item in sack
     - `Bronze Pike (Common) <~:/items/common-bronze-pike/>`_
     - `Bronze Pike (Uncommon) <~:/items/uncommon-bronze-pike/>`_
     - `Iron Pike <~:/items/common-iron-pike/>`_
     - `Steel Pike <~:/items/uncommon-steel-pike/>`_
   * - Gold in sack
     - 0
     - 0
     - 0
     - 0

Campaign encounters
-------------------

- Level 1 in *The Way to the Capital*
- Level 2 in *The Labyrinth*
- Level 3 in *The King's Tomb*
- Level 4 in *Brian's Vow*

See also
--------

- `Goblin Pikeman in Necromancer <atlas:/necromancer/monsters/goblin-pikeman/>`_
