---
up: 
---

```bash
max@base:~/test$ python3 test007_run_external_command.py
/home/maxi/base/sbc_interface/sbc_fw_uploads/AtTiny816_Blink2.hex
Device info: {'family': 'tinyAVR', 'nvm': 'P:0', 'ocd': 'D:0', 'osc': '3', 'device_id': '1E9321', 'device_rev': '0.1'}

Programming successful

max@base:~/test$ sudo python3 test007_run_external_command.py
/home/maxi/base/sbc_interface/sbc_fw_uploads/AtTiny816_Blink2.hex
Traceback (most recent call last):

File "/usr/local/bin/pyupdi.py", line 4, in <module>

import('pkg_resources').run_script('pyupdi==0.0.0', 'pyupdi.py')

File "/home/maxi/.local/lib/python3.6/site-packages/pkg_resources/init.py", line 666, in run_script

self.require(requires)[0].run_script(script_name, ns)

File "/home/maxi/.local/lib/python3.6/site-packages/pkg_resources/init.py", line 1453, in run_script

.format(**locals()),

pkg_resources.ResolutionError: Script 'scripts/pyupdi.py' not found in metadata at '/home/maxi/.local/lib/python3.6/site-packages/pyupdi-0.0.0-py3.6.egg-info'
```