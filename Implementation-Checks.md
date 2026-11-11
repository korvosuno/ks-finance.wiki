# 离线恢复、迁移与实现验收

> 作者：Korvo Suno (0%); Codex (100%); Cursor (0%);

## PWA 存储和备份

启动时检查数据库状态，通过 `navigator.storage.estimate()` 监测容量并请求 `navigator.storage.persist()`。提供明文导出、加密备份和从备份恢复三种入口。静态应用资源进入 Service Worker 缓存，财务数据使用 IndexedDB，附件可单独存放在 IndexedDB 或 OPFS。远端同步文件避开普通页面缓存。

## 版本和迁移

| 版本 | 作用 |
|--------|--------|
| DB Schema Version | IndexedDB 数据库结构版本 |
| Domain Schema Version | 业务数据结构版本 |
| Sync Protocol Version | 同步协议版本 |
| Crypto Key Version | 密钥版本 |
| App Version | 客户端应用版本 |

同步事件使用版本化结构，快照记录结构版本。重要变更提供迁移器，升级前可备份。遇到无法识别或迁移的事件时保留事件、暂停同步并提示升级。

## 验收场景

- **账务**。收入、支出、转账和冲销后，逐笔验证基准币种借贷平衡及派生账户余额。
- **多币种**。过账后更新当前汇率，历史交易的基准币种金额保持原值。
- **同步**。两台设备离线修改同一账本，恢复网络并交错上传和拉取，验证收敛、冲突记录、重复操作去重和游标恢复。
- **安全**。验证远端对象在缺少密钥时无法解密，篡改密文会触发完整性检查，重放会触发去重。覆盖无效签名、撤销设备、旧密钥和协议版本不兼容。
- **备份与恢复**。从导出的加密备份在新的浏览器环境恢复，并核对交易、分录和账户余额。

## 后续扩展：隐私与 AI

分析从客户端发起。先提取必要的统计数据，按隐私策略脱敏，再展示字段和数据范围。用户授权后发送给选定服务并校验返回结构。服务密钥在本地加密保存，账本共享范围与分析授权独立。

### 扩展表

#### `privacy_profiles`

| 字段 | 说明 |
|--------|--------|
| `id` | Profile ID |
| `owner_user_id` | 所属用户 |
| `name` | 策略名称 |
| `rules` | 脱敏规则 |
| `created_at` | 创建时间 |

#### `ai_provider_configs`

| 字段 | 说明 |
|--------|--------|
| `id` | Provider ID |
| `owner_user_id` | 用户 ID |
| `provider_type` | 服务类型 |
| `endpoint` | API 地址 |
| `model` | 模型名称 |
| `encrypted_api_key` | 本地加密保护的 API Key |
| `enabled` | 是否启用 |

#### `analysis_jobs`

| 字段 | 说明 |
|--------|--------|
| `id` | 分析任务 ID |
| `ledger_id` | 分析账本 |
| `provider_id` | 使用的 Provider |
| `privacy_profile_id` | 使用的脱敏策略 |
| `analysis_type` | 分析类型 |
| `status` | 任务状态 |
| `created_at` | 创建时间 |

来源见[项目设计对话](https://chatgpt.com/s/t_6af4235a618c8191a376b8ea82382f66)。
