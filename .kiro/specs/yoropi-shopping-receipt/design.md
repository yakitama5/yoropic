# 設計書

## 概要

Yoropic（ヨロピック）は、買い物リストをポップなレシート風画像に変換してシェアするFlutterアプリです。テキスト入力画面でアイテムを入力し、プレビューボタン（画像アイコン🖼️）をタップすると、レシート風画像が生成され、自動的にシェアダイアログが起動します。プレビュー画面では、レシートをスクロールして確認でき、画面下部に浮かぶ「シェアする」と「修正する」ボタンで操作できます。多言語対応（日本語・英語）とハプティクスフィードバックにより、直感的で快適なUXを提供します。

## アーキテクチャ

### 全体アーキテクチャ

```
┌─────────────────────────────────────────────────┐
│              Presentation Layer                  │
│  ┌─────────────────┐ ┌───────────────────────┐  │
│  │   Input Screen  │ │   Preview Screen      │  │
│  │                 │ │                       │  │
│  │ - Hint Text     │ │ - Scrollable Receipt  │  │
│  │ - TextField     │ │ - Stack Buttons       │  │
│  │ - FAB (🖼️)     │ │   - Share Button      │  │
│  │                 │ │   - Edit Button       │  │
│  └─────────────────┘ └───────────────────────┘  │
└─────────────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────────────┐
│            Application Layer                     │
│  ┌─────────────────┐ ┌───────────────────────┐  │
│  │ Input Notifier  │ │  Receipt Service      │  │
│  │                 │ │                       │  │
│  │ - Text State    │ │ - Image Generation    │  │
│  │ - Validation    │ │ - Auto Share Dialog   │  │
│  └─────────────────┘ └───────────────────────┘  │
└─────────────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────────────┐
│               Core Layer                         │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────┐ │
│  │Theme Manager │ │Haptic Manager│ │i18n(slang)│
│  │              │ │              │ │         │ │
│  │ - M3 Themes  │ │ - Vibration  │ │ - ja/en │ │
│  │ - Dark Mode  │ │ - Feedback   │ │ - Locale│ │
│  └──────────────┘ └──────────────┘ └─────────┘ │
└─────────────────────────────────────────────────┘
```

### 状態管理アーキテクチャ

Flutter Riverpodを使用したリアクティブな状態管理：

```
AppState
├── inputText: String
├── currentMode: AppMode (input | preview)
├── isLoading: bool
├── errorMessage: String?
└── generatedImageData: Uint8List?

AppMode
├── Input: テキスト入力モード
└── Preview: レシートプレビューモード（自動シェアダイアログ起動）
```

## コンポーネントとインターフェース

### 1. Input Manager

テキスト入力の状態管理を担当するコンポーネント。

```dart
class InputNotifier extends StateNotifier<InputState> {
  // テキスト更新
  void updateText(String text);
  
  // 入力検証
  bool isValidInput(String text);
  
  // テキストクリア
  void clearText();
}

class InputState {
  final String text;
  final bool isValid;
  final List<String> items;
}
```

### 2. UI Controller

画面モードの切り替えと自動シェアダイアログ起動を管理するコンポーネント。

```dart
class AppModeNotifier extends StateNotifier<AppMode> {
  // プレビューモードに切り替え（自動シェアダイアログ起動）
  Future<void> switchToPreview();
  
  // 入力モードに戻る
  void switchToInput();
  
  // 現在のモード取得
  AppMode getCurrentMode();
  
  // 自動シェアダイアログ起動
  Future<void> triggerAutoShare();
}

enum AppMode { input, preview }
```

### 3. Receipt Generator

レシート風デザインの生成を担当するコンポーネント。スクロール可能で、太く見やすいフォント、十分な行間、高コントラストを実現。

```dart
class ReceiptCard extends ConsumerWidget {
  final List<String> items;
  final bool isDarkMode;
  
  Widget build(BuildContext context, WidgetRef ref);
}

class ReceiptClipper extends CustomClipper<Path> {
  // ギザギザ形状の生成
  Path getClip(Size size);
}

class ScrollableReceiptView extends StatelessWidget {
  final Widget receiptCard;
  
  // スクロール可能なレシート表示
  Widget build(BuildContext context);
}
```

### 4. Share Service

画像生成、自動シェアダイアログ起動、シェア機能を担当するサービス。

```dart
class ReceiptService {
  // Widget to Image変換
  Future<Uint8List> captureReceiptAsImage(GlobalKey key);
  
  // 画像シェア（自動起動対応）
  Future<void> shareReceiptImage(Uint8List imageData, {bool autoTrigger = false});
  
  // プレビュー画面表示時の自動シェア
  Future<void> autoShareOnPreview(Uint8List imageData);
  
  // エラーハンドリング
  void handleShareError(Object error);
}
```

### 5. Haptic Manager

ハプティクスフィードバック（flutter_vibrateパッケージ使用）を管理するコンポーネント。

```dart
class HapticManager {
  // 軽いハプティクス（ボタンタップ）
  static Future<void> lightImpact();
  
  // 中程度のハプティクス（重要なアクション）
  static Future<void> mediumImpact();
  
  // 成功通知ハプティクス
  static Future<void> successNotification();
  
  // エラー通知ハプティクス
  static Future<void> errorNotification();
  
  // ハプティクス対応チェック
  static Future<bool> isHapticsSupported();
  
  // 安全な実行（非対応端末でもエラーを発生させない）
  static Future<void> safeExecute(Future<void> Function() hapticAction);
}
```

### 6. Theme Manager

テーマとダークモード対応を管理するコンポーネント。

```dart
class ThemeManager {
  // ライトテーマ
  static ThemeData lightTheme();
  
  // ダークテーマ
  static ThemeData darkTheme();
  
  // ピンク色パレット（#FFFF4081）
  static ColorScheme pinkColorScheme(bool isDark);
  
  // システムテーマ検出
  static Brightness getSystemBrightness(BuildContext context);
}
```

### 7. Internationalization (i18n)

多言語対応（slang/slang_flutterパッケージ使用）を管理するコンポーネント。

```dart
// slangで生成されるクラス
class Translations {
  static Translations of(BuildContext context);
  
  // 日本語（デフォルト）
  static TranslationsJa ja;
  
  // 英語
  static TranslationsEn en;
}

class TranslationsJa {
  String get hintText;
  String get shareButton;
  String get editButton;
  String get errorEmptyInput;
  String get errorImageGeneration;
  String get errorShare;
}

class TranslationsEn {
  String get hintText;
  String get shareButton;
  String get editButton;
  String get errorEmptyInput;
  String get errorImageGeneration;
  String get errorShare;
}
```

## データモデル

### ReceiptData

レシート生成に必要なデータを格納するモデル。

```dart
class ReceiptData {
  final List<String> items;
  final DateTime timestamp;
  final String headerText;
  final int totalItems;
  
  ReceiptData({
    required this.items,
    required this.timestamp,
    this.headerText = 'YOROPIC MART',
    required this.totalItems,
  });
  
  // JSON変換（将来的な拡張用）
  Map<String, dynamic> toJson();
  factory ReceiptData.fromJson(Map<String, dynamic> json);
}
```

### AppConfiguration

アプリの設定情報を管理するモデル。

```dart
class AppConfiguration {
  final double imagePixelRatio;
  final String defaultFont;
  final Color primaryColor;
  final bool enableDarkMode;
  
  static const AppConfiguration defaultConfig = AppConfiguration(
    imagePixelRatio: 3.0,
    defaultFont: 'Mochiy Pop One',
    primaryColor: Color(0xFFFF4081),
    enableDarkMode: true,
  );
}
```

## 正確性プロパティ

プロパティとは、システムのすべての有効な実行において真であるべき特性や動作のことです。プロパティは、人間が読める仕様と機械で検証可能な正確性保証の橋渡しとなる、システムが何をすべきかについての形式的な記述です。

### プロパティ 1: テキスト入力の即時反映

*任意の* テキスト入力または編集に対して、Systemは入力内容をリアルタイムで表示し、変更を即座に反映しなければならない
**検証対象: 要件 2.2, 2.5**

### プロパティ 2: テキスト分割とアイテム認識

*任意の* 改行を含むテキスト入力に対して、Systemは改行で区切って個別のアイテムとして認識し、分割されたアイテム数は元のテキストの非空行数と等しくなければならない
**検証対象: 2.3, 2.4**

### プロパティ 3: FABタップ時のハプティクスとレシート生成

*任意の* 有効な入力に対してFABをタップしたとき、Systemはハプティクスフィードバックを実行し、Receipt_Imageを生成しなければならない
**検証対象: 要件 3.1, 3.2, 10.2**

### プロパティ 4: プレビュー画面遷移と自動シェアダイアログ

*任意の* Receipt_Image生成完了に対して、SystemはPreview_Screenに遷移し、自動的にShare_Dialogを起動しなければならない
**検証対象: 要件 3.3, 3.4**

### プロパティ 5: レシートデザインの完全性

*任意の* 生成されたレシートに対して、ピンク色（#FFFF4081）を基調とし、上下にギザギザ形状を持ち、ヘッダー（アプリロゴと日時）、ボディ（アイテムを中央揃え）、フッター（バーコードと合計点数）のすべての必須要素が含まれていなければならない
**検証対象: 要件 4.1, 4.2, 4.3, 4.4, 4.5**

### プロパティ 6: レシートの可読性

*任意の* 生成されたレシートに対して、太く見やすいフォント、十分な行間、高いコントラストが維持されていなければならない
**検証対象: 要件 4.6, 4.7, 4.8**

### プロパティ 7: 高画質画像生成

*任意の* 生成された画像に対して、Pixel_Ratioは3.0以上でなければならない
**検証対象: 要件 4.9**

### プロパティ 8: レシートのスクロール機能

*任意の* 画面の高さを超えるレシートに対して、Systemはスクロール機能を有効にし、Receipt_Image全体をスクロール表示できなければならない
**検証対象: 要件 5.2, 5.3**

### プロパティ 9: シェアボタンと修正ボタンの動作

*任意の* プレビュー画面において、「シェアする」ボタンをタップしたときはハプティクスフィードバックを実行してShare_Dialogを起動し、「修正する」ボタンをタップしたときはハプティクスフィードバックを実行してInput_Screenに戻らなければならない
**検証対象: 要件 6.5, 6.6, 10.3, 10.4**

### プロパティ 10: 画像シェア機能

*任意の* Share_Dialog起動に対して、SystemはReceipt_Imageを画像ファイルとして共有可能にし、システムのシェア機能を呼び出さなければならない
**検証対象: 要件 7.1, 7.2**

### プロパティ 11: テーマ適用と切り替え

*任意の* システムテーマ設定（Light_ModeまたはDark_Mode）に対して、Systemは対応するテーマを適用し、テーマ設定が変更されたときはリアルタイムでテーマを切り替えなければならない
**検証対象: 要件 8.2, 8.3, 8.5**

### プロパティ 12: レシートデザインのテーマ独立性

*任意の* テーマ設定に対して、Receipt_Imageはテーマに関係なく一貫したデザインを維持しなければならない
**検証対象: 要件 8.6**

### プロパティ 13: テキスト正規化処理

*任意の* テキスト入力に対して、Systemは改行文字で分割し、空行を除外し、各アイテムの前後の空白を削除しなければならない
**検証対象: 要件 9.1, 9.2, 9.3**

### プロパティ 14: アイテムレイアウトと折り返し

*任意の* アイテムに対して、SystemはReceipt_Imageのボディセクションに中央揃えで配置し、適切な間隔を設け、長すぎるアイテムは適切に折り返さなければならない
**検証対象: 要件 9.4, 9.5, 9.6, 9.7**

### プロパティ 15: ハプティクス非対応端末の安全性

*任意の* ハプティクス非対応端末に対して、Systemはエラーを発生させずに処理を続行しなければならない
**検証対象: 要件 10.5**

### プロパティ 16: 多言語UI表示

*任意の* システム言語設定（日本語、英語、またはその他）に対して、Systemはすべての UIテキストを適切な言語で表示し、日本語でも英語でもない場合はデフォルトで日本語を使用しなければならない
**検証対象: 要件 11.5, 11.6, 11.7**

### プロパティ 17: すべてのテキストの多言語化

*任意の* ユーザー向けメッセージ、エラーメッセージ、Hint_Textに対して、Systemは多言語化されたテキストを表示しなければならない
**検証対象: 要件 11.8, 11.9, 11.10, 13.4**

### プロパティ 18: レシート生成のパフォーマンス

*任意の* FABタップに対して、Systemは2秒以内にReceipt_Imageを生成しなければならない
**検証対象: 要件 12.1**

### プロパティ 19: エラーメッセージの表示と自動非表示

*任意の* エラーメッセージに対して、Systemは多言語化されたメッセージを表示し、3秒間表示した後に自動的に非表示にしなければならない
**検証対象: 要件 13.4, 13.5**

### プロパティ 20: エラー時のアプリ安定性

*任意の* エラー発生に対して、Systemはアプリをクラッシュさせることなく適切に処理しなければならない
**検証対象: 要件 13.6**

## エラーハンドリング

### 入力エラー処理

- **空入力**: FABタップ時にエラーメッセージ「アイテムを入力してください」を表示し、Receipt_Image生成を実行しない
- **不正文字**: 特殊文字や絵文字を含む入力でも適切に処理し、表示可能な形式に変換
- **過度に長い入力**: 長いアイテムは適切に折り返して表示

### 画像生成エラー処理

- **メモリ不足**: 画像生成時のメモリ不足を検出し、エラーメッセージ「画像の生成に失敗しました」を表示してInput_Screenに留まる
- **Widget変換失敗**: RepaintBoundaryの取得に失敗した場合、エラーメッセージを表示してInput_Screenに留まる
- **ファイル保存失敗**: 一時ファイルの作成に失敗した場合、代替の保存方法を試行

### シェア機能エラー処理

- **シェア失敗**: OS標準シェアシートの起動に失敗した場合、エラーメッセージ「シェアに失敗しました」を表示
- **エラーメッセージ表示**: すべてのエラーメッセージは多言語化され、3秒間表示後に自動的に非表示

### システムエラー処理

- **テーマ読み込み失敗**: システムテーマの取得に失敗した場合、デフォルトのライトテーマを適用
- **フォント読み込み失敗**: カスタムフォントの読み込みに失敗した場合、システムデフォルトフォントにフォールバック
- **ハプティクス非対応**: ハプティクス非対応端末でもエラーを発生させずに処理を続行
- **アプリ安定性**: すべてのエラーに対してアプリをクラッシュさせることなく適切に処理

## テスト戦略

### 二重テストアプローチ

- **単体テスト**: 特定の例、エッジケース、エラー条件を検証
- **プロパティテスト**: すべての入力にわたる汎用的なプロパティを検証
- 両方のテストは相補的であり、包括的なカバレッジに必要

### 単体テストのバランス

単体テストは特定の例やエッジケースに焦点を当て、プロパティベーステストは多くの入力をカバーします：

**単体テストの焦点**:

- 特定の例（空文字列、日本語テキスト、長文など）
- コンポーネント間の統合ポイント
- エッジケースとエラー条件（メモリ不足、ネットワークエラーなど）

**プロパティテストの焦点**:

- すべての入力にわたって保持される汎用的なプロパティ
- ランダム化による包括的な入力カバレッジ

### プロパティベーステスト設定

- **テストライブラリ**: `fake` パッケージを使用してランダムデータ生成
- **最小反復回数**: プロパティテストごとに100回の反復を実行
- **各プロパティテストの参照**: 設計書のプロパティを参照するタグを含める
- **タグ形式**: **Feature: yoropic-shopping-receipt, Property {number}: {property_text}**
- **実装要件**: 各正確性プロパティは単一のプロパティベーステストで実装される

### テスト対象コンポーネント

1. **Input Manager**: テキスト処理とバリデーション
2. **Receipt Generator**: レシート生成、レイアウト、スクロール機能
3. **UI Controller**: 状態管理、モード切り替え、自動シェアダイアログ起動
4. **Share Service**: 画像変換、自動シェアダイアログ、シェア機能
5. **Theme Manager**: テーマ適用とダークモード対応
6. **Haptic Manager**: ハプティクスフィードバック、非対応端末の安全性
7. **Internationalization**: 多言語対応（日本語・英語）

### 統合テスト

- **エンドツーエンドフロー**: 入力→プレビュー（自動シェアダイアログ起動）→シェアの完全なユーザージャーニー
- **テーマ切り替え**: ライト/ダークモード間の切り替えテスト
- **多言語切り替え**: 日本語/英語間の切り替えテスト
- **エラーリカバリ**: エラー発生後の正常な復旧テスト
- **ハプティクスフィードバック**: 各ボタンタップ時のハプティクス実行テスト
