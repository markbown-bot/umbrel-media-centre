# Media Centre 0.2.0 (test build)
Upload the root store manifest and the entire mark-media-centre directory to GitHub. The app manifest and compose must be inside that directory, not at repository root. Never upload VPN credentials.

Existing folders: Home/Media-Centre/{anime,downloads,intermediate,movies,series}. The assumed host path is ${UMBREL_ROOT}/home/Media-Centre. Verify before installation; if different, change all three media mounts. Check available space and /dev/net/tun. Ports 8095 and 8096 must be free.

Generate a replacement Surfshark WireGuard key (the previous key was shared). Download the London configuration and use its Interface Address including prefix. Configure local Umbrel app environment variables MEDIA_VPN_KEY, MEDIA_VPN_ADDRESS and MEDIA_WEAVER_PASSWORD (a strong unique password). If your Umbrel version does not expose app environment settings, local SSH configuration is required; do not commit secrets. Gluetun selects London automatically. Weaver shares Gluetun network and waits for VPN health. Do not enable downloads until VPN and kill switch are verified.

Scryer: http://umbrel.local:8095 (Umbrel proxy). Jellyfin: http://umbrel.local:8096 (direct; finish setup immediately, LAN only). Weaver: internal gluetun:9090; optional local SSH tunnel ssh -L 9090:127.0.0.1:9090 umbrel@umbrel.local then http://localhost:9090. Scryer setup code is in private container logs. Configure Weaver host gluetun port 9090, username admin and your local password. Jellyfin internal URL http://jellyfin:8096. Libraries /data/movies, /data/series, /data/anime; downloads /data/downloads. Jellyfin media is read-only. Intel acceleration is optional: verify /dev/dri and permissions before enabling commented device mapping.

No runtime deployment performed. Images use latest tags. Check container logs, VPN egress and fail-closed behavior before downloads. Scryer and Jellyfin are not routed through Surfshark. No VPS or Tailscale changes.
