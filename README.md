# cxcxc-rds-lab

雲育鏈「A09 資料庫上雲：RDS for PostgreSQL」課程的練習檔案（課名暫定）。

上一門資料庫課留下一份課程評論的備份檔。這門課用它把 100 萬筆評論放上 Amazon RDS，再一件一件確認：哪些事交給 AWS、哪些還是要自己顧。沒上過前一門課也能直接開始。

## 檔案

| 位置 | 內容 |
|---|---|
| `cloudformation/cxcxc-rds-lab.yaml` | 一鍵建好網路和一台連線用的 EC2，不包含 RDS |
| `backup/reviews.dump` | 100 萬筆練習評論的備份檔，約 13 MB，用 PostgreSQL 18.7 的 `pg_dump` 產生 |
| `bench/latest20.sql` | 壓測用的查詢：最新 20 則公開評論 |
| `iam/connect-reviews-db.json` | IAM 資料庫驗證用的政策，帳號 ID 和資源 ID 要換成自己的 |

## 怎麼用

1. 在 AWS 雪梨區（ap-southeast-2）用 `cloudformation/cxcxc-rds-lab.yaml` 建立堆疊。
2. 照課程在主控台建立 RDS，放在範本建好的私有子網路。
3. 用 Session Manager 連進 EC2，下載這個 repo：

   ```
   cd ~
   git clone https://github.com/cxcxc-io/cxcxc-rds-lab.git
   ```

4. 設定好連線資訊後，先建應用帳號，再還原：

   ```
   psql -c "CREATE ROLE cxcxc_app LOGIN;"
   pg_restore -d reviews cxcxc-rds-lab/backup/reviews.dump
   psql -c "ANALYZE reviews;" -c "SELECT count(*) FROM reviews;"
   ```

   會看到 1000000。先建帳號是因為備份檔裡有給 `cxcxc_app` 的權限，帳號不存在會出現 `role "cxcxc_app" does not exist`。

## 備份檔的內容

- 一張 `reviews` 表，只有主鍵，沒有其他索引。索引留到課程中自己加，才看得出前後差別。
- 評論由短句隨機組成，不是真實學員評論，來源欄一律標「練習資料」。
- 沒有任何密碼。

## 費用提醒

EC2、公有 IP、RDS、快照都會收費。做完照課程最後一個單元清理，RDS 要先刪，再刪 CloudFormation 堆疊。
