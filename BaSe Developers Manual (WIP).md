[[Backup Server (BaSe)]]

connect over ssh
```shell
ssh base@ip-address
```

## start the base-application
```shell
cd base-bcu
python3 base
```
Caution: the base-application will either try to perform a backup or shutdown after a while. 
- to prevent a shutdown, you need to edit the `shutdown_delay_minutes` key in `base-bcu/base/config/schedule_config.json`. Set it to 600 or something.
- to prevent a backup you need to edit `base-bcu/base/config/schedule_backup.json` to some point of time that's far enough ahead. Don't set it to earlier the same day, because then BaSe will thing it's overdue and start right away.

### Manual control over hardware
```shell
cd base-bcu
python3 utils/control_hardware.py --help
Usage: control_hardware.py [OPTIONS]

Options:
  -D, --dock               dock backup hdd
  -d, --undock             undock backup hdd
  -P, --power              power backup hdd
  -p, --unpower            unpower backup hdd
  -M, --mount              power backup hdd
  -m, --unmount            unpower backup hdd
  -S, --open_sbu_channel   set communication path to communication (not
                           programming) and enable BCU to receive messages
  -s, --close_sbu_channel  set communication path to programming and disable
                           BCU to receive messages
  --help                   Show this message and exit.
```
for example:
- `python3 utils/control_hardware.py -DPM`  dock hdd, power hdd and mount it
- `python3 utils/control_hardware.py -mpd`  reverse

## Troubleshooting

### logs directory missing
Observation:
```
FileNotFoundError: [Errno 2] No such file or directory: '/home/base/base-bcu/base/log/2022-12-15_20-13-21.log'
```
Remedy:
```shell
mkdir -p ~/base-bcu/base/log
```

### Connection between Webapp and BaSe cannot be established
Observation:
- Webapp shows a red "Keine Verbindung zu BaSe" in the top right corner
Remedy:
- go to the directory `base-webapp/webapp/static/js/global_layout.js` and type in the correct IP Address of BaSe in line 1 or 2
- maybe you also need to go to `base-webapp/webapp/templates/settings.html` and remove the following script block around line 15
```html
<script>  
    BASE_ADDRESS = "ws://{{base_address}}:8453";  
    console.log("received BaSe IP address: {{base_address}}");  
</script>
```