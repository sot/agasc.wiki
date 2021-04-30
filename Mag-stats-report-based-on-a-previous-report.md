I am writing this for future reference until a better place is found.

This week, there were some mysterious errors in the [the weekly report](https://cxc.cfa.harvard.edu/mta/ASPECT/agasc/supplement_reports/weekly/2021:116/index-old.html) (mysterious because I don't know where they happened, why they happend, and the process works fine, so it might have to do with files not available in the file system). After re-running, the report did not include the stars that had failed before, so I had to produce [a new report](https://cxc.cfa.harvard.edu/mta/ASPECT/agasc/supplement_reports/weekly/2021:116).

This is what I did:
```python
from pathlib import Path
import pickle
from agasc.supplement.magnitudes import star_obs_catalogs, mag_estimate_report as msr

star_obs_catalogs.load()

output_dir = Path('/proj/sot/ska/data/agasc/rc')
report_dir = Path('/proj/sot/ska/data/agasc/rc/supplement_reports/weekly/2021:116')

with open('/proj/sot/ska/www/ASPECT/agasc/supplement_reports/weekly/latest/old/report_data_2021:116.pkl', 'rb') as fh:
    report_data = pickle.load(fh)
    report_data['args']['sections'] += [{'id': 'previous_fails', 'title': 'Previous Failures', 'stars': [s['agasc_id'] for s in report_data['args']['fails']]}]
    report_data['args']['fails'] = []

report = msr.MagEstimateReport(
                agasc_stats=output_dir / 'mag_stats_agasc.fits',
                obs_stats=output_dir / 'mag_stats_obsid.fits',
                directory=report_dir
            )
report.multi_star_html(**report_data['args'])
```

This creates a report just like the previous one, but now there is a new section with title "Previous Failures", which contains a table with the stars that failed previously. The one detail is that this table does not include the changes in mag_aca from the previous version.