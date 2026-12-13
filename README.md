# Hi, I'm Praveen

I build small hardware-and-software security experiments, and I learn by shipping them in the open.

## What I'm working on

### BudLock
An idea for earbuds: before a new phone can take over a pair of buds, the buds **speak a one-time code** that the new phone has to type in. The code is never shown on any screen, so only someone who can actually hear the buds can use it.

| Project | What it is | Status |
| --- | --- | --- |
| [Budlock](https://github.com/praveenplayz-insta/Budlock) | The rules in C: 6-digit code, 30 second expiry, single use, 3 tries then a block, rate limit, and phones that never asked are ignored. Tests, a simulator, and an early OpenPineBuds port. | Tests pass. Not run on real earbuds yet. |
| [BudLock-Android](https://github.com/praveenplayz-insta/BudLock-Android) | A working demo of the same rules between two Android phones, built with GitHub Actions. Starts when Bluetooth turns on, speaks the code through the connected earbuds, and releases the buds after a correct code. | Tested on real phones. A demo, not a real lock. |

I asked the OpenPineBuds community for help testing: [issue #128](https://github.com/pine64/OpenPineBuds/issues/128).

## What I use
`C` · `Kotlin` · `Android` · `Bluetooth Low Energy` · `GitHub Actions` · `Git`

## Honest notes
- BudLock is experimental. It is not audited, and the demo does not lock real earbuds yet.
- A similar spoken-passkey pairing idea exists in patents and research, so I describe BudLock as spoken-code authentication for earbud handover, not a new invention.

## Help wanted
If you own **PineBuds Pro**, I'd love help testing the earbud port: a secure random number source, the Bluetooth hook, and the touch gesture.
