# ちょい麻雀 MVP 0.1

ブラウザで動く、初心者向けミニ麻雀のローカル試作です。

## 起動方法
- `index.html` をChrome / Edge / Safariで開いてください。
- サーバー、Node.js、アカウント登録は不要です。

## 現在の実装
- 36枚（萬子・筒子・索子の1〜3を各4枚）
- 2〜4人（人間1人＋CPU）
- 5枚配牌、ツモ、打牌
- 3枚組×2セット（同一牌3枚 / 同色1・2・3）で上がり判定
- ロン / ツモ、リーチの簡易判定
- 上がり後も他プレイヤーの対局を継続
- 初心者アシスト表示
- スマートフォン対応レイアウト

## 重要な制約
これは公式商品の完全再現ではありません。公開情報で確認できた牌構成と基本的な上がり形をもとに、動作確認可能な独自プロトタイプとして構成しています。公式ルールブックに記載された全役・点数計算・萬子を点棒代わりに使う処理・ラウンド間の牌の減少などは未実装です。また、オンライン対戦・セーブ・観戦・複数人の実プレイヤー参加は未対応です。

## 次の開発項目
1. 公式ルールブックの全ルールを照合し、役・点数・ラウンド進行を正確に反映
2. 自動テストを追加（牌の枚数、上がり判定、ロン、ツモ、リーチ、終了条件）
3. CPUの打牌ロジックを改善
4. UI/演出の調整
5. オンライン対戦用にゲーム状態管理をサーバー側へ分離


## v0.2 UI improvements
- Highlight newly drawn tile with green glow and a 「ツモ」 label.
- Glow the reach button when reach is available.
- Mark discards that leave the hand in tenpai; selecting one declares reach as part of that discard.
- Display explicit reach status beside player name and hand heading.


## v0.3 visual and scoring update
- Refreshed the landing page with a clearer three-step beginner guide.
- Added beginner-friendly explanations of 同順 and 同刻.
- Added provisional bonuses: 同順 (+1) when the two sequences have the same numbers in different suits; 同刻 (+1) when the two triplets have the same number in different suits; 清一色 (+3) when all tiles use one suit. These are prototype-specific values and are not claimed to match an official score table.
- Win dialog displays the scoring breakdown.
- Added responsive visual polish, draw/reach animations, and win-dialog effects.
