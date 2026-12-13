# AOS5 WasmDroid public test server

This is an isolated deployment copy of the AOS5 WasmDroid server. It does not contain the Android image or snapshots; `local/run.mjs` downloads the page and the selected 1080/4-CPU snapshots from the public GitHub Release and serves the Android image using verified HTTP byte-range requests.

## Deployment

Deploy this repository as a Render Web Service using the included `render.yaml`. The service needs Node.js 22+, HTTP and WebSocket upgrade support. Render supplies `PORT`; `HOST=0.0.0.0` is configured in the blueprint.

## Launch URL

After deployment, open the service URL with the Wisp override query parameter:

`?wisp=wss://YOUR-SERVICE.onrender.com/wisp/`

The GameHub card must only be added after this URL is deployed and tested in a separate browser/device. Do not use localhost as the public Wisp address.

## Notes

- This is a prototype. The free host may sleep and cold-start; the first startup downloads about 300 MB of page and snapshot data.
- The Android image is not downloaded in full by the server; it is fetched by byte range as the guest requests it.
- Local runtime data is disposable and excluded from Git.
- Do not commit `local-data/`, user profiles, or local save files.
