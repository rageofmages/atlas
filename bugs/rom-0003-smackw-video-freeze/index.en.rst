Videos can freeze on multicore computers
========================================

``ROM-0003``
------------

The video can freeze on one frame.

Why it happens
--------------

The game uses SmackW32 version 3.1L to play videos and asks the library
to use DirectSound mode for audio. The game calls ``SmackWait()`` to
check whether the next frame is due. SmackW32 services the video's audio
both during that call on the game thread and from its own timer callback.
Both paths share a counter. A call increments it on entry and services
audio only if the result is one. On exit, it decrements the counter.

The library reads and writes the counter in separate steps. Two calls
can both read zero before either writes one, so both enter the service.
If they exit one after the other, the first decrement takes the counter
to zero and the second takes it to minus one.

Subsequent calls that run one at a time increment the counter from minus
one to zero, skip audio servicing, then decrement it back to minus one.
As a result, the audio playback position stops advancing. SmackW32 uses
that position to time the video, so the game can wait indefinitely for
the next frame.

The earliest version of the library confirmed to contain the fix is
SmackW32 3.1n, released on January 15, 1998. RAD Game Tools lists
DirectSound fixes for multiprocessor Windows NT systems in that release
(`Smacker development history <https://www.radgametools.com/smkhist.htm>`_).

Affected versions
-----------------

- `Rage of Mages <atlas:/mystery/>`_, Russian release 1.03
- `Rage of Mages <atlas:/mystery/>`_, English release 1.10
- `Rage of Mages II: Necromancer <atlas:/necromancer/>`_, Russian release 1.07
- `Rage of Mages II: Necromancer <atlas:/necromancer/>`_, English release 1.10
