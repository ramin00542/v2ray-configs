# Quality Report

Updated: `2027-01-02T19:15:52Z`

> Tests run from GitHub Actions servers outside Iran. Results inside Iran may differ.

## Connectivity Tests

| Metric | Value |
|---|---:|
| Test engine | `xray (/home/runner/work/_temp/xray/xray) + native fallback + sing-box for hysteria2/tuic` |
| De-duplicated configs (24h) | `49654` |
| Tested this run | `2806` |
| Working this run | `175` |
| Unsupported (skipped) | `194` |
| Not reached (time budget) | `0` |
| Test duration | `9m10s` |
| Working configs (recent) | `3455` |
| Removed after consecutive failures | `43533` |
| Countries (working, by exit IP) | `73` |
| best_50 entries | `50` (vless 20, vmess 12, hysteria2 10, trojan 7, tuic 1) |
| best_50 shape | reality 20 (40%), port 443 37 (74%), raw IP 41 (82%) |
| best_200 entries | `200` (vless 80, ss 47, vmess 39, hysteria2 24, trojan 7, tuic 3) |
| best_200 shape | reality 80 (40%), port 443 142 (71%), raw IP 180 (90%) |
| Working protocol mix | `3455` (ss 1653, vless 1034, vmess 719, hysteria2 38, trojan 8, tuic 3) |
| Protocol balance | best_200: trojan reserved 30 slots but only 7 working configs pass the quality floor |
| Protocol balance | best_200: tuic reserved 6 slots but only 3 working configs pass the quality floor |

Top countries among working configs: 🇺🇸 US (1513), 🇫🇷 FR (246), 🇩🇪 DE (215), 🇬🇧 GB (202), 🇳🇱 NL (198), 🇯🇵 JP (119), 🇮🇹 IT (86), 🇨🇦 CA (83)

## 🧼 Clean IP

Clean = working + no abuse/proxy DNSBL listing (advisory listings are reported, not dirty) + not flagged as proxy/VPN by ip-api.com. Hosting/datacenter IPs are allowed and marked, never labelled residential.

DNSBL zones checked: `bl.spamcop.net (abuse)`, `psbl.surriel.com (abuse)`, `bl.blocklist.de (abuse)`, `bl.0spam.org (abuse)`, `dnsbl.spfbl.net (abuse)`, `dnsbl.dronebl.org (proxy)`, `tor.dan.me.uk (proxy)`, `ips.backscatterer.org (advisory)`

Clean configs: `397` on `328` IPs.

| IP | Country | ISP | Latency | Type |
|---|---|---|---:|---|
| `45.86.50.142` | 🇺🇸 US | GTHost | `30ms` | hosting |
| `45.86.50.133` | 🇺🇸 US | GTHost | `38ms` | hosting |
| `172.111.38.169` | 🇺🇸 US | GTHost | `44ms` | hosting |
| `169.197.141.37` | 🇺🇸 US | GTHost | `48ms` | hosting |
| `169.197.141.213` | 🇺🇸 US | GTHost | `50ms` | hosting |
| `169.197.141.56` | 🇺🇸 US | GTHost | `52ms` | hosting |
| `15.204.73.189` | 🇺🇸 US | OVH SAS | `66ms` | hosting |
| `15.204.108.116` | 🇺🇸 US | OVH SAS | `71ms` | hosting |
| `38.128.66.160` | 🇺🇸 US | GTHost | `71ms` | hosting |
| `216.106.178.224` | 🇺🇸 US | GTHost | `75ms` | residential/business |
| `216.106.178.221` | 🇺🇸 US | GTHost | `76ms` | residential/business |
| `216.106.178.230` | 🇺🇸 US | GTHost | `76ms` | residential/business |
| `67.220.95.68` | 🇺🇸 US | GTHost | `81ms` | hosting |
| `216.106.178.235` | 🇺🇸 US | GTHost | `82ms` | residential/business |
| `173.232.182.116` | 🇺🇸 US | GTHost | `84ms` | hosting |
| `180.131.145.30` | 🇺🇸 US | OVH SAS | `84ms` | residential/business |
| `142.202.48.98` | 🇺🇸 US | GTHost | `85ms` | hosting |
| `162.251.60.11` | 🇺🇸 US | GTHost | `85ms` | hosting |
| `163.192.30.21` | 🇺🇸 US | Oracle Corporation | `86ms` | hosting |
| `38.64.138.103` | 🇺🇸 US | GTHost | `86ms` | residential/business |

## 🏠 Exit IP, Residential and AI

Country and reputation use the exit IP seen through each tunnel (not the server or CDN address).

| Metric | Value |
|---|---:|
| Exit IP lookups this run | `6 of 6` |
| Working configs with a known exit IP | `1098` |
| Residential exits | `26` |
| Datacenter exits | `211` |
| Flagged exits (proxy/VPN list/DNSBL) | `861` |
| Cached IPs in public datacenter / VPN range lists | `16579 / 2078` |
| Clean residential configs | `16 on 13 IPs` |
| AI checks this run | `64 (ok 55, blocked 8, unknown 1, tunnel failed 3, not reached 0)` |
| ai_ok configs | `58` |
| Strict tier (residential + range lists + clean + all AI probes + stable + risk check) | `0 on 0 IPs` |
| proxycheck.io risk lookups this run | `0` |
| Low ping list | `100` |
| Iran tier (estimated reachability) | `200 published of 985 eligible` |
| Fast tier (latency <= 250ms, stable) | `200 published of 1054 eligible` |
| Secure tier (verified TLS/Reality, no allowInsecure) | `200 published of 1602 eligible` |
| Clash profile validation | `validated with the real client binary, 26 config(s) dropped` |
| sing-box profile validation | `validated with the real client binary, 26 config(s) dropped` |
| Telegram MTProto proxies | `103 working of 450 tested (756 found)` |

## ☁️ Cloudflare Clean IPs

Scanned from GitHub's servers outside Iran: the best clean IP depends on your ISP, so test a few on your own connection.

| Metric | Value |
|---|---:|
| IPs sampled | `800` |
| Clean IPs kept | `20` |
| CDN-fronted base configs | `8` |
| Variants tested / working | `40 / 29` |
| Duration | `22s` |

## 📡 Telegram Channel Quality

| Channel | Enabled | Tested | Working | Ratio |
|---|---|---:|---:|---:|
| `ghalb_siya5` | yes | `10` | `9` | `90%` |
| `makbitvpn` | yes | `11` | `7` | `64%` |
| `v2raysaman` | yes | `148` | `93` | `63%` |
| `freeconfigw` | yes | `60` | `36` | `60%` |
| `v2ray_alpha` | yes | `446` | `197` | `44%` |
| `gang_connect` | yes | `126` | `52` | `41%` |
| `mtmvpn` | yes | `82` | `33` | `40%` |
| `v2all` | yes | `1493` | `532` | `36%` |
| `configx2ray` | yes | `281` | `100` | `36%` |
| `vpnhubng` | yes | `112` | `35` | `31%` |
| `cybrix_network` | yes | `81` | `25` | `31%` |
| `edtunnel` | yes | `4` | `1` | `25%` |
| `proxydotnet` | yes | `4` | `1` | `25%` |
| `v2ray313` | yes | `128` | `28` | `22%` |
| `vpn_ete` | yes | `135` | `26` | `19%` |
| `prrofile_purple` | yes | `252` | `44` | `17%` |
| `tuunnel_net` | yes | `24` | `3` | `12%` |
| `cybrix_official` | no | `0` | `0` | `0%` |
| `cybrixdev` | yes | `0` | `0` | `0%` |
| `daluoboji` | yes | `0` | `0` | `0%` |
| `freev2rays` | yes | `19` | `0` | `0%` |
| `ghalagyann` | yes | `0` | `0` | `0%` |
| `napsternetvirani` | yes | `3` | `0` | `0%` |
| `nimoproxy` | yes | `0` | `0` | `0%` |
| `v2puls` | yes | `0` | `0` | `0%` |
| `v2rayconfigamir` | no | `0` | `0` | `0%` |
| `vynx_vpn` | yes | `0` | `0` | `0%` |
| `webproxy` | yes | `0` | `0` | `0%` |
