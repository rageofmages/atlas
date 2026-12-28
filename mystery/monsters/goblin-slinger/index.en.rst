Goblin Slinger
==============

The goblin slinger attacks from a distance, throwing stones with a sling.

.. container:: portrait-gallery

   * |goblin-1| 1
   * |goblin-2| 2
   * |goblin-3| 3
   * |goblin-4| 4

.. |goblin-1| image:: ./goblin-1.png
   :alt: Goblin Slinger, level 1
.. |goblin-2| image:: ./goblin-2.png
   :alt: Goblin Slinger, level 2
.. |goblin-3| image:: ./goblin-3.png
   :alt: Goblin Slinger, level 3
.. |goblin-4| image:: ./goblin-4.png
   :alt: Goblin Slinger, level 4

Characteristics
---------------

.. monster:: ./characteristics.yaml

Hidden characteristics
----------------------

.. monster:: ./characteristics.yaml
   :type: hidden

Behavior
--------

A slinger tries to retreat when it has 8 life or less.
At level 4, it sometimes casts Shield on itself.

Rewards
-------

.. monster-loot::

   levels:
     - level: 1
       item: '`Wood Short Bow (Common) <~:/items/common-wood-short-bow/>`_'
       gold: '0 or 10–40'
     - level: 2
       item: '`Wood Short Bow (Uncommon) <~:/items/uncommon-wood-short-bow/>`_'
       gold: '0 or 110–440'
     - level: 3
       item: '`Wood Long Bow (Common) <~:/items/common-wood-long-bow/>`_'
       gold: '0 or 1210–4840'
     - level: 4
       item: '`Wood Long Bow (Uncommon) <~:/items/uncommon-wood-long-bow/>`_'
       gold: '0 or 13310–53239'

One level-1 slinger in `The Treasure <~:/missions/treasure/>`_
also carries a `common bronze spiked club <~:/items/common-bronze-spiked-club/>`_.

Campaign encounters
-------------------

- Level 1 in `The Way to the Capital <~:/missions/way-to-the-capital/>`_
- Level 2 in `The Ogre Lair <~:/missions/ogre-lair/>`_
- Level 3 in *Monk Warriors*
- Level 4 in *Precious Scroll*

See also
--------

- `Goblin Slinger in Necromancer <!:./>`_
