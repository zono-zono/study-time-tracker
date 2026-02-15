# 技術設計書

## 概要
本ドキュメントは、`study-time-tracker`フィーチャーの技術設計を定義する。このアプリケーションは、ユーザーのPCアクティビティをローカルで追跡・分類し、日・週・月単位で学習時間を可視化するデスクトップアプリケーションである。プライバシーを最優先し、全てのデータはユーザーのマシン内で完結する。

### ゴール
- 軽量でパフォーマンスの高いクロスプラットフォーム（Windows, macOS, Linux）アプリケーションを実現する。
- ユーザーのアクティビティを正確に追跡し、設定可能なルールに基づいて自動で分類する。
- 直感的なダッシュボードを通じて、ユーザーが自身の時間配分を容易に把握できるようにする。

### 非ゴール
- クラウドとのデータ同期機能。
- チームでの利用や共有機能。
- モバイルアプリケーション版の開発。

## アーキテクチャ

### アーキテクチャパターンと境界マップ
本アプリケーションは、**Tauri**フレームワークを採用する。これにより、バックエンドロジックはRustで、フロントエンドUIは最新のWeb技術で構築される。この構成は、パフォーマンス、セキュリティ、およびクロスプラットフォーム互換性のバランスに優れている。

```mermaid
graph TD
    subgraph Frontend
        A[DashboardView]
        B[SettingsView]
        C[Svelte/React/Vue Components]
    end

    subgraph Backend
        D[Tauri Core]
        E[TrackingService]
        F[PersistenceService]
        G[QueryService]
        H[SQLite Database]
    end

    C -->|Tauri IPC| D
    D -->|Commands| E
    D -->|Commands| F
    D -->|Commands| G

    E -->|OS-level APIs| I[Active Window & Idle Time]
    F -->|CRUD| H
    G -->|Read| H
```
**責務の分離**:
- **Backend (Rust)**: OSとの対話（アクティブウィンドウ、アイドル時間）、データ永続化（SQLite）、ビジネスロジック（時間集計）など、コアな機能すべてに責任を持つ。
- **Frontend (WebView)**: データの可視化とユーザーインタラクションのみに責任を持つ。状態管理は行わず、必要なデータは都度バックエンドに要求する。

### 技術スタック

| レイヤー            | 選択 / バージョン        | 役割                                        |
| ------------------- | ------------------------ | ------------------------------------------- |
| フロントエンド      | Svelte (またはReact/Vue) | UIのレンダリング、ユーザー入力の処理        |
| バックエンド        | Rust (stable)            | コアロジック、OS対話、データ処理            |
| フレームワーク      | Tauri 1.x                | アプリケーションの骨格、IPC、ウィンドウ管理 |
| データストレージ    | SQLite 3.x               | 全てのデータの永続化                        |
| インフラ/ランタイム | OSネイティブ             | アプリケーションの実行環境                  |

## コンポーネントとインターフェース

### Backend (Rust)

#### `TrackingService`
- **責務**: OSレベルのアクティビティ（アクティブウィンドウ、アイドル状態）を監視し、時間ログを生成する。
- **要件**: 1
- **インターフェース**:
  ```rust
  // このサービスはバックグラウンドで継続的に実行され、直接的なAPIは持たない。
  // Tauriのイベントを通じて状態（追跡開始/停止）をフロントエンドに通知する。
  ```

#### `PersistenceService`
- **責務**: SQLiteデータベースへの全てのCRUD（作成、読み取り、更新、削除）操作を管理する。
- **要件**: 2, 4
- **インターフェース** (Tauriコマンドとして公開):
  ```rust
  // Categories
  fn create_category(name: String) -> Result<Category, Error>;
  fn get_categories() -> Result<Vec<Category>, Error>;
  // Rules
  fn create_rule(category_id: i64, pattern: String) -> Result<Rule, Error>;
  // Activities
  // (TrackingServiceから内部的に呼び出される)
  fn record_activity(app_name: String, window_title: String, duration: u64);
  ```

#### `QueryService`
- **責務**: フロントエンドの要求に応じて、集計されたデータをデータベースから取得する。
- **要件**: 3
- **インターフェース** (Tauriコマンドとして公開):
  ```rust
  enum Period { Daily, Weekly, Monthly }
  struct CategorySummary {
      category_name: String,
      total_duration: u64,
  }
  fn get_summary(period: Period, date: NaiveDate) -> Result<Vec<CategorySummary>, Error>;
  ```

### Frontend (WebView)

#### `DashboardView`
- **責務**: `QueryService`から取得したデータを基に、カテゴリごとの学習時間をグラフや表で表示する。
- **要件**: 3
- **依存関係**: `QueryService`

#### `SettingsView`
- **責務**: カテゴリや分類ルールの作成・編集・削除を行うUIを提供する。
- **要件**: 2
- **依存関係**: `PersistenceService`

## データモデル

### 論理データモデル
- **Category**: (id, name)
- **Rule**: (id, category_id, pattern_type, pattern_value) - `pattern_type`は 'application' or 'url'など。
- **ActivityLog**: (id, rule_id, start_time, end_time, duration_seconds)

### 物理データモデル (SQLite)
```sql
CREATE TABLE categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE rules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    category_id INTEGER NOT NULL,
    pattern TEXT NOT NULL UNIQUE,
    FOREIGN KEY (category_id) REFERENCES categories (id)
);

CREATE TABLE activity_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    start_time INTEGER NOT NULL, -- Unix timestamp
    duration_seconds INTEGER NOT NULL,
    application_name TEXT,
    window_title TEXT,
    rule_id INTEGER,
    FOREIGN KEY (rule_id) REFERENCES rules (id)
);
```

## エラーハンドリング
- バックエンド(Rust)の各関数は `Result<T, E>` 型を返す。エラー `E` は詳細なエラー情報を含むカスタムエラー型とする。
- フロントエンドはバックエンドから返された `Result` を適切に処理し、必要に応じてユーザーにエラーメッセージを表示する。

## テスト戦略
- **バックエンド (Rust)**:
  - **単体テスト**: 各サービス内の純粋なロジック（時間集計、ルールマッチングなど）をテストする。
  - **結合テスト**: `PersistenceService` とインメモリSQLiteを使い、データベース操作をテストする。
- **フロントエンド**:
  - **コンポーネントテスト**: 各UIコンポーネントが与えられたpropsに対して正しく描画されることを確認する。
