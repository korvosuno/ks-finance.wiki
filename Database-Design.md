# 数据库表结构设计（初版）

> 作者：Korvo Suno (0%); Codex (100%); Cursor (0%);

本页定义纯 Web/PWA 的逻辑数据模型，由 Dexie 映射到 IndexedDB。Repository 和业务事务负责引用完整性及账本隔离。离线版优先实现身份、账本、账户、交易和必要的审计，其余表随功能启用。

```mermaid
erDiagram
    USER_PROFILE ||--o{ DEVICE : owns
    USER_PROFILE ||--o{ WORKSPACE_MEMBER : joins
    WORKSPACE ||--o{ WORKSPACE_MEMBER : contains
    WORKSPACE ||--o{ LEDGER : contains
    LEDGER ||--o{ LEDGER_MEMBER : grants
    USER_PROFILE ||--o{ LEDGER_MEMBER : accesses

    LEDGER ||--o{ ACCOUNT : owns
    LEDGER ||--o{ ACCOUNT_GROUP : defines
    ACCOUNT_GROUP ||--o{ ACCOUNT_GROUP_MEMBER : contains
    ACCOUNT ||--o{ ACCOUNT_GROUP_MEMBER : belongs

    LEDGER ||--o{ FINANCIAL_TRANSACTION : contains
    FINANCIAL_TRANSACTION ||--|{ POSTING : consists
    ACCOUNT ||--o{ POSTING : receives

    LEDGER ||--o{ ASSET : registers
    ASSET ||--o{ ASSET_VALUATION : valued

    LEDGER ||--o{ BUDGET : defines
    BUDGET ||--o{ BUDGET_ITEM : includes

    LEDGER ||--o{ RECURRENCE_RULE : defines
    RECURRENCE_RULE ||--o{ SCHEDULED_OCCURRENCE : generates

    DEVICE ||--o{ SYNC_OPERATION : creates
```

## 身份与工作空间

### `user_profiles`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 用户唯一 ID |
| `display_name` | string | 显示名称 |
| `public_encryption_key` | string | 公钥 |
| `public_signing_key` | string | 签名公钥 |
| `created_at` | datetime | 创建时间 |
| `status` | enum | active / revoked |

### `devices`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 设备 ID |
| `user_id` | UUID | 所属用户 |
| `name` | string | 设备名称 |
| `encryption_public_key` | string | 设备加密公钥 |
| `signing_public_key` | string | 设备签名公钥 |
| `created_at` | datetime | 创建时间 |
| `last_seen_at` | datetime | 最近同步时间 |
| `revoked_at` | datetime? | 撤销时间 |

### `workspaces`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | ID |
| `name` | string | 空间名称 |
| `type` | enum | personal / household |
| `owner_user_id` | UUID | 创建者 |
| `created_at` | datetime | 创建时间 |
| `timezone` | string | 默认时区 |

### `workspace_members`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `workspace_id` | UUID | Workspace |
| `user_id` | UUID | User |
| `role` | enum | Owner / Admin / Member |
| `joined_at` | datetime | 加入时间 |
| `status` | enum | invited / active / revoked |

### `ledgers`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | Ledger ID |
| `workspace_id` | UUID | 所属空间 |
| `name` | string | 账本名称 |
| `type` | enum | personal / shared |
| `owner_user_id` | UUID | 所有者 |
| `base_currency` | string | 基准币种 |
| `timezone` | string | 账本时区 |
| `created_at` | datetime | 创建时间 |
| `status` | enum | active / archived |

### `ledger_members`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `ledger_id` | UUID | 账本 ID |
| `user_id` | UUID | 用户 ID |
| `role` | enum | Owner / Admin / Member / Viewer |
| `permissions` | JSON | 额外权限 |
| `key_version` | integer | 当前授权的密钥版本 |
| `joined_at` | datetime | 加入时间 |
| `revoked_at` | datetime? | 撤销时间 |

工作空间成员关系使用复合主键 `[workspace_id+user_id]`。账本成员关系独立校验，成员只能访问明确授权的账本。设备以独立的密码学身份识别。应用权限见[应用架构与权限](Application-Architecture)。

## 账户、账户集合与交易

### `accounts`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 账户 ID |
| `ledger_id` | UUID | 所属账本 |
| `code` | string | 科目代码 |
| `name` | string | 名称 |
| `account_class` | enum | ASSET / LIABILITY / EQUITY / INCOME / EXPENSE |
| `subtype` | string | BANK / CASH / CREDIT\_CARD / LOAN 等 |
| `parent_id` | UUID? | 上级科目 |
| `currency` | string | 账户币种 |
| `normal_balance` | enum | DEBIT / CREDIT |
| `is_system` | boolean | 是否系统科目 |
| `is_archived` | boolean | 是否停用 |

### `account_groups`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 集合 ID |
| `ledger_id` | UUID | 所属账本 |
| `name` | string | 集合名称 |
| `description` | string | 描述 |
| `created_at` | datetime | 创建时间 |

### `account_group_members`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `group_id` | UUID | 集合 ID |
| `account_id` | UUID | 账户 ID |

### `financial_transactions`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 交易 ID |
| `ledger_id` | UUID | 所属账本 |
| `type` | enum | income / expense / transfer / adjustment |
| `status` | enum | draft / posted / voided |
| `description` | string | 描述 |
| `payee` | string? | 商户或对方 |
| `occurred_at` | datetime | 实际发生时间 |
| `accounting_date` | date | 记账日期 |
| `reverse_of_id` | UUID? | 冲销的原交易 |
| `created_by` | UUID | 创建者 |
| `created_at` | datetime | 创建时间 |
| `updated_at` | datetime | 最近修改时间 |
| `revision` | integer | 修订版本 |

### `postings`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 分录 ID |
| `ledger_id` | UUID | 账本 ID |
| `transaction_id` | UUID | 交易 ID |
| `account_id` | UUID | 科目 ID |
| `side` | enum | DEBIT / CREDIT |
| `amount_minor` | string | 原生币种最小单位金额 |
| `currency` | string | 原生币种 |
| `functional_amount_minor` | string | 基准币种金额 |
| `exchange_rate_snapshot_id` | UUID? | 汇率快照 |
| `memo` | string? | 备注 |

#### 账务约束

- 银行、现金和信用卡对应资产或负债科目，工资和餐饮对应收入或支出科目。账户集合与账户为多对多关系。
- 分录的交易和账户须属于同一个账本。金额以币种最小单位的整数表示，使用十进制字符串持久化，计算时转换为 BigInt。借贷双方的基准币种金额合计必须相等。
- 草稿可编辑。已过账交易通过关联原交易的冲销和重记纠正。交易、分录和本地变更记录须在同一个事务提交。账户余额由分录派生，缓存可重建。

## 币种与汇率

### `currencies`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `code` | string | ISO 4217 代码 |
| `name` | string | 币种名称 |
| `minor_unit` | integer | 最小货币单位位数 |
| `symbol` | string | 货币符号 |

### `exchange_rates`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 汇率 ID |
| `base_currency` | string | 基准币种 |
| `quote_currency` | string | 目标币种 |
| `rate` | string | 高精度汇率 |
| `provider` | string | 来源 |
| `effective_at` | datetime | 汇率生效时间 |
| `fetched_at` | datetime | 获取时间 |

汇率统一解释为每 1 单位基准币种对应的目标币种数量。过账时固定所用汇率，更新当前汇率时保留历史交易金额。初版对话提出 `exchange_rate_snapshot_id`，快照的存储表及引用方式待定。

## 固定资产

### `assets`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 资产 ID |
| `ledger_id` | UUID | 所属账本 |
| `owner_user_id` | UUID | 所属人 |
| `name` | string | 资产名称 |
| `category` | string | 资产类型 |
| `acquired_at` | date | 购入日期 |
| `acquisition_transaction_id` | UUID? | 购入交易 |
| `acquisition_cost_minor` | string | 购入价格 |
| `currency` | string | 币种 |
| `status` | enum | active / disposed |

### `asset_valuations`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 估值记录 ID |
| `asset_id` | UUID | 资产 ID |
| `effective_date` | date | 估值日期 |
| `value_minor` | string | 当前估值 |
| `currency` | string | 币种 |
| `valuation_source` | string | 估值来源 |
| `notes` | string? | 备注 |

资产购入成本与历次估值分别保存，估值按时间追加。购入交易将资金转入固定资产科目，消费统计按对应分录口径计算。

## 预算

### `budgets`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 预算 ID |
| `ledger_id` | UUID | 所属账本 |
| `name` | string | 预算名称 |
| `period_type` | enum | monthly / yearly / custom |
| `start_date` | date | 开始日期 |
| `end_date` | date? | 结束日期 |
| `currency` | string | 预算币种 |
| `rollover_enabled` | boolean | 是否结转 |

### `budget_items`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 项目 ID |
| `budget_id` | UUID | 预算 ID |
| `account_id` | UUID? | 对应的支出科目 |
| `group_id` | UUID? | 对应的账户集合（适用时） |
| `planned_amount_minor` | string | 预算金额 |
| `rollover_policy` | enum | none / remaining / full |

预算用量从交易分录计算。汇总缓存须能从原始分录重建。

## 周期自动计费

### `recurrence_rules`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 规则 ID |
| `ledger_id` | UUID | 账本 ID |
| `name` | string | 名称 |
| `frequency` | enum | daily / weekly / monthly / yearly |
| `interval` | integer | 间隔 |
| `timezone` | string | 时区 |
| `start_at` | datetime | 开始时间 |
| `end_at` | datetime? | 结束时间 |
| `next_run_at` | datetime | 下次执行 |
| `template` | JSON | 交易模板 |
| `auto_confirm` | boolean | 自动过账 |
| `status` | enum | active / paused / ended |

### `scheduled_occurrences`

| 字段 | 类型 | 说明 |
|--------|--------|--------|
| `id` | UUID | 执行记录 ID |
| `rule_id` | UUID | 规则 ID |
| `scheduled_at` | datetime | 计划时间 |
| `generated_transaction_id` | UUID? | 生成的交易 |
| `status` | enum | pending / generated / skipped |

按 `[rule_id+scheduled_at]` 建立本地复合唯一约束。多设备离线同时生成时，合并阶段还须按同一周期发生标识去重，具体策略待定。自动过账与待确认是两种产品行为，实际扣款状态另行确认。

## 其他数据表

| 表名 | 用途 |
|--------|--------|
| `tags` | 自定义标签 |
| `transaction_tags` | 交易与标签关联 |
| `attachments` | 附件元数据 |
| `transaction_attachments` | 交易附件关联 |
| `audit_logs` | 操作审计 |
| `sync_operations` | 待同步操作日志 |
| `sync_cursors` | 设备同步进度 |
| `sync_snapshots` | 加密数据库快照 |
| `sync_conflicts` | 同步冲突 |
| `crypto_key_envelopes` | 账本密钥的加密封装 |
| `device_memberships` | 设备授权与撤销信息 |

扩展表目前仅记录职责。各表的 Dexie 索引、查询排序和迁移脚本随对应功能设计。

来源见[项目设计对话](https://chatgpt.com/s/t_6af4235a618c8191a376b8ea82382f66)。
