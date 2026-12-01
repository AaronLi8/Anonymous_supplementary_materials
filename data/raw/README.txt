This directory is intentionally empty.

src/00_download.py downloads the monthly NYC TLC yellow-taxi parquet files
into this folder (about 1 GB for the 15 months used in the paper). They are
public data and are not redistributed here.

If the download is blocked by your network, 00_download.py writes URLS.txt
here listing every file it wanted, so you can fetch them another way and
drop them in this folder.

The taxi-zone shapefile also belongs here, under data/raw/taxi_zones/ --
see the "Getting the data" section of the top-level README.md.
