# NCEI Go

[简体中文](./README.md) · **English**

**[Open the station map](https://Rimagination.github.io/ncei-go/)** to download NOAA NCEI weather data by station and date. The browser builds a query for hourly, daily, monthly or yearly observations. NOAA serves the CSV directly.

## Quick start

Try one month of daily observations for a single station.

1. Choose **Daily** on the right. Search for `Beijing` or a station ID and click a station on the map.
2. Set the start and end dates and choose **下载数据 (CSV)**. The browser opens the NOAA request in a new window.
3. Check the station ID, name, dates and missing values in the CSV before expanding the selection.

## Multiple stations and time scales

Enable **批量多选** (Multi-select) to pick individual stations, or hold `Shift` and drag a rectangle on the map. Check your selection again after changing time scales because the station layer refreshes.

| Scale | Dataset | Station index |
| --- | --- | --- |
| Hourly | GHCN-Hourly, including Synoptic and Airways | `isd-history.csv` |
| Daily | GHCN-Daily | `ghcnd-stations.txt` |
| Monthly | GSOM | `ghcnd-stations.txt` |
| Yearly | GSOY | `ghcnd-stations.txt` |

For example, to compare daily precipitation across a region, select stations in Daily mode and inspect `PRCP` in the CSV. For hourly observations, switch to Hourly and select stations again. IDs can differ between the two indexes.

## Download contents and limits

Requests specify metric units. Daily queries request `TMAX`, `TMIN`, `PRCP`, `TAVG`, `SNOW`, `SNWD` and `AWND`. A station on the map may have incomplete coverage for the selected dates and variables.

## Local use

Download the repository and open [`index.html`](index.html) for a preview. For the full station list, use GitHub Pages or a static web server. Keep the [daily index](ghcnd-stations.txt) and [hourly index](isd-history.csv) beside the page. When the browser cannot load an index, the site falls back to a smaller sample of cities.

## Data sources and citation

Observations come directly from [NOAA NCEI](https://www.ncei.noaa.gov/). This app does not store or process them. Cite the dataset you use. See Menne et al. (2012) for GHCN-Daily and Menne et al. (2023) for GHCN-Hourly. The Citation sidebar provides the references.

For research and education only. The developer makes no guarantee about data accuracy or NOAA service availability.
