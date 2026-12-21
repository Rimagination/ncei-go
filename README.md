<p align="center">
  <img src="assets/readme/ncei-go.svg" alt="NCEI Go" width="116">
</p>

<div align="center">

# NCEI Go

**简体中文** · [English](./README.en.md)

**[打开气象站地图](https://Rimagination.github.io/ncei-go/)**，按站点和日期下载 NOAA NCEI 逐时、逐日、逐月或逐年气象数据。浏览器生成查询链接，CSV 由 NOAA 直接提供。

</div>

## 快速开始

先用一个站点和一个月的逐日记录试一遍。

1. 在右侧选择 **Daily**，搜索 `Beijing` 或站号，在地图上点选站点。
2. 设置一个月的起止日期，点击“下载数据 (CSV)”。浏览器会在新窗口中请求 NOAA 数据。
3. 查看 CSV 中的站号、站名、日期和缺测情况，确认后再扩展到其他站点。

## 多站点与多尺度

打开“批量多选”逐个点选站点，或按住 `Shift` 在地图上拖动框选。切换时间尺度会更新地图上的站点分布，请重新核对选择。

| 时间尺度 | 数据集 | 使用的站点索引 |
| --- | --- | --- |
| Hourly 逐时 | GHCN-Hourly，含 Synoptic 和 Airways | `isd-history.csv` |
| Daily 逐日 | GHCN-Daily | `ghcnd-stations.txt` |
| Monthly 逐月 | GSOM | `ghcnd-stations.txt` |
| Yearly 逐年 | GSOY | `ghcnd-stations.txt` |

例如，查询同一区域内多个站点的日降水量时，先用 Daily 框选，在文件中核对 `PRCP` 列。若要看逐时记录，请切换到 Hourly 后重新选站，不能假设两套索引中的站号一致。

## 下载内容与限制

请求使用公制单位。Daily 请求包含 `TMAX`、`TMIN`、`PRCP`、`TAVG`、`SNOW`、`SNWD` 和 `AWND`，实际返回取决于站点和时段的观测覆盖。地图上有站点不保证指定日期有完整记录。

## 本地使用

下载仓库后可打开 [`index.html`](index.html) 进行预览。完整站点选择建议使用 GitHub Pages 或静态服务器，并将 [逐日站点索引](ghcnd-stations.txt) 和 [逐时站点索引](isd-history.csv) 放在同一目录。若浏览器无法读取某套索引，页面会用内置城市示例代替，站点范围会缩小。

## 数据来源与引用

数据来自 [NOAA NCEI](https://www.ncei.noaa.gov/)，本工具不代存或加工观测数据。研究中请引用对应数据集。GHCN-Daily 参见 Menne 等（2012），GHCN-Hourly 参见 Menne 等（2023）。可在工具的 Citation 侧栏查看引文。

本项目仅供学术研究与教育使用。开发者不对数据准确性或 NOAA 服务可用性作保证。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fncei-go&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fncei-go&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fncei-go&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/ncei-go">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fncei-go&type=date&legend=top-left)
