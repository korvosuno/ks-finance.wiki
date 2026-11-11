# 同步协议与远端适配器（初版）

> 作者：Korvo Suno (0%); Codex (100%); Cursor (0%);

## 操作流与快照

同步引擎使用不可变的增量操作和定期生成的加密快照。WebDAV 和自托管服务端共享操作封装、加密版本、冲突规则与状态机。远端适配器实现存储和发现操作。

```json
{
  "operationId": "random-uuid",
  "ledgerId": "opaque-ledger-id",
  "deviceId": "device-001",
  "sequence": 1024,
  "lamportClock": 1024,
  "schemaVersion": 1,
  "keyVersion": 1,
  "nonce": "base64...",
  "ciphertext": "base64...",
  "signature": "base64...",
  "createdAt": "2026-11-09T10:00:00Z"
}
```

```text
vault/
└── {opaque-workspace-id}/
    └── {opaque-ledger-id}/
        ├── devices/
        │   ├── device-001/
        │   │   ├── 000001.bin
        │   │   ├── 000002.bin
        │   │   └── 000003.bin
        │   │
        │   └── device-002/
        │       ├── 000001.bin
        │       └── 000002.bin
        │
        ├── snapshots/
        │   └── snapshot-001.bin
        │
        ├── key-envelopes/
        │   ├── user-001-device-001.bin
        │   └── user-002-device-001.bin
        │
        └── manifests/
            └── ledger-manifest.bin
```

每台设备只追加自己的操作流，操作可按数量或大小打包成段。`operationId` 用于幂等去重，`sequence` 在设备与账本范围内递增，Lamport 时钟辅助排序。工作空间与账本使用随机标识。事件头仍会暴露设备活动等元数据，明文字段范围待定。

清单记录有效设备和可用快照，共享更新使用 ETag 条件写入。单设备序号、快照覆盖范围和分段边界的具体编码待定。

## 上传、拉取与恢复

```text
LOCAL_COMMITTED
      |
      v
   PENDING
      |
      v
   UPLOADING
      |
      +---- 网络失败 ----> PENDING
      |
      v
  REMOTE_COMMITTED
      |
      v
     ACKED
```

```text
DISCOVER
   |
   v
  DOWNLOAD
   |
   v
  DECRYPT
   |
   v
VERIFY SIGNATURE
   |
   v
VALIDATE SCHEMA
   |
   v
DEDUPLICATE
   |
   v
APPLY ATOMICALLY
   |
   v
UPDATE CURSOR
```

应用远端事件前校验密钥版本、完整性、设备签名、数据结构和操作 ID。业务写入成功后再推进游标，重试以幂等方式处理。通过应用启动、回到前台、网络恢复和手动操作触发同步，浏览器后台同步用于补充。

## 冲突处理

| 数据 | 推荐策略 |
|--------|--------|
| 新增交易 | 独立追加，按操作 ID 去重 |
| 已过账交易 | 不允许直接覆盖，通过冲销修正 |
| 草稿交易 | 检测基于旧版本的并发修改 |
| 账户名称 | 字段级合并或人工选择 |
| 账户余额 | 从分录派生，不直接同步余额 |
| 标签和分类 | 可以合并，但需检测删除与修改冲突 |
| 资产估值 | 追加历史估值记录 |
| 预算 | 并发修改时产生冲突记录 |
| 账户删除 | 软删除，生成 tombstone |

结合设备序号、Lamport 时钟和实体修订号判断因果关系与并发修改。系统时间用于记录事件发生时间。

## WebDAV 与自托管服务

| 能力 | WebDAV | 自托管同步服务 |
|--------|--------|--------|
| 文件存储 | 是 | 是 |
| 操作流同步 | 客户端管理 | 服务端提供接口 |
| 增量拉取 | 目录发现 / 游标文件 | 原生游标 API |
| 账号体系 | 依赖 WebDAV 服务 | 独立用户身份 |
| 家庭成员管理 | 客户端及密钥邀请 | 可提供服务端管理 |
| 实时通知 | 轮询为主 | 可选 WebSocket |
| 服务端解密 | 不需要 | 不允许 |
| 强一致性控制 | 受 WebDAV 实现影响 | 可以使用事务和唯一约束 |

WebDAV 兼容性验证覆盖浏览器 CORS、`PROPFIND`、ETag、`If-Match` 和 `If-None-Match`。共享清单更新发生版本冲突时，重新读取并合并后再尝试写入。

自托管服务规划包含用户和设备认证、成员管理、加密事件 Push/Pull、去重、同步游标、通知和密文对象存储。候选技术为 NestJS 或 Fastify、PostgreSQL、本地文件系统或 MinIO、Passkey 或设备公钥、WebSocket 和 Docker Compose。

来源见[项目设计对话](https://chatgpt.com/s/t_6af4235a618c8191a376b8ea82382f66)。
