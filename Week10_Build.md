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

<img width="298" height="345" alt="66607b638590b50edc6222b515b5cd83" src="https://github.com/user-attachments/assets/6bcd81ce-3113-4bde-8928-9f7d33cf926f" />


2. `Scenes In Build` に **TitleScene / GameScene / ResultScene** をドラッグ＆ドロップ(既に設定されている際はそのまま) 
3. プラットフォームを **PC, Mac & Linux Standalone** に設定し、ターゲットを `Windows` にする  
4. `Architecture` は `Intel 64-bit` を推奨  



<img width="758" height="599" alt="cbed2cfec521c916e40bafc56ec44e36" src="https://github.com/user-attachments/assets/9fd9fa4a-010e-4a51-91a0-8baf7a828493" />



---

### ⚙️ Step 2: Player Settings の調整

- `Player Settings...` を開き、以下を設定：<br>

`Resolution and Presentation` で起動画面の設定<br><br>
**Default Screen Width / Height**: 初回起動時の解像度  
**Fullscreen Mode**: フルスクリーン / ウィンドウ / 最大化ウィンドウの選択  
**Resizable Window**: ユーザーがウィンドウサイズを変更できるか  

<img width="1010" height="417" alt="2292073ba2161ec21ec2308bbd1f9dac" src="https://github.com/user-attachments/assets/a3396298-9439-412e-9680-a2c62500f054" />


- 補足として最後に個々の設定の説明をします。



---

### 📂 Step 3: ビルド実行

1. Step1の以下のダイアログに戻ってくる

<img width="758" height="599" alt="cbed2cfec521c916e40bafc56ec44e36" src="https://github.com/user-attachments/assets/849f71d0-f9e9-46a3-b0ca-9bc10bfff8cf" />

2. `Build and Run` を押してビルド開始  
3. `unity-game-dev-tutorial/Build/` フォルダに出力する  
4. Windowsの場合、`.exe` と `Data` フォルダが生成される  

▼成功のコンソールログ<br>
<img width="933" height="112" alt="1946aafee68e7636116d5fe177792f1f" src="https://github.com/user-attachments/assets/12926328-cd68-42e1-96c7-609c916fc58d" />

▼ビルド成功時の成果物<br>
<img width="412" height="204" alt="df10acebb63fd88bc2911dcbd98f8844" src="https://github.com/user-attachments/assets/f0605bdb-8023-4d65-a835-87c65b03bb4a" />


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

> Unity の Player Settings は **ビルドしたゲームの挙動や見た目を決める重要な設定**です。ここでは特によく使う部分をピックアップして解説します。


### 🏢 Company Name / Product Name

- **Company Name**: 開発者・チーム名。ゲームのセーブデータ保存フォルダ名にも使われる  
- **Product Name**: ゲームのタイトル。ビルドした実行ファイルのタイトルバーやセーブデータ保存に反映される  


<img width="1007" height="109" alt="c8e0d3b11df4bbfbc1d690a24b4f1767" src="https://github.com/user-attachments/assets/22570973-fe45-49d3-86c0-6e82384a1daf" />


💡 **実例**  
```
Company Name: MyStudio
Product Name: unity-game-dev-tutorial
```

---

### 🎨 アイコンとスプラッシュ

- **Default Icon**: ビルドしたアプリのアイコン（.ico形式を推奨）  
- **Splash Image**: Unity起動時のロゴを変更／追加できる（PersonalではUnityロゴは固定）  

<img width="687" height="552" alt="68fb73f9cd1f84d128f233d3a5366ac8" src="https://github.com/user-attachments/assets/0894fe15-542d-49a3-9475-4c824814c417" />


<img width="972" height="619" alt="b685cc56da185e58370a856c126f27ee" src="https://github.com/user-attachments/assets/81df9e8d-ff60-42cc-9b4b-793a3f8681ba" />



---


### ⚡ Other Settings（重要な項目）

- **Scripting Backend**:  
  - Mono / IL2CPP を選択可能  
  - Windowsビルドなら基本 Mono でOK。最適化や配布を意識するなら IL2CPP  
- **Api Compatibility Level**:  
  - `.NET Standard 2.1` を推奨（C#機能を幅広く使える）  
- **Auto Graphics API**:  
  - DirectX / OpenGL の順序を手動設定可能（Windowsなら DirectX11 が標準）  


<img width="989" height="207" alt="555f80930f918a2564fc4ea244eefe27" src="https://github.com/user-attachments/assets/4a6c9108-b361-46a6-bbf8-acc490626a86" />



- **Scripting Define Symbols（条件付きコンパイル）**
  - **Scripting Define Symbols** は、指定したキーワードに応じて **コードの一部をビルド対象に含めたり除外したりできる**仕組みです。  
プラットフォームごと、ビルド構成ごとに振る舞いを切り替えるのに便利です。


<img width="983" height="144" alt="cd09686506fa5eefbcb5aed8b1aeab9d" src="https://github.com/user-attachments/assets/7f4f0334-deab-485a-8781-075e43c17f77" />


### 使用例

- **開発ビルド専用のログ**：`#if DEVELOPMENT_BUILD`
- **外部ライブラリの有無で分岐**：`#if USE_DOTWEEN`
- **プラットフォーム依存処理**：`#if UNITY_STANDALONE` / `#if UNITY_ANDROID`
- **エディタ専用ユーティリティ**：`#if UNITY_EDITOR`（※ビルドには含まれない）


＊UNITY_HOGE 系のDefineはデフォルトで存在するので、設定不要でそのまま使用できる。<br> 
自分でカスタムしたDefineや使用しているライブラリで必要なDefineを追加する場所である。<br>

コード例<br>

```csharp
    void Start()
    {
#if APP_DEBUG
        Debug.Log("Scripting Define Symbolsに'APP_DEBUG'を追加した際にコンパイルされる");
#else
        Debug.Log("Scripting Define Symbolsに'APP_DEBUG'が存在しない際にコンパイルされる");
#endif
    }
```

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



---

👉 ここまでで 1st term の授業が終了！お疲れさまでした 🎉
