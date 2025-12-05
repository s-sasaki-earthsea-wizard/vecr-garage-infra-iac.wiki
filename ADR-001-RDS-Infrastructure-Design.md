# ADR-001: RDS Infrastructure Design

## Status

Accepted

## Date

2025-12-05

## Context

vecr-garageアプリケーションのAWS移行（Issue #3）において、PostgreSQLデータベースのインフラ構成を決定する必要がある。

### 要件

1. アプリケーション（Flask + SQLAlchemy）がPostgreSQLを使用
2. Lambda関数からDBへの読み書きが必要
3. 開発者がDBに直接アクセスして確認できる手段が必要
4. コスト最適化（dev環境: ~$20-25/月）

### 検討した選択肢

#### データベース配置

| 選択肢 | メリット | デメリット |
|--------|---------|-----------|
| **A) Private Subnet** | セキュリティが高い | 外部からの直接接続不可 |
| B) Public Subnet + IP制限 | 接続が容易 | セキュリティリスク |

#### Lambda-RDS接続方式

| 選択肢 | 月額コスト | 備考 |
|--------|-----------|------|
| A) NAT Gateway | ~$30-45 | 高コスト |
| **B) VPCエンドポイント** | ~$7 | S3 Gateway（無料）+ Secrets Manager Interface |
| C) RDS Proxy | ~$15+ | 過剰 |

#### 開発者アクセス方式

| 選択肢 | コスト | セキュリティ |
|--------|--------|-------------|
| **A) Bastion EC2（スポット）+ SSHトンネル** | ~$0.1-1/月 | 高 |
| B) RDS Public + IP制限 | $0 | 中 |
| C) SSM Session Manager | EC2必要 | 高 |

## Decision

以下の構成を採用する：

### アーキテクチャ

```
┌─────────────────────────────────────────────────────────┐
│ VPC                                                     │
│  ┌──────────────────┐    ┌──────────────────┐          │
│  │ Private Subnet   │    │ Private Subnet   │          │
│  │  ┌──────────┐   │    │  ┌──────────┐   │          │
│  │  │  Lambda  │───┼────┼──│   RDS    │   │          │
│  │  └──────────┘   │    │  └──────────┘   │          │
│  │       │         │    │                  │          │
│  └───────┼─────────┘    └──────────────────┘          │
│          │                                              │
│  ┌───────▼─────────┐                                   │
│  │ VPC Endpoints   │                                   │
│  │ - S3 (Gateway)  │ ← 無料                            │
│  │ - Secrets Mgr   │ ← ~$7/月                          │
│  └─────────────────┘                                   │
│                                                         │
│  ┌──────────────────┐                                  │
│  │ Public Subnet    │                                  │
│  │  ┌──────────┐   │                                  │
│  │  │ Bastion  │   │ ← スポット t4g.nano              │
│  │  └──────────┘   │   オンデマンド起動・停止          │
│  └──────────────────┘                                  │
└─────────────────────────────────────────────────────────┘
```

### 構成詳細

| コンポーネント | 設定 |
|---------------|------|
| RDS | db.t4g.micro, PostgreSQL 16, Private Subnet, 暗号化有効 |
| VPCエンドポイント | S3 Gateway（無料）, Secrets Manager Interface |
| Bastion | t4g.nano, スポットインスタンス, Public Subnet |
| DB認証情報 | Secrets Managerで管理 |
| 開発者権限 | RDS/EC2起動・停止権限（タグベース制限） |

### 開発者のDB接続フロー

```bash
# 1. Bastionを起動
aws ec2 start-instances --instance-ids i-xxxxx

# 2. SSHトンネルを張る
ssh -L 5432:<rds-endpoint>:5432 ec2-user@<bastion-ip>

# 3. ローカルから接続
psql -h localhost -p 5432 -U vecr_admin -d vecr
```

## Consequences

### メリット

- **セキュリティ**: RDSがPrivate Subnetにあり、直接インターネットに露出しない
- **コスト最適化**: NAT Gatewayの代わりにVPCエンドポイントを使用（月$30→$7）
- **柔軟性**: Bastionはオンデマンド起動でコスト削減
- **運用性**: SSHトンネルでローカルのDBツール（DBeaver, pgAdmin等）が使用可能

### デメリット

- **複雑性**: 接続にSSHトンネルが必要
- **手順**: Bastion起動→SSHトンネル→DB接続の3ステップ

### コスト見積もり（dev環境）

| リソース | 月額コスト |
|---------|-----------|
| RDS t4g.micro | ~$12-15 |
| VPCエンドポイント（Secrets Manager） | ~$7 |
| VPCエンドポイント（S3 Gateway） | 無料 |
| Bastion t4g.nano（スポット、使用時のみ） | ~$0.1-1 |
| S3 | ~$0.5 |
| Secrets Manager | ~$0.4 |
| **合計** | **~$20-24/月** |

## Related Issues

- Issue #3: AWS移行に必要なインフラ構築タスク
- Issue #9: RDSインフラ構成設計

## References

- [AWS RDS Terraform docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)
- [AWS VPC Endpoint docs](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
