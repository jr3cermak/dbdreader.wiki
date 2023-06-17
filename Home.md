Welcome to the dbdreader wiki!

NOTE: This is a fork of https://github.com/smerckel/dbdreader.

How to use `dbdreader` and `pandas` to replace the slocum `dba_merge` linux binary.

```python
import dbdreader
import os
import pandas as pd

# Invoke dbdreader on sbd file
    sbdf = "%s%s" % (os.path.join("binary", bn), ".sbd")
    sbd = dbdreader.DBD(sbdf, cacheDir=cache_dir, skip_initial_line=False)

    # Invoke dbdreader on tbd file
    tbdf = "%s%s" % (os.path.join("binary", bn), ".tbd")
    tbd = dbdreader.DBD(tbdf, cacheDir=cache_dir, skip_initial_line=False)

    # Simulate: dba_merge

    sbd_data = pd.DataFrame()
    for col in sbd.parameterNames:
        tm, data = sbd.get(col, return_nans=True, decimalLatLon=False)
        sbd_data[col] = data

    sbd_data = sbd_data.set_index('m_present_time')
    sbd.close()

    tbd_data = pd.DataFrame()
    for col in tbd.parameterNames:
        tm, data = tbd.get(col, return_nans=True, decimalLatLon=False)
        tbd_data[col] = data
        if col == 'sci_m_present_time':
            # Create a duplicate column for merging
            tbd_data['m_present_time'] = data

    tbd_data = tbd_data.set_index('m_present_time')
    tbd.close()

    dbd_data = pd.merge(sbd_data, tbd_data, on=['m_present_time'], how='outer', sort=True)
    dbd_data = dbd_data.reset_index()

    # dbd_data now contains a data frame equivalent to the converted ascii as obtained via dba_merge

```

Equivalent to:

```
toasc="/slocum/bin/dbd2asc"
merge="/slocum/bin/dba_merge"
cnfig="config"
bndir="binary"

${toasc} -o -c ${cnfig} ${bndir}/unit_507-2022-078-0-0.sbd > ascii/0-0-sbd.dba
${toasc} -o -c ${cnfig} ${bndir}/unit_507-2022-078-0-0.tbd > ascii/0-0-tbd.dba
${merge} ascii/0-0-sbd.dba ascii/0-0-tbd.dba > ascii/unit_507_2022_078_0_0_sbd.dat
```