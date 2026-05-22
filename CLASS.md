# CLASS.md — Pocket-Lab クラス設計

SPEC.md v0.1.6、USECASE.md、SEQUENCE.md、QandA.md の解決済み事項に基づく。

---

## 1. 設計方針

- UI は Jetpack Compose、単一 Activity + 複数画面で構成する。
- `PocketLabViewModel` は Activity スコープで全画面共有し、MVP の画面状態と測定状態を集約する。
- `SensorRepository` は Android センサ取得の抽象化境界とし、UI と `SensorManager` を直接結合しない。
- MVP では Hilt を使用せず、`MainActivity` などの Composition Root で `AndroidSensorRepository` と `PocketLabViewModel` を手動生成する。
- ライフサイクル/復元ケースで保持・復元する対象は選択中センサ種別のみとする。測定状態、最新測定値、最終更新時刻は復元しない。
- GPS、CSV 保存、グラフ、履歴保存、バックグラウンド測定、通知などは MVP の対象外であり、本設計には含めない。

---

## 2. パッケージ構成

```text
com.garyohosu.pocketlab
├── MainActivity
├── ui
│   ├── navigation
│   │   ├── PocketLabRoute
│   │   └── PocketLabNavGraph
│   ├── home
│   │   └── HomeUiState
│   ├── sensorlist
│   │   └── SensorListUiState
│   ├── sensordetail
│   │   └── SensorDetailUiState
│   └── realtime
│       ├── RealtimeUiState
│       └── MeasurementStatus
├── sensor
│   ├── SensorRepository
│   ├── AndroidSensorRepository
│   ├── SensorInfo
│   ├── SensorReading
│   ├── SensorType
│   ├── SensorCategory
│   └── SensorEventResult
└── util
    └── SensorDisplayFormatter
```

---

## 3. ドメインモデル

### 3.1 SensorType

対象 8 種類のセンサをアプリ内で識別する enum。

```kotlin
enum class SensorType(
    val androidType: Int,
    val displayName: String,
    val category: SensorCategory,
    val unit: String,
    val axisCount: Int,
)
```

対象値は定義済み表示順で保持する。

| 値 | Android センサ種別 | 表示名 | 単位 | 軸数 |
| --- | --- | --- | --- | --- |
| `Accelerometer` | `Sensor.TYPE_ACCELEROMETER` | `加速度` | `m/s²` | 3 |
| `Gyroscope` | `Sensor.TYPE_GYROSCOPE` | `ジャイロ` | `rad/s` | 3 |
| `MagneticField` | `Sensor.TYPE_MAGNETIC_FIELD` | `磁気` | `μT` | 3 |
| `Light` | `Sensor.TYPE_LIGHT` | `照度` | `lx` | 1 |
| `Pressure` | `Sensor.TYPE_PRESSURE` | `気圧` | `hPa` | 1 |
| `AmbientTemperature` | `Sensor.TYPE_AMBIENT_TEMPERATURE` | `周囲温度` | `℃` | 1 |
| `RelativeHumidity` | `Sensor.TYPE_RELATIVE_HUMIDITY` | `相対湿度` | `%` | 1 |
| `Proximity` | `Sensor.TYPE_PROXIMITY` | `近接` | `cm` | 1 |

`Sensor.TYPE_TEMPERATURE` は使用しない。

### 3.2 SensorCategory

```kotlin
enum class SensorCategory(val displayName: String) {
    Motion("動き"),
    Environment("環境"),
    DeviceOperation("端末操作"),
}
```

### 3.3 SensorInfo

センサ一覧画面とセンサ詳細画面で使用するセンサメタ情報。

```kotlin
data class SensorInfo(
    val type: SensorType,
    val displayName: String,
    val category: SensorCategory,
    val isAvailable: Boolean,
    val unit: String,
    val vendor: String?,
    val sensorName: String?,
    val maximumRange: Float?,
    val resolution: Float?,
    val power: Float?,
)
```

責務：

- 対象センサの利用可否を UI へ渡す。
- 利用可能センサについて、詳細画面に表示する正式名称、メーカー、最大範囲、分解能、公称消費電力を保持する。
- 未搭載センサでは Android 実センサ由来の詳細値を `null` とする。

### 3.4 SensorReading

センサイベント 1 件分の測定値。

```kotlin
data class SensorReading(
    val sensorType: SensorType,
    val sensorEventTimestamp: Long,
    val values: List<Float>,
    val unit: String,
)
```

責務：

- `SensorEvent.timestamp` を `sensorEventTimestamp` として内部保持する。
- 画面表示用の最終更新時刻は保持しない。ViewModel がイベント受信時に `System.currentTimeMillis()` から `HH:mm:ss.SSS` 形式の表示文字列を生成する。
- 3 軸センサは `[x, y, z]`、1 値センサは `[value]` を `values` に格納する。

### 3.5 SensorEventResult

Repository から ViewModel へ流す測定イベント。

```kotlin
sealed interface SensorEventResult {
    data class Reading(val reading: SensorReading) : SensorEventResult
    data object SensorUnavailableError : SensorEventResult
}
```

責務：

- 正常な測定値と、測定中に選択センサが利用不能になった状態を区別して通知する。
- `SensorUnavailableError` は自動再試行を要求しない。ViewModel は測定を停止し、最後の有効値を保持する。

---

## 4. Repository

### 4.1 SensorRepository

Android センサ取得の抽象インターフェース。単体テストでは Fake 実装に差し替える。

```kotlin
interface SensorRepository {
    fun getTargetSensors(): List<SensorInfo>
    fun getAvailableTargetSensors(): List<SensorInfo>
    fun findSensor(type: SensorType): SensorInfo?
    fun startSensor(type: SensorType, delay: Int = SensorManager.SENSOR_DELAY_UI): Flow<SensorEventResult>
    fun stopSensor()
}
```

責務：

- MVP 対象 8 種類のセンサについて、利用可能/未搭載を含む `SensorInfo` 一覧を返す。
- 利用可能な対象センサのみを返す。
- 選択されたセンサのイベント登録を開始し、`SensorReading` を `Flow` で通知する。
- 測定停止時、画面離脱時、バックグラウンド移行時、構成変更時にセンサリスナーを解除する。
- UI 表示文言や Snackbar の判断は持たない。

### 4.2 AndroidSensorRepository

`SensorManager` を使う本番実装。

```kotlin
class AndroidSensorRepository(
    private val sensorManager: SensorManager,
) : SensorRepository
```

責務：

- `SensorManager.getDefaultSensor(type.androidType)` で対象センサの搭載有無を判定する。
- Android の `Sensor` から `vendor`、`name`、`maximumRange`、`resolution`、`power` を `SensorInfo` に変換する。
- `startSensor()` で `SensorEventListener` を登録し、`SensorEvent` を `SensorReading` に変換する。
- `stopSensor()` で現在登録中のリスナーを解除する。
- 同時に複数センサを測定しない。新しい測定開始前には既存リスナーを解除する。
- サンプリング遅延は MVP では `SensorManager.SENSOR_DELAY_UI` を使用する。

実装メモ：

- `callbackFlow` などを用いて `SensorEventListener` と `Flow<SensorEventResult>` を接続する。
- 対象センサが未搭載の場合、`startSensor()` は測定値を流さず、ViewModel が未搭載エラーとして扱えるようにする。
- Android Sensor Framework だけを使い、MVP では危険権限を要求しない。

---

## 5. UI State

### 5.1 HomeUiState

ホーム画面の固定表示内容。

```kotlin
data class HomeUiState(
    val appName: String = "Pocket-Lab",
    val subtitle: String = "スマホ実験室",
    val description: String = "このスマホに搭載されたセンサを調べ、リアルタイムの値を観察します。",
    val enabledMenus: List<HomeMenu> = listOf(HomeMenu.SensorList, HomeMenu.Realtime),
    val upcomingMenus: List<HomeMenu> = listOf(HomeMenu.GpsObservation, HomeMenu.RecordCsv),
)

enum class HomeMenu {
    SensorList,
    Realtime,
    GpsObservation,
    RecordCsv,
}
```

責務：

- ホーム画面に表示する文言とメニュー状態を表す。
- `GPS観察` と `記録・CSV保存` は今後対応として表示するだけで、遷移先や機能は持たない。

### 5.2 SensorListUiState

```kotlin
data class SensorListUiState(
    val sensors: List<SensorInfo> = emptyList(),
    val temperatureHumidityMessage: String? = null,
)
```

責務：

- 対象 8 種類のセンサを定義済み表示順で保持する。
- 各センサの `利用可能` / `未搭載` 表示に必要な情報を保持する。
- 周囲温度と相対湿度が共に未搭載の場合、`temperatureHumidityMessage` に `この端末だけでは温度と湿度を測定できないため、温湿度計としては利用できません。` を設定する。

### 5.3 SensorDetailUiState

```kotlin
data class SensorDetailUiState(
    val sensor: SensorInfo? = null,
)
```

責務：

- センサ詳細画面の表示対象センサを保持する。
- 詳細画面は利用可能センサからのみ遷移するため、通常は `sensor?.isAvailable == true` の状態で表示する。
- `sensor == null` の場合は、Navigation 引数不整合または復元失敗として扱い、画面側は戻るなどの安全な表示にする。

### 5.4 MeasurementStatus

```kotlin
enum class MeasurementStatus {
    Stopped,
    Measuring,
}
```

### 5.5 RealtimeUiState

```kotlin
data class RealtimeUiState(
    val availableSensors: List<SensorInfo> = emptyList(),
    val selectedSensor: SensorInfo? = null,
    val status: MeasurementStatus = MeasurementStatus.Stopped,
    val latestReading: SensorReading? = null,
    val lastUpdatedText: String? = null,
    val isWaitingFirstReading: Boolean = false,
    val message: String? = null,
    val snackbarMessage: String? = null,
) {
    val canStartMeasurement: Boolean
        get() = selectedSensor?.isAvailable == true && status == MeasurementStatus.Stopped
}
```

責務：

- リアルタイム測定画面の選択肢、選択中センサ、測定状態、最新測定値、最終更新時刻を表す。
- ホームから直接遷移し、利用可能センサが一つもない場合は `selectedSensor == null`、`canStartMeasurement == false`、`message == "観察対象のセンサが見つかりませんでした。"` とする。
- 測定開始直後または測定中のセンサ切り替え直後は `isWaitingFirstReading == true` とし、画面に `取得待ち...` を表示する。
- 手動停止時は `latestReading` と `lastUpdatedText` を保持する。
- 画面離脱、バックグラウンド移行、構成変更、プロセス復帰では `latestReading` と `lastUpdatedText` を復元/保持しない。
- Snackbar 表示用の一時メッセージを `snackbarMessage` として保持する。表示後は ViewModel に通知して消費する。

---

## 6. PocketLabViewModel

Activity スコープで全画面共有する ViewModel。

```kotlin
class PocketLabViewModel(
    private val sensorRepository: SensorRepository,
    private val savedStateHandle: SavedStateHandle,
) : ViewModel()
```

### 6.1 公開状態

```kotlin
val homeUiState: StateFlow<HomeUiState>
val sensorListUiState: StateFlow<SensorListUiState>
val sensorDetailUiState: StateFlow<SensorDetailUiState>
val realtimeUiState: StateFlow<RealtimeUiState>
```

### 6.2 SavedStateHandle キー

```kotlin
private const val KEY_SELECTED_SENSOR_TYPE = "selectedSensorType"
```

保存値は `SensorType.name` などの安定した文字列とする。保存対象は選択中センサ種別のみであり、測定状態、測定値、最終更新時刻は保存しない。

### 6.3 主な操作

```kotlin
fun loadSensors()
fun selectSensorForDetail(sensorType: SensorType)
fun selectRealtimeSensor(sensorType: SensorType)
fun initializeRealtimeSelection(source: RealtimeEntrySource)
fun changeSelectedSensor(sensorType: SensorType)
fun startMeasurement()
fun stopMeasurement(clearReading: Boolean = false)
fun consumeSnackbarMessage()
```

`RealtimeEntrySource`：

```kotlin
enum class RealtimeEntrySource {
    Home,
    SensorDetail,
    Restore,
}
```

### 6.4 責務

- `SensorRepository` から対象センサ一覧を取得し、`SensorListUiState` を生成する。
- 周囲温度と相対湿度が共に未搭載かを判定し、補足メッセージを生成する。
- 利用可能センサ選択時に詳細対象を保持する。
- 未搭載センサタップ時の Snackbar 文言は画面イベントとして返すか、画面側が `SensorInfo.isAvailable` から表示する。画面遷移は行わない。
- 詳細画面の `[この値を観察する]` から呼ばれた場合、対象センサを選択し、`SavedStateHandle` に保存してからリアルタイム測定画面へ遷移できる状態にする。
- ホームからリアルタイム測定画面へ入った場合、以下の優先順位で初期選択する。
  1. `SavedStateHandle` の選択中センサ種別が現在も利用可能なら選択する。
  2. 保存値がない、または現在利用不可なら、利用可能センサの表示順先頭を選択する。
  3. 利用可能センサがない場合は未選択状態にし、測定開始不可にする。
- どの遷移でも遷移直後の測定状態は `Stopped` とし、自動測定は開始しない。
- `startMeasurement()` では選択中センサが利用可能な場合のみ Repository の測定を開始する。
- 測定開始後、最初の値を受信するまでは `isWaitingFirstReading == true` にする。
- `SensorReading` 受信時に `latestReading` と `lastUpdatedText` を更新する。
- 手動の `stopMeasurement(clearReading = false)` では最後の測定値と最終更新時刻を保持する。
- ライフサイクル停止の `stopMeasurement(clearReading = true)` では測定値と最終更新時刻をクリアし、選択中センサのみ維持する。
- 測定中にセンサを切り替えた場合は、現在のリスナー解除、古い値クリア、新センサ選択保存、`取得待ち...` 表示、新センサ測定開始の順で処理する。
- 停止中にセンサを切り替えた場合は、選択中センサを保存し、古い値をクリアし、測定は開始しない。
- `SensorUnavailableError` 受信時はセンサリスナーを解除し、`Stopped` へ遷移し、最後の有効な測定値と最終更新時刻を保持し、`センサ値を取得できませんでした。` を Snackbar 表示する。
- `onCleared()` では `sensorRepository.stopSensor()` を呼び、リスナーを残さない。

---

## 7. Navigation と状態復元

### 7.1 Route

```kotlin
sealed class PocketLabRoute(val route: String) {
    data object Home : PocketLabRoute("home")
    data object SensorList : PocketLabRoute("sensorList")
    data object SensorDetail : PocketLabRoute("sensorDetail/{sensorType}") {
        fun createRoute(sensorType: SensorType): String = "sensorDetail/${sensorType.name}"
    }
    data object Realtime : PocketLabRoute("realtime")
}
```

責務：

- BackStack は Navigation Compose の標準挙動に従う。
- リアルタイム測定画面から常にホームへ戻す特別処理や BackStack クリアは行わない。

### 7.2 Navigation 引数

- `SensorDetail` は `sensorType` を Navigation 引数として受け取る。
- 詳細画面表示時、画面または NavGraph が `sensorType` を `SensorType` に変換し、`viewModel.selectSensorForDetail(sensorType)` を呼ぶ。
- 詳細画面の `[この値を観察する]` 押下時は、`viewModel.selectRealtimeSensor(sensorType)` で `SavedStateHandle` に選択中センサ種別を保存してから `Realtime` へ遷移する。
- `Realtime` は Navigation 引数を持たない。初期選択は `SavedStateHandle` と現在の利用可能センサ一覧から ViewModel が決定する。

### 7.3 SavedStateHandle

`SavedStateHandle` は `PocketLabViewModel` が保持する。

保存対象：

```text
selectedSensorType: String?
```

保存しない対象：

- 測定中/停止中の状態
- 最新測定値
- 最終更新時刻
- Snackbar の一時メッセージ
- 将来機能用の記録データ

復元時の処理：

1. `selectedSensorType` を読み取る。
2. 現在の利用可能センサ一覧を取得する。
3. 保存センサが利用可能なら選択する。
4. 利用不可または未保存なら、利用可能センサの表示順先頭を選択する。
5. 利用可能センサがなければ未選択にする。
6. 測定状態は必ず `Stopped`、測定値と最終更新時刻は `null` にする。

### 7.4 ライフサイクル連動

リアルタイム測定画面では Compose 側で以下の停止処理を ViewModel に伝える。

```kotlin
DisposableEffect(Unit) {
    onDispose {
        viewModel.stopMeasurement(clearReading = true)
    }
}
```

バックグラウンド移行や構成変更に対しても Lifecycle 対応 API を用い、`viewModel.stopMeasurement(clearReading = true)` を呼ぶ。

責務分担：

- UI はライフサイクルイベントを検知して ViewModel の停止メソッドを呼ぶ。
- ViewModel は測定停止、状態更新、値クリア、選択中センサ維持を実行する。
- Repository は Android センサリスナーの解除だけを担当する。

---

## 8. Formatter

### SensorDisplayFormatter

```kotlin
object SensorDisplayFormatter {
    fun formatRange(value: Float?, unit: String): String
    fun formatResolution(value: Float?, unit: String): String
    fun formatPower(value: Float?): String
    fun formatReading(reading: SensorReading): List<String>
    fun formatCurrentTimeMillis(epochMillis: Long): String
}
```

責務：

- 最大範囲、分解能、公称消費電力を単位付きで表示できる文字列に変換する。
- 3 軸センサは X / Y / Z、1 値センサは単一値として表示できる文字列に変換する。
- `System.currentTimeMillis()` の値を `HH:mm:ss.SSS` 形式へ変換する。
- 計測精度の補正や校正は行わない。

---

## 9. 主要シーケンスとクラス責務対応

### センサ一覧

1. `SensorListScreen` が `sensorListUiState` を購読する。
2. `PocketLabViewModel.loadSensors()` が `SensorRepository.getTargetSensors()` を呼ぶ。
3. `AndroidSensorRepository` が `SensorManager` から `SensorInfo` を生成する。
4. `PocketLabViewModel` が `SensorListUiState` を更新する。

### センサ詳細

1. 利用可能センサ行タップで `SensorDetail/{sensorType}` へ遷移する。
2. `PocketLabViewModel.selectSensorForDetail(sensorType)` が詳細対象を設定する。
3. `SensorDetailScreen` が `SensorDetailUiState.sensor` を表示する。

### リアルタイム測定

1. `RealtimeScreen` 表示時に `initializeRealtimeSelection(source)` を呼ぶ。
2. `PocketLabViewModel` が `SavedStateHandle` と利用可能センサ一覧から初期選択を決定する。
3. `startMeasurement()` が `SensorRepository.startSensor()` を購読する。
4. `SensorReading` 受信時に `RealtimeUiState` を更新する。
5. `stopMeasurement(clearReading = false)` は手動停止として最後の値を保持する。
6. `stopMeasurement(clearReading = true)` はライフサイクル停止として値と最終更新時刻をクリアする。

---

## 10. テスト用 Fake の方針

単体テストでは `SensorRepository` の Fake 実装を用意する。

```kotlin
class FakeSensorRepository : SensorRepository
```

検証対象：

- 対象 8 種類の一覧状態生成。
- 温湿度補足メッセージ生成。
- 初期センサ選択の優先順位。
- 測定開始/停止の状態遷移。
- 測定中のセンサ切り替えで古い値と時刻がクリアされること。
- 停止中のセンサ切り替えで測定が開始されないこと。
- `stopMeasurement(clearReading = true)` で測定値と最終更新時刻がクリアされ、選択中センサのみ維持されること。
- `SavedStateHandle` から復元しても測定状態、測定値、最終更新時刻を復元しないこと。
- `SensorUnavailableError` で測定停止、最後の有効値保持、Snackbar メッセージ反映、自動再試行なしになること。

---

## 11. MVP 対象外として設計しないもの

- GPS 取得用 Repository / ViewModel / UiState
- CSV 保存、ファイル選択、記録間隔設定
- 測定履歴、グラフ表示、バックグラウンド測定
- 通知、クラウド同期、ログイン、広告
- 温湿度値の補正、校正、異常判定
- Hilt などの DI フレームワーク構成
