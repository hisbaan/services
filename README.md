# Services

This repo contains my docker compose files for the various services I host on my homelab

| Service               | Description                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| ant-archive-storage   | backup server for [typesofants.org](https://github.com/kaspar-p/types-of-ants)    |
| arr                   | \*arr stack                                                                       |
| auth                  | self-made IdP. See [hisbaan/auth](https://github.com/hisbaan/auth)                |
| bookorbit             | ebook management and syncing                                                      |
| caddy-lan             | LAN only reverse proxy                                                            |
| caddy-public          | public reverse proxy                                                              |
| coredns               | dns server mostly used for split-horizon/hairpinning                              |
| forgejo               | git server/web interface                                                          |
| gopodder              | gpodder sync compatible api                                                       |
| ha-location           | a discord bot to pull my location from home home assistant                        |
| home-assistant        | personal home automation suite                                                    |
| jellyfin              | media server                                                                      |
| loupe                 | self-made code review tool. See [hisbaan/loupe](https://github.com/hisbaan/loupe) |
| miniflux              | rss feed manager                                                                  |
| nextcloud             | personal cloud storage and suite                                                  |
| opencloud             | personal cloud storage and suite                                                  |
| supabase-inactive-fix | keep Supabase databases alive without traffic                                     |
| wallabag              | self-hosted read-it-later app                                                     |
| wg-easy               | wireguard VPN and management UI                                                   |
| zigbee2mqtt           | zigbee bridge with MQTT integration                                               |
