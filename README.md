# Runestone for Hako / Mihomo

Routing-only post-merge override for **Hako + Mihomo/Clash**.

Runestone keeps the incoming network layer intact and rebuilds only:

- `proxy-groups`
- `rule-providers`
- `rules`

## v2 policy model

### Core

- `Proxy` — normal proxy-region selector
- `Final` — dedicated catch-all group used by `MATCH`

### Regions

- `CN` — mainland China + Hong Kong + Taiwan nodes
- `US`
- `JP`
- `SG`
- `Other`

A region with 2+ nodes uses `url-test`; a one-node region becomes a one-member `select`.

There is no separate Global-Auto, Global-Fallback, All-Nodes or PROXY-Gate group.

### Apple Push

`*.push.apple.com` is routed independently:

```text
Apple Push
├── DIRECT
├── Proxy
├── APNs-Fallback
├── CN
├── US
├── JP
├── SG
└── Other
```

Apple Push also lists each available region for direct selection. `APNs-Fallback` checks
`CN -> US -> JP -> SG -> Other -> DIRECT` in order and uses Mihomo `fallback`.

### Services

- Apple
- Apple AI
- Google
- Microsoft
- OpenAI
- Anthropic
- GitHub
- Telegram
- X
- Cloudflare
- Amazon
- TikTok
- Disney+
- Spotify
- Meta
- Emby
- YouTube
- Netflix
- HBO
- PrimeVideo
- Bahamut
- BiliIntl
- Steam

Gemini stays inside the Google policy rather than creating another visible group.
Apple Intelligence, Siri and Private Relay traffic use the separate Apple AI
group; non-China AI chat domains not matched by a named service fall back to
`Proxy`.

## Rules

Most service rules use MRS files from MetaCubeX/meta-rules-dat.

Emby keeps a supplementary rule hosted in this repository to match self-hosted
domains containing `emby`:

`rules/emby.yaml`

CN direct routing uses `geosite:geolocation-cn` rather than the much broader
`geosite:cn`, which contains foreign-owned domains such as `blackberry.com` and
`byte-test.com`. STUN endpoints use `geosite:category-stun`. Domains outside
`geolocation-cn` are classified by their resolved IP: HK and TW are direct, and
`RS_CNIP` resolves the destination so the real IP can match.

Important ordering guarantees:

- Apple Push before Apple
- Apple AI exceptions and Apple Intelligence before general Apple
- YouTube before Google
- PrimeVideo before Amazon
- STUN, BiliIntl, leftover Bilibili domains and generic AI chat before the CN geolocation fallback
- Named AI services before the generic AI chat fallback
- CN geolocation before CN IP matching, then `MATCH,Final`

## Icons

Visible groups use PNG icons generated proportionally from the SVG source files in this repository and delivered through GitHub raw. Apple AI and Microsoft use 288×288 PNGs at twice the standard 144×144 resolution; the other icons remain 144×144:

`assets/icons/png/`

Notable functional icons:

- Proxy: Lucide `waypoints.svg`
- Final: Lucide `fish-symbol.svg`
- Apple Push: Lucide `bell-ring.svg`
- APNs-Fallback: Lucide `refresh-cw.svg`
- Apple AI: Apple Intelligence icon from Apple Newsroom
- Microsoft: transparent four-color Microsoft mark
- Other: Lucide `globe.svg`

Region flags use flag-icons. Brand SVGs primarily come from Dashboard Icons, with Anthropic from Simple Icons and Bahamut from the approved SVG source. SVG source files remain in `assets/icons/`; PNG files are generated into `assets/icons/png/`. See `assets/icons/README.md`.

## Hako usage

Use the post-merge script:

```text
https://raw.githubusercontent.com/lxy-l/runestone-hako/main/JS/Runestone.js
```

## Clash Verge Rev usage

Use the Clash Verge Rev compatible script in the target subscription's **Extended Script**:

```text
https://raw.githubusercontent.com/lxy-l/runestone-hako/main/JS/Runestone.ClashVerge.js
```

It provides the same groups, rules, rule-providers, icons and reference checks as `JS/Runestone.js`, including the Apple IP rule set.

The post-merge scripts leave the incoming `dns` section unchanged. The two
standalone Mihomo templates split DNS by domain: CN and private names use local
resolvers, while other names use Cloudflare DoH through the proxy rules. The
client still needs to capture system DNS; applications that use their own DoH
can bypass Mihomo's DNS listener.

Node sources are handled in two ways:

- Inline `proxies` are bucketed by name in JavaScript.
- `proxy-providers` are matched with Mihomo `filter` / `exclude-filter`, because the script cannot read remote node lists.

Both can coexist. A region group keeps its inline members and adds provider members, so provider nodes do not disappear when a profile also ships inline nodes. Provider filters follow the same first-match-wins order as inline bucketing (`CN -> US -> JP -> SG -> Other`), so a node tagged for several regions lands in exactly one group. Custom `DIRECT` rules from the incoming profile are preserved ahead of the generated rules, and a config with neither `proxies` nor `proxy-providers` is returned unchanged.

For an immutable pin, use a commit SHA instead of `main`, for example:

```text
https://raw.githubusercontent.com/lxy-l/runestone-hako/0a4a69023d384e47969f87fb6908456bf7f9f0b2/JS/Runestone.js
```

## Security

Never commit real subscription URLs, tokens, UUID credentials, private keys, controller secrets or private logs.

## Test

```bash
npm test
npm run check
```

## Version

The `sync-version` GitHub Actions workflow updates the version after pushes to
`main`, using the latest source commit time converted to Asia/Shanghai. It
synchronizes `package.json`, both script headers, and the README's immutable
commit URL, then creates a bot commit. Run `npm run version:auto` to update it
manually using the current time and current commit SHA.

## References

- https://clash.md/zh/guide/config/best-practice
- https://clash.md/zh/guide/config/
- https://github.com/MetaCubeX/meta-rules-dat

## License

MIT
