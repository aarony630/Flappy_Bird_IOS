FLAPPY BIRD HOOPS — PWA
Deploy all files together to a dedicated HTTPS static website or subdirectory. Do not open index.html from Files.
On iPhone: open the HTTPS URL in Safari, wait for Offline ready, Share > Add to Home Screen (enable Open as Web App if offered), then launch from the icon while online and wait for Offline ready again. Test in Airplane Mode by closing and reopening the app.
For NUC hosting, use a trusted HTTPS endpoint, such as Tailscale Serve with HTTPS enabled; do not expose an unauthenticated public server. Plain HTTP on a LAN IP does not support service workers.
Offline storage may be cleared by iOS or the user. High scores are local to the app storage. For updates change the CACHE version in sw.js and redeploy all files.
