Keemei currently supports [QIIME's](http://qiime.org/) metadata mapping file format. Support will be added in the future for additional metadata file formats used in bioinformatics (e.g., formats defined by [Qiita](https://github.com/biocore/qiita), [SourceTracker](http://sourceforge.net/projects/sourcetracker/), and [MG-RAST](https://metagenomics.anl.gov/)).

# QIIME mapping file format (versions 0.92 - 1.9.x)

Keemei's validation rules are based on QIIME's [metadata mapping file format description](http://qiime.org/documentation/file_formats.html#metadata-mapping-files). It provides validation similar to QIIME's `check_id_map.py`/[`validate_mapping_file.py`](http://qiime.org/scripts/validate_mapping_file.html) command-line scripts. QIIME's [`load_remote_mapping_file.py`](http://qiime.org/scripts/load_remote_mapping_file.html) script can be used to load Google Sheets that have been validated by Keemei.

# More soon!