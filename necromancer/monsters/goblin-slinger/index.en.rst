Goblin Slinger
==============

The goblin slinger attacks from a distance, throwing stones with a sling.

.. container:: portrait-gallery

   * |goblin-1| 1
   * |goblin-2| 2
   * |goblin-3| 3
   * |goblin-4| 4–5

.. |goblin-1| image:: ./goblin-1.png
   :alt: Goblin Slinger, level 1
.. |goblin-2| image:: ./goblin-2.png
   :alt: Goblin Slinger, level 2
.. |goblin-3| image:: ./goblin-3.png
   :alt: Goblin Slinger, level 3
.. |goblin-4| image:: ./goblin-4.png
   :alt: Goblin Slinger, levels 4–5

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
At levels 4 and 5, it sometimes casts Shield on itself.

Rewards
-------

.. monster-loot::

   levels:
     - level: 1
       item: '`Wood Short Bow (Common) <~:/items/common-wood-short-bow/>`_'
       gold: '0 or 30–120'
     - level: 2
       item: '`Wood Short Bow (Uncommon) <~:/items/uncommon-wood-short-bow/>`_'
       gold: '0 or 210–813'
     - level: 3
       item: '`Wood Long Bow (Common) <~:/items/common-wood-long-bow/>`_'
       gold: '0 or 1470–5510'
     - level: 4
       item: '`Wood Long Bow (Uncommon) <~:/items/uncommon-wood-long-bow/>`_'
       gold: '0 or 10290–37359'
     - level: 5
       item: '`Wood Long Bow (Uncommon) <~:/items/uncommon-wood-long-bow/>`_'
       gold: '0 or 30870–96404'

Campaign encounters
-------------------

- Level 2 in `The Desert Star <~:/missions/desert-star/>`_
- Level 3 in *Village Under Attack*
- Level 4 in *The Orcologist*

See also
--------

- `Goblin Slinger in Seal of Mystery <!:./>`_
