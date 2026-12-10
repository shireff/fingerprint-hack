# ZkTeco password reset

Recovers the admin login of a ZkTeco attendance terminal from the time it shows on
screen. The terminal derives its reset code from that clock, so the code is
`(9999 - shown_time) ** 2` and the login is `8888` with that number as the password.

```
python3 main.py
```

Type the time from the device screen, press Calculate, and use the code it prints.

`att2000.mdb` / `attBackup.mdb` are sample attendance databases from the same device
family, kept for reference only; the script does not read them.
