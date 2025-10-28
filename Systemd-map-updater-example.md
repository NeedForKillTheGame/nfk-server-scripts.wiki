nfk-maps.service:
```bash
[Unit]
Description=Service for updating nfk maps from git repository
After=network-online.target

[Service]
Restart=on-failure
Type=oneshot
WorkingDirectory=/opt/nfk-maps
ExecStart=/usr/bin/git pull
```
nfk-maps.timer:
```bash
[Unit]
Description=Timer for updating nfk maps from git repository

[Timer]
OnCalendar=*:0/5
Persistent=true

[Install]
WantedBy=timers.target
```