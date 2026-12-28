Ogre
====

The ogre is a giant that fights with a large club.
It occupies 2 × 2 cells on the map.

.. container:: portrait-gallery

   * |ogre-1| 1
   * |ogre-2| 2
   * |ogre-3| 3
   * |ogre-4| 4

.. |ogre-1| image:: ./ogre-1.png
   :alt: Ogre, level 1
.. |ogre-2| image:: ./ogre-2.png
   :alt: Ogre, level 2
.. |ogre-3| image:: ./ogre-3.png
   :alt: Ogre, level 3
.. |ogre-4| image:: ./ogre-4.png
   :alt: Ogre, level 4

Characteristics
---------------

.. monster:: ./characteristics.yaml

Hidden characteristics
----------------------

.. monster:: ./characteristics.yaml
   :type: hidden

Behavior
--------

At level 4, the ogre sometimes casts Haste on itself.

Rewards
-------

.. monster-loot::

   levels:
     - level: 1
       gold: '0 or 50–300'
     - level: 2
       gold: '0 or 550–3300'
     - level: 3
       gold: '0 or 6050–36300'
     - level: 4
       gold: '0 or 1017–132084'

Campaign encounters
-------------------

- Level 1 in `The Cure <~:/missions/cure/>`_
- Level 2 in `The Ogre Lair <~:/missions/ogre-lair/>`_
- Level 3 in *Fortress Kargallas*
- Level 4 in *Precious Scroll*

See also
--------

- `Ogre in Necromancer <!:./>`_
