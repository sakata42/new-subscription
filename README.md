# AOS5 WasmDroid public server — prototype only

This branch contains an isolated server prototype for the AOS5 WasmDroid release.

**Do not deploy this prototype publicly yet.** The local Wisp handshake has been tested, but the public deployment still needs production authentication and abuse protection. The local development session token is not suitable for public hosting.

The Android image is intended to be fetched from the public GitHub Release using verified HTTP byte-range requests. The page and 1080/4-CPU snapshots are downloaded at server startup.

The source is isolated on branch `aos5-public-server`; the default branch and published game release are unchanged.
