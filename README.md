# Unraid templates (joshsalvi)

Community Applications templates for [Chirp](https://ourchirp.com) and [judyrecords-ui](https://github.com/joshsalvi/judyrecords-ui).

| Template | Needed? |
|---|---|
| `templates/chirp.xml` | Yes: the Chirp server and web app (port 8768) |
| `templates/chirp-headscale.xml` | Only for stations away from home |
| `templates/chirp-caddy.xml` | Only with Chirp-Headscale: public HTTPS for it |
| `templates/judyrecords-ui.xml` | Separate app: unofficial web UI for the judyrecords court-records API (port 8686) |

Images: `joshsalvi/chirp`, `joshsalvi/chirp-headscale`, `joshsalvi/chirp-caddy` on Docker Hub.
Image: `joshsalvi/judyrecords-ui` on Docker Hub (source: github.com/joshsalvi/judyrecords-ui).
Full instructions: `docs/PUBLISHING_DOCKER_UNRAID.md` in the Chirp repository.

## License

MIT (see LICENSE). It covers the templates and metadata in this repository only, not the software or the container images they refer to.
