Goblin Pikeman
==============

The goblin fights with a pike in melee. It moves quickly and has little
health for its level. Its Attack rating rises sharply across levels 1–5.

Goblins are dim-witted and cowardly. They usually live near orc settlements.

.. container:: portrait-gallery

   * |goblin-1| 1
   * |goblin-2| 2
   * |goblin-3| 3
   * |goblin-4| 4–5

.. |goblin-1| image:: ./goblin-1.png
   :alt: Goblin Pikeman, level 1
.. |goblin-2| image:: ./goblin-2.png
   :alt: Goblin Pikeman, level 2
.. |goblin-3| image:: ./goblin-3.png
   :alt: Goblin Pikeman, level 3
.. |goblin-4| image:: ./goblin-4.png
   :alt: Goblin Pikeman, levels 4–5

Characteristics
---------------

.. monster:: ./characteristics.yaml

Hidden characteristics
----------------------

.. monster:: ./characteristics.yaml
   :type: hidden

Behavior
--------

A goblin tries to flee from nearby enemies when it has 10 health or less.
At levels 4 and 5, it sometimes casts Slow in place of a regular attack.

Rewards
-------

.. monster-loot::

   levels:
     - level: 1
       item: '`Bronze Pike (Common) <~:/items/common-bronze-pike/>`_'
       gold: '0 or 30–120'
     - level: 2
       item: '`Bronze Pike (Uncommon) <~:/items/uncommon-bronze-pike/>`_'
       gold: '0 or 210–813'
     - level: 3
       item: '`Iron Pike <~:/items/common-iron-pike/>`_'
       gold: '0 or 1,470–5,510'
     - level: 4
       item: '`Steel Pike <~:/items/uncommon-steel-pike/>`_'
       gold: '0 or 10,290–37,359'
     - level: 5
       item: '`Steel Pike <~:/items/uncommon-steel-pike/>`_'
       gold: '0 or 30,870–96,404'

Campaign encounters
-------------------

- Level 1 in *The Elf*
- Level 2 in *The Desert Star*
- Level 3 in *Village Under Attack*
- Level 4 in *The Orcologist*

See also
--------

- `Goblin Pikeman in Seal of Mystery <atlas:/mystery/monsters/goblin-pikeman/>`_
