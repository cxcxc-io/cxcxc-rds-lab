# cxcxc-rds-lab

雲育鏈課程「雲端必備技能 - 資料庫上雲的主流路線-Amazon RDS」的練習檔案。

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

4. 設定好連線資訊後，先還原，再建應用帳號：

   ```
   pg_restore --no-privileges -d reviews cxcxc-rds-lab/backup/reviews.dump
   psql -c "ANALYZE reviews;" -c "SELECT count(*) FROM reviews;"
   ```

   會看到 1000000。備份檔裡帶著原本給 `cxcxc_app` 的權限，`--no-privileges` 會略過這一段，所以不用先建帳號。

5. 建應用帳號，只給需要的權限：

   ```
   psql -c "CREATE ROLE cxcxc_app LOGIN;"
   psql -c "\password cxcxc_app"
   psql -c "GRANT SELECT, INSERT, UPDATE ON reviews TO cxcxc_app;"
   ```

   沒有執行 `GRANT` 之前，用 `cxcxc_app` 新增評論會出現 `permission denied for table reviews`。

## 備份檔的內容

- 一張 `reviews` 表，只有主鍵，沒有其他索引。索引留到課程中自己加，才看得出前後差別。
- 評論由短句隨機組成，不是真實學員評論，來源欄一律標「練習資料」。
- 沒有任何密碼。

## 費用提醒

EC2、公有 IP、RDS、Secrets Manager 代管的密碼、快照都會收費，放著不用也會。當天不接著做，就照下面的順序清掉，下次再重建。

## 清理順序

1. 有唯讀複本就先刪複本，等 `cxcxc-reviews-db` 回到「可用」再刪它。不需要資料就不要留快照和自動備份。留了快照，用完也要刪。
2. 自己有另外建 CloudWatch 警示和 SNS 主題才需要刪，課程主線不會建。
3. 在 EC2 的 IAM 角色刪掉內嵌政策 `ConnectReviewsDb`。有做 IAM 資料庫驗證才會有。
4. 刪除資料庫子網路群組 `cxcxc-rds-subnets` 和安全群組 `cxcxc-rds-sg`。這兩個沒刪，堆疊會刪不掉 VPC。
5. 刪除 CloudFormation 堆疊 `cxcxc-rds-lab`。
6. 到 S3 看有沒有 `cf-templates` 開頭的儲存貯體，那是上傳範本時自動建立的。裡面的 `cxcxc-rds-lab.yaml` 可以刪；儲存貯體沒有別的檔案才刪。
7. 建複本時如果開著 Enhanced Monitoring，IAM 會多一個 `rds-monitoring-role`，沒有其他用途就刪掉。
