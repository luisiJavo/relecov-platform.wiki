> ## Error console
```
pip install rich
```
```
import rich
```
```
stderr = rich.console.Console(
    stderr=True,
    style="dim",
    highlight=False,
    force_terminal=relecov_tools.utils.rich_force_colors(),
)
```
```
 stderr.print("[red]Incorrect Format, fields don't have the same order")
 sys.exit(1)

```


> ## pip
#### install packages
#### install relecov-tools
 > from test repository
>>1º install manually the next depencencies:
* paramiko==2.11.0
* click
* questionary
* ena-upload-cli
* yaml (pip install pyyaml)
* requests==2.27.1
* rich>=10.0.0

>>2º execute the next command
```pip install -i https://test.pypi.org/simple/ relecov-tools ```
>>>ERROR uninstalling paramiko 2.6.0
```
PermissionError: [Errno 13] Permission denied: 'hostkeys.py'
PermissionError: [Errno 13] Permission denied: '/usr/lib/python3/dist-packages/paramiko' -> '/tmp/pip-uninstall-bhm8hv9k'
```
Solution:
 delete manually 2 files: paramiko and paramiko-egg from '/usr/lib/python3/dist-packages/paramiko'.using the next command: 
```
sudo rm -rf paramiko-2.6.0.egg-info/
sudo rm -rf paramiko
```
>>>>ERROR: django-plotly-dash 1.6.6 has requirement dash<1.21.0,>=1.11, but you'll have dash 2.3.1 which is incompatible.
>>>>ERROR: Could not find a version that satisfies the requirement requests==2.27.1 (from relecov-tools) (from versions: 2.5.4.1)
>>>>ERROR: No matching distribution found for requests==2.27.1 (from relecov-tools)

#### list installed packages
#### uninstall packages
```

> ## Read excel file with xlrd
```
"""
    # read excel file xlrd example
    book = xlrd.open_workbook(
        "documents/metadata/2022_05_08/METADATA_LAB_RESPIRATORIOS_V2.xlsx"
    )
    print("The number of worksheets is {0}".format(book.nsheets))
    print("Worksheet name(s): {0}".format(book.sheet_names()))
    sh = book.sheet_by_index(1)
    print("{0} {1} {2}".format(sh.name, sh.nrows, sh.ncols))
    print("Cell D30 is {0}".format(sh.cell_value(rowx=29, colx=3)))
    # for rx in range(sh.nrows):
    #    print(type(sh.row(rx)))
    print(type(sh.row(0)))
    print(sh.row(0))
    sample_recorded["Process"] = "File Upload"
    """

```

> ##  **Text Format**
#### text.format() 
```
text = "record = {}(lineage = 'linage.bueno',)record.save()"
        text.format(table_name)
```

> ## **Formating Dates** 
#### Converting string into to datetime
```
from datetime import datetime
 received_date = "2022-07-21 14:38:36.408"
date_object = datetime.strptime(received_date, "%Y-%m-%d %H:%M:%S.%f")


```
