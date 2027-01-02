# 2025 Tea Plantations Study | Yunnan, China

Shared field observations and reproducible analyses for a series of studies in mountain tea plantations. The repository includes the AWM study and the DG-WCM notebook release.

## Available now

| Directory | Contents |
| --- | --- |
| [wcm](wcm/) | DG-WCM notebooks for Sentinel-1 and LiDAR retrievals. Derived inputs are distributed separately with the study. |
| [data](data/) | Shared soil moisture profiles, field quality checks and acquisition dates |
| [Integration/code](Integration/code/exp_11.ipynb) | AWM analysis, public edition of V11, including the scale-wise error decomposition |
| [Integration/data](Integration/data/) | Paired spectral features and archived predictions for consistency checks |

The AWM release starts from audited observations and extracted features. It does not contain the original field workbooks, exact geographic coordinates, point clouds, raw imagery, or third-party basemaps. Region and site identifiers, dates, and local grid indices are retained for grouped validation. The repository name refers to the study, not a restriction to observations from one calendar year.

## Reproduce the AWM analysis

Use Python 3.11 in a clean environment. From the repository root run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab Integration/code/exp_11.ipynb
```

Run all cells in order. The notebook finds the repository from the working directory. It requires no private workbooks, credentials or online imagery services. Results are written to Integration/out/ and excluded from Git. Rerunning replaces generated files of the same name.

| Output under Integration/out/ | What to check |
| --- | --- |
| awm11/analysis_summary.json | Input hashes, software versions, resampling and performance summary |
| tables/awm11_oof.csv | Held-out predictions for 76 positions under each of two validation designs |
| tables/awm11_scores.csv and tables/awm11_contrasts.csv | Water storage errors and paired comparisons |
| tables/awm_scale.csv | Plot-weighted point, sampled-mean and within-plot errors |

For the seven-region holdout, the expected RMSE for sampled plot means at 0–10 cm is 0.0690 for direct Sentinel-2 estimation, 0.0704 for UAV-to-satellite transfer and 0.0572 m³/m³ for UAV observations at the target plantation. The last configuration requires additional local imagery. These estimates apply to the sampled positions. The proposed joint estimator is outside this V11 release.

## Data dictionary and limitations

- [profiles.csv](data/profiles.csv) contains 80 profiles from 16 sites in seven regions. Each site has five positions. SMC10 through SMC60 are volumetric water contents (m³/m³) in consecutive 10 cm layers, named by lower depth. Storage in mm equals 100 times their sum. The plot_id column identifies a sampling position.
- [field_audit.csv](data/field_audit.csv) contains 480 layer records with original and aligned depth labels, ring volume (cm³), masses (g) and reconstructed moisture. The had_conflict flag identifies 30 profiles with depth-label discrepancies. The any100 flag identifies use of a 100 cm³ ring. The public notebook reads the audited records directly. It cannot repeat the original workbook edits.
- [acquisition.csv](data/acquisition.csv) contains 16 site records. UAV survey dates are assumed where flagged. Holdouts by date block and region are complementary checks because geography and survey timing overlap.
- [plot_features.csv](Integration/data/transfer/plot_features.csv) contains 76 matched positions. [grid_features.csv](Integration/data/transfer/grid_features.csv) contains 13,296 candidate 10 m cells across 15 scenes. Join on grid_site, row and col. Green, Red, RedEdge and NIR are UAV features. S2_B3, S2_B4, S2_B5 and S2_B8 are Sentinel-2 features. Candidate cells do not count as independent field measurements.
- The model_only and profile directories contain prior out-of-fold predictions used for numerical checks. They are not additional observations.

## 中文说明

首批发布云南茶园共享水分数据与 AWM 协同估算研究的 V11 分析代码。安装依赖后从头运行笔记本，即可复算地区留出、日期分组、储水量、采样敏感性和跨尺度误差。后续论文将使用独立目录，共用数据统一保留在 data 下。

DG-WCM 的复现代码在 [wcm](wcm/) 目录。运行时需要本研究配套补充材料中的派生输入，仓库中的共享土壤剖面不足以独立运行该模型。
