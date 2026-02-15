# 要件定義書

## 1. 導入
本ドキュメントは「study-time-tracker」アプリケーションの要件を定義します。このアプリケーションは、PCのローカル環境でブラウザ等の操作時間を自動的に追跡し、ユーザーが日々の学習時間を「読書」「英語」「プログラミング」といったカテゴリごとに把握し、その進捗を日・週・月単位で確認できることを目的とします。

## 2. 要件

### Requirement 1: アクティビティ時間の計測
**目的:** ユーザーとして、どのウェブサイトやアプリケーションにどれだけの時間を費やしているかを正確に把握したい。そのために、システムにはフォーカスされているアプリケーションの利用時間を自動で追跡してほしい。

#### 受入基準
1. When a browser tab or application window is in focus, the タイムトラッカー shall start a timer for that activity.
2. When the focus changes to another tab or window, the タイムトラッカー shall stop the timer for the previous activity and record the elapsed time.
3. While the user is idle (no keyboard or mouse activity for a configurable period), the タイムトラッカー shall pause the active timer.
4. The タイムトラッカー shall store all recorded time logs locally on the user's machine.

### Requirement 2: 学習カテゴリの管理
**目的:** ユーザーとして、追跡された時間を「読書」「英語」「プログラミング」のような具体的な学習カテゴリに分類したい。これにより、学習目標に対する進捗を管理したい。

#### 受入基準
1. The タイムトラッカー shall allow users to create, edit, and delete custom study categories (e.g., "読書", "英語").
2. The タイムトラッカー shall allow users to create rules that automatically assign specific applications or URLs (e.g., 'vscode', 'deepl.com') to a study category.
3. When time is recorded for an activity, the タイムトラッカー shall assign it to a category based on the user-defined rules.
4. If an activity does not match any user-defined rule, then the タイムトラッカー shall assign it to a default "Uncategorized" category.

### Requirement 3: 学習時間の集計と閲覧
**目的:** ユーザーとして、日・週・月単位でカテゴリごとの学習時間を確認したい。これにより、短期および長期的な学習傾向を把握したい。

#### 受入基準
1. The タイムトラッカー shall provide a dashboard view to visualize study time.
2. When the user selects a "Daily" view, the タイムトラッカー shall display a summary of total time per category for the selected day.
3. When the user selects a "Weekly" view, the タイムトラッカー shall display a summary of total time per category for the selected week.
4. When the user selects a "Monthly" view, the タイムトラッカー shall display a summary of total time per category for the selected month.
5. The タイムトラッカー shall allow the user to easily navigate to view data for previous and future days, weeks, and months.

### Requirement 4: ローカルでのデータ永続化
**目的:** ユーザーとして、プライバシー保護のため、全てのトラッキングデータが自分のPC内にのみ保存されることを望む。

#### 受入基準
1. The タイムトラッカー shall save all time logs, categories, and rules to the local file system.
2. When the application restarts, the タイムトラッカー shall load all previously saved data.
3. If the application fails to save data, then the タイムトラッカー shall display an error notification to the user.
