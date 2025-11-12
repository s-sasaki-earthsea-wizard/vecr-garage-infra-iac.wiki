# AWS IAM Profile Setup

このガイドでは、vecr-garage プロジェクトで作成されたIAMユーザーを使用して、AWS CLIのプロファイルを設定する手順を説明します。

## 前提条件

- AWS CLI がインストールされていること
- 管理者から以下の情報を受け取っていること：
  - IAMユーザー名（例: `vecr-garage-dev-yourname@example.com`）
  - 初期パスワード
  - アクセスキーID
  - シークレットアクセスキー
  - AWSアカウントID（例: `575907694783`）

## ステップ1: コンソールログインとパスワード変更

### 1.1 初回ログイン

1. AWSコンソールにアクセス: https://console.aws.amazon.com/
2. **IAM user** を選択
3. **Account ID (12 digits)** にアカウントIDを入力
4. **IAM user name** に管理者から受け取ったIAMユーザー名を入力
5. **Password** に初期パスワードを入力

### 1.2 パスワード変更

初回ログイン時にパスワード変更が求められます：

1. **Old password**: 初期パスワードを入力
2. **New password**: 新しいパスワードを入力（推奨: 16文字以上、大小英数字・記号を含む）
3. **Confirm new password**: 新しいパスワードを再入力
4. **Confirm password change** をクリック

> **💡 Tip**: 1Passwordなどのパスワードマネージャーで管理することを推奨します。

## ステップ2: AWS CLI プロファイルの設定

### 2.1 プロファイルの追加

ターミナルで以下のコマンドを実行：

```bash
aws configure --profile vecr-garage-dev-<yourname>
```

> **注意**: `<yourname>` は自分のユーザー名に置き換えてください（例: `rin`）

### 2.2 認証情報の入力

以下を入力：

```
AWS Access Key ID [None]: AKIAXXXXXXXXXXXXXXXX  # 管理者から受け取ったアクセスキーID
AWS Secret Access Key [None]: ****************************************  # シークレットアクセスキー
Default region name [None]: ap-northeast-1  # 東京リージョン
Default output format [None]: json  # または yaml, text
```

### 2.3 設定の確認

```bash
# プロファイル一覧の確認
cat ~/.aws/credentials

# 設定したプロファイルでの動作確認
aws sts get-caller-identity --profile vecr-garage-dev-<yourname>
```

正しく設定できていれば、以下のような出力が得られます：

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "XXXXXXXXXXXXX",
    "Arn": "arn:aws:iam::575907694783:user/vecr-garage-dev-yourname@example.com"
}
```

## ステップ3: プロジェクトリソースへのアクセステスト

### 3.1 Secrets Manager からAPIキーを取得

```bash
aws secretsmanager get-secret-value \
  --secret-id vecr-garage-dev-secrets-v1 \
  --profile vecr-garage-dev-<yourname> \
  | jq -r '.SecretString | fromjson | .open_router_api_key'
```

成功すると、OpenRouter APIキーが表示されます：

```
sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 3.2 S3バケットへのアクセス

```bash
# バケット一覧の確認
aws s3 ls --profile vecr-garage-dev-<yourname>

# プロジェクトバケットの内容確認
aws s3 ls s3://vecr-garage-dev/ --profile vecr-garage-dev-<yourname>

# ファイルのアップロード（テスト）
echo "Hello from $(whoami)" > /tmp/test.txt
aws s3 cp /tmp/test.txt s3://vecr-garage-dev/test-$(whoami).txt --profile vecr-garage-dev-<yourname>
```

## ステップ4: デフォルトプロファイルの設定（オプション）

毎回 `--profile` を指定するのが面倒な場合、環境変数で設定できます：

### Bash/Zsh の場合

`~/.bashrc` または `~/.zshrc` に追加：

```bash
export AWS_PROFILE=vecr-garage-dev-<yourname>
```

設定を反映：

```bash
source ~/.bashrc  # または source ~/.zshrc
```

### Fish の場合

```fish
set -Ux AWS_PROFILE vecr-garage-dev-<yourname>
```

## トラブルシューティング

### ❌ AccessDeniedException が発生する

**症状:**
```
An error occurred (AccessDeniedException) when calling the GetSecretValue operation
```

**原因と対処:**
- プロファイル名が間違っている → `aws configure list --profile <profile-name>` で確認
- IAMユーザーの権限が付与されていない → 管理者に確認

### ❌ InvalidClientTokenId が発生する

**症状:**
```
An error occurred (InvalidClientTokenId) when calling the GetCallerIdentity operation
```

**原因と対処:**
- アクセスキーIDが間違っている → `~/.aws/credentials` を確認
- アクセスキーが無効化されている → 管理者に確認

### ❌ SignatureDoesNotMatch が発生する

**症状:**
```
An error occurred (SignatureDoesNotMatch) when calling the GetCallerIdentity operation
```

**原因と対処:**
- シークレットアクセスキーが間違っている → `aws configure --profile <profile-name>` で再設定

## 関連リンク

- [プロジェクトREADME](../blob/main/README.md)
- [Terraform tfvars example](../blob/main/terraform.tfvars.example)
- [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

## 質問・問題がある場合

- Discord等で気軽に問い合わせてください

---

最終更新: 2025-11-12
