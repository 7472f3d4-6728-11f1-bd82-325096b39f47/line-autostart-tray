# line-autostart-tray

Windows ログオン時に LINE を自動起動し、メインウィンドウをトレイへ格納して常駐させる PowerShell スクリプトです。

## 背景

LINE for Windows には、Discord のような「起動直後からトレイに常駐する」オプションがありません。このスクリプトは LINE を通常起動したあと、ウィンドウが安定して表示されるタイミングを見計らって自動的に閉じる（＝トレイに格納する）ことで、疑似的な常駐起動を実現します。

## 特徴

- ログイン時に LINE を自動起動
- メインウィンドウ出現から約 2.5 秒後にトレイへ格納（実測値に基づくタイミング調整）
  - LINE はウィンドウ出現の約 1.9 秒後に一度だけ再表示する仕様があるため、それを越えたタイミングで閉じることで安定して定着します
- プロセス自体は終了させず、バックグラウンドに常駐したまま
- 対象ウィンドウは「可視」「タイトルに `LINE` を含む」「クラス名が `QWindowIcon` で終わる」「トップレベル」の条件で厳密に絞り込み、誤って他のウィンドウを閉じないようにしています
- レジストリとスタートアップフォルダーの両方から起動されても、名前付きMutexで二重処理を防ぎます

## 使い方

### 手動実行

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\startup_line.ps1
```

### Windows ログオン時に自動実行

タスクスケジューラ、またはスタートアップフォルダ（`shell:startup`）にこのスクリプトを呼び出すショートカットを登録してください。

```powershell
powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "C:\path\to\startup_line.ps1"
```

## 確認済み構成と復旧メモ

Windows 11 10.0.26200 / LINE 26.2.0.3894 では、次の構成でログオン後のトレイ常駐を確認しています。

- `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` の `LINE.LegacyBackup` から、`%LOCALAPPDATA%\LINE\bin\LineLauncher.exe --booting` を実行する。
- 同じRunキーの `LINE Autostart Tray` から、`startup_line.ps1` を非表示のPowerShellで実行する。
- スタートアップフォルダーの `LINE Autostart Tray.lnk` は無効にする。

この構成では「LINE本体の起動 → 起動直後の再表示 → メインウィンドウを閉じてトレイ常駐」の順序が安定し、同じPowerShell項目の二重表示も避けられる。ログオン直後に画面が残る場合は、予備経路としてスタートアップフォルダーの `LINE Autostart Tray.lnk` を再度有効にする。両方から同じスクリプトが実行されても、名前付きMutexにより二重処理は行われない。

常駐状態は、次の確認でLINEプロセスが存在し、`MainWindowHandle` が `0` になっていることで判断できる。

```powershell
Get-Process LINE |
    Select-Object Id, MainWindowHandle, MainWindowTitle, Responding
```

## 注意

- LINE の実行ファイルパスは `%LOCALAPPDATA%\LINE\bin\LineLauncher.exe` を前提にしています。環境によって異なる場合はスクリプト内のパスを調整してください。
- LINE のアップデートでウィンドウのクラス名や再表示の挙動が変わった場合、タイミング調整（2.5 秒待機など）が合わなくなる可能性があります。動作しなくなった場合は `startup_line.ps1` 内のウィンドウ判定条件を見直してください。
- 通常はLINE自体の「Windows起動時に自動起動」設定を無効化することを推奨します。ただし、ログオン直後にメインウィンドウが残る環境では、先に「復旧メモ」の互換構成を確認してください。

## 必要環境

- Windows 10 / 11
- PowerShell 5.1 以降（Windows 標準搭載のもので動作）
- LINE for Windows がインストール済みであること

## 配置先

長期運用では、次のユーザー単位の配置先を推奨します。管理者権限は不要です。

```text
C:\Users\<ユーザー名>\AppData\Local\Programs\LINE Autostart Tray
```

`startup_line.ps1`をこのフォルダーへコピーし、自動起動の登録先もこの配置先に揃えてください。フォルダーを移動した場合は、既存のレジストリ値やスタートアップショートカットの参照先も更新します。

## ライセンス

MIT License
