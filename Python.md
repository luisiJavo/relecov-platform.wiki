> ## pip
#### install packages
#### install relecov-tools
 > from test repository
>>1º install manually the next depencencies:
paramiko
click
questionary
ena-upload-cli
yaml

>>2º execute the next command
```pip install -i https://test.pypi.org/simple/ relecov-tools ```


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