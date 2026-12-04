---
{
  "id": "topic-2026-12-04-research-candidates",
  "kind": "topic",
  "title": "研究选题候选：医疗 AI 生命周期、商业空间站需求、场外量价与 DeFi 数据口径",
  "category": "研究选题",
  "date": "2026-12-04",
  "summary": "四个可核验候选题，覆盖 AI×医疗、商业航天、威科夫与碎片化成交量、Crypto/DeFi；每题列出研究价值、核心问题、证据和反方解释。",
  "tags": [
    "研究选题",
    "AI 医疗",
    "FDA",
    "商业航天",
    "NASA",
    "威科夫",
    "量价分析",
    "FINRA",
    "Crypto",
    "DeFi",
    "BIS"
  ],
  "status": "curated",
  "ownerViewpoint": false,
  "sourceVerified": true,
  "sources": [
    {
      "title": "FDA：Artificial Intelligence-Enabled Medical Devices（updated 2026; over 1,600 authorized devices as of September 2026）",
      "url": "https://www.fda.gov/medical-devices/digital-health-center-excellence/artificial-intelligence-enabled-medical-devices"
    },
    {
      "title": "NASA：Seeks U.S. Industry Plans for Commercial Space Stations（9 October 2026）",
      "url": "https://www.nasa.gov/news-release/nasa-seeks-us-industry-plans-for-commercial-space-stations/"
    },
    {
      "title": "FINRA Developer Center：Catalog of Equity Transparency Datasets",
      "url": "https://developer.finra.org/catalog"
    },
    {
      "title": "CFTC：24/7 Trading Roundtable Participants and Agenda（1 December 2026）",
      "url": "https://www.cftc.gov/PressRoom/PressReleases/9332-26"
    }
  ]
}
---

## 本期说明

固定锚点为北京时间 2026 年 10 月 10 日。本期日期 2026 年 12 月 4 日距锚点 55 天，是非负 5 的整数倍；现有非演示 topic 尚未包含本期，因此仅补这一期候选。以下都是待 Linna 选择的研究问题，不是已批准研究文章、个人观点或买卖建议。

## 1. 医疗 AI 的护城河会从模型准确率转向全生命周期证据吗？

研究价值：FDA 表示截至 2026 年 9 月已授权超过 1,600 个 AI-enabled medical devices，并把开发、验证、部署、监测、维护与修改纳入 total product life cycle。设备数量增加后，单次获批不再足以解释商业质量，真实世界监测、PCCP、医院工作流与责任边界可能成为更稀缺的能力。

核心问题：什么类型的医疗 AI 能凭借数据闭环、临床整合和变更管理持续提高效果，而不是在获批后迅速同质化？应比较 510(k)、De Novo、PMA 路径、适应证、报销、部署成本、模型漂移、召回和真实世界表现。

现有证据：FDA 明确按 intended use 与技术特征采用风险导向监管，并列出 PCCP、生命周期管理和透明度资源。反方解释：授权数量的增长可能主要反映影像类产品和标签识别改善，不代表医院采用、临床结局或商业收入同步增长；公开列表也不是完整总体。

## 2. 商业空间站的关键约束是技术认证，还是 NASA 之外的付费需求？

研究价值：NASA 已发布商业低轨空间站最终 RFP，提案截止 2026 年 12 月 8 日，计划采用 firm-fixed-price、多获奖者 IDIQ 合同，并在早期开发后通过 task order 继续竞争。这把行业从概念展示推进到合同、认证和资本共担阶段。

核心问题：在 ISS 退役过渡中，NASA 购买量能否支持多个平台，还是只有能够发展制药、材料、国家安全、旅游与国际客户的运营商可持续？需要拆解认证里程碑、运输依赖、在轨利用率、客户集中、资本开支和 NASA 任务订单。

现有证据：NASA 强调企业应有可信计划、技术执行与自有投资，并明确商业站要同时提供目的地和运输服务。反方解释：多家早期获奖不等于多家最终存活，固定价合同可能把延期和成本超支风险转给承包商；非 NASA 需求目前仍可能更多是意向而非长期合同。

## 3. 用 FINRA 场外数据重做威科夫量价：吸筹信号有多少只是交易场所迁移？

研究价值：FINRA 数据目录提供 NMS 股票的 ATS blocks、OTC non-ATS 月度数据、每周 ATS/firm 汇总、Reg SHO 日度卖空量与 consolidated short interest。若只看交易所 K 线总量，暗池、内部化和大宗成交可能把“放量吸筹/派发”解释成市场行为，却忽略成交发生在哪类场所。

核心问题：在价格横盘、放量、波动收窄和突破前，ATS block share、OTC share、短卖量与报告延迟能否提高对 accumulation/distribution 的区分？应建立按证券和周频对齐的数据集，控制回购、指数调仓、期权做市、财报和公司行动，并做无前瞻回测。

现有证据：FINRA 明确区分 ATS、OTC non-ATS、block、short-sale volume 和 short interest 口径，说明“成交量”不是单一来源。反方解释：聚合场所数据缺少投资者身份和买卖方向，短卖量也不等于净空头；任何有效性都可能来自规模、流动性或事件因子，而非威科夫阶段本身。

## 4. 24/7 衍生品交易：延长交易时段，还是重构清算与运营体系？

研究价值：CFTC 将于 12 月 15 日召开 24/7 trading roundtable，议题明确包括周末交易、tokenization、margin、基础设施、人员配置和 operational readiness，并分别讨论哪些资产适合 24/7、清算风险管理和市场结构。Crypto 已证明连续交易可以实现，但把传统期货、商品和 RWA 衍生品延长到全时段，不只是把撮合系统保持在线。

核心问题：不同资产的现货参考价格、保证金补缴、银行支付、托管和人工处置在周末是否可用？应比较 Crypto、利率、能源、农产品与事件合约的价格源和交割约束，设计周末流动性折扣、动态 margin、default waterfall、值班与系统降级方案。

现有证据：CFTC 把 asset readiness、24/7 clearing risk 和 market structure 分成三个讨论环节，参与者覆盖传统商品、交易所、清算机构、做市商、Coinbase、Circle、Backpack 与 Robinhood。反方解释：参与者名单和议题不代表监管已经批准 24/7，也不证明所有资产有足够周末流动性；更长交易时段可能只是把风险分散到更薄的盘口，并提高运营成本和故障暴露。
## 下一步

若 Linna 选定其中一题，再进入真实研究文章流程：先定义决策问题与证伪条件，补齐原始数据和可复现方法，区分事实、推断、假设与观点，并在发布前由 Linna 明确确认。
