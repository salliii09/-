# 百人一首 早押しバトル

The battle page now uses PeerJS (same peer-to-peer approach as TYPE LIVE), not Firebase.

- No Firebase project or database setup.
- No player login or account creation.
- The room creator's browser acts as the room host and relays room state, answers and chat to connected players.
- The host must keep the page open during the game. If the host closes the page or loses connection, the room ends.
- GitHub Pages serves the page; PeerJS Cloud is used for peer connection signaling.

## Play
1. Open https://salliii09.github.io/-/battle.html
2. Create a room, then share its invite URL, QR code, or room code.
3. Friends open the invite URL or enter the room code.
4. Everyone marks ready; the host starts the battle.

This is a peer-to-peer prototype. Actual multi-device testing is still needed; network/firewall restrictions may prevent some peer connections.
