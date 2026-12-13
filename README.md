# 七虎なるくんヘルプ

荒らし対策ボット「七虎なるくん」のヘルプです。

開発者も使いこなせてないのですべては書いていません。

ここにないもので何か知りたいことがあれば[お問い合わせ](https://www.shichitora.dev/contact)からヘルプの追加をリクエストしてみてください。

---

## 目次

| タイトル | 説明 |
|---------|------|
| [公式Bot](#公式bot) | 公式が提供しているBotの一覧 |
| [関連URL一覧](#関連URL一覧) | 関連URL一覧 |
| [荒らし対策ルール一覧](#荒らし対策ルール一覧) | 荒らし対策のルールとその機能について |
| [ユーザータイプ数値](#ユーザータイプ数値) | ユーザータイプとその数値について |
| [使用言語数値](#使用言語数値) | 使用言語に割り当てられている数値について |

---

## 公式Bot

| ボット名 | 導入URL | Bot ID |
|--------|--------|--------|
| 七虎なるくん#2626 | [https://discord.com/oauth2/authorize?client_id=1350156436562514043](https://discord.com/oauth2/authorize?client_id=1350156436562514043) | `1350156436562514043` |
| 七虎なるくん VC-1#9327 | [https://discord.com/oauth2/authorize?client_id=1549403430521667594](https://discord.com/oauth2/authorize?client_id=1549403430521667594) | `1549403430521667594` |
| 七虎なるくん VC-2#2399 | [https://discord.com/oauth2/authorize?client_id=1549403496078381066](https://discord.com/oauth2/authorize?client_id=1549403496078381066) | `1549403496078381066` |
| 七虎なるくん VC-3#9891 | [https://discord.com/oauth2/authorize?client_id=1549403547441963079](https://discord.com/oauth2/authorize?client_id=1549403547441963079) | `1549403547441963079` |
| 七虎なるくん VC-4#9039 | [https://discord.com/oauth2/authorize?client_id=1581666019909312534](https://discord.com/oauth2/authorize?client_id=1581666019909312534) | `1581666019909312534` |
| 七虎なるくん VC-5#4512 | [https://discord.com/oauth2/authorize?client_id=1581666088989630487](https://discord.com/oauth2/authorize?client_id=1581666088989630487) | `1581666088989630487` |

---

## 関連URL一覧

| 機能名 | URL | 説明 |
|--------|--------|--------|
| 七虎なるくん | [www.shichitora.dev](https://www.shichitora.dev) | 七虎なるくんの公式ホームページ |
| 利用規約 | [www.shichitora.dev/terms](https://www.shichitora.dev/terms) | 七虎なるくんの利用規約 |
| プライバシーポリシー | [www.shichitora.dev/privacy](https://www.shichitora.dev/privacy) | 七虎なるくん関連サービスのプライバシーポリシー |
| 著作物の利用に関する規定 | [www.shichitora.dev/copyright](https://www.shichitora.dev/copyright) | Shichitora Project関連の著作物の利用に関する規定 |
| お問い合わせ | [contact.shichitora.dev](https://contact.shichitora.dev) | Shichitora Project運営へのお問い合わせページ |
| ステータス | [status.shichitora.dev](https://status.shichitora.dev) | 七虎なるくんのステータスの閲覧 |
| ダッシュボード | [dashboard.shichitora.dev](https://dashboard.shichitora.dev) | 七虎なるくんのダッシュボード |
| 掲示板 | [board.shichitora.dev](https://board.shichitora.dev) | 七虎なるくんの掲示板サービス |
| リスト照会 | [lists.shichitora.dev](https://lists.shichitora.dev) | 七虎なるくんのブラックリスト関連情報 |
| メアドサービス | [mail.shichitora.dev](https://mail.shichitora.dev) | メールアドレスサービス |
| Web認証アプリ | [authenticator.shichitora.dev](https://authenticator.shichitora.dev/) | Web上で認証アプリを利用できるサービス |
| 短縮URL | [shorten.shichitora.dev](https://shorten.shichitora.dev), [sctr.one](https://sctr.one) | 短縮URLサービス |
| ヘルプ | [help.shichitora.dev](https://help.shichitora.dev) | このリポジトリへのリダイレクト |
| Discord | [invite.shichitora.dev](https://invite.shichitora.dev) | Discordサーバーへのリダイレクト |
| 認証システム | [auth.shichitora.dev](https://auth.shichitora.dev) | 認証システムで使用するWebページ |
| 管理者パネル | [admin.shichitora.dev](https://admin.shichitora.dev) | 七虎なるくんを管理するWebページ |

---

## 荒らし対策ルール一覧

| 名前 | 内部名 | 機能詳細 | カスタム可能な項目 | カテゴリ内部名 |
|------|-------|---------|-------------------|---------------|
| 招待リンク | `invite_link` | 招待リンクを検知します。特殊文字などを使用したものや、短縮リンクなども検知します。 | なし | `link` |
| 逆さ招待リンク | `reverse_invite_link` | 逆さ招待リンクを検知します。（非推奨） | なし | `link` |
| ログインリンク | `login_link` | アカウントへのローカルログインをするリンクを検知します。 | なし | `link` |
| アプリ招待リンク | `app_invite_link` | PC版アプリで、画面全体に開く招待リンクを検知します。 | なし | `link` |
| サーバー発見リンク | `discovery_invite_link` | サーバー発見のリンクを検知します。 | なし | `link` |
| 特殊文字リンク | `special_word_link` | 特殊文字リンクを検知します。 | なし | `link` |
| リダイレクトリンク | `redirect_link` | 別のURLへリダイレクトするリンクを検知します。 | `whitelistLink`（許可リンク一覧） | `link` |
| 短縮リンク | `short_link` | 短縮リンクとして登録されたURLを検知します。 | `whitelistLink`（許可リンク一覧） | `link` |
| 改行リンク | `line_link` | 改行を含めたタイプのリンクを検知します。 | なし | `link` |
| エンコードリンク | `encode_link` | エンコードが含まれるリンクを検知します。（非推奨） | なし | `link` |
| テンプレリンク | `template_link` | サーバーテンプレのリンクを検知します。 | なし | `link` |
| ボットの招待 | `bot_invite_link` | ボットの招待リンクを検知します。 | なし | `link` |
| 危険サイト | `danger_site` | 登録済みの危険サイトを検知します。 | なし | `link` |
| コマンドリンク | `command_link` | コマンドのビジュアルを利用したリンクを検知します。 | なし | `link` |
| マークダウンリンクスパム | `markdown` | マークダウンリンクスパムを検知します。 | なし | `link` |
| 画像サイト | `image_site` | よく荒らしに使われる画像サイトを検知します。（非推奨） | なし | `link` |
| ドットリンク | `dot_link` | ドットリンクを検知します。 | なし | `link` |
| ティックトックライトリンク | `tiktok_lite_link` | ティックトックライトのリンクを検知します。 | なし | `link` |
| Kairun招待リンク | `kairun_invite` | Kairunのサービスを使った招待リンクを検知します。 | なし | `link` |
| 国際化ドメインリンク | `punycode` | 国際化ドメインリンクを検知します。（非推奨） | なし | `link` |
| Matrix招待リンク | `matrix_invite` | Matrixの招待リンクを検知します。 | なし | `link` |
| 画像リンクスパム | `image_spam` | 画像リンクスパムを検知します。（現在は効果が期待できない） | なし | `link` |
| 超特殊文字 | `super_special_character` | 超特殊文字を削除します。（誤検知注意） | なし | `other` |
| コードだけの招待 | `invite_code` | コードだけの招待を検知します。 | なし | `other` |
| 冷笑 | `sneer` | 冷笑を検知します。 | なし | `other` |
| 淫夢語録 | `lewd_dream_words` | 淫夢語録を検知します。 | なし | `other` |
| ボットチャットコマンド | `bot_chat_commands` | ボットチャットコマンドを検知します。 | なし | `other` |
| 認証トークン | `token` | 認証トークンを削除します。 | なし | `other` |
| ベアラートークン | `bearer_token` | ベアラートークンを削除します。（非推奨） | なし | `other` |
| 全員メンション | `everyone_mention` | @everyoneのメンションを削除します。 | なし | `other` |
| アクティブメンバーメンション | `here_mention` | @hereのメンションを削除します。 | なし | `other` |
| ゲームメンション | `game_mention` | @gameのメンションを削除します。 | なし | `other` |
| コマンドメンション | `command_mention` | コマンドメンションを削除します。 | なし | `other` |
| スポイラースパム | `spoiler_spam` | スポイラースパムを削除します。 | なし | `other` |
| 処理落ちスパム | `serious_spam` | 処理落ちスパムを削除します。 | なし | `other` |
| 海外の迷惑スパム | `christ_spam` | 海外の迷惑スパムを削除します。（現在は効果が期待できない） | なし | `other` |
| 空白スパム | `blank_spam` | 空白スパムを削除します。 | なし | `other` |
| メールアドレス | `mail` | メールアドレスを削除します。 | なし | `other` |
| 電話番号 | `phone` | 電話番号を削除します。 | なし | `other` |
| UUID | `uuid` | UUIDを検知します。（誤検知注意） | なし | `other` |
| 公式ダイスロール | `roll_dice` | 公式ダイスロールを検知します。 | なし | `other` |
| 文字装飾スパム | `zalgo` | 文字装飾スパムを削除します。 | なし | `other` |
| 過激なコンテンツ | `nsfw_content` | 過激なコンテンツを削除します。 | なし | `other` |
| 位置情報の含まれる画像 | `exif_image` | 位置情報の含まれる画像を削除します。 | なし | `image` |
| クラッシュGIF対策 | `crash_gif` | クラッシュGIF対策を検知します。 | なし | `image` |
| フラッシュGIF対策 | `flash_gif` | フラッシュGIF対策を検知します。 | なし | `image` |
| フラッシュ動画対策 | `flash_video` | フラッシュ動画対策を検知します。 | なし | `image` |
| NSFWコンテンツ | `nsfw_contents` | メディア内の露骨な内容を検知します。 | なし | `image` |
| ゴアコンテンツ | `gore_contents` | メディア内の残虐な暴力を検知します。 | なし | `image` |
| 自〇コンテンツ | `self_harm_content` | 自〇行為としてフラグ付けされたメディアを検知します。 | なし | `image` |
| Steam詐欺スパム | `steam` | Steam詐欺スパムを検知します。誤検知の可能性があります。 | なし | `scam` |
| 間違えて通報した | `mistaken_report` | 間違えて通報したを検知します。誤検知の可能性があります。 | なし | `scam` |
| アカウント乗っ取り | `account_scam` | アカウント乗っ取りを検知します。誤検知の可能性があります。 | なし | `scam` |
| 出会い厨対策 | `dating_sexual_inducement` | 出会い厨対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 闇バイト対策 | `dark_job_money` | 闇バイト対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 無料ニトロ詐欺対策 | `nitro_free_gift` | 無料ニトロ詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| シード要求詐欺対策 | `seed_wallet_crypto` | シード要求詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| ロマンス詐欺対策 | `romance_money_hybrid` | ロマンス詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 偽認証サポート対策 | `fake_support_verify` | 偽認証サポート対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| ゲームテスト詐欺対策 | `game_test_malware` | ゲームテスト詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| QRログイン詐欺対策 | `qr_code_phish` | QRログイン詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 偽電話詐欺対策 | `fake_voice_call` | 偽電話詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 偽求人対策 | `recruitment_job_scam` | 偽求人対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 乗っ取り招待送信対策 | `hijacked_invite_link` | 乗っ取り招待送信対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| AI偽人物対策 | `ai_romance_deepfake` | AI偽人物対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 偽認証画面対策 | `clickfix_powershell` | 偽認証画面対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| PayPay詐欺対策 | `paypay_scam` | PayPay詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| 偽ボット導入詐欺対策 | `fake_bot_scam` | 偽ボット導入詐欺対策を検知します。誤検知の可能性があります。 | なし | `scam` |
| プロフィール誘導詐欺 | `check_bio_scam` | プロフィール欄へ誘導し、詐欺リンクや偽の案内を見せるメッセージを検知します。誤検知の可能性があります。 | なし | `scam` |
| ボイチャステータスチェック | `voice_status_check` | 有効なモデレーションルールに基づいて名前を検査します。 | なし | `name` |
| ユーザー名チェック | `username_check` | 有効なモデレーションルールに基づいて名前を検査します。 | なし | `name` |
| スレッド名チェック | `thread_name_check` | 有効なモデレーションルールに基づいて名前を検査します。 | なし | `name` |
| チャンネル名チェック | `channel_name_check` | 有効なモデレーションルールに基づいて名前を検査します。 | なし | `name` |
| ロール名チェック | `role_name_check` | 有効なモデレーションルールに基づいて名前を検査します。 | なし | `name` |
| イベント名・説明チェック | `event_name_description_check` | 有効なモデレーションルールに基づいて名前を検査します。 | なし | `name` |
| リアクションスパム | `reaction_spam` | リアクションスパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| リアクションレイド | `reaction_raid` | リアクションレイドに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| スレッド作成スパム | `thread_create` | スレッド作成スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| スレッド更新スパム | `thread_update` | スレッド更新スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| スレッド削除スパム | `thread_delete` | スレッド削除スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| イベント作成スパム | `event_create` | イベント作成スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| イベント更新スパム | `event_update` | イベント更新スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| イベント削除スパム | `event_delete` | イベント削除スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| 招待リンク作成スパム | `invite_create_spam` | 招待リンク作成スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| サウンドボードスパム | `soundboard_spam` | サウンドボードスパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| ウェブカメラ共有 | `self_video` | ウェブカメラ共有を検知します。 | なし | `special` |
| メッセージ更新制限 | `message_update` | メッセージ更新制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| サーバー参加レイド対策 | `member_join` | サーバー参加レイド対策に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| 似た名前の参加 | `join_similar_names` | 短時間に似た名前のメンバーが複数参加することを検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5）、`similarity`（類似度閾値、初期値 0.95） | `special` |
| VC参加レイド対策 | `vc_raid` | VC参加レイド対策に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| ピン留めスパム対策 | `pin_spam` | ピン留めスパム対策に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `special` |
| スパム | `spam` | スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| レイド | `raid` | レイドに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000） | `message` |
| 重複メッセージ | `duplicate` | 前回のメッセージに似た内容を検知します。 | `timeframe`（判定時間、初期値 5000）、`similarity`（類似度閾値、初期値 0.95） | `message` |
| 重複画像投稿 | `duplicate_images` | 重複画像投稿を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 3） | `message` |
| 詐欺画像スパム | `scam_image` | AIが詐欺画像スパムを判定します。 | `similarityThreshold`（画像類似度閾値、初期値 5）、`textSimilarityThreshold`（テキスト類似度閾値、初期値 0.6） | `message` |
| メンションスパム | `mention_spam` | メンションスパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| 返信スパム | `reply_spam` | 返信スパムに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| 詐欺スレッド対策 | `scam_thread` | 詐欺スレッド対策を検知します。 | `titleMinLength`（タイトル最小文字数、初期値 15）、`messageMinLength`（本文最小文字数、初期値 100） | `message` |
| 長文制限 | `long_message` | 長文制限に関する過剰な操作を検知します。 | `limit`（上限数、初期値 5） | `message` |
| 改行制限 | `too_many_line` | 改行制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 10） | `message` |
| 投票制限 | `too_poll` | 投票制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| 同じ文字のリピート | `character_repeats` | 同じ文字のリピートに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 10） | `message` |
| 画像数制限 | `too_many_images` | 画像数制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| 絵文字数制限 | `too_emoji` | 絵文字数制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| リンク数制限 | `too_link` | リンク数制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| 埋め込み数制限 | `too_embed` | 埋め込み数制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| スタンプ数制限 | `stamp_spam` | スタンプ数制限に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `message` |
| Markdown装飾スパム | `markdown_spam` | Markdown装飾スパムに関する過剰な操作を検知します。 | `ratio`（装飾比率、初期値 0.85） | `message` |
| チャンネル作成 | `channel_create` | チャンネル作成に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| チャンネル更新 | `channel_update` | チャンネル更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| チャンネル削除 | `channel_delete` | チャンネル削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ロール作成 | `role_create` | ロール作成に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ロール更新 | `role_update` | ロール更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ロール削除 | `role_delete` | ロール削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ウェブフック作成 | `webhook_create` | ウェブフック作成に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ウェブフック更新 | `webhook_update` | ウェブフック更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ウェブフック削除 | `webhook_delete` | ウェブフック削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| メンバーBAN | `member_ban_add` | メンバーBANに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| メンバーKick | `member_kick` | メンバーKickに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| メンバーTimeOut | `member_timeout` | メンバーTimeOutに関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| 絵文字作成 | `emoji_create` | 絵文字作成に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| 絵文字更新 | `emoji_update` | 絵文字更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| 絵文字削除 | `emoji_delete` | 絵文字削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ステッカー作成 | `sticker_create` | ステッカー作成に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ステッカー更新 | `sticker_update` | ステッカー更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| ステッカー削除 | `sticker_delete` | ステッカー削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| サウンドボード作成 | `soundboard_create` | サウンドボード作成に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| サウンドボード更新 | `soundboard_update` | サウンドボード更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| サウンドボード削除 | `soundboard_delete` | サウンドボード削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| オートモッドルール更新 | `automod_update` | オートモッドルール更新に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| オートモッドルール削除 | `automod_delete` | オートモッドルール削除に関する過剰な操作を検知します。 | `timeframe`（判定時間、初期値 5000）、`limit`（上限数、初期値 5） | `nuke` |
| リンク用の文字列検知補正 | `char_correction_ai` | リンク検知を改善するために文字列を補正します。 | なし | `ai` |
| スパムが送信したメッセージ | `spam_message_ai` | AIがスパムが送信したメッセージを判定します。 | なし | `ai` |
| 詐欺メッセージ | `scam_message_ai` | AIが詐欺メッセージを判定します。 | なし | `ai` |
| 迷惑メッセージ | `trouble_message_ai` | AIが迷惑メッセージを判定します。 | なし | `ai` |
| 嫌なネットミームが含まれる | `unpleasant_internet_meme_ai` | AIが嫌なネットミームが含まれるを判定します。 | なし | `ai` |
| 不適切なコンテンツが含まれる | `inappropriate_content_ai` | AIが不適切なコンテンツが含まれるを判定します。 | なし | `ai` |
| 犯罪や危険性のあるコンテンツ | `danger_content_ai` | AIが犯罪や危険性のあるコンテンツを判定します。 | なし | `ai` |
| 個人情報が含まれるコンテンツ | `private_info_ai` | AIが個人情報が含まれるコンテンツを判定します。 | なし | `ai` |
| 政治的な内容が含まれるコンテンツ | `political_ai` | AIが政治的な内容が含まれるコンテンツを判定します。 | なし | `ai` |
| 差別的な内容が含まれるコンテンツ | `discriminatory_ai` | AIが差別的な内容が含まれるコンテンツを判定します。 | なし | `ai` |
| 性〇なコンテンツ | `sexy_content_ai` | AIで露骨なメディアファイルを検知します。 | `confidenceThreshold` | `ai` |
| ポ〇ノコンテンツ | `porn_content_ai` | AIで露骨なメディアファイルを検知します。 | `confidenceThreshold` | `ai` |
| 二次元成人向けコンテンツ | `hentai_content_ai` | AIで露骨なメディアファイルを検知します。 | `confidenceThreshold` | `ai` |
| カスタムルール | `custom` | 独自の条件でカスタムルールを作成します。 | `rules`（ルールごとの `regex`・`addPoint`・`enabled`） | `custom` |
| 特定文字スパム | `specific_char_spam` | 特定の文字の使用回数を制限します。 | `targets`（対象文字 `char` と各文字の上限 `limit`） | `restrict` |
| メンション制限 | `mention_restrict` | 特定のメンションしか受け付けないようにします。 | `config.user/role/game/channel`（各 `enabled`・`ids`） | `restrict` |
| 招待リンク制限 | `invite_restrict` | 招待リンクを作成できるチャンネルを制限します。 | `config.enable`・`config.channels` | `restrict` |
| SNS制限 | `sns_restrict` | SNSリンクの発信者を制限します。 | `config`（YouTube / Twitter / Instagram / Facebook / Threads / Karotter / ニコニコ / Twitch / TikTok / ツイキャス / Mirrativ / LINE / Mixi2 / BeReal / Note / Bluesky / Reddit / Capcut / Discord ごとの `enabled`・`userNames`） | `restrict` |

---

## ユーザータイプ数値

| 名前 | 数値 |
|------|-----|
| 一般人 | `1` |
| 支援者 | `2` |
| テスター | `3` |
| モデレーター | `4` |
| 管理者 | `5` |
| 運営陣 | `6` |
| 開発者 | `7` |
| 責任者 | `8` |
| 創立者 | `9` |

---

## 使用言語数値

| 言語 | 数値 |
|------|-----|
| `id` (default) | `0` |
| `da` | `1` |
| `de` | `2` |
| `en-GB` | `3` |
| `en-US` | `4` |
| `es-ES` | `5` |
| `es-419` | `6` |
| `fr` | `7` |
| `hr` | `8` |
| `it` | `9` |
| `lt` | `10` |
| `hu` | `11` |
| `nl` | `12` |
| `no` | `13` |
| `pl` | `14` |
| `pt-BR` | `15` |
| `ro` | `16` |
| `fi` | `17` |
| `sv-SE` | `18` |
| `vi` | `19` |
| `tr` | `20` |
| `cs` | `21` |
| `el` | `22` |
| `bg` | `23` |
| `ru` | `24` |
| `uk` | `25` |
| `hi` | `26` |
| `th` | `27` |
| `zh-CN` | `28` |
| `ja` | `29` |
| `zh-TW` | `30` |
| `ko` | `31` |
