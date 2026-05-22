# SEQUENCE.md — Pocket-Lab 処理シーケンス

SPEC.md v0.1.7、USECASE.md、QandA.md の解決済み事項に基づく。

---

## 1. 前提

- UI は Jetpack Compose、単一 Activity + 複数画面で構成する。
- `PocketLabViewModel` は Activity スコープで全画面共有し、`SensorRepository` を保持する。
- `SensorRepository` は Android `SensorManager` からセンサ一覧を取得し、センサイベントの登録・解除を担当する。
- 測定開始・停止の判断と UI 状態更新は `PocketLabViewModel` が担当する。
- MVP ではバックグラウンド測定を行わない。
- 画面離脱、アプリのバックグラウンド移行、画面回転などの構成変更時は、直前の測定中/停止中を問わず `stopMeasurement(clearReading = true)` を実行する。センサリスナーは解除し、状態を `停止中` にする。
- 構成変更、画面離脱、バックグラウンド移行、プロセス復帰などのライフサイクル/復元ケースで維持・復元する対象は選択中センサ種別のみとし、測定状態、最新測定値、最終更新時刻は復元しない。また、表示中の最新測定値と最終更新時刻はクリアする。
- 測定中に選択センサが利用できなくなった場合は、センサリスナーを解除して状態を `測定中` から `停止中` へ遷移させる。選択中センサ種別は維持し、最新測定値と最終更新時刻はクリアする。

---

## 2. センサ一覧表示

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Home as ホーム画面
    participant Nav as Navigation
    participant List as センサ一覧画面
    participant VM as PocketLabViewModel
    participant Repo as SensorRepository
    participant SM as SensorManager

    User->>Home: 「センサ一覧を見る」をタップ
    Home->>Nav: navigate(sensorList)
    Nav->>List: センサ一覧画面を表示
    List->>VM: センサ一覧UiStateを購読
    VM->>Repo: getTargetSensors()
    Repo->>SM: 対象8種類のSensor情報を問い合わせ
    SM-->>Repo: Sensorまたは未搭載
    Repo-->>VM: SensorInfo一覧
    VM->>VM: 利用可能/未搭載、温湿度補足文を生成
    VM-->>List: SensorListUiState
    List-->>User: センサ一覧と補足文を表示
```

---

## 3. センサ詳細表示

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant List as センサ一覧画面
    participant Snackbar as Snackbar
    participant Nav as Navigation
    participant Detail as センサ詳細画面
    participant VM as PocketLabViewModel

    alt 利用可能センサをタップ
        User->>List: 利用可能センサ行をタップ
        List->>VM: selectSensorForDetail(sensorType)
        VM->>VM: 詳細対象センサを保持
        List->>Nav: navigate(sensorDetail)
        Nav->>Detail: センサ詳細画面を表示
        Detail->>VM: SensorDetailUiStateを購読
        VM-->>Detail: SensorInfo
        Detail-->>User: 正式名称/メーカー/最大範囲/分解能/公称消費電力を表示
    else 未搭載センサをタップ
        User->>List: 未搭載センサ行をタップ
        List->>Snackbar: 「この端末には、このセンサが搭載されていません。」
        Snackbar-->>User: メッセージ表示
    end
```

---

## 4. リアルタイム測定画面への遷移と初期センサ選択

### 4.1 ホームから直接遷移した場合

ホーム画面から直接リアルタイム測定画面に入る場合、初期選択センサは以下の優先順位で決定する。

1. `SavedStateHandle` に保存済みの選択中センサ種別があり、そのセンサが現在も利用可能な場合は、そのセンサを選択する。
2. 保存済みセンサが存在しない、または現在利用不可の場合は、利用可能センサのうち定義済み表示順の先頭を選択する。
3. 利用可能な対象センサが一つもない場合は未選択状態とし、`測定開始` ボタンを無効化する。

定義済み表示順は、加速度、ジャイロ、磁気、照度、気圧、周囲温度、相対湿度、近接とする。

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Home as ホーム画面
    participant Nav as Navigation
    participant RT as リアルタイム測定画面
    participant VM as PocketLabViewModel
    participant Saved as SavedStateHandle
    participant Repo as SensorRepository

    User->>Home: 「リアルタイム測定」をタップ
    Home->>Nav: navigate(realtime)
    Nav->>RT: リアルタイム測定画面を表示
    RT->>VM: initializeRealtimeSelection(source = home)
    VM->>Saved: saved selectedSensorTypeを取得
    Saved-->>VM: 保存済みセンサ種別またはnull
    VM->>Repo: getAvailableTargetSensors()
    Repo-->>VM: 利用可能センサ一覧

    alt 保存済みセンサが現在も利用可能
        VM->>VM: 保存済みセンサを初期選択
    else 保存済みセンサなし、または現在利用不可
        alt 利用可能センサあり
            VM->>VM: 定義済み表示順の先頭センサを初期選択
        else 利用可能センサなし
            VM->>VM: センサ未選択、測定開始ボタン無効
        end
    end

    VM->>VM: 測定状態=停止中、測定値/最終更新時刻は未表示
    VM-->>RT: RealtimeUiState
    RT-->>User: 初期状態を表示
```

### 4.2 センサ詳細から遷移した場合

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Detail as センサ詳細画面
    participant Nav as Navigation
    participant RT as リアルタイム測定画面
    participant VM as PocketLabViewModel
    participant Saved as SavedStateHandle

    User->>Detail: 「この値を観察する」をタップ
    Detail->>VM: selectRealtimeSensor(sensorType)
    VM->>Saved: selectedSensorTypeを保存
    VM->>VM: 対象センサを選択、測定状態=停止中
    VM->>VM: 測定値/最終更新時刻をクリア
    Detail->>Nav: navigate(realtime)
    Nav->>RT: リアルタイム測定画面を表示
    RT->>VM: RealtimeUiStateを購読
    VM-->>RT: 対象センサ選択済み、停止中
    RT-->>User: リアルタイム測定画面を表示
```

---

## 5. 測定開始とセンサ値更新

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant VM as PocketLabViewModel
    participant Repo as SensorRepository
    participant SM as SensorManager

    User->>RT: 「測定開始」をタップ
    RT->>VM: startMeasurement()

    alt 選択中センサが利用可能
        VM->>VM: 測定状態=測定中、値表示=取得待ち
        VM->>Repo: startSensor(sensorType, SENSOR_DELAY_UI)
        Repo->>SM: registerListener(sensor, SENSOR_DELAY_UI)
        alt registerListener成功
            SM-->>Repo: SensorEvent
            Repo-->>VM: SensorReading
            VM->>VM: latestReadingと最終更新時刻(HH:mm:ss.SSS)を更新
            VM-->>RT: RealtimeUiState
            RT-->>User: センサ値/単位/最終更新時刻を表示
        else registerListener失敗（false）
            Repo-->>VM: SensorUnavailableError
            VM->>Repo: stopSensor()
            VM->>VM: 測定状態=停止中、選択中センサは維持、測定値/最終更新時刻をクリア
            VM-->>RT: RealtimeUiState(errorMessage)
            RT-->>User: Snackbar「センサ値を取得できませんでした。」
        end

    else 選択中センサが未搭載または不整合
        VM->>VM: 測定状態=停止中
        VM-->>RT: errorMessage
        RT-->>User: Snackbar「この端末には、このセンサが搭載されていません。」
    else センサ未選択
        VM->>VM: 測定開始しない
        VM-->>RT: 測定開始ボタン無効、未選択状態
        RT-->>User: 「観察対象のセンサが見つかりませんでした。」
    end
```

---

## 6. 測定中のセンサ利用不能

測定中に選択センサが利用できなくなった場合は、取得不能イベントとして扱う。測定は即時停止し、選択中センサ種別は維持したまま、最新測定値と最終更新時刻をクリアする。自動再試行は行わず、再開には、利用可能なセンサを選択したうえでユーザーが `測定開始` をタップする必要がある。

MVP での `SensorUnavailableError` 発生トリガーは以下に限定する。
- `startMeasurement()` または測定中センサ切替時に `SensorManager.registerListener(...)` が `false` を返した場合。
- 測定中に `SensorRepository` が対象センサの購読継続不能を検知した場合（例：センサ参照消失、登録解除済み状態への遷移）。
- `onAccuracyChanged` の精度低下のみは利用不能扱いにしない。
- 一定時間無更新によるタイムアウト判定は MVP では導入しない。

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant Snackbar as Snackbar
    participant VM as PocketLabViewModel
    participant Repo as SensorRepository
    participant SM as SensorManager

    Note over RT,Repo: 測定状態=測定中、最新測定値/最終更新時刻を表示中
    SM-->>Repo: 選択センサの利用不能を検知
    Repo-->>VM: SensorUnavailableError
    VM->>Repo: stopSensor()
    Repo->>SM: unregisterListener()
    SM-->>Repo: 解除完了
    Repo-->>VM: 停止完了
    VM->>VM: 測定状態=停止中
    VM->>VM: 選択中センサ種別は維持
    VM->>VM: 最新測定値/最終更新時刻をクリア
    VM-->>RT: RealtimeUiState(errorMessage)
    RT-->>User: 停止中、値と最終更新時刻は未表示
    RT->>Snackbar: 「センサ値を取得できませんでした。」
    Snackbar-->>User: メッセージ表示
    Note over VM,RT: 自動再試行しない。再開には利用可能なセンサ選択後、ユーザーの「測定開始」タップが必要。
```

---

## 7. 測定停止

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant VM as PocketLabViewModel
    participant Repo as SensorRepository
    participant SM as SensorManager

    User->>RT: 「測定停止」をタップ
    RT->>VM: stopMeasurement(clearReading = false)
    VM->>Repo: stopSensor()
    Repo->>SM: unregisterListener()
    SM-->>Repo: 解除完了
    Repo-->>VM: 停止完了
    VM->>VM: 測定状態=停止中、最後の値と最終更新時刻は保持
    VM-->>RT: RealtimeUiState
    RT-->>User: 停止中、最後の値を表示
```

---

## 8. 測定中のセンサ切り替え

測定中に別センサを選択した場合は、古い値が新しいセンサの値として見えることを防ぐため、必ず「解除 → クリア → 新センサ開始 → 取得待ち」の順で処理する。

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant VM as PocketLabViewModel
    participant Saved as SavedStateHandle
    participant Repo as SensorRepository
    participant SM as SensorManager

    User->>RT: センサ選択欄で別センサを選択
    RT->>VM: changeSelectedSensor(newSensorType)
    VM->>Saved: selectedSensorTypeを保存
    VM->>Repo: stopSensor()
    Repo->>SM: unregisterListener(現在のセンサ)
    SM-->>Repo: 解除完了
    Repo-->>VM: 停止完了
    VM->>VM: 古い測定値と最終更新時刻を直ちにクリア
    VM->>VM: 選択中センサ=newSensorType、測定状態=測定中、値表示=取得待ち
    VM-->>RT: RealtimeUiState(取得待ち)
    RT-->>User: 「取得待ち...」を表示
    VM->>Repo: startSensor(newSensorType, SENSOR_DELAY_UI)
    Repo->>SM: registerListener(新しいセンサ, SENSOR_DELAY_UI)
    alt registerListener成功
        SM-->>Repo: 新しいセンサのSensorEvent
        Repo-->>VM: SensorReading
        VM->>VM: 新しいセンサの値と最終更新時刻を更新
        VM-->>RT: RealtimeUiState
        RT-->>User: 新しいセンサ値を表示
    else registerListener失敗（false）
        Repo-->>VM: SensorUnavailableError
        VM->>Repo: stopSensor()
        VM->>VM: 選択中センサ=newSensorTypeを維持
        VM->>VM: 測定状態=停止中、測定値/最終更新時刻をクリア
        VM-->>RT: RealtimeUiState(errorMessage)
        RT-->>User: Snackbar「センサ値を取得できませんでした。」
        Note over VM,RT: 自動再試行しない。ユーザーが再度「測定開始」を押すまで再開しない。
    end
```

---

## 9. 停止中のセンサ切り替え

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant VM as PocketLabViewModel
    participant Saved as SavedStateHandle

    User->>RT: センサ選択欄で別センサを選択
    RT->>VM: changeSelectedSensor(newSensorType)
    VM->>Saved: selectedSensorTypeを保存
    VM->>VM: 選択中センサ=newSensorType
    VM->>VM: 古い測定値と最終更新時刻をクリア
    VM->>VM: 測定状態=停止中を維持
    VM-->>RT: RealtimeUiState
    RT-->>User: 選択センサ変更、測定開始待ち
```

---

## 10. ライフサイクル停止条件

画面離脱、バックグラウンド移行、画面回転はいずれも測定停止条件とする。再表示時やフォアグラウンド復帰時に自動再開しない。

### 10.1 アプリがバックグラウンドへ移行した場合

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant Lifecycle as Compose Lifecycle Effect
    participant VM as PocketLabViewModel
    participant Repo as SensorRepository
    participant SM as SensorManager

    User->>RT: ホームボタン等でアプリ外へ移動
    Lifecycle->>VM: stopMeasurement(clearReading = true)
    VM->>Repo: stopSensor()
    Repo->>SM: unregisterListener()
    SM-->>Repo: 解除完了
    Repo-->>VM: 停止完了
    VM->>VM: 測定状態=停止中、測定値/最終更新時刻をクリア、選択中センサは維持
    VM-->>RT: RealtimeUiState
    User->>RT: アプリへ戻る
    RT->>VM: RealtimeUiStateを再表示
    VM-->>RT: 停止中、選択中センサのみ維持
    RT-->>User: 自動再開せず「測定開始」待ち
```

### 10.2 リアルタイム測定画面から離脱した場合

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant RT as リアルタイム測定画面
    participant Lifecycle as DisposableEffect
    participant VM as PocketLabViewModel
    participant Repo as SensorRepository
    participant SM as SensorManager
    participant Nav as Navigation

    User->>RT: 戻るボタン等で画面離脱
    Lifecycle->>VM: stopMeasurement(clearReading = true)
    VM->>Repo: stopSensor()
    Repo->>SM: unregisterListener()
    SM-->>Repo: 解除完了
    VM->>VM: 測定状態=停止中、測定値/最終更新時刻をクリア、選択中センサは維持
    RT->>Nav: 標準BackStackで戻る
    Nav-->>User: 前画面を表示
```

### 10.3 画面回転などの構成変更が発生した場合

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant OldRT as 旧リアルタイム測定画面
    participant Lifecycle as Compose Lifecycle Effect
    participant VM as PocketLabViewModel
    participant Saved as SavedStateHandle
    participant Repo as SensorRepository
    participant SM as SensorManager
    participant NewRT as 新リアルタイム測定画面

    User->>OldRT: 端末を回転
    Lifecycle->>VM: stopMeasurement(clearReading = true)
    VM->>Repo: stopSensor()
    Repo->>SM: unregisterListener()
    SM-->>Repo: 解除完了
    VM->>Saved: selectedSensorTypeのみ保存/維持
    VM->>VM: 測定状態=停止中、測定値/最終更新時刻をクリア
    OldRT-->>NewRT: Activity/画面を再作成
    NewRT->>VM: RealtimeUiStateを購読
    VM->>Saved: selectedSensorTypeを取得
    Saved-->>VM: 選択中センサ種別
    VM-->>NewRT: 選択中センサのみ維持、停止中、測定値なし
    NewRT-->>User: 自動再開せず「測定開始」待ち
```

---

## 11. プロセス終了後の復帰

```mermaid
sequenceDiagram
    autonumber
    participant System as Android OS
    participant VM as PocketLabViewModel
    participant Saved as SavedStateHandle
    participant Repo as SensorRepository
    participant RT as リアルタイム測定画面
    actor User as ユーザー

    System->>VM: ViewModelを再生成
    VM->>Saved: selectedSensorTypeを復元
    Saved-->>VM: 保存済みセンサ種別またはnull
    VM->>Repo: getAvailableTargetSensors()
    Repo-->>VM: 利用可能センサ一覧
    VM->>VM: 保存済みセンサが利用可能なら選択、不可なら表示順先頭または未選択
    VM->>VM: 測定状態=停止中、測定値/最終更新時刻は復元しない
    RT->>VM: RealtimeUiStateを購読
    VM-->>RT: 復元後の停止中状態
    RT-->>User: 自動再開せず表示
```
