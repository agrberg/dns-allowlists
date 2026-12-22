# dns-allowlists

Small per-service DNS allowlists for people who run an aggressive blocklist and still need a specific service to work.

A broad list such as Hagezi Pro blocks whole vendor domains because they carry telemetry. That is the right default, until you need to sign in to one of those vendors. Each file here lists only the hostnames one service needs for its logged-in web interface, and leaves the telemetry and browser-agent hosts blocked.

## Lists

| File | Service | Verified against |
|---|---|---|
| [`lists/clarity.txt`](lists/clarity.txt) | Microsoft Clarity dashboard | Hagezi Pro, OpenWrt Adblock Fast and adblock 4.5.11 |
| [`lists/newrelic.txt`](lists/newrelic.txt) | New Relic web UI (US region) | Hagezi Pro, OpenWrt adblock 4.5.9 and 4.5.11, Adblock Fast |

## Blocklists

Files in `blocklists/` do the opposite of the files in `lists/`. They hold extra hosts to block on top of a broad blocklist. Add them to your blocker's custom blocklist, for example **Blocked Domains** on the AdBlock-Fast page in LuCI. Do not load them as an allowlist.

| File | Contents |
|---|---|
| [`blocklists/extra-ad-hosts.txt`](blocklists/extra-ad-hosts.txt) | Five ad and tracking hosts |

## Format

- One domain per line.
- Lines that start with `#` are comments. Everything after the first whitespace on a line is ignored.
- Each file starts with a comment header: what it unlocks, the date and setup it was verified against, what is left out on purpose, and what was not tested.

## Using a list

Copy the entries into your resolver's allowlist.

- **OpenWrt adblock 4.5.11 or later:** add the raw URL of a list to the `adb_allowurl` list in `/etc/config/adblock`, for example `https://raw.githubusercontent.com/agrberg/dns-allowlists/main/lists/clarity.txt`, then run `/etc/init.d/adblock restart`. adblock downloads the list at each load. The load fails with `preparation of '<feed>' failed, rc: 2` when `/usr/bin/sort` is the BusyBox applet, because adblock passes GNU `sort` options. Install `coreutils-sort` and point `/usr/bin/sort` to `/usr/libexec/sort-coreutils`.
- **OpenWrt adblock 4.5.9:** append the entries to `/etc/adblock/adblock.allowlist`, then reload adblock. This version reads only this local file. With `tld` enabled, an allowlisted domain also covers its subdomains, and an entry can be allowed even when its parent domain is blocked.
- **OpenWrt Adblock Fast:** it does not read `/etc/adblock/adblock.allowlist`. Add the raw URL of a list as a file URL with the action `allow`, which is an `adblock-fast.@file_url` section in `/etc/config/adblock-fast`. Adblock Fast downloads the list at each refresh. You can also add single entries under **Allowed Domains** on the AdBlock-Fast page in LuCI, or run `/etc/init.d/adblock-fast allow <domain>` for each one. An allowed domain is removed from the combined blocklist together with its subdomains, and the change persists across list refreshes.
- **Other resolvers:** check whether your allowlist entries match subdomains. Some tools match the exact name only.

After adding a list, confirm that the service works and that the hosts you left out are still blocked.

## Adding a service

1. Open the service with your blocklist active and note the hostnames that fail to load, using your browser's developer tools.
2. Allow them one at a time, and prefer specific hostnames over a whole parent domain.
3. Check that the telemetry hosts you did not allow are still blocked.
4. Add `lists/<service>.txt` with the comment header described above, then open a pull request.

## License

[CC0 1.0](LICENSE). Copy, adapt and redistribute the lists freely.
