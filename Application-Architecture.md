# 应用架构与权限

> 作者：Korvo Suno (0%); Codex (100%); Cursor (0%);

## 工程结构

```text
apps/
├── web/
│   ├── src/
│   │   ├── app/
│   │   ├── pages/
│   │   ├── components/
│   │   └── pwa/
│   │
│   └── vite.config.ts
│
└── sync-server/               # 后续阶段
    ├── src/
    │   ├── auth/
    │   ├── membership/
    │   ├── sync/
    │   ├── storage/
    │   └── notification/
    └── docker/

packages/
├── domain/
│   ├── identity/
│   ├── ledger/
│   ├── account/
│   ├── transaction/
│   ├── asset/
│   ├── budget/
│   └── recurrence/
│
├── application/
│   ├── commands/
│   ├── queries/
│   └── policies/
│
├── infrastructure/
│   ├── database/
│   ├── repositories/
│   ├── exchange-rates/
│   └── attachments/
│
├── sync/
│   ├── protocol/
│   ├── engine/
│   ├── transports/
│   │   ├── webdav/
│   │   └── server/
│   ├── conflict/
│   └── snapshot/
│
├── security/
│   ├── key-management/
│   ├── encryption/
│   ├── signatures/
│   └── privacy/
│
├── analytics/
├── ai/
├── shared/
└── ui/
```

Web 客户端依次通过应用服务、领域规则、Repository 和 Dexie 写入 IndexedDB。领域包独立于 React、存储实现、传输适配器和 AI 服务。同步引擎从本地变更记录读取已提交的操作。

## 支出过账流程

1. 校验操作者对目标账本的写权限。
2. 校验账户、支出科目、币种及金额，创建交易和借贷分录。
3. 按基准币种验证借贷平衡。
4. 在同一个 IndexedDB 事务保存交易、分录及本地变更记录。

## 工作空间与账本权限

Workspace 成员关系表示加入个人或家庭空间，Ledger 成员关系决定账本访问范围。家庭成员可分别获得日常账本或资产账本的权限，私人账本独立授权。

| 角色 | 查看 | 记账 | 修改配置 | 管理成员 |
|--------|--------|--------|--------|--------|
| Owner | 是 | 是 | 是 | 是 |
| Admin | 是 | 是 | 是 | 是 |
| Member | 是 | 是 | 有限 | 否 |
| Viewer | 是 | 否 | 否 | 否 |

应用服务在每次命令执行时校验权限。持有账本密钥的设备可以解密该账本的密文，Viewer 的写入限制由应用策略执行。跨设备授权与撤销见[端到端加密与密钥管理](Encryption-and-Keys)。

来源见[项目设计对话](https://chatgpt.com/s/t_6af4235a618c8191a376b8ea82382f66)。
