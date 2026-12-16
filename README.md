# Unraid templates (joshsalvi)

Community Applications templates for [Chirp](https://ourchirp.com), [judyrecords-ui](https://github.com/joshsalvi/judyrecords-ui), [sec-suite](https://github.com/joshsalvi/sec-suite) and [unraid-ops](https://github.com/joshsalvi/unraid-ops).

| Template | Needed? |
|---|---|
| `templates/chirp.xml` | Yes: the Chirp server and web app (port 8768) |
| `templates/chirp-headscale.xml` | Only for stations away from home |
| `templates/chirp-caddy.xml` | Only with Chirp-Headscale: public HTTPS for it |
| `templates/judyrecords-ui.xml` | Separate app: unofficial web UI for the judyrecords court-records API (port 8686) |
| `templates/unraid-ops.xml` | Separate app: read-only Unraid health monitor with dashboard (port 8484) |
| `templates/sec-suite.xml` | Separate app: installer for the sec-suite security stack (Compose Manager required; status page on 8471) |

Images: `joshsalvi/chirp`, `joshsalvi/chirp-headscale`, `joshsalvi/chirp-caddy` on Docker Hub.
Image: `joshsalvi/judyrecords-ui` on Docker Hub (source: github.com/joshsalvi/judyrecords-ui).
Image: `joshsalvi/sec-suite` on Docker Hub (source: github.com/joshsalvi/sec-suite).
Image: `joshsalvi/unraid-ops` on Docker Hub (source: github.com/joshsalvi/unraid-ops).
Full instructions: `docs/PUBLISHING_DOCKER_UNRAID.md` in the Chirp repository.

## License

MIT (see LICENSE). It covers the templates and metadata in this repository only, not the software or the container images they refer to.
