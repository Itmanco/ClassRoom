# 📚 Classroom Manager

[English](README.md) | **日本語**

**文書レビュー日：** 2026-12-06 · **ソース確認基準：** `8446048`（`main`）

Classroom Manager は、学校データの管理と、説明可能で教師が最終判断を行える座席表作成を目的とした Vue 3 + Firebase の Web アプリケーションです。

学校・クラスの明確なコンテキスト、Firestore によるリアルタイムデータ、英語・日本語対応、説明可能な座席推薦、実際の教室運用を意識したワークフローを中心に設計しています。

実用的な学校管理アプリケーションとしてだけでなく、保守しやすいフロントエンド設計、ドメインモデリング、Firebase 連携、国際化、説明可能なプランニングロジックを学び実践するポートフォリオプロジェクトとして開発しています。

---

## 🌐 ライブデモ

**フロントエンド URL：** [GitHub Pages の ClassRoom](https://itmanco.github.io/ClassRoom/)

リポジトリには `gh-pages` を使ったフロントエンド公開設定があります。ただし、URL の存在だけでは、すべての Firebase callable Functions のデプロイ、本番データの初期化、各機能の本番動作確認まで完了したことにはなりません。完全なデモには、別途確認したバックエンドと適切なテストアカウントが必要です。

---

## 🚀 現在の開発状況

コミット済みソースには、学校管理・管理者操作・クラス運用・座席表・スケジューリングの主要機能が実装されています。ただし、**実装やテストファイルの存在は、最新の全テスト合格や本番リリース承認を意味しません**。

```text
認証済みユーザー
  ↓
Dashboard / 使用中学校
  ↓
学校ドメイン管理
  ↓
Class Workspace
  ↓
在籍登録 + 座席表
  ↓
推薦 / 手動調整
  ↓
教室プレビュー
  ↓
印刷向け Excel 出力
```

現在実装されている主な機能：

- Firebase Authentication とログイン状態の保持
- Firestore ユーザープロフィールと有効 / 無効アカウント状態
- Firebase Authentication UID を正規ユーザー ID として使用
- `users/{uid}.systemRole` によるグローバル `system-admin` 権限
- `schools/{schoolId}/members/{uid}` による学校単位の権限
- System Admin による学校・ユーザー管理
- School Admin による対象学校のユーザー・メンバーシップ管理
- Admin Users からのユーザープロフィール編集
- ユーザーのアーカイブ / 再有効化と、無効アカウントのアプリ利用ブロック
- 自分自身の重要権限削除と最後の有効 System Admin のアーカイブ防止
- System / School スコープ、フィルター、変更詳細を備えた Activity Log
- 対象ユーザーの全学校メンバーシップへ分配されるユーザー監査イベント（学校未所属時のみ System Log）
- 特権ユーザー操作用 callable Cloud Functions
- 既存 Emulator データを import/export して再利用する Authentication / Firestore / Functions ローカル開発環境
- 複数学校コンテキスト、使用中学校の選択、学校未所属状態
- ロールに応じた Dashboard の件数・活動情報、生徒本人のクラス・座席表示
- 生徒、コース、建物、教室、クラス管理、Class Workspace、在籍登録、座席表
- `teacherUids` による担当教師割り当てと `mainTeacherUid` によるメイン教師指定
- 権限検証済み callable Functions を使う生徒ログインアカウントの紐付け・ライフサイクル
- 学校全体の営業時間、学校のタイムゾーン、教室予約
- 単発・週次予約、カレンダー／タイムライン、編集、キャンセル、メモ
- 日付・教室単位のトランザクションによる予約重複防止と、予約を考慮したクラス期間変更・アーカイブ
- 手動座席設定と履歴を使う優先順位付き座席推薦（全探索による最適解保証はなし）
- 教室プレビュー、机配置、教師用机位置、印刷向け Excel 座席表出力
- 英語／日本語 UI、レスポンシブ対応、将来の多言語展開方針
- GitHub Pages の**フロントエンド**公開設定（Firebase バックエンドのデプロイは別）

メンバーシップ ID と `userUid` の不変条件、およびロール／メンバーシップ基準の学校ドメインルールは、すでに実装された基盤です。**リリース前の残課題**は、クライアントからの特権メンバーシップ更新、クライアント作成監査ログ、旧 `/artifacts/` ルール、回帰テスト拡充、CI、本番リリース審査などです。包括的な教師管理画面・モデルの追加は、既存の担当教師割り当てとは別の今後の検討事項です。

---

## 🎯 プロダクト設計方針

このアプリケーションでは、以下の考え方を重視しています。

### 学校コンテキストを明確にする

学校に属するデータには常に `schoolId` を使用します。

これにより、異なる学校のデータが誤って混在することを防ぎます。

### クラスに関する処理はクラス内にまとめる

在籍登録や座席表はクラスに属する処理として扱い、Class Workspace にまとめています。

### 完全削除よりアーカイブを優先する

履歴から参照される可能性があるデータは、原則として完全削除ではなくアーカイブします。

### 推薦はするが、最終判断は教師が行う

座席エンジンは候補とその理由を提示します。

最終的な座席決定は教師が行います。

### ドメインロジックと表示を分離する

Firestore へのアクセスは service モジュールに分離しています。

座席エンジンは Vue に依存しない設計です。

### 国際化をアーキテクチャの一部として扱う

ユーザーに表示する新しいテキストは、原則としてコンポーネントに直接記述せず Vue I18n を使用します。

### 物理的な教室配置と座席割り当てを分けて考える

保存済み座席表は **誰がどこに座るか** を決定します。

現在の教室設定は **教室をどのように表示・印刷するか** を決定します。

この区別は、プレビューや Excel 出力で特に重要です。

---

## 🧭 主なアプリケーションフロー

```text
ログインユーザー
└── 使用中の学校
    ├── 生徒
    ├── コース
    ├── 建物
    ├── 教室
    ├── 教室予約 / カレンダー
    └── クラス
        └── Class Workspace
            ├── 概要
            ├── 生徒 / 在籍登録
            └── 座席表
                ├── 手動割り当て
                ├── 順番割り当て
                ├── 座席推薦エンジン
                ├── 教室プレビュー
                └── Excel 出力
```

---

# ✨ 機能

## 認証・ユーザープロフィール

Firebase Authentication と Firestore のユーザープロフィールを使用しています。

現在の機能：

- Firebase メールアドレス・パスワード認証
- アプリ起動時の認証状態復元
- Firestore からのプロフィール取得
- プロフィール編集
- Admin からの許可済みプロフィール項目編集
- グローバルアカウントのアーカイブ / 再有効化
- 無効アカウントのアプリ利用ブロック
- ログアウト
- 学校所属情報
- 使用中学校の保存
- 学校に所属していないログインユーザー専用画面

Firebase のパスワードを変更しても、すでに認証済みのクライアントセッションが自動的に無効になるわけではありません。通常の Firebase Authentication のセッション動作が適用されます。

---

## 複数学校への対応

Firebase Authentication の UID をユーザーの正式な識別子として使用します。システム全体の権限と学校ごとの権限は分離しています。

```text
Firebase Authentication uid
├── users/{uid}
│   ├── systemRole: system-admin | null
│   └── active: true | false
└── schools/{schoolId}/members/{uid}
    ├── userUid: uid
    ├── role: school-admin | teacher | student
    └── active: true | false
```

`activeSchool` は現在使用している学校を表します。利用可能な学校は学校メンバーシップから解決し、学校を変更した場合は学校・クラス固有の UI 状態をリセットしてデータの混在を防ぎます。

旧 `users.schools[]` / `users.role` が履歴データに残る場合がありますが、学校アクセスの認可はメンバーシップドキュメントを基準とし、旧 role フィールドは認可フォールバックとして使用しません。

System Admin はシステム全体を管理し、有効な `school-admin` メンバーシップを持つ School Admin は対象学校のみ Admin 機能を利用できます。School Admin は対象学校のユーザー作成と、他ユーザーのメンバーシップ管理を行えます。

School Admin のユーザー取得は、他ユーザーの `/users/{uid}` をクライアントから広く読み取れるようにするのではなく、学校権限を検証する callable backend を使用します。グローバルアカウントのアーカイブ / 再有効化は System Admin のみが実行でき、無効アカウントは通常アプリを利用できません。自分自身の重要権限削除や、最後の有効 System Admin の無効化を防ぐ保護も実装しています。

---

## 生徒管理

現在の生徒管理機能：

- 生徒作成
- 生徒編集
- 生徒検索
- 生徒アーカイブ
- Firestore リアルタイム更新
- 固定された生徒 ID
- 学校単位のデータ保存

生徒 ID を安定させることで、過去の座席表から同じ生徒を継続して参照できます。

---

## コース管理

コース管理では以下に対応しています。

- コース作成
- コース編集
- コースアーカイブ
- 固定されたコースコード
- 学校単位のデータ保存

コースはクラスの学習内容・学術的コンテキストとして使用されます。

---

## 建物・教室管理

建物は学校の施設を表します。

教室データは、実際の教室レイアウトを定義します。

教室には以下の情報があります。

- 教室コード
- 教室名
- 建物
- 階
- 教室番号
- 机数
- 1机あたりの座席数
- 1列あたりの机数
- 自動計算された定員
- 教師用机の位置
- 有効 / アーカイブ状態

教師用机の位置：

```text
front-left
front-right
back-left
back-right
```

Room Management には教室レイアウトのプレビュー機能もあり、座席表や Excel 出力で使用する前に物理配置を確認できます。

`desksPerRow` は、同じ机数でも異なる教室レイアウトを表現するための重要な設定です。

例：

```text
机数: 9
1机あたり: 2席
1列あたり: 3机
定員: 18
```

---

## クラス管理

クラスは学習内容と物理的な教室情報を結びつけます。

現在のクラス情報：

- コース・教室
- 年度・学期
- クラスの開始日・終了日
- 担当教師 UID（`teacherUids`）とメイン教師 UID（`mainTeacherUid`）
- 有効 / アーカイブ状態

**Manage Class** から Class Workspace を開きます。教師割り当てには学校メンバーシップの UID を使用し、別の `teacherIds` コレクションを前提としません。クラス期間変更・アーカイブ時は将来の予約を保護する必要があります。

---

## Class Workspace

Class Workspace では、クラスに属する処理を1か所にまとめています。

```text
Class Workspace
├── Overview
├── Students
│   └── EnrollmentManager
└── Seating Plans
    └── SeatingPlanManager
```

これにより、在籍登録や座席表の操作を対象クラスのコンテキスト内で行えます。

EnrollmentManager と SeatingPlanManager は任意の `classId` を受け取ることができ、Class Workspace 内の埋め込みワークフローとして動作できます。

---

# 🗓️ 学校スケジュールと教室予約

ClassRoom は学校全体の営業時間と学校のタイムゾーンを管理します。予約履歴ができた後はタイムゾーン変更を制限します。現在の予約ワークフローには次の機能があります。

- 曜日ごとの学校営業時間の設定と整合性チェック
- クラス期間・教室の空き状況に基づく単発／週次予約
- カレンダー、日別タイムライン、メモ、単発／今後の週次予約の編集・キャンセル
- callable バックエンドによる権限、学校・クラス・教室、営業時間、競合の検証
- 教室／日付単位のトランザクションによる重複予約防止
- 予約を考慮したクラス期間変更のプレビュー・適用と安全なクラスアーカイブ

週次予約は同じ `seriesId` を持つ予約レコードとして保存され、独立した `reservationSeries` ドキュメントは現在作成しません。クラス期間とは独立した任意の週次予約開始日・終了日は未実装です。詳細は `docs/ARCHITECTURE.md` と `docs/FIRESTORE_SCHEMA.md` を参照してください。

---

# 🪑 座席表

現在の座席表機能：

- 手動座席割り当て
- 順番による割り当て
- 保存済み座席表履歴
- 編集
- アーカイブ
- 教室形式の表示
- 実際の机単位でのグループ化
- 1机あたりの座席数設定
- 1列あたりの机数設定
- ホワイトボード / 教室前方の表示
- 教室設定から取得する教師用机位置
- 複数の推薦候補生成
- 保存済み座席表の Excel 出力

座席表では、生徒の座席割り当てと現在の教室レイアウトを別々に扱います。

そのため、一部の教室設定を変更した後でも、既存の座席表を新しいレイアウトで再出力できます。

---

## 座席推薦エンジン

座席エンジンは Vue に依存せず、過去の座席表を評価して新しい推薦を生成します。

現在の目的優先順位：

1. 同じ机のパートナーの繰り返しを避ける
2. 同じ机の繰り返しを避ける
3. 同じ座席位置の繰り返しを避ける
4. 上位条件が同じ場合はランダムに決定する

エンジンは翻訳済みの UI テキストではなく、構造化された推薦候補を返します。

結果には以下を含めることができます。

- 座席割り当て候補
- 目的別の評価値
- 制約違反
- 品質情報
- 探索統計

翻訳と表示は UI レイヤーで行います。

これにより、座席エンジンを Vue や Vue I18n から独立させています。現在のエンジンは重複を除くサンプル候補を優先順位に従って比較する方式で、全探索や大域的な最適解を保証しません。専用回帰テストや入力・履歴検証の強化は今後の課題です。

---

# 📄 印刷向け Excel 座席表

保存済み座席表は **ExcelJS** を使用して `.xlsx` ファイルとして出力できます。

単なるデータ出力ではなく、実際に印刷して使用できる教室座席表として設計しています。

生成されるファイルには以下が含まれます。

- クラスコード
- クラス名
- 建物
- 教室コード
- 現在の教室レイアウト
- 1列あたりの机数
- 実際の机グループ
- 各座席の生徒名
- 教師用机の位置
- ホワイトボード
- 座席表名
- 年度
- 学期
- 印刷日時
- 机配置の概要
- 教室定員
- クラス識別子と出力日時を使用したファイル名

### 印刷設定

生成される Excel ファイルには以下の印刷設定を適用しています。

- A4
- 横向き
- Fit to Page
- 1ページ幅
- 1ページ高さ
- 印刷範囲指定
- 水平方向中央配置
- 垂直方向中央配置
- コンパクトな印刷余白

Excel 出力は `src/services/seatingPlanExportService.js` で ExcelJS を使って実装しています。クラスのメイン教師情報はエクスポート処理へ渡されていますが、実際のワークブック出力については代表的な操作での結合テストが必要です。`Teacher` や `WHITEBOARD` など、一部の印刷ラベルは英語に固定されており、完全な国際化は未完了です。

---

## 現在の教室設定と保存済み座席割り当て

Excel 出力では、教室の物理設定と生徒の座席割り当てを意図的に分離しています。

```text
保存済み座席表
        ↓
誰がどこに座るか

現在の教室設定
        ↓
教室をどのように描画するか
```

現在の教室から使用する情報：

- `deskCount`
- `seatsPerDesk`
- `desksPerRow`
- `teacherPosition`

保存済み座席表から使用する情報：

- 生徒の座席割り当て

そのため、例えば：

```text
desksPerRow: 2 → 3
teacherPosition: front-left → back-right
```

と変更した場合でも、座席表そのものを作り直さずに、新しく生成する Excel ファイルへ最新の教室設定を反映できます。

ただし、机数や1机あたりの座席数を変更した場合、過去の座席割り当てが存在しない座席を参照する可能性があるため、追加の注意が必要です。

---

# 🌐 国際化

Classroom Manager は現在以下の言語に対応しています。

- 英語 (`en`)
- 日本語 (`ja`)

初期言語の決定方法：

1. 保存済みのアプリ言語があれば使用
2. なければブラウザ言語を確認
3. ブラウザ言語が `ja` の場合は日本語
4. その他の未対応言語では英語

アプリ内で言語を変更でき、選択内容は学校のスケジュール用タイムゾーンとは独立してブラウザのローカルストレージに保存されます。既定・フォールバック言語は英語です。

**現時点で実装済みの言語は英語と日本語のみです。** スペイン語・イタリア語は将来の追加候補で、現在選択できる言語ではありません。将来的には共通の言語登録設定、動的言語セレクター、翻訳カタログの自動整合性検証によって、言語ごとにアプリやデータベースを分けずにデモ／公開を支援する方針です。エラー文、Excel 出力、地域別書式には未対応部分があります。

新しいユーザー向けテキストには Vue I18n を使用します。詳細：

```text
docs/INTERNATIONALIZATION.md
```

---

# 🔥 Firestore データモデル

主要な Firestore 構造：

```text
users/{uid}
systemAuditLogs/{logId}

schools/{schoolId}
├── members/{uid}
├── auditLogs/{logId}
├── students/{studentId}
├── studentAccounts/{userUid}
├── buildings/{buildingId}
├── rooms/{roomId}
├── roomReservations/{reservationId}
├── roomReservationDays/{roomId}_{localDate}
├── courses/{courseId}
└── classes/{classId}
    ├── enrollments/{studentId}
    └── seatingPlans/{seatingPlanId}
```

学校に属するデータは学校ドキュメント配下に保存します。在籍登録と座席表はクラス配下にあり、教室予約は学校配下からクラス・教室を参照します。`roomReservationDays` はバックエンド専用の競合調整レコードで、クライアントから直接書き込めません。旧 `roomAvailability` と `reservationSeries` 用ルールは存在しますが、現在の実装では独立した週次予約シリーズドキュメントを作成しません。

詳細：

```text
docs/FIRESTORE_SCHEMA.md
```

---

# 🏗️ アーキテクチャ

全体構成：

```text
App.vue
│
├── Firebase 認証 / セッション
├── ユーザープロフィール
├── 利用可能な学校
├── 使用中学校
├── トップレベルナビゲーション
└── 選択中クラス
        │
        ▼
Vue pages / components
        │
        ├── Dashboard / 各管理ページ
        ├── Admin Console
        ├── Class Workspace
        ├── 教室プレビュー
        └── 座席表 UI
        │
        ├───────────────┐
        ▼               ▼
Service layer      Callable Functions
        │               │
        ├── Firestore    └── 特権 Admin SDK 操作
        └── XLSX export
                │
                └── ExcelJS
        │
        ▼
Firebase

SeatingPlanManager
        │
        ▼
Vue 非依存 Seating Engine
```

以下を意図的に分離しています。

- Vue による表示
- Firestore 永続化
- 学校 / クラスのドメインワークフロー
- 座席推薦ロジック
- Excel ドキュメント生成

詳細：

```text
docs/ARCHITECTURE.md
```

---

# 🧰 技術スタック

## フロントエンド

- Vue 3.2
- Vue CLI 5
- JavaScript
- CSS
- Vue I18n 11

## バックエンド / サービス

- Firebase Authentication
- Cloud Firestore
- Callable Cloud Functions for Firebase（Node.js 22）
- Firebase Emulator Suite（Auth / Firestore / Functions）
- 特権ユーザー・生徒・学校設定・予約・クラス操作に使用する Firebase Admin SDK

## 座席表 Excel 出力

- `ExcelJS`

## 開発・デプロイ

- ESLint
- Babel
- npm
- Git
- GitHub
- GitHub Pages
- `gh-pages`

---

# 📁 プロジェクト構成

```text
src/
├── App.vue
├── components/
│   ├── LanguageSelector.vue
│   ├── LoginModal.vue
│   ├── NavigationMenu.vue
│   ├── SchoolSelector.vue
│   └── UserProfileCard.vue
├── engine/seating/
│   ├── SeatingEngine.js
│   └── constraints/
│       ├── AvoidPreviousDesks.js
│       ├── AvoidPreviousPartners.js
│       ├── AvoidPreviousSeat.js
│       └── history.js
├── i18n/
│   ├── index.js
│   └── locales/
│       ├── en.json
│       └── ja.json
├── pages/
│   ├── AdminAuditLog.vue
│   ├── AdminPage.vue
│   ├── AdminSchoolManager.vue
│   ├── AdminUserManager.vue
│   ├── BuildingManager.vue
│   ├── ClassManager.vue
│   ├── ClassWorkspace.vue
│   ├── CourseManager.vue
│   ├── DashboardPage.vue
│   ├── EnrollmentManager.vue
│   ├── NoSchoolPage.vue
│   ├── ProfilePage.vue
│   ├── RoomManager.vue
│   ├── SeatingPlanManager.vue
│   ├── SettingsPage.vue
│   └── StudentManager.vue
└── services/
    ├── adminUserService.js
    ├── auditLogService.js
    ├── buildingService.js
    ├── classService.js
    ├── courseService.js
    ├── enrollmentService.js
    ├── membershipService.js
    ├── roomService.js
    ├── schoolService.js
    ├── seatingPlanExportService.js
    ├── seatingPlanService.js
    ├── studentService.js
    └── userService.js

functions/
└── index.js

scripts/
├── createTestSchool.js
└── exportSchoolStructure.js

docs/
├── AI_CONTEXT.md
├── ARCHITECTURE.md
├── AUDIT_ROADMAP.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DECISIONS.md
├── DEVELOPER_PROFILE.md
├── DOCUMENTATION_INDEX.md
├── FIREBASE_BILLING_RUNBOOK.md
├── FIRESTORE_SCHEMA.md
├── INTERNATIONALIZATION.md
├── PLANNING_ENGINE.md
├── PLANNING_ENGINE_ROADMAP.md
├── PROJECT_CONTEXT.md
├── ROADMAP.md
├── SEATING_ENGINE.md
├── START_NEW_CHAT.md
└── TODO.md
```

旧 Classroom/Home コンポーネントと `classroomService.js` は削除済みです。現在のデフォルト画面は `DashboardPage.vue` です。

---

# 💻 ローカル開発

## 必要環境

- Node.js
- npm
- Firebase プロジェクト
- Firebase Web 設定
- ローカル管理スクリプトを使用する場合は Firebase Admin のサービスアカウント認証情報

依存関係をインストール：

```bash
npm install
```

開発サーバーを起動：

```bash
npm run serve
```

特権ユーザー・予約・セキュリティ操作の開発には Authentication (`:9099`)、Firestore (`:8080`)、Functions (`:5001`) の Emulator を使用します。**`./emulator-data` が既に存在する場合にのみ**、別ターミナルで次の既存データ保持コマンドを使用します。

```bash
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

保存データがない場合は、ローカル開発データを新規作成するか、独立したテスト用データを用意するか先に判断します。普段の Emulator データをテストで上書きしないでください。また、Firebase 設定に Emulator ポートがあるだけでは Vue アプリの接続先は保証されないため、初期化コードを確認してください。

```bash
npm run test:rules    # Firestore rules の6テスト。callableテストは別
npm run build         # dist/ を生成するがデプロイはしない
```

ルートの `npm run lint`（`vue-cli-service lint`）はファイルを自動修正する場合があります。非修正の確認には `--fix` を付けずに ESLint CLI を使用し、lint 後も `git status -sb` を確認してください。Callable／予約テストの必要な Emulator 構成は `docs/CONTRIBUTING.md` を参照してください。

---

# 🔐 Firebase 設定と機密情報

フロントエンドの Firebase 設定：

```text
src/firebase-init.js
```

管理スクリプトではローカルのサービスアカウントファイルを使用します。

```text
serviceAccountKey.json
```

このファイルは **絶対に Git にコミットしないでください**。

`.gitignore` では以下も除外しています。

```text
serviceAccountKey.json
school-structure.json
emulator-data/
emulator-data.zip
```

管理スクリプトをコミットする前に、認証情報が無視対象のローカルファイルから読み込まれており、ソースコードへ直接記述されていないことを確認してください。

コミット前の確認：

```bash
git status
```

必要に応じて：

```bash
git check-ignore -v serviceAccountKey.json school-structure.json
```

---

# 🛠️ 管理スクリプト

## 学校構造エクスポート

```bash
node scripts/exportSchoolStructure.js
```

Firestore の学校・ユーザー構造をローカルで確認・文書化するためのユーティリティです。

生成される：

```text
school-structure.json
```

は Git の管理対象外です。

---

## テスト学校作成

```bash
node scripts/createTestSchool.js
```

複数学校機能をテストするための開発用ユーティリティです。

管理スクリプトを実行する前に、対象 ID と Firebase 環境を必ず確認してください。

---

# 🚀 デプロイとリリース前確認

ルートの `npm run deploy` は `gh-pages` を使った **GitHub Pages フロントエンド公開**です。Firebase Functions、Firestore ルール、インデックスはデプロイされず、別の Firebase CLI ターゲットと承認・検証が必要です。

**ドキュメント更新時にデプロイコマンドを実行しないでください。** 承認済みリリースに先立って、Firebase プロジェクト、必須 callable Functions、認可ルール、インデックス、Emulator 回帰テスト、未完了のセキュリティ課題、監視、課金を確認します。初回本番 Firestore は新しいデータセットを想定し、Emulator／旧データを取り込まず、既存の本番データを初期化・削除する指示でもありません。

本番動作確認では、権限別・学校別アクセスと拒否、アカウント／生徒紐付け、Dashboard、担当教師、教室予約／競合防止、座席表、Excel 出力、監査ログ、英日表示などを対象にします。GitHub のコミットやフロントエンド URL だけでは、Firebase バックエンド全体の本番デプロイやテスト合格を証明できません。

詳細は `docs/FIREBASE_BILLING_RUNBOOK.md` と `docs/CONTRIBUTING.md` を参照してください。

---

# ⚠️ 現在の技術的課題

旧 Classroom/Home は削除済みで、Dashboard がデフォルト画面です。メンバーシップ document ID／`userUid` の不変条件と、学校ドメインのメンバーシップ／ロール基準 Firestore ルールは、**今後の課題ではなく実装済みの基盤**です。

本番リリース前の主な残課題：

- クライアント側に残る特権メンバーシップ更新処理の確認・強化
- 旧 `/artifacts/` のアクセス権とクライアント作成監査ログの完全性確認
- ルール・callable・予約・生徒・座席推薦エンジンの回帰テスト拡充と CI 導入
- 代表的な UI／Excel 出力テスト、セキュリティ審査、ログ・エラー処理と Firebase リリース確認
- Authentication／サービス／ブラウザのエラー、Excel ラベル、地域別書式の国際化
- Vue CLI バンドルと将来のツールチェーン刷新の別途検討

詳細は `docs/TODO.md`、`docs/AUDIT_ROADMAP.md`、`docs/ROADMAP.md` を参照してください。

---

# 🗺️ ロードマップ

## 現在のチェックポイント — セキュリティ検証とリリース準備

担当教師のクラス割り当て、生徒アカウント／本人向け表示、メンバーシップ基準の学校ドメインルール、学校営業時間と予約はコミット済みソースに実装されています。次の重点は、残る特権更新・監査ログの検証、重要な回帰テストの実行結果記録、CI、本番リリース手順の整備です。

---

## 教師管理

教師割り当て・メイン教師の指定には、すでにクラスドキュメント内で学校メンバーシップの UID を使用します。

```js
{
  teacherUids: ["firebase_teacher_uid"],
  mainTeacherUid: "firebase_teacher_uid"
}
```

クラスの担当教師 UI、権限を限定した教師一覧 callable、Class Workspace／Dashboard の教師向け表示は実装されています。メイン教師情報は座席表 Excel 出力処理に渡されますが、ワークブックでの結果は結合テストが必要です。独立した包括的な教師プロフィール・一覧・管理ドメインや UI の拡張は、**今後の製品方針の検討事項**であり、現時点で実装済みの機能ではありません。

---

## 将来の座席プランニング機能

座席エンジンは、将来的に新しい制約を追加できる構造を意識しています。

候補：

- 生徒ごとの座席希望
- 前方 / 後方の座席条件
- アクセシビリティ要件
- より高度な履歴制約
- 教師が設定する座席ルール
- より詳細な推薦理由
- 推薦候補の比較機能

---

# 📖 ドキュメント

詳細なドキュメントは `/docs` にあります。

最初に確認するファイル：

```text
docs/DOCUMENTATION_INDEX.md
```

主なドキュメント：

- `ARCHITECTURE.md`
- `FIRESTORE_SCHEMA.md`
- `DECISIONS.md`
- `SEATING_ENGINE.md` / `PLANNING_ENGINE.md` / `PLANNING_ENGINE_ROADMAP.md`
- `INTERNATIONALIZATION.md`
- `FIREBASE_BILLING_RUNBOOK.md`
- `AUDIT_ROADMAP.md`
- `CONTRIBUTING.md` / `DEVELOPER_PROFILE.md`
- `ROADMAP.md` / `TODO.md` / `CHANGELOG.md`
- `PROJECT_CONTEXT.md` / `AI_CONTEXT.md` / `START_NEW_CHAT.md`

README は GitHub 上でプロジェクト全体を理解するための概要です。

より詳細な技術情報・設計判断は `/docs` にまとめています。

---

# 👤 Author

実用的なアプリケーション設計と学校・教室の実際のワークフローを学び実践するための、ポートフォリオ兼学習プロジェクトとして開発しています。

このプロジェクトで扱っている主な技術・設計テーマ：

- Vue アプリケーション設計
- Firebase Authentication
- Cloud Firestore データモデリング
- 複数学校コンテキスト
- ドメイン指向の service 設計
- 国際化
- 説明可能な推薦アルゴリズム
- 過去の座席履歴を利用した制約
- Excel ドキュメント生成
- 印刷レイアウト設定
- レスポンシブ UI
- 旧アーキテクチャからの段階的移行

Classroom Manager は、実用的な学校・クラス管理と教室プランニングのためのアプリケーションを目指して、継続的に開発しています。

## 🔐 管理ユーザー、アカウント状態、監査スコープ、Firebase Emulator

Firebase Authentication UID を `users/{uid}` と `schools/{schoolId}/members/{uid}` の正規 ID として使用します。システム全体の権限は `users/{uid}.systemRole`、学校単位の権限は membership document に保存します。旧 profile の role フィールドは認可フォールバックとして使用しません。

特権アカウント操作には callable Cloud Functions `createUser`、`getSchoolUsers`、`updateManagedUser`、`setManagedUserActive`、`setSystemRole` を使用します。`users/{uid}.active === false` のユーザーは、認証状態が残っていても通常アプリを利用できません。

監査ログの保存先は実行者ではなく「影響を受けるリソース」で決まります。`user.updated`、`user.archived`、`user.reactivated` は、対象ユーザーが所属するすべての学校に 1 件ずつ School Audit を作成し、重複する System Audit は作成しません。学校未所属の場合のみ `systemAuditLogs` に 1 件作成します。

開発中は Authentication / Firestore / Functions Emulator を同時に起動し、`./emulator-data` を import/export して既存のテストデータを維持します。本番 Cloud Functions のデプロイには Blaze プランが必要なため、`docs/FIREBASE_BILLING_RUNBOOK.md` の手順に従います。
