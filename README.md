# log-watch (log-alert)

Live **email alerts** for security-relevant events on a Linux desktop or server: failed sudo and login attempts, account changes, new startup items, kernel modules, programs run from temp or download folders, and security services failing. The script is called `log-alert`. It follows the systemd journal and the audit log, batches events, and emails you within about a minute.

## Why this script exists

Daily log summaries like Logwatch are useful, but they tell you about yesterday. I wanted to know **right away** when something happened that I didn't do: a password changed, a new systemd unit or autostart entry appeared, a kernel module loaded, or a program ran from `/tmp`. Those are the footprints malware leaves when it settles in.

Existing tools were either heavy (a full SIEM or intrusion-detection suite) or noisy. This is one small bash script plus a few audit rules, with:

- **Only high-signal events**, chosen from a short list of patterns you can read and edit.
- **No email floods:** events are collected for 60 seconds and sent as one email, at most 6 emails an hour (held events are sent together later).
- **Easy silencing:** anything harmless on your system is filtered with a narrow regex in `ignore.conf`.

## What it alerts on

**From the journal** (`/etc/log-alert/patterns.conf`, one `LABEL | regex` per line):

| Alert | Example |
| --- | --- |
| sudo: wrong password / not allowed | Someone guessing your password |
| su: failed, login: wrong password, polkit: failed auth | Failed logins and privilege requests |
| account changed, password changed | `useradd`, `usermod`, `passwd`, … |
| SSH login / attempt | Accepted or failed SSH logins |
| kernel: untrusted module | Unsigned or out-of-tree kernel modules |
| security service failed | maldet, ClamAV, auditd, firewalld, ufw or log-alert itself stopped |
| crash of privileged program | sudo, su, passwd, polkit, sshd, gdm crashing (possible exploit attempt) |

**From the audit log:** every audit rule whose key starts with `la_` is emailed. The included rules:

| File | Key | Watches |
| --- | --- | --- |
| `50-log-alert.rules` | `la_identity` | `/etc/passwd`, `shadow`, `group`, `gshadow` |
| | `la_privilege` | sudoers, `sudoers.d`, `sshd_config`, `pam.d` |
| | `la_persistence` | `/etc/systemd/system`, cron folders, `/etc/xdg/autostart`, `/etc/profile.d`, `/etc/ld.so.preload` |
| | `la_user_persistence` | Your `~/.config/autostart`, `~/.config/systemd/user`, `~/.ssh`, `.bashrc`, `.bash_profile`, `.profile` |
| | `la_kmod`, `la_bpf` | Kernel modules and eBPF programs being loaded |
| `55-exec-tmp.rules` | `la_exec_tmp` | Any program **run** from `/tmp`, `/var/tmp`, `/dev/shm` or your `~/Downloads` |

`la_exec_tmp` is a behavior-based check: malware droppers almost always run their payload from a writable temp folder. You'll also get an alert when you run an AppImage or installer from Downloads, which is intended.

## Requirements

- Linux with **systemd** (written and tested on Arch Linux)
- **audit** (`auditd`): Arch `sudo pacman -S audit`, Debian/Ubuntu `sudo apt install auditd`. Optional but recommended; without it only journal patterns are checked.
- A **`mail` command** that works for root, e.g. **s-nail** with **msmtp** set up for your email provider. With Gmail you need an *app password*, not your normal password.
- bash, sed, coreutils, `ausearch` (part of audit)

## Setup

**1. Install the script, settings and service**

```bash
sudo install -Dm 755 log-alert /usr/local/sbin/log-alert
sudo install -Dm 644 config/alert.conf config/patterns.conf config/ignore.conf -t /etc/log-alert/
sudo install -Dm 644 systemd/log-alert.service /etc/systemd/system/log-alert.service
```

**2. Set your email address:** edit `/etc/log-alert/alert.conf` and set `EMAIL`.

**3. Install the audit rules, with your user name filled in**

```bash
for f in audit-rules/*.rules; do
  sed "s|/home/USERNAME|$HOME|g" "$f" | sudo tee "/etc/audit/rules.d/$(basename "$f")" >/dev/null
done
sudo systemctl enable --now auditd
sudo augenrules --load
sudo auditctl -l | grep -c ' la_'        # number of loaded la_ rules
```

`augenrules` may print `No rules` or `Old style watch rules are slower`; both are harmless.

**4. Test email, then start it**

```bash
sudo log-alert --test                         # sends a test email
sudo systemctl daemon-reload
sudo systemctl enable --now log-alert
journalctl -u log-alert -n 5                  # "watching journal and audit log, mailing …"
```

**5. Trigger a real alert** (a harmless program run from `/tmp`):

```bash
cp /usr/bin/true /tmp/la-test && /tmp/la-test; rm /tmp/la-test
```

An email titled `security alert: exec_tmp (1)` should arrive in about a minute.

## Usage

| Command | What it does |
| --- | --- |
| `sudo log-alert --test` | Send a test email |
| `sudo systemctl restart log-alert` | Reload after editing `patterns.conf` or `ignore.conf` |
| `journalctl -u log-alert` | The script's own log (start-up, mail failures) |
| `sudo ausearch -k la_exec_tmp -i --start week-ago` | Review what an audit key caught |
| `… --raw \| sudo DRY=1 log-alert --stdin` | Preview the email for past events without sending, e.g. `sudo ausearch -k la_exec_tmp --start recent --raw \| sudo DRY=1 log-alert --stdin` |

## Maintenance

- **First week: tune out harmless alerts.** When an alert is something your system does on its own, add a narrow regex for it to `/etc/log-alert/ignore.conf` and restart log-alert. Match the program and path, not just the key: `^AUDIT key=la_exec_tmp` alone would hide real attacks. Audit events are matched in this form:
  ```
  AUDIT key=la_xxx user=NAME exe=/path/to/program comm=NAME path=/changed/file
  ```
- **Adding alerts:** a new journal pattern is one `LABEL | regex` line in `patterns.conf`. A new audit watch is a rule in `/etc/audit/rules.d/` with a key starting `la_`, then `sudo augenrules --load`.
- **Changed your email password?** Many providers (Gmail included) cancel app passwords when you change your main password. Make a new app password and update your mail setup (e.g. `/etc/msmtprc`), or every alert silently stops arriving. `sudo log-alert --test` after any change.
- **Updating the script:** replace `/usr/local/sbin/log-alert` and restart the service; settings in `/etc/log-alert/` are kept.

## Troubleshooting

- **No emails:** run `sudo log-alert --test`, then check `journalctl -u log-alert` for `mail failed`. Test mail on its own: `echo test | sudo mail -s test you@example.com`.
- **Audit events never alert:** check the rules are loaded (`sudo auditctl -l | grep la_`) and that `/var/log/audit/audit.log` exists.
- **Lots of `la_exec_tmp` alerts** from one program (an installer, a game launcher): add an ignore line matching that program's `exe=` and path.
- **Alerts arrive late:** that's the batching (60 s) or the hourly email limit; both are in `alert.conf`.
- **Using AppArmor or SELinux?** They write their own audit records; log-alert only acts on `la_` keys and journal patterns, so they don't trigger alerts.

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/log-alert` | The script |
| `/etc/log-alert/alert.conf` | Email address and batching limits |
| `/etc/log-alert/patterns.conf` | Journal patterns that alert |
| `/etc/log-alert/ignore.conf` | Regexes for harmless events |
| `/etc/audit/rules.d/50-log-alert.rules`, `55-exec-tmp.rules` | Audit rules |
| `/etc/systemd/system/log-alert.service` | Runs it all the time |

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

GPL-3.0-or-later. See `LICENSE`.
