# 📦 Week11 - ゲーム完成・ビルド

---

## 🎯 今週の目的

- Windows用の `.exe` ファイルをビルドできるようにする  
- シーン管理や設定が正しく反映されているか確認する  
- 配布用にフォルダ構成を整える  
- 完成したゲームを遊んでみて、これまでの学習を振り返る  

---

## 🛠 授業の流れ

---

### 🧱 Step 1: Build Settings の確認

1. メニューから `File > Build Settings` を開く  
2. `Scenes In Build` に **TitleScene / GameScene / ResultScene** をドラッグ＆ドロップ  
3. プラットフォームを **PC, Mac & Linux Standalone** に設定し、ターゲットを `Windows` にする  
4. `Architecture` は `x86_64` を推奨  

📷 `![Build Settings](画像URL)`

---

### ⚙️ Step 2: Player Settings の調整

- `Player Settings...` を開き、以下を設定：
  - `Resolution and Presentation` で起動画面の設定
  - 補足として最後に個々の設定の説明をします。

📷 `![Player Settings](画像URL)`

---

### 📂 Step 3: ビルド実行

1. `Build and Run` を押してビルド開始  
2. `unity-game-dev-tutorial/Build/` フォルダに出力する  
3. Windowsの場合、`.exe` と `Data` フォルダが生成される  

📷 `![Build Output](画像URL)`

---

### 🧪 Step 4: 動作確認

- `.exe` をダブルクリックして起動  
- Title → Game → Result の一連の流れを確認  
- BGM・SE・エフェクト・UIが正常に再生されているかチェック  

---

### 🎁 Step 5: 配布用準備

- ビルドしたフォルダをZIP圧縮して配布できる。
- Steam, EpicGames, Switch,　PS, Android, iOS....とプラットフォームごとにビルドや配布は実際ことなります。
- 審査会の際は自身のPC上のデスクトップあたりにに配置し、当日すぐに遊べるようにすること。

---

## ⚙️ Player Settings 補足ガイド

Unity の Player Settings は **ビルドしたゲームの挙動や見た目を決める重要な設定**です。ここでは特によく使う部分をピックアップして解説します。

---

### 🏢 Company Name / Product Name

- **Company Name**: 開発者・チーム名。ゲームのセーブデータ保存フォルダ名にも使われる  
- **Product Name**: ゲームのタイトル。ビルドした実行ファイルのタイトルバーやセーブデータ保存に反映される  

💡 **実例**  
```
Company Name: MyStudio
Product Name: VampireSurvivorClone
```

---

### 🎨 アイコンとスプラッシュ

- **Default Icon**: ビルドしたアプリのアイコン（.ico形式を推奨）  
- **Splash Image**: Unity起動時のロゴを変更／追加できる（PersonalではUnityロゴは固定）  

---

### 🖥️ Resolution and Presentation

- **Default Screen Width / Height**: 初回起動時の解像度  
- **Fullscreen Mode**: フルスクリーン / ウィンドウ / 最大化ウィンドウの選択  
- **Resizable Window**: ユーザーがウィンドウサイズを変更できるか  

💡 授業では固定解像度 (1280x720) のウィンドウモードが扱いやすい

---

### ⚡ Other Settings（重要な項目）

- **Scripting Backend**:  
  - Mono / IL2CPP を選択可能  
  - Windowsビルドなら基本 Mono でOK。最適化や配布を意識するなら IL2CPP  
- **Api Compatibility Level**:  
  - `.NET Standard 2.1` を推奨（C#機能を幅広く使える）  
- **Auto Graphics API**:  
  - DirectX / OpenGL の順序を手動設定可能（Windowsなら DirectX11 が標準）  
- **Define Symbols**
  - コンパイル時に 

---

### 📂 Publishing Settings（Windows向け）

- **Product Name と一致した exe が生成**  
- **Company Name と Product Name に基づき SaveDataフォルダが作られる**  
  - Windows: `C:/Users/ユーザー名/AppData/LocalLow/CompanyName/ProductName/`  

---

## ✅ チェックリスト

- [ ] シーンがすべて Build Settings に登録されているか  
- [ ] ゲームがエラーなく起動できるか  
- [ ] ゲーム終了までの流れが問題なく動くか  
- [ ] 配布用にフォルダを整理できたか  
- [ ] Player Settings の基本設定（Company, Product, 解像度, API）が適切か  

---

## 🔗 参考リンク

- [Unity Build Settings](https://docs.unity3.com/Manual/BuildSettings.html)  
- [Unity Player Settings](https://docs.unity3.com/Manual/class-PlayerSettings.html)  
- [Unity公式 - Standalone ビルド](https://docs.unity3.com/Manual/BuildStandalonePlayer.html)  

---

👉 ここまでで 1st term の授業が終了！お疲れさまでした 🎉
