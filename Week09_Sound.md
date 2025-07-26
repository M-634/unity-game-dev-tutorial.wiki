# 🔊 Week09 - サウンドの実装（BGM・効果音）

---

## 🎯 今週の目的

- BGM（バックグラウンドミュージック）の再生とループ設定
- SE（効果音）の再生タイミングと同時再生の管理
- AudioSource と AudioClip の基本的な理解
- AudioManager による一元管理と Object Pool でのSE同時再生対応

---

## 🛠 授業の流れ

---

### 🎵 Step 1: AudioClip の導入

1. `_Workspace/Assets/Sounds` フォルダを作成
2. BGM（mp3/wav）と SE 素材をインポート

- 今回はインゲームの弾を発射する際のSEと、インゲーム中のBGMのフリー素材を用意します。
- 素材はすべて「mp3」という形式を使用します。

3. BGMは添付リンクから「サイバー45」をダウンロード 🔗[魔王魂](https://maou.audio/category/bgm/bgm-cyber/)
4. SEは添付リンクから「ショット（ノーマル弾）」をダウンロード 🔗[効果音ラボ](https://soundeffect-lab.info/sound/battle/battle2.html)

5. ダウンロードしたら、1で作成したフォルダに入れてください。
6. そうすると添付画像のようにAudioClipが作成されるので、それが確認できら導入完了です。


<img width="477" height="159" alt="984311e0205a82b7c20f8934c517e933" src="https://github.com/user-attachments/assets/aa749413-33ae-47aa-b57c-b7d1decef927" />




---

### 🎚 Step 2: AudioClipデータクラスの準備

- SE, BGMを再生する際にkeyを指定して再生できるように以下２つのクラスを作成する
- `_Workspace/Scripts`内に`Audio`フォルダを作成し、その中に.csファイルを作成するとよい。

#### SoundDataBaseSo.cs (ScriptableObject) : サウンドデータ格納
```csharp

using System;
using System.Collections.Generic;
using System.Linq;
using UnityEngine;

[CreateAssetMenu(fileName = "SoundData", menuName = "Audio/SoundData", order = 1)]
public class SoundDataBaseSo : ScriptableObject
{
    [SerializeField] 
    private List<SoundData> _soundMap = new List<SoundData>();

    public SoundData GetSoundData(string key)
    {
        return _soundMap.FirstOrDefault(x => x.Key == key);
    }
}

[Serializable]
public class SoundData
{
    [SerializeField, Header("keyを指定する")]
    private string _key; 
    
    [SerializeField, Header("サウンドの種類を設定する")] 
    private SoundDataUtility.SoundType _type;
    
    [SerializeField, Header("ループ再生させるか")]
    private bool _isLoop;

    [SerializeField, Header("即再生させるか")]
    private bool _playOnAwake;
    
    [SerializeField, Header("AudioClipをアサインする")]
    private AudioClip _clip;
    
    public string Key => _key;
    public SoundDataUtility.SoundType Type => _type;
    public bool IsLoop => _isLoop;
    public bool PlayOnAwake => _playOnAwake;
    public AudioClip Clip => _clip;
}


```

#### SoundDataUtility.cs: サウンドデータのkeyの定義。その他Utility

```csharp
using UnityEngine;

public static class SoundDataUtility
{
    public static class KeyConfig
    {
        public static class Se
        {
            public static readonly string Shoot = "Shoot";
        }
    
        public static class Bgm
        {
            public  static readonly string InGame = "InGame";
        }
    }
    
    public enum SoundType
    {
        Bgm = 0,
        Se = 1
    }
    
    public static void PrepareAudioSource(this AudioSource source, SoundData soundData)
    {
        source.playOnAwake = soundData.PlayOnAwake;
        source.loop = soundData.IsLoop;
        source.clip = soundData.Clip;
    }
}

```


1. 作成後はメニュー > Audio > SoundData からScriptableObjectを作成する。
2. 格納先はC#スクリプトと同じ `_Workspace/Scripts/Audio`内で問題ない。
3. そうしたら、BGM/SEそれぞれの設定をScriptableObjectのインスペクター上で添付画面のように各種設定する。


- BGM

<img width="1285" height="458" alt="af676f5853917dbf5d76903fca5ab214" src="https://github.com/user-attachments/assets/a9275e45-e9f7-4dde-be50-415341a2e4ec" />


- SE


<img width="1275" height="486" alt="e786cbb98861abc7e1c38b980bed71d7" src="https://github.com/user-attachments/assets/d20544c6-68e5-434d-98ef-3978ce19b046" />

---

### 🎛 Step 3: AudioManager（Singleton）＋ SE用ObjectPool 作成

- ゲーム実行中のサウンドの再生や停止を管理するマネージャークラスを作成する。

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;


public class AudioManager : MonoBehaviour
{
    public static AudioManager Instance { get; private set; }
    
    [SerializeField] 
    private SoundDataBaseSo _soundDataBase;

    [SerializeField]
    private AudioSource _bgmSource;
    
    [SerializeField]
    private Transform _seRoot;
    
    [SerializeField]
    private int _sePoolSize = 10;
    
    private readonly Queue<AudioSource> _seAudioSourcePools = new Queue<AudioSource>();

    private void Awake()
    {
        if (Instance != null)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(gameObject);
    }

    private void Start()
    {
        if (_seRoot == null)
        {
            _seRoot = transform;
        }

        for (int i = 0; i < _sePoolSize; i++)
        {
            var instance = new GameObject("SeAudioSource_" + i, typeof(AudioSource));
            instance.transform.SetParent(_seRoot);
            instance.gameObject.SetActive(false);
            _seAudioSourcePools.Enqueue(instance.GetComponent<AudioSource>());
        }
        
    }
    
    public void PlayBGM(string key)
    {
        StopBGM();
        var soundData = _soundDataBase.GetSoundData(key);

        if (soundData == null)
        {
            Debug.LogWarning("Sound Data not found: " + key);
            return;
        }
        
        _bgmSource.PrepareAudioSource(soundData);
        
        _bgmSource.Play();
    }

    public void StopBGM()
    {
        if (_bgmSource.isPlaying)
        {
            _bgmSource.Stop();
        }
    }

    public void PlaySe(string key)
    {
        var soundData = _soundDataBase.GetSoundData(key);
        if (soundData == null)
        {
            Debug.LogWarning("Sound Data not found: " + key);
            return;
        }
        
        AudioSource seAudioSource = default;
        if (_seAudioSourcePools.TryDequeue(out AudioSource source))
        {
            seAudioSource = source;
        }
        else
        {
            seAudioSource = new GameObject("seAudioSource_" + "NewInstance", typeof(AudioSource)).GetComponent<AudioSource>();
        }
        
        seAudioSource.PrepareAudioSource(soundData);
        seAudioSource.gameObject.SetActive(true);
        seAudioSource.Play();
        
        StartCoroutine(ReturnToPoolAfterPlaying(seAudioSource));
    }
    
    private IEnumerator ReturnToPoolAfterPlaying(AudioSource source)
    {
        yield return new WaitWhile(() => source.isPlaying);
        source.gameObject.SetActive(false);
        _seAudioSourcePools.Enqueue(source);
    }
}

```

---

### 🧱 Step 4: 設定する

1. Title.scene内の`GameManager`オブジェクトに先程作成した`AudioManager`コンポーネントをアタッチする
2. そしたら添付画像のように設定する


<img width="1000" height="426" alt="4d5250b0a2c9bf41486269f585ed1924" src="https://github.com/user-attachments/assets/049faf93-98a3-4a58-934f-cdd9a7ed7a10" />


---

### 🔁 Step 5: イベントごとに効果音を再生

再生するタイミングは以下である。

- 今回はインゲーム開始/終了時
- Spaceキーを押した弾を発射する時 

再生する方法は以下に添付しておくので、自分で再生できるようにコードを追加してみよう！

```csharp

//BGM再生
if (AudioManager.Instance != null)
{
    AudioManager.Instance.PlayBGM(SoundDataUtility.KeyConfig.Bgm.InGame);
}

//BGM停止
if (AudioManager.Instance != null)
{
    AudioManager.Instance.StopBGM();
}

//Se再生
if (AudioManager.Instance != null)
{
    AudioManager.Instance.PlaySe(SoundDataUtility.KeyConfig.Se.Shoot);
}

```

---

## ✅ チェックリスト

- 事前チェック
- [ ] UnityEditor上のGameビューがMuteになっていないか確認する
- [ ] PCの音量がMuteになっていないか確認する
- [ ] `GameScene.scene`内の`MainCamera`に`Audio Listener`コンポーネントがアタッチされているか確認する

- 確認事項
- [ ] BGM がループ再生されているか
- [ ] SE が複数同時に再生されるか（重なっても消えないか）

---

## 📝 課題

- 各サウンドごとにvolume(ボリューム)を調整できるようにしてみよう
- タイトルやリザルト画面にもBGMを追加してみよう
- スキルやレベルアップ演出時にse(効果音)を再生してみよう

---

## 🔗 参考リンク

- [Audio Source](https://docs.unity3d.com/ja/2023.2/Manual/class-AudioSource.html)
- [オーディオクリップ](https://docs.unity3d.com/ja/2023.2/Manual/class-AudioClip.html)
- [オーディオファイル](https://docs.unity3d.com/ja/2023.2/Manual/AudioFiles.html)


## 🔗 サウンド系のフリー素材サイト紹介

- [魔王魂](https://maou.audio/)
- [効果音ラボ](https://soundeffect-lab.info/sound/battle/battle2.html)
- [甘茶の音楽工房](https://amachamusic.chagasi.com/image_hageshii.html)

