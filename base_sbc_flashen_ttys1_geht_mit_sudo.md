[[Backup Server (BaSe)]]

```python
import sys, os

path_to_module = os.path.dirname(os.path.dirname(os.path.abspath(file)))
sys.path.append(path_to_module)

from base.common.utils import run_external_command_as_generator_2
from base.sbc_interface.sbc_updater import *

def test_sbc_flashing_via_subprocess():
SBCU = SBC_Updater()

sbc_fw_filename = SBCU._get_filename_of_newest_hex_file()
print(sbc_fw_filename)
sbc_flash_command = ['su','-','max','-c','pyupdi.py -d tiny816 -c /dev/ttyS1 -f {}'.format(sbc_fw_filename)]
0. sbc_flash_command = ['pyupdi.py','-d','tiny816','-c','/dev/ttyS1','-f',sbc_fw_filename]
outcome = run_external_command_as_generator_2(sbc_flash_command)
for line in outcome:
print(line)

if name == "main":
test_sbc_flashing_via_subprocess()
```