# Media Centre (experimental 0.1.0)

For Intel x86-64 Umbrel, fresh installation. Four upstream containers plus Umbrel's app proxy. No Tailscale or VPS changes. Not runtime tested. Images use latest tags for initial testing; pin tested digests before routine use.

## Install
1. Create a public GitHub repository and upload the contents of this folder (not the enclosing folder). Never upload credentials. Add its URL under Umbrel App Store > Community App Stores.
2. Check ports 8095, 8096 and 9090 are free. Check the shared downloads path is on the intended storage pool and /dev/net/tun exists. This package uses the legacy official Umbrel downloads mount; newer versions may require adjusting it to the actual shared folder. Do not proceed if it points to the system SSD.
3. Generate Surfshark WireGuard credentials at https://my.surfshark.com/ (VPN > Manual setup > WireGuard). Keep the private key local.
4. Install Media Centre. In Umbrel app settings > Advanced > Environment variables add MEDIA_VPN_KEY, MEDIA_VPN_ADDRESS (CIDR from downloaded config), MEDIA_VPN_COUNTRY (optional, defaults United Kingdom). Apply and restart. If installation fails before settings become available, stop and use local configuration via SSH; do not put credentials in the public repository. Alternatively a local WireGuard file at the app's data/gluetun/wireguard/wg0.conf can be used per Gluetun docs. Do not enable downloads until VPN is verified.
5. Open Scryer at http://umbrel.local:8095; obtain setup code from Scryer logs. Jellyfin at http://umbrel.local:8096: create administrator immediately. Weaver at http://umbrel.local:9090: admin and Umbrel APP_PASSWORD (check app credentials; if unavailable set a unique local bootstrap password before first start). Change Weaver password in its UI.
6. Create movies, series, anime folders in the shared media-centre directory using Umbrel Files. In Scryer use /data/movies, /data/series, /data/anime. Connect Weaver using http://gluetun:9090 and its API credentials. Connect Jellyfin using http://jellyfin:8096 and a Jellyfin API key. Add corresponding libraries in Jellyfin. Configure authorised content sources in Scryer and Weaver.
7. Check Gluetun logs for successful VPN and healthy status. Verify egress IP from Weaver's network namespace, and test loss of VPN before enabling downloads. A failed VPN must never result in direct downloads. Do not expose Weaver or first-run Jellyfin to the internet. Scryer indexer traffic is not VPN routed.
8. Intel acceleration: confirm /dev/dri/renderD128 exists and container permissions, then enable the commented device mapping locally and choose QSV or VAAPI in Jellyfin. CPU transcoding is the default.

## Sources
- https://github.com/getumbrel/umbrel-community-app-store
- https://www.scryer.media/scryer/docs/installation/docker/
- https://www.scryer.media/weaver/docs/installation/docker/
- https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/surfshark.md
- https://umbrel.com/support/apps/app-settings
- https://github.com/getumbrel/umbrel-apps/blob/master/transmission/docker-compose.yml

Back up app settings and media before updates or uninstall. Direct Jellyfin and Weaver ports are LAN-accessible and bypass Umbrel proxy authentication; use their own authentication. Do not forward these ports until setup is complete. No custom VPN web UI is included; use Umbrel environment settings where supported.
