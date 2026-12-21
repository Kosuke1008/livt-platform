# LIVT

**Web3 Stablecoin Infrastructure**

LIVTは、日本円建てステーブルコインJPYCによる店舗決済を、自己管理型ウォレット・決済検証・ガス代の代理負担によって実現するWeb3決済基盤です。利用者の秘密鍵を決済サーバーに預けず、オンチェーンの送金証拠を独立検証して決済を確定します。

## Architecture

```mermaid
flowchart LR
    POS["Merchant / POS"] -->|"Payment / QR"| G["Payment Gateway"]
    G -->|"Payment request"| W["LIVT Wallet"]
    W -->|"Sender-signed transaction"| G
    G -->|"Authenticated sponsorship"| F["Fee Payer"]
    F -->|"Digest signing"| K["AWS KMS"]
    K -->|"Fee payer signature"| F
    F -->|"Broadcast"| C["Kaia Network"]
    C -->|"Receipt / Transfer event"| G
    G -->|"Confirmed payment"| POS
```

| Component | Responsibility | Stack |
| --- | --- | --- |
| [Payment Gateway](payment-gateway/) | 店舗POS、認証、決済管理、オンチェーン検証、監査 | Laravel / PHP / MySQL / Sanctum |
| [Wallet](wallet/) | 利用者鍵の暗号化保存、端末内署名、暗号化バックアップ | React / TypeScript / Vite / viem |
| [Fee Payer](fee-payer/) | Fee Delegation、トランザクション検証、ガス代負担、送信 | Node.js / TypeScript / AWS KMS |

各コンポーネントは独立したアプリケーションとして動作し、HTTP APIで連携します。モノレポで開発履歴を一元管理しながら、実行環境・認証・秘密情報の境界は維持します。

## Payment Flow

1. 店舗がPOSで金額を指定し、Gatewayが支払条件と有効期限を固定したPaymentを作成。
2. 利用者がQRコードからWalletで支払い内容を確認。
3. Walletが利用者の端末内で送金トランザクションに署名。
4. Fee Delegation利用時はGatewayとFee Payerがポリシーを検証し、Fee Payerが追加署名してKaiaに送信。
5. Gatewayがreceipt、ERC-20 Transfer event、送金先、金額、chain ID、finalityを独立検証。
6. 検証成功時のみPaymentをconfirmedに更新。

## Mainnet Proof of Concept

既存の実証記録によると、Kaia Mainnet上で、送信者がガス代用のKAIAを保有せずに1 JPYCのFee Delegated決済に成功しています。

| Item | Result |
| --- | --- |
| Network | Kaia Mainnet (chain ID 8217) |
| Payment | 1 JPYC |
| Sender KAIA balance | 0 KAIA |
| Fee payer signer | AWS KMS |
| Payment status | confirmed |
| Fee payer gas cost | 0.00187957 KAIA |
| Transaction | [View on KaiaScan](https://kaiascan.io/ja/tx/0xc045b4894d6e6bbd4178422dc63bd36ecf5eee9478ad393cc1f150b942ef9779) |

これは管理された単一のpilotであり、一般公開済みの決済サービスや商用運用の完了を意味するものではありません。

## Repository Structure

```text
livt-platform/
├── payment-gateway/  # Laravel backend and merchant POS
├── wallet/           # Non-custodial web wallet
├── fee-payer/        # Self-hosted fee delegation service
└── README.md
```

## Development & Testing

```bash
git clone https://github.com/Kosuke1008/livt-platform.git
cd livt-platform
```

各コンポーネントは独立した依存関係、lockfile、設定、テストを保持します。セットアップ・起動・テストはそれぞれのREADMEを参照してください。開発・テストにはKairosと専用テストDBを使用し、本番環境と分離してください。

- [Payment Gateway](payment-gateway/README.md)
- [Wallet](wallet/README.md)
- [Fee Payer](fee-payer/README.md)

WalletのE2Eテストでは、旧リポジトリ名へのデフォルト参照を上書きするため、wallet/ から以下を実行します。

```bash
export LIVT_E2E_BACKEND_DIRECTORY="$(realpath ../payment-gateway)"
export LIVT_LIVE_BACKEND_DIRECTORY="$(realpath ../payment-gateway)"
export LIVT_FEE_PAYER_DIRECTORY="$(realpath ../fee-payer)"
corepack pnpm test:e2e:payment
```

実ネットワークを使用するreviewコマンドは通常のテストとは別扱いです。

## Security

- Non-custodial wallet：平文秘密鍵・mnemonicを決済サーバーへ送信しない。
- Independent verification：Payment snapshotとオンチェーンの送金証拠を照合。
- Gas sponsorship：Fee Payerで署名・送金条件を再検証し、Mainnet署名はAWS KMSを使用。
- Fail-closed：不一致や結果不明を成功扱いせず、送信済みの可能性がある取引を自動再送しない。
- Operational controls：Mainnet gate、kill switch、allowlist、gas budgetを分離。

秘密鍵、実環境の認証情報、.env、activation artifactをGitに追加しないでください。Mainnet運用は必ずレビュー済みrunbookに従ってください。

## Roadmap

- 決済確定とFee Delegation Attemptの監査状態の自動連携
- 複数店舗対応、永続的なreplay防止、予算・レート制限
- Passkey / WebAuthn、生体認証、鍵の復旧UX改善
- Native wallet app
- 実店舗での段階的な実証、監視と運用の強化
- 追加ネットワーク対応の検討

## Documentation

- [Payment flow](payment-gateway/docs/livt-wallet-payment-flow.md)
- [Mainnet pilot runbook](payment-gateway/docs/mainnet-1-jpyc-pilot-runbook.md)
- [Mainnet readiness](payment-gateway/docs/mainnet-readiness-runbook.md)
- [Self-hosted fee payer](payment-gateway/docs/self-hosted-mainnet-fee-payer-runbook.md)
- [Browser testing](wallet/docs/payment-browser-testing.md)

---

LIVT — Web3 Stablecoin Infrastructure
