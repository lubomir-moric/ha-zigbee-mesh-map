# Security Policy

## Supported versions

Only the latest release of Zigbee Mesh Map Card receives security fixes.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.
Use GitHub's private reporting: **Security → Report a vulnerability** on
<https://github.com/lubomir-moric/ha-zigbee-mesh-map/security/advisories/new>.

You can expect an initial response within a few days.

## Supply chain

The release file `ha-zigbee-mesh-map.js` is a self-contained bundle. Its only
dependencies (d3 modules) are pinned in `package-lock.json`, built with esbuild
from `src/`, and make no network requests at load time.
