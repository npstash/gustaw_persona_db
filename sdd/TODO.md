# TODO — Persona DB

Open work and open issues. Check an item when its work is committed. The steps are the steps of [ADR-20261115-service_split](https://github.com/npstash/voice_code/blob/main/sdd/adr/ADR-20261115-service_split.md) of voice_code.

## Step 9: service

- [ ] 8a. Design of the inside: components, file formats, technology of the web page (DESIGN, sections 5, 8, 11). This needs decisions first.
- [ ] 8b. HTTP API and the file storage (DESIGN, sections 6.1, 8).
- [ ] 8c. Review web page (DESIGN, section 6.1.2).
- [ ] 8d. `compose.yaml` and `update.sh` (DESIGN, section 9).

## Open issues

The open issues are in [DESIGN.md](DESIGN.md), section 11.

## Tests of dependencies that are not direct

- Find each test of this project that tests a dependency that is not direct. Remove it. A project tests only its own code and its direct dependencies.
