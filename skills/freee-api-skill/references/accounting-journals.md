# Journals

## 概要

仕訳帳

## エンドポイント一覧

### GET /api/1/journals

操作: 仕訳帳のダウンロード要求

説明: 概要 指定した事業所の仕訳帳ファイルの作成を依頼する（非同期処理） 本APIはファイル作成のリクエストを受け付けるのみで、ファイルは非同期で作成されます。レスポンスの id（受け付けID）を使って、仕訳帳のステータスの取得（GET /api/1/journals/reports/{id}/status）でステータスを確認し、uploaded になったら仕訳帳のダウンロード（GET /api/1/journals/reports/{id}/download）でファイルを取得してください。 生成されるファイルのファイル形式と出力項目に関しては、ヘルプページをご参照ください。download_type ごとの詳細は以下をご参照ください。 generic (旧CSV) generic_v2 (新CSV（freee汎用形式）) csv (弥生会計) pdf (PDF) 注意点 start_date・end_date を指定しない場合は、当期の会計年度の開始日・終了日が自動で設定されます。 encoding は download_type が generic・generic_v2 の場合のみ指定で...

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| download_type | query | はい | string | ダウンロード形式
* `generic` - 旧CSV形式
* `generic_v2` - 新CSV形式（freee汎用形式）
* `csv` - 弥生会計形式のCSV
* `pdf` - PDF形式 (選択肢: generic, generic_v2, csv, pdf) |
| encoding | query | いいえ | string | 出力ファイルの文字コード。download_type が generic・generic_v2 の場合のみ指定できます。未指定の場合は sjis になります。
* `sjis` - Shift_JIS
* `utf-8` - UTF-8 (選択肢: sjis, utf-8) |
| company_id | query | はい | integer(int64) | 事業所ID。/api/1/companies（事業所一覧の取得）で取得できます。 |
| visible_tags[] | query | いいえ | array[string] | 補助科目やコメントとして出力する項目。download_type が generic・csv・pdf の場合のみ指定できます。
* `partner` - 取引先タグ
* `item` - 品目タグ
* `tag` - メモタグ
* `section` - 部門タグ
* `description` - 備考欄
* `wallet_txn_description` - 明細の備考欄
* `segment_1_tag` - セグメント１タグ（download_type:generic のみ）
* `segment_2_tag` - セグメント２タグ（download_type:generic のみ）
* `segment_3_tag` - セグメント３タグ（download_type:generic のみ）
* `all` - セグメントタグを除く上記すべてを有効として扱います。セグメントが必要な場合は all ではなく segment_1_tag・segment_2_tag・segment_3_tag を個別に指定してください。 |
| visible_ids[] | query | いいえ | array[string] | 追加出力するID項目。download_type が generic の場合のみ指定できます。
* `deal_id` - 取引ID
* `transfer_id` - 取引（振替）ID
* `manual_journal_id` - 振替伝票ID |
| start_date | query | いいえ | string | 取得開始日（yyyy-mm-dd）。未指定の場合は当期の会計年度の開始日になります。 |
| end_date | query | いいえ | string | 取得終了日（yyyy-mm-dd）。未指定の場合は当期の会計年度の終了日になります。 |

### GET /api/1/journals/reports/{id}/status

操作: 仕訳帳のステータスの取得

説明: 概要 仕訳帳のダウンロードリクエストのステータスを取得する 仕訳帳のダウンロード要求（GET /api/1/journals）のレスポンスで返る id（受け付けID）を指定します。status が uploaded になると、レスポンスに download_url（仕訳帳のダウンロード（GET /api/1/journals/reports/{id}/download）のURL）が含まれます。 注意点 status が failed の場合はファイルの作成に失敗しています。仕訳帳のダウンロード要求（GET /api/1/journals）から再度やり直してください。 指定した id が存在しない場合は 404 エラーになります。

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| company_id | query | はい | integer(int64) | 事業所ID。/api/1/companies（事業所一覧の取得）で取得できます。 |
| id | path | はい | integer(int64) | 受け付けID。仕訳帳のダウンロード要求（GET /api/1/journals）のレスポンスで返る id を指定します。 |

### レスポンス (200)

- journals (必須): object
  - id (必須): integer(int64) - 受け付けID。仕訳帳のダウンロード要求（GET /api/1/journals）のレスポンスで返る id です。 例: `1` (最小: 1)
  - company_id (必須): integer(int64) - 事業所ID 例: `1` (最小: 1)
  - download_type (必須): string - ダウンロード形式
* `generic` - 旧CSV形式
* `generic_v2` - 新CSV形式（freee汎用形式）
* `csv` - 弥生会計形式のCSV
* `pdf` - PDF形式 (選択肢: generic, generic_v2, csv, pdf) 例: `csv`
  - encoding (必須): string - 出力ファイルの文字コード。download_type が csv の場合は常に sjis、pdf の場合は null になります。 (選択肢: sjis, utf-8) 例: `sjis`
  - status (必須): string - ダウンロードリクエストのステータス
* `enqueued` - 実行待ち
* `working` - 実行中
* `uploaded` - 準備完了（仕訳帳のダウンロード（GET /api/1/journals/reports/{id}/download）でダウンロードできます）
* `failed` - ファイルの作成に失敗（仕訳帳のダウンロード要求（GET /api/1/journals）から再度やり直してください） (選択肢: enqueued, working, uploaded, failed) 例: `enqueued`
  - start_date (必須): string - 取得開始日（yyyy-mm-dd） 例: `2019-12-17`
  - end_date (必須): string - 取得終了日（yyyy-mm-dd） 例: `2019-12-17`
  - visible_tags (任意): array[string] - 補助科目やコメントとして出力する項目。ダウンロード要求時に visible_tags を指定した場合のみ返ります。all を指定した場合は展開された個別の項目が返ります。
  - visible_ids (任意): array[string] - 追加出力するID項目。ダウンロード要求時に visible_ids を指定した場合のみ返ります。
  - download_url (任意): string - 仕訳帳のダウンロード（GET /api/1/journals/reports/{id}/download）用URL。status が uploaded の場合のみ返ります。 例: `https://api.freee.co.jp/api/1/journals/reports/1/download`

### GET /api/1/journals/reports/{id}/download

操作: 仕訳帳のダウンロード

説明: 概要 作成が完了した仕訳帳ファイルをダウンロードする 仕訳帳のステータスの取得（GET /api/1/journals/reports/{id}/status）で status が uploaded になった後に呼び出してください。ファイルは仕訳帳のダウンロード要求（GET /api/1/journals）で指定した download_type に応じて CSV（text/csv）または PDF（application/pdf）で返ります。 注意点 ファイルの作成が完了していない場合や、指定した id が存在しない場合は 404 エラーになります。

### パラメータ

| 名前 | 位置 | 必須 | 型 | 説明 |
|------|------|------|-----|------|
| id | path | はい | integer(int64) | 受け付けID。仕訳帳のダウンロード要求（GET /api/1/journals）のレスポンスで返る id を指定します。 |
| company_id | query | はい | integer(int64) | 事業所ID。/api/1/companies（事業所一覧の取得）で取得できます。 |

### レスポンス (200)

### POST /api/1/journals/search

操作: 仕訳帳の仕訳一覧の取得

説明: ## 概要 指定した事業所の仕訳を、仕訳帳と同じ検索条件で絞り込んで取得します。検索条件はリクエストボディで指定します。 ## 定義 - `debit` / `credit`: 仕訳の借方行・貸方行。配列の順が表示順です。 - 消費税行 (`line_type: tax`): 税抜経理の期間に、仮払消費税等・仮受消費税等を取引先・税区分・貸借ごと (部門必須設定が「全科目」の事業所ではさらに部門ごと) にまとめた行です。`debit` / `credit` の末尾に付きます。明細としては存在しないため、`id` など一部の項目は `null` になります。 ## 検索条件の判定 複数の条件を指定したときは、次の単位で判定します。 - 仕訳単位: `start_issue_date` / `end_issue_date` / `deal_ids` / `start_created_date` / `end_created_date` / `adjustment` / `approval_status` / `current_approver_user_id` / `last_approv...

### リクエストボディ

(必須)

- company_id (必須): integer(int64) - 事業所ID (最小: 1)
- start_issue_date (任意): string(date) - 発生日 開始 (YYYY-MM-DD、両端含む)。deal_ids が指定されていない場合は必須。
- end_issue_date (任意): string(date) - 発生日 終了 (YYYY-MM-DD、両端含む)。deal_ids が指定されていない場合は必須。
- deal_ids (任意): array[integer] - 取引ID配列。最大 500 件で、超えた場合は 400。複数指定は OR。指定時は発生日範囲を省略可能。両方指定した場合は取引の仕訳のうち発生日範囲内のものだけが返る。
- start_created_date (任意): string(date) - 作成日 開始 (YYYY-MM-DD、両端含む)。仕訳の作成日時 (created_at) を日付単位で絞り込む。
- end_created_date (任意): string(date) - 作成日 終了 (YYYY-MM-DD、両端含む)。仕訳の作成日時 (created_at) を日付単位で絞り込む。
- account_item_id (任意): integer(int64) - 勘定科目ID (単数)。仕訳帳画面と同様に単数指定のみ。指定した勘定科目が仮払消費税等 / 仮受消費税等の場合、税抜経理の期間は消費税行の元になる明細行 (税額があるもの) も検索対象に含まれます。
- partner_id (任意): integer(int64) - 取引先ID (単数)。
- item_id (任意): integer(int64) - 品目ID (単数)。
- section_id (任意): integer(int64) - 部門ID (単数)。指定した部門が事業所に存在しない場合は 400。閲覧不可な部門を指定した場合は 0 件を返す。
- memo_tag_id (任意): integer(int64) - メモタグID (単数)。
- segment_tag_1_id (任意): integer(int64) - セグメント1タグID (単数)。事業所で当該セグメントが未契約の場合に指定すると 400。
- segment_tag_2_id (任意): integer(int64) - セグメント2タグID (単数)。事業所で当該セグメントが未契約の場合に指定すると 400。
- segment_tag_3_id (任意): integer(int64) - セグメント3タグID (単数)。事業所で当該セグメントが未契約の場合に指定すると 400。
- tax_code (任意): integer(int32) - 税区分コード。仕訳内のいずれかの明細行がこの税区分に一致する仕訳を返す。
- detail_amount_min (任意): integer(int64) - 明細金額の下限。基準は detail_amount_basis で指定。
- detail_amount_max (任意): integer(int64) - 明細金額の上限。基準は detail_amount_basis で指定。
- detail_amount_basis (任意): object - 明細金額絞り込みの基準。既定 auto。
- adjustment (任意): object - 決算整理仕訳による絞り込み。
- approval_status (任意): object - 承認ステータスによる絞り込み。
- receipts (任意): object - 証憑 (レシート) 添付有無による絞り込み。
- cost_allocation (任意): object - 配賦仕訳による絞り込み。
- reverse_journal (任意): object - 逆仕訳・元仕訳による絞り込み。
- create_user_id (任意): integer(int64) - 作成者ユーザーID。
- current_approver_user_id (任意): integer(int64) - 現在の承認待ちユーザーID (承認申請中のものが対象)。
- last_approver_user_id (任意): integer(int64) - 最終承認者ユーザーID (承認済みのものが対象)。
- comment_status (任意): object - コメントステータスによる絞り込み。
- comment_important (任意): boolean - 重要コメントで絞り込む。true のときのみ意味を持つ。false は指定なしと同義。
- comment_details (任意): string - コメント本文の部分一致検索。
- comment_poster_user_id (任意): integer(int64) - コメント投稿者ユーザーID。
- comment_recipient_user_id (任意): integer(int64) - コメント宛先ユーザーID。
- receipt_partner_name (任意): string - 証憑の発行元名で検索 (部分一致)。
- ref_number (任意): string - 管理番号 (ref_number) による前方一致検索。
- txn_number (任意): string - 仕訳番号 (txn_number) による完全一致検索。
- description (任意): string - 明細行の備考による部分一致検索。行単位ではなく仕訳単位で返る。
- wallet_txn_description (任意): string - 口座明細の取引内容による部分一致検索。口座明細から作られた仕訳のみが対象。
- order_by (任意): object - 並び順のキー。既定は txn_date。
- direction (任意): object - 並び順の方向。既定は asc。
- page_size (任意): integer(int32) - 最大取得件数。既定 100、範囲 1〜1000。 (最小: 1, 最大: 1000)
- page_token (任意): string - ページネーションのトークン。前レスポンスの next_page_token をそのまま渡す。不透明文字列。

### レスポンス (200)

仕訳帳の仕訳一覧取得レスポンス

- data (必須): array[object] - 仕訳のリスト。
  配列の要素:
    - id (必須): integer(int64) - 仕訳ID。
    - deal_id (必須): integer(int64) - 取引ID。取引に紐づかない仕訳 (振替伝票のみ等) では null。
    - txn_date (必須): string(date) - 発生日 (YYYY-MM-DD)。
    - txn_number (必須): string - 仕訳番号。仕訳番号を使用しない設定の事業所では常に null。英数字形式があるため文字列。
    - adjustment (必須): boolean - 決算整理仕訳フラグ。
    - approval_status (必須): object - 承認ステータス。
    - create_user_id (必須): integer(int64) - 作成者ユーザーID。
    - last_approver_user_id (必須): integer(int64) - 最終承認者ユーザーID。未承認は null。
    - current_approver_user_ids (必須): array[integer] - 現在の承認待ちユーザーIDのリスト。承認済み・フローなしは空配列。会計のロールを持たないユーザーは含まない。
    - ref_number (必須): string - 管理番号 (ref_number)。
    - deal_origin_name (必須): string - 取引の登録元表示ラベル (「手動」「自動で経理」「freee請求書」など)。
    - created_at (必須): string(date-time) - 仕訳の作成日時。
    - updated_at (必須): string(date-time) - 仕訳の最終更新日時。
    - receipt_ids (必須): array[integer] - 紐づく証憑IDのリスト。閲覧権限がない場合は空配列。
    - debit (必須): array[object] - 借方行のリスト。配列順が表示順。税抜経理事業所では消費税行 (line_type: tax) が末尾に付与されることがある。
    - credit (必須): array[object] - 貸方行のリスト。配列順が表示順。税抜経理事業所では消費税行 (line_type: tax) が末尾に付与されることがある。
- next_page_token (必須): string - 次ページ取得のためのトークン。null の場合が最終ページ。



## 参考情報

- freee API公式ドキュメント: https://developer.freee.co.jp/docs
- OpenAPIスキーマ: [accounting-api-schema.json](../../openapi/accounting-api-schema.json)
