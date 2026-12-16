# 第一阶段实施规格：儒意电影数据底座与研究档案

- 项目：投资交易决策系统 Pilot
- 标的：儒意电影娱乐股份有限公司（深交所 002739）
- 阶段：Phase 1 / 数据底座与基础研究
- 状态：规格已建立；数据接入、清洗和验收待执行
- 版本：1.0
- 规则：所有数据均带来源、披露/交易日期、采集时间、单位、口径、质量状态。

## 1. 阶段目标

第一期只解决“数据可信、业务拆分清楚、经营变化可解释、后续模型有输入”四件事。不在数据不完整时给目标价、买卖点或仓位指令。

交付：
1. 公司身份与证券主数据；
2. 交易行情历史库；
3. 财报与公告结构化数据库；
4. 业务分部与院线经营指标库；
5. 产业链与行业数据台账；
6. 数据质量报告和异常清单；
7. 一份带证据、假设、反证的个股研究档案；
8. 第二阶段估值所需的标准化输入表。

## 2. 公司主数据

| 字段 | 目标值/口径 |
|---|---|
| issuer_name | 儒意电影娱乐股份有限公司 |
| ticker | 002739 |
| exchange | 深圳证券交易所 |
| currency | CNY |
| fiscal_year_end | 12-31 |
| former_names | 万达院线、万达电影 |
| security_name_as_of | 儒意电影 |
| business_scope | 电影放映、影视剧业务、广告及多元娱乐业务 |
| data_cutoff | 以实际采集日记录，不预填 |
| identity_source | 巨潮资讯/深交所/公司IR公告 |

注意：不与中国儒意（00136.HK）混淆。任何数据源若证券代码或发行人不匹配，禁止入库。

## 3. 行情数据字段

粒度：日线；后续可扩展分钟线。至少采集最近 5 年，若数据授权及可得性允许，尽量回溯至上市以来。

字段：
- trade_date、ticker、open、high、low、close
- prev_close、change、change_pct
- volume_shares、turnover_cny、turnover_rate_pct
- adj_factor、adj_close_forward、adj_close_backward
- limit_up、limit_down、suspension_flag、special_treatment_flag
- source、retrieved_at、quality_status

规则：
- 原始 OHLC 与复权因子分开存储，不覆盖原始价格。
- 形态、收益率、均线统一使用明确标注的复权口径；盘口价位使用未复权原始价格。
- 停牌日不得补造 OHLCV；涨跌停日单独标记。
- 成交量与成交额单位必须校验，发现数量级异常进入异常队列。
- 当日未收盘数据标记 provisional，不进入收盘信号判定。

## 4. 财务数据字段

粒度：年度、半年度、季度累计；另行计算单季度值。保留原始披露值，不以计算值覆盖。

### 利润表
revenue、operating_cost、gross_profit、selling_expense、admin_expense、rd_expense、finance_expense、operating_profit、investment_income、fair_value_change、impairment_loss、total_profit、income_tax、net_profit、net_profit_parent、net_profit_ex_nonrecurring、eps_basic、eps_diluted。

### 资产负债表
cash、trading_financial_assets、accounts_receivable、contract_assets、inventory、goodwill、fixed_assets、right_of_use_assets、intangible_assets、short_term_borrowings、long_term_borrowings、lease_liabilities、accounts_payable、contract_liabilities、total_assets、total_liabilities、equity_parent、shares_outstanding。

### 现金流量表
cash_received_from_sales、cash_paid_to_suppliers、cash_paid_to_employees、net_cash_operating、capex_cash_paid、net_cash_investing、net_cash_financing、cash_equivalents_begin、cash_equivalents_end。

### 质量与衍生指标
gross_margin、net_margin、OCF_to_net_profit、FCF、net_debt、asset_liability_ratio、ROE、ROIC、receivable_days、inventory_days、lease_adjusted_leverage。

规则：
- 同时保存披露日与报告期末；财报只能从披露日开始用于当时可得信息回测，避免前视偏差。
- 单季度值 = 本期累计值 - 上期累计值；Q1 直接使用一季度值。标注为 derived。
- 扣非归母净利润与归母净利润必须分开。
- 经营现金流不能直接等同自由现金流；FCF 需定义 capex 口径。
- 影院租赁负债/使用权资产需单独观察，不能只看有息借款。

## 5. 业务分部字段

对每个报告期逐业务分部记录：
segment_name、segment_revenue、segment_cost、segment_gross_profit、segment_operating_profit（若披露）、segment_assets（若披露）、segment_capex（若披露）、segment_cashflow（若披露）、disclosure_note、source_page。

至少拆分：
- 国内院线/影院经营；
- 海外院线（Hoyts）；
- 影视内容投资、制作、发行；
- 广告；
- 卖品及非票业务；
- 潮玩/IP/线下娱乐新业态；
- 游戏及其他；
- 战略投资及其他收益。

若公司披露口径变更，建立 mapping_version，不得强行拼接不可比数据。

## 6. 院线经营与产业数据

公司经营指标（按季度/半年度/年度）：
- domestic_boxoffice_including_service_fee
- domestic_admissions
- domestic_market_share
- directly_operated_cinemas
- screens_domestic
- new_openings、closures（若披露）
- boxoffice_per_cinema、admissions_per_screen（derived）
- Hoyts_boxoffice_AUD、Hoyts_admissions、Hoyts_cinemas、Hoyts_screens
- concession_revenue、advertising_revenue（若披露）
- non_ticket_revenue、membership_count（若披露）

行业指标：
- national_boxoffice、national_admissions、average_ticket_price
- film_release_count、major_release_boxoffice、release_calendar
- cinema_count、screen_count、screen_net_additions
- industry_top10_share、market_concentration（可得时）
- holiday_period_boxoffice、year_on_year_comparison

规则：
- 公司票房与全国票房必须统一是否含服务费口径。
- 观影人次、票房、银幕数量必须同一期间对比。
- 区分直营、加盟、澳洲业务，不把总银幕数当作全部自营产能。
- 单片票房是内容项目指标，不等同公司确认收入或利润。

## 7. 公告与事件数据

字段：
announcement_id、publish_datetime、announcement_type、title、event_date、business_segment、event_summary、financial_impact_direction、quantified_impact、dilution_flag、related_party_flag、source_url、review_status。

事件类别：
业绩预告、定期报告、回购、股权激励、并购重组、关联交易、商誉减值、诉讼、监管、影片定档/上映、重大合作、资本开支、股本变化。

规则：
- 记录公告发布日期，不以事件发生日替代信息可得日。
- 对重大事件标注“已确认/公司预计/媒体报道/市场传闻”。
- 传闻不能进入基本面事实字段。

## 8. 产业与公司判断规则

### 8.1 经营趋势
- 收入增长必须同时检查票房、人次、客单价、非票收入和并表范围。
- 国内市场份额上升但全国票房下滑，判为“相对份额改善、绝对市场仍承压”，不可简单标记行业高景气。
- 影院利润必须考虑租金、折旧、能耗、人工等刚性成本和租赁负债。
- 海外 Hoyts 与国内院线分别分析汇率、市场、票房和成本，之后才可合并。

### 8.2 盈利质量
- 同时观察归母净利润、扣非归母净利润、经营现金流。
- 若归母盈利但扣非亏损，标记“非经常性项目支撑/主营盈利待验证”。
- 若经营现金流与利润长期背离，检查预收款、应付、票房结算周期、营运资本变化。
- 商誉、应收账款、存货、租赁负债、资本开支及并购摊薄列为重点风险字段。

### 8.3 新业务验证
对“超级娱乐空间”、IP、潮玩、拼好片、拍立方等新业务，必须建立独立指标：
投入资本、门店/设备铺设数、单店收入、客流转化率、复购率、毛利率、现金回收期、可复制性。
没有披露的指标标记 missing，不用宣传覆盖城市数替代盈利验证。

### 8.4 三真检查
- 物理/技术真相：影院容量、排片时长、银幕利用率、场景空间、内容供给和设备利用边界。
- 经济真相：单影院贡献利润、租金/折旧/能耗、人次与票价、非票收入、资本开支、自由现金流。
- 人性真相：观影偏好、IP情绪、档期效应、会员复购、消费频率及市场预期偏差。

### 8.5 CAS 与周期
将行业/公司阶段标记为稳态积累、能量积蓄、临界阈值、相变候选；必须给出经营指标证据。宏观、行业库存/供需、短期资金情绪分层记录，不能用短期票房脉冲推断长期趋势。

## 9. 数据质量与状态规则

每条记录必须有 source、source_url（或文件名+页码）、period_end/trade_date、published_at、retrieved_at、unit、currency、quality_status。

quality_status：
- verified：原始公告/交易所/公司正式披露可核验；
- cross_checked：至少两个独立可靠来源核对；
- estimated：估算或推导，必须保存公式；
- missing：未披露/未取得；
- stale：超过本字段更新周期；
- rejected：代码、单位、期间或口径错误。

正式决策硬门槛：
- 证券代码、报告期、披露日任一缺失，拒绝进入决策；
- 重要财务字段未核对原始报告，估值只能标 provisional；
- 行情缺失超过 1 个交易日，禁止生成最新量价状态；
- 单位、币种、复权口径不一致，禁止比较；
- 所有推导字段保存公式和输入字段。

## 10. 本期初步事实观察（不是投资结论）

截至 2026-10-30 已披露的 2026 三季报：
- 前三季度营业收入 83.967 亿元，同比下降 14.20%；
- 前三季度归母净利润约 567.66 万元，同比下降 99.20%；
- 前三季度扣非归母净利润约 -1.254 亿元；
- 前三季度经营活动现金流净额约 11.230 亿元，同比下降 46.32%；
- 单三季度营业收入 33.074 亿元，同比增长 6.77%；单三季度扣非归母净利润约 1.601 亿元，同比增长 22.08%。
- 三季度国内直营影院票房 19.5 亿元，同比增长 4.0%；观影人次 4,560.3 万，同比增长 1.2%；市场份额 16.0%。

解读边界：
- 单季度改善与前三季度累计盈利质量偏弱同时存在，必须同时呈现，不能只挑有利数字。
- 三季度国内院线改善不代表影视内容和其他分部已全面改善。
- 三季报未经审计；所有数字须以正式报告原文再次核验后进入 verified。

## 11. 验收标准

A. 身份与数据源
- [ ] 证券代码、名称、市场、币种、报告期全部正确；
- [ ] 所有记录可追溯至公告/交易所/公司IR或合规行情源；
- [ ] 港股 00136.HK 数据未混入 002739。

B. 行情
- [ ] 至少 5 年日线 OHLCV，或记录无法取得的区间及原因；
- [ ] 复权因子与原始价格分离；
- [ ] 停牌、涨跌停、ST/特别处理标记正确；
- [ ] 抽样 20 个交易日与独立行情源核对，关键价格/成交额无单位错误。

C. 财务
- [ ] 至少 5 个完整年度、最近 12 个季度/累计报告（若披露可得）；
- [ ] 三大报表主要字段完整；
- [ ] 披露日与报告期末分离；
- [ ] 单季度推导可复算；
- [ ] 归母、扣非、经营现金流三者并列。

D. 业务与产业
- [ ] 国内院线、Hoyts、影视内容、广告、非票业务及新业态分别建档；
- [ ] 票房口径含/不含服务费明确；
- [ ] 直营/加盟/海外口径明确；
- [ ] 至少 8 个核心公司经营指标形成季度序列（以公开披露为准）。

E. 研究档案
- [ ] 形成市场、产业、企业、财务质量、管理层战略、三真和风险初稿；
- [ ] 每个关键判断至少有一条证据和一条可能证伪的反证；
- [ ] 未披露项目标记 missing，不用推测填空。

F. 发布门槛
- [ ] 数据完整率、来源覆盖率、异常记录数形成报告；
- [ ] 所有重大异常关闭或明确列为阻塞项；
- [ ] 不输出未经验证的目标价、买卖点或仓位。

## 12. 下一阶段输入
Phase 1 完成后，交付标准化历史财务、分部经营、股本、净债务、现金流、市场行情和事件台账，作为 Phase 2（三情景估值与估值敏感性）输入。
