# 量化决策模型规范（初始版）

指标字典字段建议：id、name、layer、definition、formula、unit、currency、frequency、direction、source_policy、evidence_grade、freshness_days、transform、weight_group、default_weight、missing_policy、version。

观测状态：observed、estimated、missing、stale、conflicted、restated。证据等级独立于观点方向。指标方向统一为越高越有利或越低越有利，变换函数可测试。

宏观、行业、公司层分别评分，不直接混加；层间结论通过显式决策规则形成。评分范围可采用 0–100，但必须同时输出分项贡献、有效权重、覆盖率、证据质量、时效性、置信度、不确定性、反向证据和待验证假设。

硬性否决条件与软评分分开。覆盖率不足时不可评分或降级；不以剩余项无条件归一化掩盖缺失。概率只有在样本、定义和校准验证充分时才可输出。

防止幸存者偏差、前视偏差、重复计分、数据挖掘偏差和过拟合；回测纳入交易成本、停牌、退市和流动性约束。
