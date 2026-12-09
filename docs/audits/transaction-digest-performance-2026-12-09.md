# Record transaction digest performance

A new record reuses the digest calculated for its journal when it writes the history event and returns the receipt. Replay reuses the verified journal digest. Completion still rereads and verifies the staged journal, and the publication barriers and locks remain in place.

Thirteen alternating runs on Intel macOS with Kujo 1.5.0 measured writes with an 840 KB UTF-8 payload. The median fell from 241.97 ms to 228.44 ms, with overlapping ranges. The record and history bytes matched in every run. The save and replay paths each remove two SHA-256 calls over the full record.
