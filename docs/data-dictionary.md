# 数据字典与质量规范

## 通用字段
symbol、name、market、as_of、source、retrieved_at、unit、currency、value、quality_status（verified/estimated/missing/stale）、notes。

## 行情
date、open、high、low、close、volume、turnover_value、turnover_rate、adjustment_factor、suspended_flag。统一复权口径，保留原始单位和交易日历。

## 财务
period_end、report_type、revenue、operating_profit、net_profit、net_profit_ex_nonrecurring、gross_margin、operating_margin、ROE、ROIC、operating_cash_flow、capex、free_cash_flow、total_assets、interest_bearing_debt、cash、receivables、inventory、goodwill、diluted_shares。保留报告期、披露日、币种、单位及合并口径。

## 产业
industry、demand_volume、penetration_rate、capacity、output、utilization_rate、orders、inventory、inventory_days、selling_price、raw_material_cost、capex、market_share、source_period。统计口径差异写入 notes。

## 估值
valuation_date、model、scenario、revenue_growth、margin、tax_rate、reinvestment_rate、WACC、terminal_growth、net_debt、diluted_shares、fair_value_per_share、implied_upside。保存全部假设和计算过程。

## 交易量价
trend_state、trading_range_high/low、support_level、resistance_level、event_phase、spring_candidate、test_confirmed、sos_candidate、lps_candidate、volume_vs_average、spread_vs_average、relative_strength、invalidation_level。形态必须有 evidence 和 confidence。

## 数据质量
无来源或日期不得进入正式决策；过期标 stale；单位/币种不一致禁止直接比较；缺失值不得以 0 替代；估算值必须注明方法。