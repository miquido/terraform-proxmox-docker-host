## [1.3.1](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.3.0...v1.3.1) (2026-12-01)


### Bug Fixes

* **deps:** update terraform github.com/miquido/terraform-docker-host to v2.5.0 ([f58b797](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/f58b79731cdc982e461264e09f26f0b7d1a4e862))

# [1.3.0](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.2.2...v1.3.0) (2026-11-26)


### Features

* autoheal service on by default (still opt-in per container) ([cad2b44](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/cad2b44d27ca9b78426e3c28dafbbf74e22fb60d))

## [1.2.2](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.2.1...v1.2.2) (2026-11-26)


### Bug Fixes

* docker-compose-runner v1.5.0 by default (rolls a failed deploy back to the last good one) ([88ffccc](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/88ffccc00b6a0c365c397b0b38ba8c10fb69ed61))

## [1.2.1](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.2.0...v1.2.1) (2026-11-16)


### Bug Fixes

* bump terraform-docker-host to v2.2.2 ([4f28ddd](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/4f28ddd38cfd30b480be439203347295a206319f))

# [1.2.0](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.1.1...v1.2.0) (2026-11-06)


### Bug Fixes

* also ignore cloud-init snippet content changes on existing hosts ([9faedf7](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/9faedf73294bf14b31d74dbb965c2c31af136e93))


### Features

* enable_autoheal, and stop cloud-init changes from replacing a running VM ([df881eb](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/df881eba9cf31f3034d724f8c0608fabc5ef6240))

## [1.1.1](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.1.0...v1.1.1) (2026-11-02)


### Bug Fixes

* bump cloudflared to 2026.10.7 ([405002e](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/405002e5682881b2d32ebbe36a0281b0a9a48ef0))

# [1.1.0](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.0.1...v1.1.0) (2026-10-12)


### Features

* image_file_name and roles_anywhere_key_gid, a complete example, docker-host 2.1.0 ([80b185f](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/80b185fdcd82a1f7212cf2fd454601038fc3cb12))

## [1.0.1](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/compare/v1.0.0...v1.0.1) (2026-10-08)


### Bug Fixes

* make DNS-01 via IAM Roles Anywhere actually work (AWS_CONFIG_FILE and AWS_REGION) ([658006a](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/658006a3a663eedfb95338737c36f67877d3934a))

# 1.0.0 (2026-10-07)


### Bug Fixes

* review follow-ups — NAS restore/backup race, registry auth, narrower chown, pinned versions ([15359b3](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/15359b39ab6bf59b2ee8a90a7d704f169d960046))
* use docker-host v2.0.1 (fresh boots no longer abort in write_files) ([6781c12](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/6781c12a01d581a77873029ded855d100c2843bf))


### Features

* initial release — Proxmox docker host built on terraform-docker-host v2 ([7a2823c](https://gitlab.miquido.com/miquido/terraform/proxmox-docker-host/commit/7a2823cee4a31b75e65b43c654966fdcfaa71cae))
