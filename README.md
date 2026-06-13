# UnityLong0613

中文 | [English](#english)

用手機瀏覽器透過 WebRTC 即時控制 Unity 場景中的物件（陀螺儀旋轉、搖桿移動、射線抓取），並內建一套「拍照式拼圖吸附」小遊戲系統。

主要場景：**`Assets/Assets/Scenes/0611.unity`**

## 重點摘要（TL;DR）

- 下載 ZIP → 解壓 → Unity Hub 開啟專案 → 等套件還原 → 開 `Assets/Assets/Scenes/0611.unity` → Play → 手機掃 QR Code
- 手機控制：陀螺儀轉動 / 搖桿移動 / 按鈕抓放，皆透過 `SensorEvents` 靜態事件分發給各控制腳本
- 拼圖玩法：每片拼圖掛 `BoundingBoxOverlapSnap`，移到 UI 提示圖（PNG）對應位置、重疊比例達標即自動吸附；`PuzzleStageManager` 依「累計完成片數」觸發關卡事件
- 想新增一片拼圖：複製 `puzzie1.prefab`（或場景中的 `puzzie1` 物件）整組（含 `Canvas Puzzle/Image` 提示圖 + 拼圖本體 + `snapPoint/snaprenderer`），照下方「拼圖範例」調整即可

## 需求

- Unity **6000.0.60f1**（URP）
- 網路連線（手機與電腦需能連到 Railway Signaling Server）

## 下載與開啟方式

> ⚠️ 這是完整的 Unity **專案**，**不是 Package**。
> 不要把連結貼到 Unity Package Manager，那樣會報錯。

### 方法一：直接下載 ZIP（不需安裝 git）

1. **[點此下載 ZIP](https://github.com/AhhhhHeyyy/UnityLong0613/archive/refs/heads/main.zip)**
2. 解壓縮，得到 `UnityLong0613-main` 資料夾
3. 打開 **Unity Hub** → **Add** → **Add project from disk**
4. 選取解壓縮後的資料夾，確認 Unity 版本 **6000.0.60f1** → Open

### 方法二：git clone（需安裝 git）

```bash
git clone https://github.com/AhhhhHeyyy/UnityLong0613.git
```

clone 完後同樣用 Unity Hub **Add project from disk** 開啟 `UnityLong0613` 資料夾。

### 開啟後

- 第一次開啟時 Unity 會自動下載套件（WebRTC、NativeWebSocket、URP），需等幾分鐘
- 套件還原完後，打開 `Assets/Assets/Scenes/0611.unity`，按 **Play**
- 畫面上的 QR Code 用手機掃描即可開始用手機控制（陀螺儀 / 搖桿 / 抓取）

---

## 運作原理（手機遙控）

```
手機瀏覽器 (sensor.html)
    │  WebSocket (Signaling)
    ▼
Railway Signaling Server
    │  WebRTC DataChannel (28 bytes / packet)
    ▼
Unity (WebRtcGyroscopeReceiver)
    │  SensorEvents (static events)
    ├─▶ GyroToRotation            → 物件旋轉
    ├─▶ WebRtcJoystickController  → 移動「目前抓取中的物件」
    └─▶ WebRtcScreenRayController / WebRtcSelectController → 射線抓取
```

手機每幀發送封包：

| 長度 | 內容 |
|------|------|
| 28 bytes | 四元數（陀螺儀方向）+ 加速度，Big-Endian float32 |
| 9 bytes | `0x02` + 搖桿水平軸 + 垂直軸（Big-Endian float32） |
| 1 byte | `0x03` 抓取按下 / `0x04` 抓取放開 / `0x05` 設定校正點 |

Unity 端 `WebRtcGyroscopeReceiver` 解析封包後，透過 `SensorEvents` 靜態事件分發給各控制元件。

---

## 拼圖系統使用說明

這個專案內建一套「3D 物件對齊螢幕上的 PNG 範圍 → 自動吸附 + 觸發關卡階段」的拼圖玩法，由兩個腳本組成：

- **`BoundingBoxOverlapSnap.cs`** — 掛在「每一片拼圖」上
- **`PuzzleStageManager.cs`** — 掛在一個管理用的空物件上（場景中為 `puzzlestage`），統籌全部拼圖片的進度

### 玩法概念

1. 畫面 UI 上有一張（或多張）半透明的 PNG 提示圖（`Image`），標示出每一片拼圖該放的位置範圍。
2. 玩家用手機操控相機 / 抓取功能，把 3D 拼圖片移動、旋轉到對應的提示圖位置。
3. 當這片拼圖在螢幕空間中的 AABB（外接矩形）與該 PNG 的 AABB 重疊比例 ≥ 設定的 `overlapThreshold` 時：
   - PNG 變色（`overlapColor`，預設紅色），提示「已對齊」
   - 該拼圖片自動釋放（若正被抓取）、關閉物理、停用 Collider，並平滑移動／旋轉吸附到指定的目標位置與朝向（一次性，只會觸發一次）
   - 通知 `PuzzleStageManager.OnPieceCompleted()`，累計完成片數 +1
4. `PuzzleStageManager` 持續比對「累計完成片數」與每個 `Stage` 設定的 `requiredCount`：
   - 一旦達到，就觸發該 Stage 的 `onActivate`（例如：播放一段影片、啟用一個 3D 模型、觸發動畫…）
   - 同時呼叫「上一個已啟用 Stage」的 `onDeactivate`（例如：關閉上一階段顯示的物件）

> 場景 `0611.unity` 中的範例：`puzzlestage` 物件上的 `PuzzleStageManager` 設了兩個 Stage（`requiredCount = 1` 與 `2`），分別對應拼完第 1 片 / 第 2 片時要發生的事（例如啟用 `long` 物件、播放 `1-idle` 影片）。可在 Inspector 的 `onActivate` / `onDeactivate` 中自行掛上要啟用 / 停用的物件或要播放的動畫。

### 在 Inspector 設定 `BoundingBoxOverlapSnap`（掛在每片拼圖上）

| 欄位 | 說明 |
|------|------|
| `targetCamera` | 用哪台相機投影到螢幕空間，留空則用 `Camera.main` |
| `pngRectTransform` / `pngImage` | 對應的 UI 提示圖（`RectTransform` + `Image`），重疊判定與變色都用這個 |
| `snapTarget` | 吸附後要移動到的位置與旋轉（一個空的 Transform 標記點） |
| `boardPlane` | （選填）若拼圖要投影到一個 3D 平面上吸附，指定該平面物件（用其 `position` + `up`） |
| `followPngPosition` | 勾選後：吸附位置改為「PNG 在螢幕上的位置投影到平面」算出來的點，而不是固定的 `snapTarget.position` |
| `planeNormal` | 沒設定 `boardPlane` 時，平面的法向量（預設 `Vector3.up`，水平面） |
| `screenRayController` | 指向場景中的 `WebRtcScreenRayController`；觸發吸附時會強制釋放這片（避免吸附後又被搖桿/抓取拖走） |
| `stageManager` | 指向 `PuzzleStageManager`，吸附完成時通知它累計片數 |
| `overlapThreshold` | 0~1，重疊面積 / 拼圖投影面積，達到此比例才觸發吸附（預設 0.7） |
| `overlapColor` | 對齊成功時 PNG 變成的顏色（預設紅色） |
| `snapDuration` | 吸附動畫時間（秒）；設 `0` 則瞬間吸附 |

`ResetTrigger()` 可手動呼叫，將這片拼圖恢復成尚未吸附的狀態（重玩關卡用）。

### 在 Inspector 設定 `PuzzleStageManager`（掛在管理物件上，例如 `puzzlestage`）

- `stages`：陣列，每個元素是一個 `Stage`：
  - `stageName`：自訂名稱（方便辨識）
  - `requiredCount`：累計完成片數達到此值時觸發
  - `onActivate`：`UnityEvent`，觸發時要做的事（拖入物件的 Enable/Disable、Animator.Play 等）
  - `onDeactivate`：`UnityEvent`，被下一個 Stage 取代時要做的事

`ResetStages()` 可手動呼叫，重置整個關卡進度（重玩關卡用）。

### 快速搭建一片新拼圖的步驟

1. 在場景中放入這片拼圖的 3D 模型，加上 `Collider` 與 `Rigidbody`
2. 掛上 `BoundingBoxOverlapSnap`
3. 在 Canvas 上放一張對應的提示用 `Image`（半透明 PNG），拖進 `pngRectTransform` / `pngImage`
4. 建一個空物件當作吸附目標點，調整好最終位置與旋轉，拖進 `snapTarget`
5. 把場景中的 `WebRtcScreenRayController` 拖進 `screenRayController`
6. 把管理用的 `puzzlestage` 物件（掛了 `PuzzleStageManager`）拖進 `stageManager`
7. 視需要調整 `overlapThreshold`、`snapDuration`
8. 到 `puzzlestage` 的 `PuzzleStageManager` 上，把這片完成後對應的 `requiredCount` Stage 設好 `onActivate` / `onDeactivate`

### 拼圖範例：`puzzie1.prefab`（複製成 `puzzie2` 等新拼圖）

![puzzie2 hierarchy example](Assets/Assets/螢幕擷取畫面%202026-06-13%20210649.png)

`Assets/Assets/puzzie1.prefab` 就是一個完整可複製的拼圖範本，整組包含 4 個物件：

| 物件 | 角色 | 對應欄位 |
|------|------|----------|
| `puzzie1`（根物件） | 空 Transform，把下面三者打包成一組，方便整體複製/移動 | — |
| `Canvas Puzzle` → `Image` | UI 提示圖（PNG），上圖 Game 視窗中的紅色圓餅即此圖；玩家要把拼圖片移到這個位置 | `BoundingBoxOverlapSnap.pngRectTransform` / `pngImage` |
| `Crate (4)` | 拼圖片本體（`Crate` 預製件的變體），已掛 `BoundingBoxOverlapSnap`（+ `AntiGravityObject` 讓它懸浮），是玩家實際抓取移動的物件 | 整片拼圖 |
| `snapPoint` → `snaprenderer` | `snapPoint` 是吸附目標點（`snapTarget`）；子物件 `snaprenderer` 是一顆**球體 Mesh，但 MeshRenderer 預設關閉**，純粹做視覺輔助用 | `BoundingBoxOverlapSnap.snapTarget` |

> 上圖中 `puzzlestage`（`PuzzleStageManager`）與 `puzzie2` 是同一層級的兩個物件——`puzzlestage` 負責統籌所有拼圖片的完成進度，`puzzie2` 是其中一片拼圖的範例。

**如何用 `snaprenderer` 確認吸附點位置：**

1. 選取 `snapPoint` 的子物件 `snaprenderer`
2. 在 Inspector 把它的 `MeshRenderer` 元件打勾啟用（球體會出現在 Game 視窗中）
3. 切到 Scene/Game 視窗，調整 `snapPoint` 的 Position，直到球體出現在你想要的吸附位置（例如紅色 PNG 圖案的正上方）
4. 確認位置後，把 `snaprenderer` 的 `MeshRenderer` 重新關閉（正式遊玩時不應顯示這顆球）

**新增一片拼圖（例如 `puzzie2`）的做法：**

1. 在 Hierarchy 對 `puzzie1` 按右鍵 → **Duplicate**（或直接從 Project 視窗把 `puzzie1.prefab` 拖入場景），重新命名為 `puzzie2`
2. 調整 `Canvas Puzzle/Image` 的 `RectTransform`（`m_AnchoredPosition` / `m_SizeDelta`），把提示 PNG 移到畫面上新的目標區域
3. 調整 `Crate (4)`（拼圖片本體）的位置/旋轉/縮放，放到場景中合適的初始位置
4. 調整 `snapPoint`（與其子物件 `snaprenderer`）的位置與旋轉，對齊新的提示 PNG（用上面「確認吸附點位置」的方法檢查）
5. 在 `Crate (4)` 的 `BoundingBoxOverlapSnap` 上，把 `screenRayController` 指回場景中的 `WebRtcScreenRayController`，`stageManager` 指回 `puzzlestage`
6. 在 `puzzlestage` 的 `PuzzleStageManager.stages` 中，確認這片完成後對應的 `requiredCount` 設定了正確的 `onActivate` / `onDeactivate`

---

## 腳本說明

### 手機遙控核心

| 腳本 | 功能 |
|------|------|
| `WebRtcGyroscopeReceiver.cs` | 核心：連線 Railway Signaling Server → 建立 WebRTC PeerConnection + DataChannel → 接收手機封包並解析（28 / 9 / 1 bytes）→ 透過 `SensorEvents` 廣播。會自動產生 4 碼房間碼 `roomCode`，並計算目前封包接收頻率 `currentHz` |
| `SensorEvents.cs` | 靜態事件匯流排，定義所有手機輸入事件：`OnGyroscopeDataReceived`、`OnAccelerationReceived`、`OnJoystickReceived`、`OnGrabPressed`、`OnGrabReleased`、`OnSetPointReceived`。所有控制器都透過訂閱這些事件來反應手機輸入，彼此互不直接耦合 |
| `GyroToRotation.cs` | 訂閱陀螺儀事件，把四元數轉換成 Unity 座標系後套用到自身 `transform.rotation`。提供 `eulerOffset` 校正角度，並有一個 Game 視窗內的即時調整面板（X/Y/Z 滑桿 + Reset）。收到 `OnSetPointReceived`（手機按下設定點）時，會自動校正 yaw/pitch 讓目前朝向對齊主攝影機方向 |
| `WebRtcJoystickController.cs` | 訂閱搖桿事件。若 `screenRayController` 目前抓著一個物件，搖桿輸入會轉換成位移量加到該物件的 `holdOffset` 上（移動「正在抓的東西」，不是移動自己）。提供速度滑桿與水平/垂直軸反轉選項的即時面板 |
| `WebRtcScreenRayController.cs` | 收到抓取按下後，從相機對著 `aimPoint` 在螢幕上的投影位置發射射線（等同滑鼠點擊的視角邏輯），命中第一個有 `DraggableObject` 的物件即抓取。抓取期間物體跟著 `lockTarget` 移動；放開後恢復重力。`AddHoldOffset()` 給 `WebRtcJoystickController` 呼叫，`ForceRelease()` 給 `BoundingBoxOverlapSnap` 在吸附時呼叫 |
| `WebRtcSelectController.cs` | 與 `WebRtcScreenRayController` 類似的射線抓取控制器，但用 `aimPoint` 自身朝向（或指向 `lockTarget`）發射射線，並用 `LineRenderer` 即時畫出一條霓虹光柱當作視覺化雷射，方便辨識瞄準方向 |
| `DraggableObject_套於物件.cs` | 掛在「可被抓取/拖曳」的物件上，做為標記元件供上述射線控制器判定；同時也支援滑鼠直接拖曳（`OnMouseDown/Drag/Up`） |
| `QrCodeDisplay.cs` | 讀取 `WebRtcGyroscopeReceiver.roomCode`，呼叫 `api.qrserver.com` 產生對應的 QR Code 圖片並顯示在 `RawImage` 上，手機掃描即可帶入房間碼連線 |

### 拼圖 / 關卡系統

| 腳本 | 功能 |
|------|------|
| `BoundingBoxOverlapSnap.cs` | 偵測自身 3D 物件的螢幕空間 AABB 與 UI 提示圖 AABB 的重疊比例，達標後變色、自動吸附到目標位置/旋轉（一次性），並通知 `PuzzleStageManager` |
| `PuzzleStageManager.cs` | 依「累計完成拼圖片數」觸發對應 `Stage` 的 `UnityEvent`（啟用物件、播放動畫等），並自動停用上一個 Stage |

詳見上方「拼圖系統使用說明」。

### 物理 / 動態效果

| 腳本 | 類別名稱 | 功能 |
|------|----------|------|
| `AntiGravityObject.cs` | `AntiGravityObject` | 持續對自身 `Rigidbody` 施加與重力等大反向的力（+ 額外 `antiGravityForce`），使物件呈現懸浮效果 |
| `Gravity_CSharpScript2_TkOver.cs` | `MaxStyleGravityPro` | 區域重力場：以 `OverlapSphere` 偵測範圍內的 `Rigidbody`，依 `Planar`（平面方向）或 `Spherical`（朝中心點）施加自訂重力；可設定離開區域後是否維持無重力（`maintainWeightlessOnExit`），並支援圖層過濾與物件白名單 |
| `Motor_Rotate&Move.cs` | `ObjectTransformer` | 通用旋轉 + 位移動畫元件：依 `AnimationCurve` 緩動曲線驅動旋轉角度與位置插值，支援來回（PingPong）、重複循環、多段位移週期（`movementCycles`）。Inspector 右鍵可一鍵將目前位置設為起點/終點 |
| `MouseDragPhysics2_套於Camera.cs` | `MouseDragPhysics` | 掛在 Camera 上：滑鼠左鍵拖曳場景中的 Rigidbody 物件（編輯器/PC 測試用），拖曳時關閉重力與阻尼，放開後還原 |

### Joy-Con 輸入（選用）

| 腳本 | 功能 |
|------|------|
| `JoyconDemo.cs` | Joy-Con 輸入示範：讀取搖桿、陀螺儀、加速度與按鈕，依方向鍵變色並套用體感旋轉到物件上 |
| `JoyconIK.cs` | 用 Joy-Con 體感方向與加速度驅動一個 IK 手部目標點（`handTarget`）的位置與旋轉，可用於角色手部跟隨控制器 |

> Joy-Con 相關腳本需搭配專案中的 `JoyconLib_scripts` / `JoyconLib_plugins`（HIDapi 原生函式庫），純手機遙控與拼圖功能不需要這兩支腳本。

---

## 腳本掛載速查

| 腳本 | 掛在 | 必填欄位 |
|------|------|----------|
| `WebRtcGyroscopeReceiver` | 任意 GameObject | Signaling URL（預設已填） |
| `QrCodeDisplay` | 有 `RawImage` 的 UI 物件 | `Receiver`（拖入上面的物件） |
| `GyroToRotation` | 想被陀螺儀旋轉的物件 | — |
| `WebRtcJoystickController` | 任意 GameObject | `screenRayController` |
| `WebRtcScreenRayController` / `WebRtcSelectController` | 任意 GameObject（相機上亦可） | `aimPoint`、`lockTarget` |
| `DraggableObject` | 每個可被抓取的物件 | — |
| `BoundingBoxOverlapSnap` | 每片拼圖 | `pngRectTransform`、`pngImage`、`snapTarget`、`stageManager` |
| `PuzzleStageManager` | 管理用空物件 | `stages` |

### WebRtcScreenRayController / WebRtcSelectController 欄位

- **aimPoint** — 射線起點（通常是相機或手持點的 Transform）
- **lockTarget** — 持有物件時跟隨的 Transform（與 aimPoint 相同即可）
- **draggableLayer** — 只有同層的物件會被射線命中

---

## 套件依賴

| 套件 | 版本 |
|------|------|
| com.unity.webrtc | 3.0.0-pre.8 |
| com.endel.nativewebsocket | git (upm branch) |
| com.unity.render-pipelines.universal | 17.0.4 |

套件清單記錄在 `Packages/manifest.json`，開啟專案後 Unity 會自動還原，無需手動安裝。

---

## Signaling Server

預設連線至 `wss://wtb-sensor-production.up.railway.app`，可在 `WebRtcGyroscopeReceiver` Inspector 的 **Signaling URL** 欄位修改。手機端頁面為同網域下的 `sensor.html`，掃 QR Code 後會自動帶入房間碼參數。

---
---

# English

Control Unity scene objects in real time using a mobile browser via WebRTC (gyroscope rotation, joystick movement, raycast grab), plus a built-in "photo-align puzzle snap" mini-game system.

Main scene: **`Assets/Assets/Scenes/0611.unity`**

## Requirements

- Unity **6000.0.60f1** (URP)
- Network access (both PC and phone must reach the Railway Signaling Server)

## Download & Open

> ⚠️ This is a full Unity **project**, not a Package.
> Do **not** paste the URL into Unity Package Manager — that will throw an error.

### Option A — Download ZIP (no git required)

1. **[Download ZIP](https://github.com/AhhhhHeyyy/UnityLong0613/archive/refs/heads/main.zip)**
2. Extract the archive — you'll get a `UnityLong0613-main` folder
3. Open **Unity Hub** → **Add** → **Add project from disk**
4. Select the extracted folder, confirm Unity version **6000.0.60f1** → Open

### Option B — git clone

```bash
git clone https://github.com/AhhhhHeyyy/UnityLong0613.git
```

Then open the `UnityLong0613` folder the same way via Unity Hub **Add project from disk**.

### After opening

- Unity will automatically restore packages (WebRTC, NativeWebSocket, URP) on first launch — wait a few minutes
- Once packages are resolved, open `Assets/Assets/Scenes/0611.unity` and press **Play**
- Scan the QR Code on screen with your phone to start controlling (gyroscope / joystick / grab)

---

## How It Works (phone remote control)

```
Mobile browser (sensor.html)
    │  WebSocket (Signaling)
    ▼
Railway Signaling Server
    │  WebRTC DataChannel (28 bytes / packet)
    ▼
Unity (WebRtcGyroscopeReceiver)
    │  SensorEvents (static events)
    ├─▶ GyroToRotation            → object rotation
    ├─▶ WebRtcJoystickController  → moves the currently held object
    └─▶ WebRtcScreenRayController / WebRtcSelectController → raycast grab
```

Per-frame packets from the phone:

| Length | Content |
|--------|---------|
| 28 bytes | Quaternion (gyroscope orientation) + acceleration, Big-Endian float32 |
| 9 bytes | `0x02` + joystick horizontal + vertical axis (Big-Endian float32) |
| 1 byte | `0x03` grab pressed / `0x04` grab released / `0x05` set calibration point |

`WebRtcGyroscopeReceiver` parses the packets and dispatches them to each controller via `SensorEvents` static events.

---

## Puzzle System Usage

This project includes a "align a 3D piece to an on-screen PNG outline → auto-snap + trigger stage" puzzle gameplay, made of two scripts:

- **`BoundingBoxOverlapSnap.cs`** — attached to **each puzzle piece**
- **`PuzzleStageManager.cs`** — attached to a manager object (`puzzlestage` in the sample scene), tracks overall progress

### Gameplay concept

1. A semi-transparent PNG hint (UI `Image`) on screen marks where each piece should go.
2. The player moves/rotates a 3D piece (via phone controls) toward that hint.
3. When the piece's on-screen AABB overlaps the PNG's AABB by at least `overlapThreshold`:
   - The PNG changes color (`overlapColor`, default red) to indicate "aligned"
   - The piece is force-released (if held), physics is disabled, its collider is turned off, and it smoothly snaps to a target position/rotation (one-time trigger)
   - `PuzzleStageManager.OnPieceCompleted()` is called, incrementing the completed-piece count
4. `PuzzleStageManager` compares the completed count against each `Stage.requiredCount`:
   - Once reached, it fires that stage's `onActivate` (e.g. enable a model, play an animation)
   - And calls the previous active stage's `onDeactivate` (e.g. disable what was shown before)

> In `0611.unity`, the `puzzlestage` object's `PuzzleStageManager` has two stages (`requiredCount = 1` and `2`), each wired to its own `onActivate`/`onDeactivate` (e.g. enabling the `long` object, playing the `1-idle` video). Wire your own objects/animations there.

### `BoundingBoxOverlapSnap` Inspector fields (per piece)

| Field | Description |
|-------|-------------|
| `targetCamera` | Camera used for screen-space projection; defaults to `Camera.main` |
| `pngRectTransform` / `pngImage` | The UI hint image (`RectTransform` + `Image`) used for overlap check and color change |
| `snapTarget` | Transform marking the position/rotation to snap to |
| `boardPlane` | (optional) a 3D plane object (using its `position` + `up`) to project onto when snapping |
| `followPngPosition` | If checked, the snap position is computed by projecting the PNG's screen position onto the plane instead of using a fixed `snapTarget.position` |
| `planeNormal` | Plane normal used when `boardPlane` is not set (default `Vector3.up`) |
| `screenRayController` | Reference to `WebRtcScreenRayController`; forces release of this piece on snap |
| `stageManager` | Reference to `PuzzleStageManager`; notified when this piece snaps |
| `overlapThreshold` | 0~1, overlap area / piece projected area required to trigger snap (default 0.7) |
| `overlapColor` | Color the PNG turns to when aligned (default red) |
| `snapDuration` | Snap animation duration in seconds; `0` = instant |

Call `ResetTrigger()` to restore a piece to its unsnapped state (for level replay).

### `PuzzleStageManager` Inspector fields (manager object, e.g. `puzzlestage`)

- `stages`: array of `Stage`:
  - `stageName`: label for readability
  - `requiredCount`: completed-piece count needed to trigger this stage
  - `onActivate`: `UnityEvent` fired when triggered
  - `onDeactivate`: `UnityEvent` fired when replaced by the next stage

Call `ResetStages()` to reset overall progress (for level replay).

### Setting up a new puzzle piece

1. Add the 3D model with a `Collider` and `Rigidbody`
2. Attach `BoundingBoxOverlapSnap`
3. Add a hint `Image` (semi-transparent PNG) on a Canvas, drag it into `pngRectTransform` / `pngImage`
4. Create an empty Transform at the final snap position/rotation, drag it into `snapTarget`
5. Drag the scene's `WebRtcScreenRayController` into `screenRayController`
6. Drag the `puzzlestage` object (with `PuzzleStageManager`) into `stageManager`
7. Adjust `overlapThreshold` / `snapDuration` as needed
8. On `PuzzleStageManager`, configure the stage whose `requiredCount` corresponds to this piece's completion

### Worked example: `puzzie1.prefab` (duplicate to make `puzzie2`, etc.)

![puzzie2 hierarchy example](Assets/Assets/螢幕擷取畫面%202026-06-13%20210649.png)

`Assets/Assets/puzzie1.prefab` is a ready-to-duplicate template made of 4 objects:

| Object | Role | Maps to |
|--------|------|---------|
| `puzzie1` (root) | Empty Transform grouping the three objects below so the whole piece can be duplicated/moved as one | — |
| `Canvas Puzzle` → `Image` | The UI hint PNG — the red disc in the Game view above. The player must move the piece onto this spot | `BoundingBoxOverlapSnap.pngRectTransform` / `pngImage` |
| `Crate (4)` | The puzzle piece itself (a `Crate` prefab variant), already has `BoundingBoxOverlapSnap` (+ `AntiGravityObject` for floating) — this is what the player grabs and moves | the piece |
| `snapPoint` → `snaprenderer` | `snapPoint` is the snap target (`snapTarget`); its child `snaprenderer` is a sphere mesh whose `MeshRenderer` is disabled by default — purely a visual aid | `BoundingBoxOverlapSnap.snapTarget` |

> In the screenshot, `puzzlestage` (`PuzzleStageManager`) and `puzzie2` are siblings — `puzzlestage` tracks overall progress across all pieces, while `puzzie2` is one piece instance.

**Previewing the snap point with `snaprenderer`:**

1. Select the `snaprenderer` child of `snapPoint`
2. Enable its `MeshRenderer` component in the Inspector (a sphere appears in the Game view)
3. Adjust `snapPoint`'s position until the sphere sits exactly where the piece should snap to (e.g. right above the red PNG hint)
4. Disable `MeshRenderer` again afterward — it should not be visible during normal play

**Adding a new piece (e.g. `puzzie2`):**

1. Right-click `puzzie1` in the Hierarchy → **Duplicate** (or drag `puzzie1.prefab` from the Project window into the scene), rename it to `puzzie2`
2. Move the `Canvas Puzzle/Image` `RectTransform` (`m_AnchoredPosition` / `m_SizeDelta`) to the new target area on screen
3. Reposition/rotate/scale `Crate (4)` (the piece itself) to its starting location in the scene
4. Reposition `snapPoint` (and `snaprenderer`) to align with the new hint PNG (use the preview steps above)
5. On `Crate (4)`'s `BoundingBoxOverlapSnap`, re-assign `screenRayController` to the scene's `WebRtcScreenRayController` and `stageManager` to `puzzlestage`
6. On `puzzlestage`'s `PuzzleStageManager.stages`, make sure the stage whose `requiredCount` covers this piece has the right `onActivate` / `onDeactivate`

---

## Script Reference

### Phone remote control core

| Script | Purpose |
|--------|---------|
| `WebRtcGyroscopeReceiver.cs` | Core: connects to the Railway signaling server → establishes a WebRTC PeerConnection + DataChannel → receives and parses phone packets (28 / 9 / 1 bytes) → broadcasts via `SensorEvents`. Generates a 4-character `roomCode` and tracks `currentHz` |
| `SensorEvents.cs` | Static event bus declaring all phone-input events: `OnGyroscopeDataReceived`, `OnAccelerationReceived`, `OnJoystickReceived`, `OnGrabPressed`, `OnGrabReleased`, `OnSetPointReceived`. All controllers subscribe to these instead of coupling to each other |
| `GyroToRotation.cs` | Subscribes to gyroscope events, converts the quaternion to Unity's coordinate system and applies it to `transform.rotation`. `eulerOffset` provides calibration, with an in-Game-view panel (X/Y/Z sliders + Reset). On `OnSetPointReceived`, auto-calibrates yaw/pitch to align current orientation with the main camera's forward direction |
| `WebRtcJoystickController.cs` | Subscribes to joystick events. If `screenRayController` is currently holding an object, joystick input is converted into a delta added to that object's `holdOffset` (moves the held object, not itself). Includes a live panel for speed and axis inversion |
| `WebRtcScreenRayController.cs` | On grab-pressed, raycasts from the camera through `aimPoint`'s screen projection (FPS-crosshair style), grabbing the first object with a `DraggableObject`. The held object follows `lockTarget`; gravity is restored on release. `AddHoldOffset()` is called by `WebRtcJoystickController`, `ForceRelease()` by `BoundingBoxOverlapSnap` |
| `WebRtcSelectController.cs` | Similar raycast-grab controller, but casts along `aimPoint`'s own forward (or toward `lockTarget`) and draws a neon laser via `LineRenderer` for visual feedback |
| `DraggableObject_套於物件.cs` | Marker component for "grabbable" objects used by the raycast controllers above; also supports direct mouse dragging (`OnMouseDown/Drag/Up`) |
| `QrCodeDisplay.cs` | Reads `WebRtcGyroscopeReceiver.roomCode`, fetches a QR code from `api.qrserver.com` and displays it on a `RawImage` so the phone can scan and join |

### Puzzle / stage system

| Script | Purpose |
|--------|---------|
| `BoundingBoxOverlapSnap.cs` | Detects overlap between this object's screen-space AABB and a UI hint image's AABB; when threshold is met, changes the hint's color, auto-snaps the piece (one-time), and notifies `PuzzleStageManager` |
| `PuzzleStageManager.cs` | Fires each `Stage`'s `UnityEvent` based on the cumulative completed-piece count (enable objects, play animations, etc.), deactivating the previous stage automatically |

See "Puzzle System Usage" above for details.

### Physics / motion effects

| Script | Class | Purpose |
|--------|-------|---------|
| `AntiGravityObject.cs` | `AntiGravityObject` | Continuously applies a force to its `Rigidbody` that cancels out gravity (plus extra `antiGravityForce`), creating a floating effect |
| `Gravity_CSharpScript2_TkOver.cs` | `MaxStyleGravityPro` | Local gravity field: uses `OverlapSphere` to find `Rigidbody`s in range and applies custom gravity, either `Planar` (along a direction) or `Spherical` (toward the center). Supports keeping objects weightless after leaving the field (`maintainWeightlessOnExit`), layer filtering, and an object whitelist |
| `Motor_Rotate&Move.cs` | `ObjectTransformer` | Generic rotation + movement animator driven by an `AnimationCurve`; supports ping-pong, looping, and multi-cycle movement (`movementCycles`). Right-click context menu to set current position as start/end |
| `MouseDragPhysics2_套於Camera.cs` | `MouseDragPhysics` | Attach to the Camera: drag `Rigidbody` objects with the mouse (editor/PC testing), disabling gravity/damping while dragged and restoring on release |

### Joy-Con input (optional)

| Script | Purpose |
|--------|---------|
| `JoyconDemo.cs` | Joy-Con input demo: reads stick, gyro, accel and buttons, changes color on D-pad input and applies motion-controller rotation to the object |
| `JoyconIK.cs` | Drives an IK hand target (`handTarget`) position/rotation from Joy-Con orientation and acceleration — useful for hand-tracking on a character rig |

> The Joy-Con scripts require `JoyconLib_scripts` / `JoyconLib_plugins` (native HIDapi libraries) in this project. They are not required for the phone-remote or puzzle features.

---

## Script Setup Cheat Sheet

| Script | Attach to | Required fields |
|--------|-----------|-----------------|
| `WebRtcGyroscopeReceiver` | Any GameObject | Signaling URL (pre-filled) |
| `QrCodeDisplay` | UI object with `RawImage` | `Receiver` (drag in the receiver object) |
| `GyroToRotation` | Object to rotate | — |
| `WebRtcJoystickController` | Any GameObject | `screenRayController` |
| `WebRtcScreenRayController` / `WebRtcSelectController` | Any GameObject (Camera works) | `aimPoint`, `lockTarget` |
| `DraggableObject` | Each grabbable object | — |
| `BoundingBoxOverlapSnap` | Each puzzle piece | `pngRectTransform`, `pngImage`, `snapTarget`, `stageManager` |
| `PuzzleStageManager` | Manager empty object | `stages` |

### WebRtcScreenRayController / WebRtcSelectController fields

- **aimPoint** — raycast origin (typically the camera or a hand-held point Transform)
- **lockTarget** — Transform the held object follows (can be the same as aimPoint)
- **draggableLayer** — only objects on this layer will be hit by the ray

---

## Package Dependencies

| Package | Version |
|---------|---------|
| com.unity.webrtc | 3.0.0-pre.8 |
| com.endel.nativewebsocket | git (upm branch) |
| com.unity.render-pipelines.universal | 17.0.4 |

Dependencies are recorded in `Packages/manifest.json`. Unity restores them automatically on first open — no manual installation needed.

---

## Signaling Server

Default: `wss://wtb-sensor-production.up.railway.app`
Can be changed in the `WebRtcGyroscopeReceiver` Inspector under **Signaling URL**.
The mobile page (`sensor.html`) is hosted on the same domain; scanning the QR Code passes the room code automatically.
