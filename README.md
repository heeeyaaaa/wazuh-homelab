> [!IMPORTANT]
> **This repo has moved to [github.com/NameNotMine/wazuh-homelab](https://github.com/NameNotMine/wazuh-homelab).** I got locked out of this account (heeeyaaaa), so this copy is no longer updated. Blog: https://heeeyaaa.pages.dev

# Wazuh Homelab

Config files for setting up Wazuh monitoring on a personal Linux instance using Docker.

> 📖 Full setup guide: [heeeyaaaa.github.io/posts/wazuh-homelab](https://heeeyaaaa.github.io/posts/wazuh-homelab/)

## Prerequisites
- Arch Linux (or any systemd-based distro)
- Docker + docker-compose
- auditd
- yay (for Wazuh agent AUR package)
- Discord server with a webhook URL

## Usage
1. Clone this repo into your home directory
2. Edit `ossec.conf` — replace `CHANGE_ME_INDEXER_PASSWORD` with your indexer password
3. Edit `ossec.conf` — replace `YOUR-DISCORD-WEBHOOK-URL` with your webhook URL
4. Run the setup script:
```bash
   bash copy-configs.sh
```

## Files
| File                             | Description                                      |
| -------------------------------- | ------------------------------------------------ |
| `copy-configs.sh`                | Places all config files in the correct locations |
| `ossec.conf`                     | Wazuh manager config                             |
| `agent.conf`                     | Wazuh agent config                               |
| `local_rules.xml`                | Custom detection rules                           |
| `wazuh-command.rules`            | Auditd monitoring rules                          |
| `local_decoder.xml`              | Decoder for screencast-watch log events          |
| `dangerous-commands`             | Commands to watch for execution                  |
| `sca_detect_linux_keylogger.yml` | SCA keylogger detection policy                   |
| `custom-discord`                 | Discord integration wrapper                      |
| `custom-discord.py`              | Discord integration script                       |
| `screencast-watch.sh`            | Watches PipeWire for screen/window capture, logs events |
| `screencast-watch.service`       | Systemd user service running screencast-watch.sh |

## Note
The suppression rules in `local_rules.xml` are specific to my desktop setup. Review and adjust them for your system before use.
