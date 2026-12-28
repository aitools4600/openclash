<a href="https://openclash.app"><img src="https://openclash.app/favicon.ico" width="96" alt="OpenClash"></a>

# OpenClash — Clash Proxy Management for OpenWrt Routers

>   OpenClash  : install the LuCI plugin on OpenWrt/iStoreOS, add a Clash YAML config, and route your whole network.

**Website:** [openclash.app](https://openclash.app)

## What is OpenClash?

OpenClash brings Clash-powered proxy routing to OpenWrt and iStoreOS firmware through a LuCI web dashboard. The plugin is not a proxy by itself: it downloads the Mihomo (Clash Meta) core, starts it as a service, and sets up firewall and DNS so traffic from your network reaches it. You bring your own server or subscription in Clash format — proxy servers are not included. It is free and MIT-licensed, from the vernesong/OpenClash project on GitHub.

## Key features

- Transparent network-wide routing: phones, TVs and consoles need no app
- LuCI dashboard: switch nodes, view logs, monitor live traffic
- YAML configuration: upload Clash configs or paste node definitions
- Rule-based policies: chosen domains/countries/IP ranges via proxy, rest direct
- Meta and Smart core options, updated from the web page
- Scheduled subscription/config refresh
- Runs as an OpenWrt service with autostart and watchdog

## How to get started

1. Check your firmware: OpenWrt 24.10 and older needs the .ipk package, 25.12 and newer the .apk. Replace dnsmasq with dnsmasq-full.
2. Install dependencies, then the luci-app-openclash package via LuCI Software page or SSH.
3. Download the Mihomo core build that matches your router CPU.
4. Upload a Clash YAML file or paste your subscription link; OpenClash checks the syntax.
5. Start the service from the Overviews page and open the dashboard (port 9090) to confirm connections appear.

## FAQ

**Does OpenClash include proxy servers?**

No. It routes traffic; you bring your own server or subscription in Clash YAML format.

**Does it run on Windows or Android?**

No. It needs OpenWrt-class firmware (OpenWrt, ImmortalWrt, iStoreOS) with LuCI. The .apk file is an OpenWrt package, not an Android app.

**Which protocols are supported?**

Shadowsocks, ShadowsocksR, VMess, VLESS, Trojan, Snell, TUIC and Hysteria, via the Mihomo core.

**The core will not start — why?**

Usually the core build does not match your CPU, or ruby/ruby-yaml is missing. Check the log, back up your config before changes, and set a dashboard secret (it is empty by default).

## Website and updates

Step-by-step articles, comparisons and troubleshooting live on the website: **[https://openclash.app](https://openclash.app)**

## Notes

   .   with the OpenClash project. The package runs as root on your router — download only from the official GitHub releases and check local regulations.
