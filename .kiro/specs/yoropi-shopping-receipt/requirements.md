# 要件定義書

## はじめに

Yoropic（ヨロピック）は、買い物リストをレシート風の画像に変換してシェアできるFlutterアプリケーションです。ユーザーは買ってきてほしいものを1行ずつ入力し、プレビューボタンを押すだけで、見やすいレシート風の画像が生成され、自動的にシェアダイアログが起動します。

## 用語集

- **System**: Yoropicアプリケーション全体
- **Input_Screen**: テキスト入力画面
- **Preview_Screen**: レシート画像のプレビュー画面
- **Receipt_Image**: レシート風にデザインされた画像
- **Share_Dialog**: システムのシェア機能を呼び出すダイアログ
- **FAB**: フローティングアクションボタン（画面右下に固定表示されるボタン）
- **Hint_Text**: 入力画面上部に表示される使い方のヒント
- **Dark_Mode**: ダークモード（暗い配色のテーマ）
- **Light_Mode**: ライトモード（明るい配色のテーマ）
- **Haptic_Feedback**: 触覚フィードバック（振動による操作感）
- **Slang**: 多言語化パッケージ
- **Pixel_Ratio**: 画像の解像度倍率

## 要件

### 要件1: 入力画面のUI表示

**ユーザーストーリー:** ユーザーとして、買い物リストを簡単に入力できるように、わかりやすいヒントと入力エリアが表示されることを期待します。

#### 受入基準

1. THE System SHALL Input_Screen上部にHint_Textを表示する
2. THE Hint_Textには「買ってきてほしいものを1行ずつ入力してください」というテキストが含まれる
3. THE System SHALL Input_Screen中央にテキスト入力エリアを表示する
4. THE System SHALL Input_Screen右下にFABを表示する
5. THE FABには画像アイコン（🖼️）が表示される

### 要件2: テキスト入力機能

**ユーザーストーリー:** ユーザーとして、買い物リストのアイテムを自由に入力・編集できることを期待します。

#### 受入基準

1. WHEN ユーザーがテキスト入力エリアをタップしたとき、THEN THE System SHALLキーボードを表示する
2. WHEN ユーザーがテキストを入力したとき、THEN THE System SHALL入力内容をリアルタイムで表示する
3. THE System SHALL複数行のテキスト入力をサポートする
4. THE System SHALL入力されたテキストを改行で区切って個別のアイテムとして認識する
5. WHEN ユーザーがテキストを編集したとき、THEN THE System SHALL変更内容を即座に反映する

### 要件3: プレビューボタンの動作

**ユーザーストーリー:** ユーザーとして、プレビューボタンを押すだけで、レシート画像の生成とシェアが同時に行われることを期待します。

#### 受入基準

1. WHEN ユーザーがFABをタップしたとき、THEN THE System SHALL Haptic_Feedbackを実行する
2. WHEN ユーザーがFABをタップしたとき、THEN THE System SHALL Receipt_Imageを生成する
3. WHEN Receipt_Imageの生成が完了したとき、THEN THE System SHALL Preview_Screenに遷移する
4. WHEN Preview_Screenが表示されたとき、THEN THE System SHALL自動的にShare_Dialogを起動する
5. IF テキスト入力エリアが空の場合、THEN THE System SHALLエラーメッセージを表示し、Receipt_Image生成を実行しない

### 要件4: レシート風デザインの生成

**ユーザーストーリー:** ユーザーとして、見やすく魅力的なレシート風の画像が生成されることを期待します。

#### 受入基準

1. THE Receipt_Image SHALLピンク色（#FFFF4081）を基調とする
2. THE Receipt_Image SHALL上下にギザギザ形状を持つ
3. THE Receipt_Image SHALLヘッダーセクションにアプリロゴと日時を表示する
4. THE Receipt_Image SHALLボディセクションに入力されたアイテムを中央揃えで表示する
5. THE Receipt_Image SHALLフッターセクションにバーコードと合計点数を表示する
6. THE Receipt_Image SHALL太く見やすいフォントを使用する
7. THE Receipt_Image SHALL十分な行間を確保する
8. THE Receipt_Image SHALL高いコントラストを維持する
9. THE System SHALL Pixel_Ratio 3.0以上で高画質な画像を生成する

### 要件5: レシートのスクロール機能

**ユーザーストーリー:** ユーザーとして、長い買い物リストでも全体を確認できるように、スクロール可能なプレビュー画面を期待します。

#### 受入基準

1. THE Preview_Screen SHALL Receipt_Imageを画面いっぱいに表示する
2. WHEN Receipt_Imageが画面の高さを超える場合、THEN THE System SHALLスクロール機能を有効にする
3. WHEN ユーザーが画面をスワイプしたとき、THEN THE System SHALL Receipt_Image全体をスクロール表示する
4. THE System SHALLスクロール位置を滑らかに移動させる

### 要件6: プレビュー画面のボタン配置

**ユーザーストーリー:** ユーザーとして、プレビュー画面で「シェアする」と「修正する」の操作を簡単に行えることを期待します。

#### 受入基準

1. THE Preview_Screen SHALL「シェアする」ボタンと「修正する」ボタンを表示する
2. THE System SHALLボタンをStackウィジェットを使用してReceipt_Imageの上に重ねて表示する
3. THE System SHALLボタンを画面下部に横並びで配置する
4. THE System SHALLボタンの背景を半透明にする
5. WHEN ユーザーが「シェアする」ボタンをタップしたとき、THEN THE System SHALL Share_Dialogを起動する
6. WHEN ユーザーが「修正する」ボタンをタップしたとき、THEN THE System SHALL Input_Screenに戻る

### 要件7: 画像シェア機能

**ユーザーストーリー:** ユーザーとして、生成されたレシート画像を他のアプリやサービスに簡単にシェアできることを期待します。

#### 受入基準

1. WHEN Share_Dialogが起動されたとき、THEN THE System SHALLシステムのシェア機能を呼び出す
2. THE System SHALL Receipt_Imageを画像ファイルとして共有可能にする
3. THE System SHALLシェア可能なアプリのリストを表示する
4. WHEN ユーザーがシェア先を選択したとき、THEN THE System SHALL選択されたアプリにReceipt_Imageを送信する
5. IF シェアが失敗した場合、THEN THE System SHALLエラーメッセージを表示する

### 要件8: ダークモード対応

**ユーザーストーリー:** ユーザーとして、システムのテーマ設定に応じて、ライトモードとダークモードが自動的に切り替わることを期待します。

#### 受入基準

1. THE System SHALLシステムのテーマ設定を検出する
2. WHEN システムがLight_Modeの場合、THEN THE System SHALLライトテーマを適用する
3. WHEN システムがDark_Modeの場合、THEN THE System SHALLダークテーマを適用する
4. THE System SHALL Material Design 3のテーマシステムを使用する
5. WHEN システムのテーマ設定が変更されたとき、THEN THE System SHALLリアルタイムでテーマを切り替える
6. THE Receipt_Image SHALLテーマに関係なく一貫したデザインを維持する

### 要件9: テキスト処理とレイアウト

**ユーザーストーリー:** ユーザーとして、入力したテキストが適切に処理され、レシート上で読みやすく表示されることを期待します。

#### 受入基準

1. THE System SHALL入力テキストを改行文字で分割する
2. THE System SHALL空行を除外する
3. THE System SHALL各アイテムの前後の空白を削除する
4. THE System SHALL各アイテムをReceipt_Imageのボディセクションに配置する
5. THE System SHALLアイテムを中央揃えで表示する
6. THE System SHALLアイテム間に適切な間隔を設ける
7. IF アイテムが長すぎる場合、THEN THE System SHALLテキストを適切に折り返す

### 要件10: ハプティクスフィードバック

**ユーザーストーリー:** ユーザーとして、ボタンをタップしたときに触覚フィードバックを感じることで、操作が受け付けられたことを確認できることを期待します。

#### 受入基準

1. THE System SHALL flutter_vibrateパッケージを使用する
2. WHEN ユーザーがFABをタップしたとき、THEN THE System SHALL軽い振動フィードバックを実行する
3. WHEN ユーザーが「シェアする」ボタンをタップしたとき、THEN THE System SHALL軽い振動フィードバックを実行する
4. WHEN ユーザーが「修正する」ボタンをタップしたとき、THEN THE System SHALL軽い振動フィードバックを実行する
5. IF デバイスが振動をサポートしていない場合、THEN THE System SHALLエラーを発生させずに処理を続行する

### 要件11: 多言語化対応

**ユーザーストーリー:** ユーザーとして、自分のシステム言語設定に応じて、アプリが日本語または英語で表示されることを期待します。

#### 受入基準

1. THE System SHALL slangパッケージとslang_flutterパッケージを使用する
2. THE System SHALLデフォルト言語として日本語をサポートする
3. THE System SHALL英語をサポートする
4. THE System SHALLシステムの言語設定を検出する
5. WHEN システム言語が日本語の場合、THEN THE System SHALLすべてのUIテキストを日本語で表示する
6. WHEN システム言語が英語の場合、THEN THE System SHALLすべてのUIテキストを英語で表示する
7. WHEN システム言語が日本語でも英語でもない場合、THEN THE System SHALLデフォルトで日本語を使用する
8. THE System SHALLすべてのユーザー向けメッセージを多言語化する
9. THE System SHALLエラーメッセージを多言語化する
10. THE System SHALL Hint_Textを多言語化する

### 要件12: パフォーマンスと安定性

**ユーザーストーリー:** ユーザーとして、アプリが高速に動作し、クラッシュせずに安定して動作することを期待します。

#### 受入基準

1. WHEN ユーザーがFABをタップしたとき、THEN THE System SHALL 2秒以内にReceipt_Imageを生成する
2. WHEN Receipt_Imageを生成する際、THEN THE System SHALLメモリ使用量を適切に管理する
3. IF 画像生成中にエラーが発生した場合、THEN THE System SHALLエラーメッセージを表示し、Input_Screenに留まる
4. THE System SHALLアプリの起動時間を3秒以内に抑える
5. THE System SHALL画面遷移を滑らかに実行する
6. THE System SHALLメモリリークを発生させない
7. WHEN 長時間使用された場合でも、THEN THE System SHALLパフォーマンスを維持する

### 要件13: エラーハンドリング

**ユーザーストーリー:** ユーザーとして、エラーが発生した場合に、わかりやすいメッセージが表示され、適切に対処できることを期待します。

#### 受入基準

1. IF テキスト入力エリアが空の状態でFABがタップされた場合、THEN THE System SHALL「アイテムを入力してください」というエラーメッセージを表示する
2. IF 画像生成に失敗した場合、THEN THE System SHALL「画像の生成に失敗しました」というエラーメッセージを表示する
3. IF シェア機能の呼び出しに失敗した場合、THEN THE System SHALL「シェアに失敗しました」というエラーメッセージを表示する
4. THE System SHALLすべてのエラーメッセージを多言語化する
5. THE System SHALLエラーメッセージを3秒間表示した後、自動的に非表示にする
6. WHEN エラーが発生したとき、THEN THE System SHALLアプリをクラッシュさせない
