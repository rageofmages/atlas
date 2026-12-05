Map-edge scrolling is too fast
==============================

``ROM-0001``
------------

On a map larger than the visible area, hold the mouse pointer against the
edge of the game screen. The camera can move so quickly that it is difficult
to stop at the part of the map you want to see.

Why it happens
--------------

The Microsoft Foundation Classes (MFC) message loop uses the Win32 function
``PeekMessageA()`` to check for pending Windows messages. When the queue is
empty and idle processing is active, MFC calls the game's ``OnIdle()`` handler.
The handler tells MFC to keep going. If the queue is still empty, MFC can
call it again immediately. The frequency varies with how quickly the computer
completes each pass and how often Windows messages arrive.

During normal map play, each ``OnIdle()`` call first processes any simulation
ticks that are due. The game then checks the pointer position and redraws the
map before the call returns. Both steps run even when no simulation ticks
are due.

If the pointer is at an edge, the check queues one map cell of camera movement
in that direction (32 pixels at native scale). At a corner, the camera can
move on both axes. The renderer applies the queued movement at the start of
the redraw.

Each pass adds the same distance regardless of how much real time has passed
since the previous call. The more ``OnIdle()`` calls the computer can process
per second, the faster the map scrolls.

Affected versions
-----------------

- `Rage of Mages <atlas:/mystery/>`_, Russian release 1.03.
- `Rage of Mages <atlas:/mystery/>`_, English release 1.10.
- `Rage of Mages II: Necromancer <atlas:/necromancer/>`_, Russian release 1.07.
- `Rage of Mages II: Necromancer <atlas:/necromancer/>`_, English release 1.10.
