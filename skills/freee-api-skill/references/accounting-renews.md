# Renews

## 概要

取引（収入・支出）の+更新

## エンドポイント一覧

### POST /api/1/deals/{id}/renews

操作: 取引（収入・支出）の+更新の作成

説明: 概要 指定した事業所の取引（収入・支出）の+更新を作成する 定義 issue_date : 発生日 due_date : 支払期日 amount : 金額 due_amount : 支払残額 type income : 収入 expense : 支出 details : 取引の明細行 accruals : 取引の債権債務行 renews : 取引の+更新行 payments : 取引の支払行 from_walletable_type bank_account : 銀行口座 credit_card : クレジットカード wallet : 現金 private_account_item : プライベート資金（法人の場合は役員貸付金もしくは役員借入金、個人の場合は事業主貸もしくは事業主借） 注意点 本APIではdetails(取引の明細行)、accruals(債権債務行)、renewsのdetails(+更新の明細行)のみ操作可能です。 本APIで取引を更新すると、消費税の計算方法は必ず内税方式が選択されます。 ほかの操作と同時に実行されて処理が競合した場合は409エラーが返ります。何も保存...

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 取引ID |

### リクエストボディ

(必須)

- company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
- update_date (必須): string - 更新日 (yyyy-mm-dd) 例: `2019-12-17`
- renew_target_id (必須): integer(int64) - +更新対象行ID (details(取引の明細行), accruals(債権債務行), renewsのdetails(+更新の明細行)のIDを指定)  例: `1` (最小: 1)
- details (必須): array[object] - +更新の明細行
  配列の要素:
    - account_item_id (必須): integer(int64) - 勘定科目ID 例: `1` (最小: 1)
    - tax_code (必須): integer(int64) - 税区分コード 例: `1` (最小: 0, 最大: 2147483647)
    - amount (必須): integer(int64) - 取引金額（円・税込で指定してください）<br>
マイナスの値を指定した場合、控除・マイナス行として登録されます。<br>
上記以外の値を指定した場合、通常行として登録されます。
 例: `1080` (最小: -9223372036854776000, 最大: 9223372036854776000)
    - vat (任意): integer(int64) - 消費税額（円。指定しない場合は自動で計算されます） 例: `80` (最小: -9223372036854776000, 最大: 9223372036854776000)
    - item_id (任意): integer(int64) - 品目ID 例: `1` (最小: 1)
    - section_id (任意): integer(int64) - 部門ID 例: `1` (最小: 1)
    - partner_id (任意): integer(int64) - 取引先ID 例: `1` (最小: 0)
    - tag_ids (任意): array[integer] - メモタグID 例: `[1,2,3]`
    - segment_1_tag_id (任意): integer(int64) - セグメント１タグID 例: `1` (最小: 1)
    - segment_2_tag_id (任意): integer(int64) - セグメント２タグID 例: `1` (最小: 1)
    - segment_3_tag_id (任意): integer(int64) - セグメント３タグID 例: `1` (最小: 1)
    - description (任意): string - 備考 例: `備考`

### レスポンス (201)

- deal (必須): object
  - id (必須): integer(int64) - 取引ID 例: `101` (最小: 1)
  - company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
  - issue_date (必須): string - 発生日 (yyyy-mm-dd) 例: `2019-12-17`
  - due_date (任意): string - 支払期日 (yyyy-mm-dd)。支払期日が設定されていない場合はnullを返します。 例: `2019-12-17`
  - amount (必須): integer(int64) - 金額（円・税込） 例: `5250` (最小: -9223372036854776000, 最大: 9223372036854776000)
  - due_amount (任意): integer(int64) - 支払残額（円）。決済が完了している場合は0を返します。 例: `0`
  - type (任意): string - 収支区分 (収入: income, 支出: expense) (選択肢: income, expense) 例: `expense`
  - partner_id (必須): integer(int64) - 取引先ID。取引先が設定されていない場合はnullを返します。 例: `201`
  - partner_code (任意): string - 取引先コード。事業所の設定で取引先コードの利用が無効の場合、または取引先が設定されていない場合はnullを返します。 例: `code001`
  - ref_number (任意): string - 管理番号。設定されていない場合はnullを返します。 例: `123-456`
  - status (必須): string - 決済状況 (未決済: unsettled, 完了: settled) (選択肢: unsettled, settled) 例: `settled`
  - deal_origin_name (任意): string - 取引の登録元の表示名（例: 手動, freee請求書, 自動で経理, 経費精算）。登録元の機能・連携アプリによって値が異なります。 例: `手動`
  - details (任意): array[object] - 取引の明細行
  - accruals (任意): array[object] - 取引の債権債務行。一覧の取得（GET /api/1/deals）または取引の取得（GET /api/1/deals/{id}）でクエリパラメータaccruals=withを指定し、かつ債権債務行が存在する場合のみレスポンスに含まれます。
  - renews (任意): array[object] - 取引の+更新行。+更新行が存在しない場合、キー自体がレスポンスに含まれません。
  - payments (任意): array[object] - 取引の支払行。支払行が存在しない場合、キー自体がレスポンスに含まれません。決済行単位の配列のため、1回の決済でも口座タグの組合せによって複数の要素に分かれることがあります。各行のタグは口座タグ設定に基づくサーバー決定値のため、detailsのタグと一致しないことがあります。+更新による決済行は含まれず、renewsに出力されます。
  - receipts (任意): array[object] - 取引に添付されたファイルボックス（証憑ファイル）

### PUT /api/1/deals/{id}/renews/{renew_id}

操作: 取引（収入・支出）の+更新の更新

説明: 概要 指定した事業所の取引（収入・支出）の+更新を更新する 定義 issue_date : 発生日 due_date : 支払期日 amount : 金額 due_amount : 支払残額 type income : 収入 expense : 支出 details : 取引の明細行 accruals : 取引の債権債務行 renews : 取引の+更新行 payments : 取引の支払行 from_walletable_type bank_account : 銀行口座 credit_card : クレジットカード wallet : 現金 private_account_item : プライベート資金（法人の場合は役員貸付金もしくは役員借入金、個人の場合は事業主貸もしくは事業主借） 注意点 本APIでは+更新の更新のみ可能です。取引や支払行に対する更新はできません。 renew_idにはrenewsのid(+更新ID)を指定してください。renewsのdetailsのid(+更新の明細行ID)を指定できません。 月締めされている仕訳に紐づく＋更新行の編集・削除はできません。 承認済み...

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 取引ID |
| renew_id | path | はい | integer(int64) | +更新ID |

### リクエストボディ

(必須)

- company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
- update_date (必須): string - 更新日 (yyyy-mm-dd) 例: `2019-12-17`
- details (必須): array[object] - +更新の明細行
  配列の要素:
    - account_item_id (必須): integer(int64) - 勘定科目ID 例: `1` (最小: 1)
    - tax_code (必須): integer(int64) - 税区分コード 例: `1` (最小: 0, 最大: 2147483647)
    - amount (必須): integer(int64) - 取引金額（円・税込で指定してください）<br>
マイナスの値を指定した場合、控除・マイナス行として登録されます。<br>
上記以外の値を指定した場合、通常行として登録されます。
 例: `1080` (最小: -9223372036854776000, 最大: 9223372036854776000)
    - vat (任意): integer(int64) - 消費税額（円。指定しない場合は自動で計算されます） 例: `80` (最小: -9223372036854776000, 最大: 9223372036854776000)
    - item_id (任意): integer(int64) - 品目ID 例: `1` (最小: 1)
    - section_id (任意): integer(int64) - 部門ID 例: `1` (最小: 1)
    - partner_id (任意): integer(int64) - 取引先ID 例: `1` (最小: 0)
    - tag_ids (任意): array[integer] - メモタグID 例: `[1,2,3]`
    - segment_1_tag_id (任意): integer(int64) - セグメント１タグID 例: `1` (最小: 1)
    - segment_2_tag_id (任意): integer(int64) - セグメント２タグID 例: `1` (最小: 1)
    - segment_3_tag_id (任意): integer(int64) - セグメント３タグID 例: `1` (最小: 1)
    - description (任意): string - 備考 例: `備考`

### レスポンス (200)

- deal (必須): object
  - id (必須): integer(int64) - 取引ID 例: `101` (最小: 1)
  - company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
  - issue_date (必須): string - 発生日 (yyyy-mm-dd) 例: `2019-12-17`
  - due_date (任意): string - 支払期日 (yyyy-mm-dd)。支払期日が設定されていない場合はnullを返します。 例: `2019-12-17`
  - amount (必須): integer(int64) - 金額（円・税込） 例: `5250` (最小: -9223372036854776000, 最大: 9223372036854776000)
  - due_amount (任意): integer(int64) - 支払残額（円）。決済が完了している場合は0を返します。 例: `0`
  - type (任意): string - 収支区分 (収入: income, 支出: expense) (選択肢: income, expense) 例: `expense`
  - partner_id (必須): integer(int64) - 取引先ID。取引先が設定されていない場合はnullを返します。 例: `201`
  - partner_code (任意): string - 取引先コード。事業所の設定で取引先コードの利用が無効の場合、または取引先が設定されていない場合はnullを返します。 例: `code001`
  - ref_number (任意): string - 管理番号。設定されていない場合はnullを返します。 例: `123-456`
  - status (必須): string - 決済状況 (未決済: unsettled, 完了: settled) (選択肢: unsettled, settled) 例: `settled`
  - deal_origin_name (任意): string - 取引の登録元の表示名（例: 手動, freee請求書, 自動で経理, 経費精算）。登録元の機能・連携アプリによって値が異なります。 例: `手動`
  - details (任意): array[object] - 取引の明細行
  - accruals (任意): array[object] - 取引の債権債務行。一覧の取得（GET /api/1/deals）または取引の取得（GET /api/1/deals/{id}）でクエリパラメータaccruals=withを指定し、かつ債権債務行が存在する場合のみレスポンスに含まれます。
  - renews (任意): array[object] - 取引の+更新行。+更新行が存在しない場合、キー自体がレスポンスに含まれません。
  - payments (任意): array[object] - 取引の支払行。支払行が存在しない場合、キー自体がレスポンスに含まれません。決済行単位の配列のため、1回の決済でも口座タグの組合せによって複数の要素に分かれることがあります。各行のタグは口座タグ設定に基づくサーバー決定値のため、detailsのタグと一致しないことがあります。+更新による決済行は含まれず、renewsに出力されます。
  - receipts (任意): array[object] - 取引に添付されたファイルボックス（証憑ファイル）

### DELETE /api/1/deals/{id}/renews/{renew_id}

操作: 取引（収入・支出）の+更新の削除

説明: 概要 指定した事業所の取引（収入・支出）の+更新を削除する 注意点 本APIでは+更新の削除のみ可能です。取引や支払行に対する削除はできません。 renew_idにはrenewsのid(+更新ID)を指定してください。renewsのdetailsのid(+更新の明細行ID)を指定できません。 月締めされている仕訳に紐づく＋更新行の編集・削除はできません。 承認済み仕訳に紐づく＋更新行の編集・削除は管理者権限のユーザーのみ可能です。 本APIで取引を更新すると、消費税の計算方法は必ず内税方式が選択されます。 ほかの操作と同時に実行されて処理が競合した場合は409エラーが返ります。何も保存されていないので、取引を取得し直してから、もう一度呼んでください。

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 取引ID |
| renew_id | path | はい | integer(int64) | +更新ID |
| company_id | query | はい | integer(int64) | 事業所ID |

### レスポンス (200)

- deal (必須): object
  - id (必須): integer(int64) - 取引ID 例: `101` (最小: 1)
  - company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
  - issue_date (必須): string - 発生日 (yyyy-mm-dd) 例: `2019-12-17`
  - due_date (任意): string - 支払期日 (yyyy-mm-dd)。支払期日が設定されていない場合はnullを返します。 例: `2019-12-17`
  - amount (必須): integer(int64) - 金額（円・税込） 例: `5250` (最小: -9223372036854776000, 最大: 9223372036854776000)
  - due_amount (任意): integer(int64) - 支払残額（円）。決済が完了している場合は0を返します。 例: `0`
  - type (任意): string - 収支区分 (収入: income, 支出: expense) (選択肢: income, expense) 例: `expense`
  - partner_id (必須): integer(int64) - 取引先ID。取引先が設定されていない場合はnullを返します。 例: `201`
  - partner_code (任意): string - 取引先コード。事業所の設定で取引先コードの利用が無効の場合、または取引先が設定されていない場合はnullを返します。 例: `code001`
  - ref_number (任意): string - 管理番号。設定されていない場合はnullを返します。 例: `123-456`
  - status (必須): string - 決済状況 (未決済: unsettled, 完了: settled) (選択肢: unsettled, settled) 例: `settled`
  - deal_origin_name (任意): string - 取引の登録元の表示名（例: 手動, freee請求書, 自動で経理, 経費精算）。登録元の機能・連携アプリによって値が異なります。 例: `手動`
  - details (任意): array[object] - 取引の明細行
  - accruals (任意): array[object] - 取引の債権債務行。一覧の取得（GET /api/1/deals）または取引の取得（GET /api/1/deals/{id}）でクエリパラメータaccruals=withを指定し、かつ債権債務行が存在する場合のみレスポンスに含まれます。
  - renews (任意): array[object] - 取引の+更新行。+更新行が存在しない場合、キー自体がレスポンスに含まれません。
  - payments (任意): array[object] - 取引の支払行。支払行が存在しない場合、キー自体がレスポンスに含まれません。決済行単位の配列のため、1回の決済でも口座タグの組合せによって複数の要素に分かれることがあります。各行のタグは口座タグ設定に基づくサーバー決定値のため、detailsのタグと一致しないことがあります。+更新による決済行は含まれず、renewsに出力されます。
  - receipts (任意): array[object] - 取引に添付されたファイルボックス（証憑ファイル）

### POST /api/1/deals/{id}/renews/bulk_create

操作: 取引（収入・支出）の+更新の一括作成

説明: 1つの作成元から、＋更新をまとめて作成します。作成元が複数あるときは、作成元ごとに呼びます。 ### 制約 - renewsは1〜200件です。 - 振替先の行（renews[].details）は、リクエスト全体の合計で200本までです。 ### 注意点 - 作成できない＋更新が含まれていた場合、全件失敗となります。 - 任意の項目はnullを送っても、省略したときと同じに扱います。 - 2回目を作るときは、返ってきたdata[].details[].idを次の呼び出しのrenew_target_idに指定します。 - 同じ取引が別の操作で書き換えられた場合は409エラーが返ります。何も保存されていないので、取引を取得し直してから、もう一度呼んでください。

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 取引ID |

### リクエストボディ

(必須)

- company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
- renew_target_id (必須): integer(int64) - 作成元の行のID。取引の明細行のIDか、＋更新の明細行のIDを指定する。債権債務行は指定できない 例: `9001`
- renews (必須): array[object] - 作成する＋更新（1〜200件）
  配列の要素:
    - update_date (必須): string(date) - ＋更新日（振替日）。同じ日付を複数指定できる 例: `2026-05-31`
    - details (必須): array[object] - 振替先の行（1行以上）

### レスポンス (201)

作成した＋更新

- data (必須): array[object] - 作成・更新した＋更新。リクエストのrenewsと同じ順・同じ件数
  配列の要素:
    - id (必須): integer(int64) - ＋更新のID 例: `55001`
    - update_date (必須): string(date) - ＋更新日 例: `2026-05-31`
    - renew_target_id (必須): integer(int64) - 作成元の行のID 例: `9001`
    - renew_target_type (必須): string - 作成元の種類。detailは取引の明細行（1回目）、renewは＋更新の明細行（2回目以降） (選択肢: detail, renew) 例: `detail`
    - details (必須): array[object] - 振替先の行。リクエストのdetailsと同じ順

### PUT /api/1/deals/{id}/renews/bulk_update

操作: 取引（収入・支出）の+更新の一括更新

説明: 同じ取引の＋更新をまとめて更新します。振替先の行の内容を置き換えます。＋更新日と金額は変えられません。 ### 制約 - renewsは1〜200件です。同じIDを重複して指定できません。 - 振替先の行（renews[].details）は、リクエスト全体の合計で200本までです。 - 取引の取得（GET /api/1/deals/{id}）のrenews[].renew_target_typeがaccrualの＋更新（決済の＋更新）は、指定できません。 ### 注意点 - 更新できない＋更新が含まれていた場合、全件失敗となります。 - 置き換えのため、変えない項目も今の値を送ります。省略した任意の項目は未設定になります。ただし、取引先は作成元の行の取引先を引き継ぎ、消費税額は税区分から計算し直します。 - 任意の項目はnullを送っても、省略したときと同じに扱います。 - 取引先を省略した行の作成元の行（1回目の振替先の行）も同じリクエストで更新するときは、更新後の取引先を引き継ぎます。 - 2回目がある1回目の振替先の行を更新すると、その2回目の逆仕訳の行（1回目を打ち消す行）の...

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 取引ID |

### リクエストボディ

(必須)

- company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
- renews (必須): array[object] - 更新する＋更新（1〜200件）
  配列の要素:
    - id (必須): integer(int64) - ＋更新のID 例: `55006`
    - details (必須): array[object] - 振替先の行。その＋更新が持つ行をすべて指定する（行の追加・削除はできない）

### レスポンス (200)

更新後の＋更新

- data (必須): array[object] - 作成・更新した＋更新。リクエストのrenewsと同じ順・同じ件数
  配列の要素:
    - id (必須): integer(int64) - ＋更新のID 例: `55001`
    - update_date (必須): string(date) - ＋更新日 例: `2026-05-31`
    - renew_target_id (必須): integer(int64) - 作成元の行のID 例: `9001`
    - renew_target_type (必須): string - 作成元の種類。detailは取引の明細行（1回目）、renewは＋更新の明細行（2回目以降） (選択肢: detail, renew) 例: `detail`
    - details (必須): array[object] - 振替先の行。リクエストのdetailsと同じ順

### POST /api/1/deals/{id}/renews/bulk_delete

操作: 取引（収入・支出）の+更新の一括削除

説明: 同じ取引の＋更新をまとめて削除します。指定した＋更新を作成元にした2回目以降も、一緒に削除されます。 ### 制約 - renew_idsは1〜200件です。同じIDを重複して指定できません。 - 取引の取得（GET /api/1/deals/{id}）のrenews[].renew_target_typeがaccrualの＋更新（決済の＋更新）は、指定できません。 ### 注意点 - 削除できない＋更新が含まれていた場合、全件失敗となります。 - 一緒に削除される2回目以降は、応答では分かりません。削除の前に、取引の取得（GET /api/1/deals/{id}）のrenews[]で確かめられます（削除する＋更新の明細行のIDをrenew_target_idに持つものが、その2回目です）。 - 同じ取引が別の操作で書き換えられた場合は409エラーが返ります。何も保存されていないので、取引を取得し直してから、もう一度呼んでください。

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 取引ID |

### リクエストボディ

(必須)

- company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
- renew_ids (必須): array[integer] - 削除する＋更新のID（1〜200件） 例: `[55001,55002]`

### レスポンス (204)

削除した



## 参考情報

- freee API公式ドキュメント: https://developer.freee.co.jp/docs
- OpenAPIスキーマ: [accounting-api-schema.json](../../openapi/accounting-api-schema.json)
