# Demo 與部署注意事項

Demo 影片（網頁版 + 讀卡機）：https://www.youtube.com/watch?v=MFzoVMOGYjg

## 組成

| 元件 | 在哪裡跑 |
| --- | --- |
| HiPKI LocalSignServer + 讀卡機 | 使用者的電腦 |
| 網頁版（靜態檔案）與證明金鑰 | 任一 HTTPS 主機 |
| go-zkid-verifier | x86_64 Linux 主機 |

## 驗證伺服器主機

- CPU 需支援 BMI2/ADX（Intel Broadwell 2014 以後）。較舊的 CPU 見 [#1](https://github.com/Ptt-official-app/innovation-labs/issues/1)。
- 建議 4 vCPU / 8 GB RAM 以上；驗證金鑰解壓後約 880 MB。
- 設定 `APP_ID`（31 個 hex 字元，所有客戶端一致）、`CORS_ORIGIN`（網頁的 origin）。
- 正式環境保留 `SMT_ROOT_ENFORCE`、`ISSUER_CERT_ENFORCE` 的預設值（啟用），不要設 `DEBUG_TOKEN`。
- 前面放 HTTPS 反向代理；資料庫（匿名識別）需備份。

## 網頁版

- 需要安全環境（HTTPS 或 localhost）以及 cross-origin isolation headers（見 `web/public/_headers`）。
- `VITE_VERIFIER_BASE_URL` 是建置時寫入的。
- 目前不支援無痕模式（OPFS 無法使用）。
- 同一張卡對同一個 `APP_ID` 只能註冊一次，重複送出會得到 `nullifier already registered`。
