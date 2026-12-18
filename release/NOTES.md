# Talha Streaming Hub v1.2.9

- Faster event-driven detection of a returning player loading screen during audio/language changes.
- Native loading cover in normal and fullscreen playback, with a stable-readiness recheck before revealing the player.
- Stale readiness callbacks can no longer uncover a player that has begun loading again.
- Provider audio controls and manual playback are unchanged.
- Retains v1.2.8 premium native UI, approved-source policies and passive release checks.
- Internet permission only, signed with the same Android update certificate.

Automated build and transition tests pass. Actual provider behavior can vary by device and player. Existing v1.2.8 installations show an update indicator in the header on a successful release check; Android retains installation confirmation.
