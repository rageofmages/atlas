Orc Archer
==========

The orc archer fights at range with a bow.

.. container:: portrait-gallery

   * |orc-1| 1
   * |orc-2| 2
   * |orc-3| 3
   * |orc-4| 4–5

.. |orc-1| image:: ./orc-1.png
   :alt: Orc Archer, level 1
.. |orc-2| image:: ./orc-2.png
   :alt: Orc Archer, level 2
.. |orc-3| image:: ./orc-3.png
   :alt: Orc Archer, level 3
.. |orc-4| image:: ./orc-4.png
   :alt: Orc Archer, levels 4–5

Characteristics
---------------

.. monster:: ./characteristics.yaml

Hidden characteristics
----------------------

.. monster:: ./characteristics.yaml
   :type: hidden

Behavior
--------

At levels 1–4, an orc archer may back away from a nearby enemy if it has
90 life or less. At levels 4 and 5, it sometimes casts Bless on itself.

Rewards
-------

.. monster-loot::

   levels:
     - level: 1
       item: '`Wood Short Bow (Uncommon) <~:/items/uncommon-wood-short-bow/>`_'
       gold: '0 or 90–360'
     - level: 2
       item: '`Wood Long Bow (Common) <~:/items/common-wood-long-bow/>`_'
       gold: '0 or 630–2439'
     - level: 3
       item: '`Wood Long Bow (Uncommon) <~:/items/uncommon-wood-long-bow/>`_'
       gold: '0 or 4410–16530'
     - level: 4
       item: '`Magic Wood Short Bow (Uncommon) <~:/items/uncommon-magic-wood-short-bow/>`_'
       gold: '0 or 30870–96404'
     - level: 5
       item: '`Magic Wood Short Bow (Uncommon) <~:/items/uncommon-magic-wood-short-bow/>`_'
       gold: '0 or 27075–158140'

The sack can also contain one randomly generated item.

Campaign encounters
-------------------

- Level 2 in `The Desert Star <~:/missions/desert-star/>`_
- Level 3 in *The Scarab Wastes*
- Level 4 in *The Orcologist*

See also
--------

- `Orc Archer in Seal of Mystery <!:./>`_
