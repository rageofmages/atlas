Loot bags do not drop for players who connect before the map loads
==================================================================

``ROM-0002``
------------

In local and Internet multiplayer, a player who connects before the map
loads drops no loot bag on death. Their equipped and carried items
disappear.

If you join a server after the map loads, your items drop as usual when
your character dies on that map. If you stay connected while the server
changes maps, the bug affects you on the new map.

Why it happens
--------------

Normally, when a hero dies, the game moves their equipped items into the
backpack and then puts its contents into a loot bag. Between those two
steps, the game checks the combat reward restriction flag on the hero's
owner record. If the flag is set, the game empties the backpack before
deciding whether to create the bag. When awarding combat XP, the game
checks the flag of the player whose unit was attacked. If the flag is
set, the attacker gains no XP for killing that unit and, in some cases,
for dealing damage to it. The flag applies to all units owned by the
player who has it. On maps, this limits rewards from fighting guards and
neutral monsters.

The game sets up diplomacy in two stages. At the first stage, when the
first or next map loads, it builds a table from the map file, adds the
player named ``Self`` from that file, and sets ``Self → Self`` to allied.
On a map change, the game first removes the old ``Self`` and discards
the previous table.

Once the table is filled in, the game checks the relationship toward
``Self`` for every player already in the session.
A neutral entry has a value of zero, with hostility, alliance, and chat
mute all unset. If all three are unset, the game sets the combat reward
restriction flag on that player's record. ``Self``'s own alliance entry
leaves its flag clear.

At the second stage, the game uses ``Self``'s relationships as a template
for the player's diplomacy with the computer-controlled players. For
players already connected at map load, the entry toward ``Self`` is still
zero when the check runs, so the game sets the combat reward restriction
flag. It stays set through the second stage, so those players drop no loot
bag on death. Players who join after loading go through only the second
stage on that map.

Affected versions
-----------------

- `Rage of Mages <atlas:/mystery/>`_, Russian release 1.03.
- `Rage of Mages <atlas:/mystery/>`_, English release 1.0.
