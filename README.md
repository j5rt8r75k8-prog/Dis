# Acoustic Dial-Up v0.5 — ECM-style image transfer

GitHub Pages / iPhone Safari test build.

## What changed
- JPEG is split into 96-byte chunks.
- Each packet has its own CRC-16.
- START metadata packet carries transfer id, dimensions, total bytes/chunks and final file CRC.
- Every chunk is transmitted twice. The receiver keeps the first valid copy and ignores duplicates.
- END reports missing chunks; image is displayed only after every chunk is present and the final JPEG CRC matches.
- Receiver auto-tries 1200, 600 and 300 baud for each acoustic packet. Image TX uses 1200 baud.

This is ECM-inspired, not full T.30 ECM: there is no acoustic NAK/retransmit feedback yet. That is the next step.
