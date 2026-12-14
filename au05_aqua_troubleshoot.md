# AU05・Ulanzi Studio・Aqua Voice が動かない：原因の切り分け手順

> LG gram 上の Claude Code（PowerShell が使えるもの）に「指示」の部分を貼り付けて実行する。
> 物を挿し直す・ボタンを押す・声を出すのは本人。Claude はその結果を受け取って判断する。

## 現状（2026-12-14 時点）
- 動かないもの：AU05 のボタン、Ulanzi Studio が AU05 を認識しない、Aqua Voice が起動しない（キーボードのショートカットでも）、Aqua で録音しても文字にならない
- Aqua Voice のアカウントは問題なし（Pro プラン、言語は日本語、プライバシーモードはオン）。原因は PC 側にある
- **ポイント**：AU05 を使わない Aqua Voice 単体でも動かないので、原因は1つとは限らない。少なくとも「AU05 側」と「Aqua 側」の2つに分けて調べる

---

## 指示

AU05、Ulanzi Studio、Aqua Voice が使えない。下の順番で原因を切り分けること。
**ステップ A〜C は読み取りだけ。設定は一切変えない。** 各ステップの結果を報告してから次へ進む。

### ステップ A：状態の確認（PowerShell、読み取りだけ）
```powershell
# 1. 関係するプロセスが動いているか
Get-Process | Where-Object { $_.ProcessName -match 'ulanzi|aqua' } | Select-Object ProcessName, Id, StartTime

# 2. USB デバイス：ドングルが見えているか（エラーの状態も出る）
Get-PnpDevice -PresentOnly | Where-Object { $_.Class -in 'HIDClass','Keyboard','Mouse','AudioEndpoint','MEDIA','USB' } |
  Sort-Object Class | Format-Table Status, Class, FriendlyName, InstanceId -AutoSize

# 3. 状態が OK でない装置
Get-PnpDevice -PresentOnly | Where-Object { $_.Status -ne 'OK' } | Format-Table Status, Class, FriendlyName -AutoSize

# 4. マイクのプライバシー設定（全体／デスクトップアプリ）
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\microphone' -Name Value -ErrorAction SilentlyContinue
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\microphone\NonPackaged' -Name Value -ErrorAction SilentlyContinue

# 5. 最近の Windows 更新（壊れた時期と重なっていないか）
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5

# 6. 自動起動の登録
Get-CimInstance Win32_StartupCommand | Where-Object { $_.Name -match 'ulanzi|aqua' -or $_.Command -match 'ulanzi|aqua' } | Select-Object Name, Command, Location
```
結果を表にまとめて報告する。

### ステップ B：AU05 側の切り分け（本人が手で操作）
1. ドングルを別の USB ポートに挿し直す（USB ハブを通していれば、PC 本体のポートに直接挿す）
2. AU05 の電源と充電を確認する
3. ステップ A の 2 と 3 をもう一度実行し、挿し直す前と何が変わったか比べる
4. Ulanzi Studio を完全に終了（タスクトレイからも）して起動し直し、AU05 が表示されるか確認する

判定：
- ドングルが装置一覧に出ない → ドングルか USB ポートの問題。ソフトの問題ではない
- 装置一覧には出るが Ulanzi Studio に表示されない → Ulanzi Studio 側の問題（版やドライバ）。版の番号を報告する
- Ulanzi Studio に表示される → AU05 側は直った。ステップ C へ

### ステップ C：Aqua Voice 側の切り分け（AU05 は使わない）
1. Aqua Voice を完全に終了して起動し直す
2. メモ帳を開き、**キーボードで** Aqua のショートカットを押して話す
3. 結果を次の3つに分けて報告する：
   - Aqua が起動しない（画面に何も出ない）
   - 録音の表示は出るが文字にならない
   - 文字になる（Aqua 単体は正常）

判定：
- 録音の表示は出るが文字にならない → マイクの問題が濃厚。ステップ A の 4（`Value` が `Deny` なら設定でオフ）と、Windows の「設定 → システム → サウンド → 入力」で選ばれているマイクを確認する
- Aqua が起動しない → Aqua のアプリ自体の問題。再インストールが必要か判断するため、ここで止まって報告する

### ステップ D：組み合わせの確認（A〜C で両方が単体で動いた後）
- AU05 のボタンに割り当てたショートカットが、Aqua のショートカットと**完全に同じ**か確認する
- AU05 → Aqua の順に押して、文字になるか確かめる

### 止まる条件
- ドライバや Ulanzi Studio・Aqua Voice の再インストール、設定の変更が必要になった時点で、何を変えるか報告して止まる（本人の了承を得てから実施）
- Ulanzi Studio・Aqua Voice 以外のアプリはインストールしない
- アカウント登録や課金を求められたら止まる
