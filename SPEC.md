# 「ちょい卓（choitaku）」設計仕様書

## 1. プロダクト概要
- **サービス名:** ちょい卓（choitaku）
- **キャッチコピー:** ログイン不要の気楽な大会ボード
- **想定ユースケース:** ポケモンカード等のTCGショップ大会（ジムバトル等）や身内対戦会の簡易運営
- **公開URL:** `https://songlinerecords.github.io/choitaku/`
- **ホスティング:** GitHub Pages（静的HTML + PWAアイコン・`manifest.json` のシンプル静的構成）
- **バックエンド:** Firebase Realtime Database（プロジェクトID: `choitaku-f62d8` / リージョン: `asia-southeast1`）

## 2. コア設計思想
1. **ログイン不要・全員ホワイトボード方式**
   - 管理者アカウントやパスワードは設けない。
   - 同じ `?shop={shopId}` を開いた全員が同じボードをリアルタイムで閲覧・操作可能。
   - 誤操作防止のため、全体進行ボタン（大会作成・1回戦開始・次回戦進行・終了・リセット）には必ず確認ダイアログを挟む。
2. **店舗ごとの完全分離**
   - URLパラメータ `?shop={shopId}` の配下（`shops/{shopId}`）のみを監視・操作し、他店舗のデータは表示しない。
3. **24時間・当日自動クリーンアップ**
   - `tournament.updatedAt` から24時間以上経過した大会データ、および当日（`dateKey`）以外の `dailyHistory` が残っている状態でアクセスされた場合、自動的に削除する。
4. **2段階の迷子復帰**
   - **自動復元:** 参加登録または名前選択時に `localStorage`（キー: `choitaku_my_id_{shopId}`）へ `{ tournamentId, playerId }` を保存し、再読み込み時に自動復元。
   - **手動切替:** 参加者一覧・対戦表内の任意のプレイヤー名をタップすることで、確認ダイアログの上で操作対象プレイヤー（`myPlayerId`）をいつでも切り替え可能（代理登録・別スマホからの復帰対応）。

## 3. Firebase Realtime Database データ構造

```json
{
  "shops": {
    "{shopId}": {
      "shopName": "店舗名（1〜30文字）",
      "tournament": {
        "id": "t_1735470000000_xxxx",
        "title": "12/29 ジムバトル",
        "format": "swiss | round_robin | tournament",
        "matchFormat": "bo1 | bo3",
        "firstTurnMode": "janken | coin",
        "durationMin": 25,
        "status": "entry | playing | finished",
        "currentRound": 1,
        "updatedAt": 1735470000000,
        "timer": {
          "status": "stopped | paused | running",
          "startTime": 1735470003000,
          "endTime": 1735471503000,
          "remainingMs": 1500000,
          "audioHostId": "{clientId}",
          "sessionId": "abc123"
        },
        "players": {
          "{playerId}": {
            "name": "プレイヤー名（1〜15文字）",
            "dropped": false,
            "hasBye": false,
            "joinedAt": 1735470000000
          }
        },
        "rounds": {
          "1": {
            "matches": {
              "m1": {
                "tableNo": 1,
                "p1": "{playerId}",
                "p2": "{playerId} | BYE",
                "p1Wins": 0,
                "p2Wins": 0,
                "coin": { "winnerId": "{playerId}", "choice": "first | second", "firstPlayerId": "{playerId}", "tossedAt": 1735470000000 },
                "ready": false,
                "result": "null | p1 | p2 | double_loss | bye"
              }
            }
          }
        }
      },
      "dailyHistory": {
        "{tournamentId}": {
          "id": "{tournamentId}",
          "title": "12/29 ジムバトル",
          "format": "swiss | round_robin | tournament",
          "dateKey": "2026-12-29",
          "finishedAt": 1735475000000,
          "totalRounds": 3,
          "standings": [
            { "rank": 1, "name": "プレイヤー名", "points": 9, "wins": 3, "losses": 0, "doubleLosses": 0, "omw": 66.7, "dropped": false }
          ]
        }
      }
    }
  }
}
```

## 4. 全6画面構成
- **SCR-01：店舗QR発行画面（`?shop=` なし）**
  - 店舗名を入力し、専用URL（`?shop={shopId}`）とQRコード画像を発行。過去に入力した店舗名の履歴候補（`localStorage` / `datalist`・履歴ボタン）を表示。
- **SCR-02：大会作成画面（`?shop=` あり・`tournament` 未作成）**
  - 大会名（デフォルト：`M/D ジムバトル`）、大会方式（スイスドロー / 総当たり / トーナメント）、試合本数（BO1 1本先取〔デフォルト〕 / BO3 2本先取）、先攻・後攻の決め方（じゃんけん〔デフォルト〕 / コイントス＋準備完了）、対戦時間（25分 / 30分 / 50分 / タイマーなし）を設定して作成。ヘッダーに「店舗QRを表示」、下部に当日終了済み大会の振り返り一覧（`dailyHistory`）と「別店舗QR新規発行」リンクを配置。
- **SCR-03：受付画面（`status === "entry"`）**
  - ニックネーム登録（過去に入力した自分の名前の履歴候補を `localStorage` / `datalist`・履歴ボタンで表示）、参加者一覧表示（PC幅は2列グリッド）、名前タップによる表示プレイヤー切替、参加人数に応じた試合数（総当たり・トーナメントは「全○戦」、スイスドローは「最大○戦」）のリアルタイム表示、1回戦開始（2名以上で有効）。管理メニューボタンは誤タップ防止のため下部へ配置（PC幅は左カラム）。
- **SCR-04：対戦中画面（`status === "playing"`）**
  - 同期タイマーバー（現在の回戦と総戦数・最大戦数表示、大きめの開始/一時停止ボタン、初回開始時3秒カウントダウン、残り10分・5分・3分・終了時に画面通知＋「開始」を押した端末のみチャイム＆音声アナウンス＆消音切替、進行中の画面スリープ防止 Wake Lock）、自分の対戦卓カード（`あなた VS 対戦相手` の対称表示、BO1時は「〇〇 勝ち / 両敗 / △△ 勝ち」の名前ボタン、BO3時は星取り `+1` カウントで2勝自動確定・途中経過共有）、コイントスモード時は STEP 1〜3（コインを振る → 表が出た側が先攻・後攻を選択 → 1卓1回の「準備完了」）の完了後に準備バーを1行へ圧縮して勝敗入力を表示（開始後・入力後の解除には確認ダイアログあり、全卓揃うと開始ボタンが有効化）、全卓の対戦表（PC幅2列グリッド・過去回戦タブで振り返り・結果修正可・コイン回転中同期・BO3スコア戻し対応）、リアルタイム暫定順位表（PC幅は右カラム固定追従）、次回戦/終了ボタン（スイスドローは全勝者1人以下で終了をメイン表示・複数残存時も途中終了可）。
- **SCR-05：最終結果画面（`status === "finished"`）**
  - 最終順位・勝ち点・OMW%の表示、新規大会作成（リセット）ボタン、誤終了リカバリー（「対戦画面へ戻す」ボタン：当日履歴の整合も含めて復帰）。大会終了時に同日履歴（`dailyHistory`）へ自動保存。
- **SCR-06：大会管理メニュー（モーダル）**
  - 現在の店舗・大会の参加用QRコード・URL表示（コピーボタン付き）、参加者の代理追加（Enter連続入力対応）、名前修正（対戦中も戦績維持で変更可）、途中ドロップ切替、登録削除、大会方式・試合本数（BO1/BO3）・先攻決めモード・対戦時間の途中変更、全卓一括準備完了（コイントスモード時の保険）、1つ前の状態へ戻す（1回戦→受付、第N回戦→第N-1回戦）、タイマーリセット、強制次回戦進行、大会初期化、同日の過去大会結果の振り返り表示、表示テーマ切替（全6種）＆PC画面レイアウト切替（Apple / Google、いずれも端末ごと `localStorage` 保存）。

## 5. 競技ルール・計算仕様
- **勝ち点:** 勝ち＝3点、負け＝0点、両者敗北＝0点、不戦勝（BYE）＝3点。
- **スイスドロー（`swiss`）:**
  - 1回戦はランダムペアリング。2回戦以降は勝ち点降順＋バックトラック探索による再戦回避ペアリング。
  - 奇数時は未不戦勝者（`hasBye === false`）の中から最下位を不戦勝に選出。
  - **OMW%:** 各対戦相手の勝率 `max(0.33, 獲得勝ち点 / (完了試合数 × 3))` の平均値（不戦勝ラウンド除外）。順位基準：勝ち点 ＞ OMW% ＞ 直接対決 ＞ 登録順。
- **総当たり（`round_robin`）:**
  - サークル法で1回戦開始時に全ラウンドを一括生成。途中ドロップ者の未消化試合は自動的に相手の不戦勝扱い。他方式から対戦中に総当たりへ切り替えた場合は、これまでの対戦結果を保持しつつ未対戦ペア優先のバックトラック探索で次ラウンドを生成。順位基準：勝ち点 ＞ 直接対決 ＞ OMW%。
- **トーナメント（`tournament`）:**
  - 参加人数 N 以上の最小の2の累乗 S を算出し、`S - N` 個の1回戦不戦勝シードを配置。`tableNo` 順に勝者同士を次ラウンドへ進出。
- **排他制御:**
  - ラウンド進行処理は Firebase の `runTransaction` を使用し、複数端末の同時押下による二重生成を防止。

## 6. UIデザイン・フォント・PWA・OGP方針
- **デザイン指針・表示テーマ／PCレイアウト切替:** 初期表示は Apple Human Interface Guidelines 準拠のライトテーマ（`#f5f5f7` 背景・白カード・Appleブルー `#0071e3`・44px 基準の押しやすい操作領域）。管理メニュー最下部から表示テーマ6種（`choitaku_theme`）および PC 向け2カラムレイアウト2種（Apple 上部ツールバー型 / Google Material 3 右ペイン集約型、`choitaku_pc_layout`）を端末ごとに切り替え可能。全入力欄で Enter 確定（日本語IME変換誤発火防止）と二重送信防止、Esc/背景クリックによるモーダル閉じに対応。`index.html` にはカスタマイズガイドコメントを整備。
- **フォント指定:** OS別の定石フォント指定（`"Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", "BIZ UDPGothic", Meiryo, "Noto Sans JP", sans-serif`）により、Mac はヒラギノ角ゴシック、Windows は BIZ UDPゴシック（フォールバック：メイリオ）、Android は Noto Sans JP を適用。
- **アイコン・PWA・OGP対応:** `manifest.json`、`icon-192.png`、`icon-512.png`、`ogp.png`（1200×630・中央セーフゾーン設計）および `apple-touch-icon`・OGP/Twitter Card メタタグを配置し、ホーム画面追加および note / X / LINE のリンクカード画像表示に対応。各画面ヘッダーにもアプリロゴアイコンをシンプルに配置。
- **説明欄の折りたたみ:** 全画面の説明欄はデフォルトで閉じた状態とし、必要なときだけ「`説明 ▾` / `閉じる ▴`」で開閉（既読履歴は保存しない）。
