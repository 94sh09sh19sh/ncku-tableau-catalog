---
title: 成功大學校務圖表：Tableau 工作簿分類清單
---

# 成功大學校務圖表：Tableau 工作簿分類清單

## 摘要
- 來源：Tableau Public 帳號「成功大學校務圖表」（計網中心負責）：<https://public.tableau.com/app/profile/.72853017>
- 共 50 本公開工作簿：校務主題 31 本、防疫問卷 14 本（2020–2021，已停更）、非校務的農業資料 5 本。
- 校務主題大多在 2019-08 到 2020-01 建置，2026-10-14 有一批重新擷取並發布。
- 資料來源（從可下載的工作簿檔讀出，49 本可下載）：
  - 校務主題 30 本、防疫問卷 13 本：ODBC 連 Informix 資料庫（DSN `datalake`，擷取檔路徑標示「校務系統irdb」），資料表在 `irsys2` 或 `informix` 兩個 schema。
  - 「各單位問卷填寫比例」：匯入 csv 檔。
  - 農業資料 5 本：SQL Server 的 `dbo` 資料表。
- 各表「資料來源」欄列出該本用的資料表。查法：圖表下方工具列「Download」→「Tableau Workbook」，把 .twbx 改成 .zip 解壓，用記事本開 .twb，搜尋 `odbc-dsn` 和 `relation`。
- 連結點下去會開啟該工作簿的預設儀表板。
- 清單整理日期：2026-12-02；瀏覽數與日期取自當天的 Tableau Public。

## 1. 學生人數與註冊

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [在學人數統計](https://public.tableau.com/app/profile/.72853017/viz/10393/sheet3) | `irsys2.ir_sem_register_view` | 2019-08-26 | 2026-10-14 | 1,168 |
| [歷年註冊人數總覽](https://public.tableau.com/app/profile/.72853017/viz/6945/-) | `informix.ir_his_register_view` | 2019-09-05 | 2026-10-14 | 358 |
| [歷年各院系註冊人數](https://public.tableau.com/app/profile/.72853017/viz/10726/-_2) | `informix.ir_his_register_view` | 2019-09-05 | 2026-10-14 | 270 |

## 2. 入學

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [歷年入學資料統計](https://public.tableau.com/app/profile/.72853017/viz/10143/sheet2) | `informix.lth_view_001` | 2019-08-18 | 2026-05-15 | 277 |
| [歷年各入學管道人數統計](https://public.tableau.com/app/profile/.72853017/viz/10908/sheet2) | （未開放下載） | 2019-09-11 | 2026-10-14 | 548 |
| [各入學管道在校成績表現](https://public.tableau.com/app/profile/.72853017/viz/14281/D) | `irsys2.ir_entrschool_1yearrank` | 2019-12-02 | 2026-10-14 | 246 |
| [各系成績前15名主要入學管道統計](https://public.tableau.com/app/profile/.72853017/viz/15_15752116038360/15) | `irsys2.ir_semrank_preschool` | 2019-12-01 | 2026-10-14 | 277 |
| [固定學校碩博新生比率](https://public.tableau.com/app/profile/.72853017/viz/15326/sheet3) | `irsys2.ir_entr_school_per` | 2019-12-19 | 2026-10-14 | 252 |
| [固定學校碩博新生歷年曲線](https://public.tableau.com/app/profile/.72853017/viz/15732/D) | `irsys2.ir_entr_school_per` | 2019-12-26 | 2026-10-14 | 239 |

## 3. 課程與學業表現

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [歷年各學系開課成績分布](https://public.tableau.com/app/profile/.72853017/viz/13484/sheet4) | `informix.ir_dept_score_01avg`、`irsys2.ir_dept_score_23avg` | 2019-11-16 | 2026-10-15 | 330 |
| [歷年各年級學生課業表現](https://public.tableau.com/app/profile/.72853017/viz/14093/D) | `informix.ir_studep_sm_avg` | 2019-11-28 | 2026-10-14 | 239 |
| [各系畢業學分數](https://public.tableau.com/app/profile/.72853017/viz/11566/sheet1) | `irsys2.ir_grad_credits_view` | 2019-09-26 | 2026-10-14 | 354 |
| [系所專業必選修實際開設學分數統計表](https://public.tableau.com/app/profile/.72853017/viz/11529/sheet1) | `informix.ir_suc_course_credit` | 2019-09-25 | 2026-10-14 | 308 |
| [前一學年外系選讀人數統計](https://public.tableau.com/app/profile/.72853017/viz/14277/D) | `irsys2.ir_otherdep_select` | 2019-12-01 | 2026-10-14 | 181 |
| [前學年外系選讀人數統計](https://public.tableau.com/app/profile/.72853017/viz/14278/D)（舊版，2019 後未更新） | `irsys2.ir_otherdep_select` | 2019-12-01 | 2019-12-01 | 24 |

## 4. 學籍異動（休學、退學、轉系、延畢）

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [歷年休學人數統計](https://public.tableau.com/app/profile/.72853017/viz/10395/sheet2) | `irsys2.ir_stu_suspension_view` | 2019-08-27 | 2026-10-14 | 558 |
| [歷年退學人數總覽](https://public.tableau.com/app/profile/.72853017/viz/10142/sheet2) | `informix.lth_view_001` | 2019-08-18 | 2026-10-14 | 226 |
| [歷年轉系人數統計](https://public.tableau.com/app/profile/.72853017/viz/11891/sheet2) | `irsys2.ir_stu_trans_view` | 2019-10-06 | 2026-10-14 | 302 |
| [歷年延畢人數統計](https://public.tableau.com/app/profile/.72853017/viz/12926/sheet3) | `irsys2.stu_delay_reason_view` | 2019-11-03 | 2026-10-14 | 118 |

## 5. 輔系與雙主修

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [歷年輔雙申請系所與人數統計](https://public.tableau.com/app/profile/.72853017/viz/11561/sheet8) | `irsys2.ir_stu_mdappl_view` | 2019-09-26 | 2026-10-14 | 243 |
| [歷年輔雙畢業人數統計](https://public.tableau.com/app/profile/.72853017/viz/11812/sheet6) | `irsys2.ir_stu_grad_md_view` | 2019-10-02 | 2026-10-14 | 357 |

## 6. 畢業

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [歷年畢業人數總覽](https://public.tableau.com/app/profile/.72853017/viz/11565/sheet3) | `irsys2.ir_stu_grad_view` | 2019-09-26 | 2026-10-14 | 269 |
| [歷年學生畢業意向統計](https://public.tableau.com/app/profile/.72853017/viz/14998/sheet0) | `informix.ir_qa_gfs0_grad` | 2019-12-13 | 2026-05-15 | 201 |

## 7. 境外生與交換生

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [境外生註冊人數統計](https://public.tableau.com/app/profile/.72853017/viz/10361/sheet12) | `irsys2.ir_stu_ofm_view` | 2019-08-26 | 2026-10-14 | 275 |
| [境外生註冊人數總表](https://public.tableau.com/app/profile/.72853017/viz/15500/sheet4) | `irsys2.ir_stu_ofm_view` | 2019-12-23 | 2026-10-14 | 210 |
| [歷年境外生註冊人數總表](https://public.tableau.com/app/profile/.72853017/viz/15499/sheet4)（舊版，2019 後未更新） | `irsys2.ir_stu_ofm_view` | 2019-12-23 | 2019-12-23 | 28 |
| [歷年交換生人數總覽](https://public.tableau.com/app/profile/.72853017/viz/_17445855814980/sheet4) | `irsys2.ir_stu_exchange_view` | 2025-04-14 | 2026-10-14 | 105 |
| [各國交換生人數分布圖](https://public.tableau.com/app/profile/.72853017/viz/_17788296455950/sheet2) | `irsys2.ir_stu_exchange_view` | 2026-05-15 | 2026-10-14 | 40 |

## 8. 弱勢學生

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [歷年大專院校弱勢生家庭年收入統計](https://public.tableau.com/app/profile/.72853017/viz/16510/D_1) | `irsys2.ir_sad_dedu_uni` | 2020-01-22 | 2026-10-14 | 237 |

## 9. 教師

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [本校教師各項統計](https://public.tableau.com/app/profile/.72853017/viz/11982/sheet4) | `informix.v_ir_edu_01` | 2019-10-09 | 2026-10-14 | 502 |
| [歷年教師新聘與升等人數](https://public.tableau.com/app/profile/.72853017/viz/16289/D) | `irsys2.ir_prof_psfquality` | 2020-01-14 | 2026-10-14 | 305 |

## 10. 防疫問卷填報統計（2020–2021，已停更）

- 13 本用 `informix` schema 的問卷資料表，「各單位問卷填寫比例」用 csv 檔。

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [武漢肺炎問卷填報人數統計](https://public.tableau.com/app/profile/.72853017/viz/16895/sheet6) | `informix.ir_ncov_dept_code`、`informix.ir_ncov_dept_no`、`informix.ir_ncov_profile` | 2020-02-08 | 2020-02-08 | 26 |
| [各身分別問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/17214/D) | `informix.ir_ncov_dept_no`、`informix.ir_ncov_survey` | 2020-02-16 | 2020-04-25 | 786 |
| [在校學生問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/17212/D-) | `informix.ir_ncov_dept_no`、`informix.ir_ncov_survey` | 2020-02-16 | 2020-02-20 | 1,020 |
| [在校教職員問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/17211/D-) | `informix.ir_tmp_e_v3` | 2020-02-16 | 2020-03-30 | 58 |
| [各單位問卷填寫比例](https://public.tableau.com/app/profile/.72853017/viz/17341/DL) | csv 檔（學生、教職員、臨時工各版問卷） | 2020-02-20 | 2021-11-02 | 4,173 |
| [在校臨時工第五次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/28928/D-) | `informix.ir_tmp_g_v5` | 2020-08-31 | 2021-02-18 | 695 |
| [在校學生第五次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/28929/D-) | `informix.ir_tmp_s_v5` | 2020-08-31 | 2021-02-18 | 687 |
| [在校教職員第五次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/28927/D-) | `informix.ir_tmp_e_v5` | 2020-08-31 | 2021-02-18 | 753 |
| [在校學生第六次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/37399/D-) | `informix.ir_tmp_s_v6` | 2021-02-19 | 2021-05-13 | 298 |
| [在校臨時工第六次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/37403/D-) | `informix.ir_tmp_g_v6` | 2021-02-19 | 2021-05-13 | 305 |
| [在校教職員第六次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/37397/D-) | `informix.ir_tmp_e_v6` | 2021-02-19 | 2021-05-13 | 335 |
| [在校教職員第七次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/_16209079568280/D-) | `informix.ir_tmp_e_v7` | 2021-05-13 | 2021-11-02 | 208 |
| [在校學生第七次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/_16209079292920/D-) | `informix.ir_tmp_s_v7` | 2021-05-13 | 2021-11-02 | 230 |
| [在校臨時工第七次問卷填寫人數統計](https://public.tableau.com/app/profile/.72853017/viz/_16209079127630/D-) | `informix.ir_tmp_g_v7` | 2021-05-13 | 2021-11-02 | 174 |

## 11. 非校務資料（2024 農業統計）

- 和校務無關，可能是練習用。

| 工作簿 | 資料來源（schema.資料表） | 首次發布 | 最後更新 | 瀏覽 |
|---|---|---|---|---|
| [臺灣地區農牧戶數113](https://public.tableau.com/app/profile/.72853017/viz/113_17202505438620/sheet2) | `dbo.6_farmer_income_and_price_index`、`dbo.general_situation_of_peasant_and_agricultural_labor_force` | 2024-07-06 | 2024-07-06 | 39 |
| [豬肉進口量及其單價113](https://public.tableau.com/app/profile/.72853017/viz/113_17202504957540/sheet1) | `dbo.new_pig_milk` | 2024-07-06 | 2024-07-06 | 46 |
| [養豬場數及飼養頭數113](https://public.tableau.com/app/profile/.72853017/viz/113_17202504481600/_1_) | `dbo.new_pig_milk` | 2024-07-06 | 2024-07-06 | 37 |
| [雞蛋產地價格113](https://public.tableau.com/app/profile/.72853017/viz/113_17202504030760/5_9) | `dbo.total_chicken` | 2024-07-06 | 2024-07-06 | 39 |
| [雞蛋產地價格及日均產蛋箱數113](https://public.tableau.com/app/profile/.72853017/viz/113_17202503167820/5_6) | `dbo.total_chicken_year` | 2024-07-06 | 2024-07-06 | 48 |
