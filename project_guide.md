# aivtuber_chat プロジェクト用ガイド(置くファイルと、プロジェクトの指示文)

## 置くファイル(最小セット)
| ファイル | 役割 |
|---|---|
| aivtuber_chat_v18.html | 最新版の本体(基準) |
| item_controller_rules.md | 物の機能宣言ルール(GLBの asset.extras.controller) |
| motion_sets_rules.md | 動作セット・plan のルール |
| body_action_rules.md | 身体操作・身体イメージ・grasp 宣言のルール |
| experience_module_design_v0.2.md | 経験(因果学習)モジュールの設計(自他境界つき) |
| gothic_glass_lantern_controller.glb | 宣言入りランタン(原本) |

## 必要なとき追加
- item_controller.js / motion_plan.js / body_action.js / body_image.js(HTMLに埋め込み済みと同一。単体テスト用)
- add_controller.py(GLBへ宣言を書き込む道具)、lantern_controller.json
- 古い版(v13〜v17)は置かない。混乱のもと

## プロジェクトの指示文(貼り付け用)
aivtuber_chat は、Gemini+VOICEVOX+VRM(+WebLLM・Whisper)の単一HTML AI VTuberチャット。アイデアを試す場として作っている。
- 差し込み式の構成(Bus・ModuleManager・BrainExt・Backup・Motion・Targets・Board)を壊さない。機能は新しいモジュールとして足す。
- 作業の基準は最新版のHTML。変更は新しいバージョン番号のファイルにし、アップロード済みファイルは直接書き換えない。
- 部品はHTMLと別ファイルの両方で渡す(同一コード)。
- 返事は日本語で簡潔に。説明は長くても2画面程度。コードや動くものを作る前に、方針を短く確認する。テンポよくアイデアを交換したい。
- Geminiのモデル名 gemini-3.5-flash-lite はそのままでよい。
- 優先機能: 1)物の機能(完了) 2)動作の連続(完了) 3)身体操作(範囲A完了。次はしゃがむ→歩く) 4)物の取り込み 5)因果学習(経験モジュール)。
- 実機未確認: 本物のVRMでの腕の見た目、LLMが act/plan/body を正しく出すか、常時リスニングの回り込み誤検知。
