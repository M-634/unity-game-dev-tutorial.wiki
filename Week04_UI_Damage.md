# Week04 - UI_Damage

## 🎯 今回のゴール

- 弾が敵に当たると HP を削るようにする
- 敵ごとに HP を持たせ、HP0で消滅させる
- キル数をカウントして UI に表示する
- ダメージを与えたときに、数字を表示する（簡易演出）
- UnityでUIを実装するための基礎を取得する

---

## 🧭 授業の流れ（追加）

- 必要なScriptsを作成する。
- UIの簡単な説明と設定


---

### ① 敵にHPを持たせる

#### 📄 `EnemyHealth.cs`

```csharp
using UnityEngine;

public class EnemyHealth : MonoBehaviour
{
    [SerializeField] private int _maxHp = 3;
    private int _currentHp;

    private void Start()
    {
        _currentHp = _maxHp;
    }

    public void TakeDamage(int damage)
    {
        _currentHp -= damage;

        DamagePopup.Create(transform.position, damage); // ダメージ表示

        if (_currentHp <= 0)
        {
            Destroy(gameObject);
            EnemyKillCounter.Instance.AddKill();
        }
    }
}


```

### ② 弾が敵にダメージを与える処理


📄 Bullet.cs の修正

```csharp

using UnityEngine;

public class Bullet : MonoBehaviour
{
    [SerializeField] private int _damage = 1;

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.CompareTag("Enemy"))
        {
            EnemyHealth enemy = collision.GetComponent<EnemyHealth>();
            if (enemy != null)
            {
                enemy.TakeDamage(_damage);
            }
            Destroy(gameObject);
        }
        else if (collision.CompareTag("Wall"))
        {
            Destroy(gameObject);
        }
    }
}


```

### ③ キルカウント用のスクリプト

📄 EnemyKillCounter.cs

```csharp

using UnityEngine;
using UnityEngine.UI;

public class EnemyKillCounter : MonoBehaviour
{
    public static EnemyKillCounter Instance { get; private set; }

    [SerializeField] private Text _killText;
    private int _killCount = 0;

    private void Awake()
    {
        if (Instance == null) Instance = this;
        else Destroy(gameObject);
    }

    public void AddKill()
    {
        _killCount++;
        _killText.text = $"Kills: {_killCount}";
    }
}


```

✅ 設定手順

- Canvas に Text を作成 → フォント大きめ・右上表示など
- EnemyKillCounter.cs を空オブジェクトにアタッチ
-  _killText に Text UI をアタッチ



### ④ ダメージ数値の表示（簡易）

📄 DamagePopup.cs

```csharp

using UnityEngine;
using UnityEngine.UI;

public class DamagePopup : MonoBehaviour
{
    [SerializeField] private Text _popupText;
    [SerializeField] private float _floatSpeed = 1f;
    [SerializeField] private float _duration = 0.5f;

    public static void Create(Vector3 position, int damage)
    {
        GameObject popup = Instantiate(Resources.Load<GameObject>("DamagePopup"), position, Quaternion.identity);
        popup.GetComponent<DamagePopup>().Setup(damage);
    }

    public void Setup(int damage)
    {
        _popupText.text = damage.ToString();
        Destroy(gameObject, _duration);
    }

    private void Update()
    {
        transform.position += Vector3.up * _floatSpeed * Time.deltaTime;
    }
}


```

✅ 設定手順

- Popup用のPrefabを作成し、Prefabフォルダに格納する。
- 中に Canvas → Text（World Space）を入れ、DamagePopup.cs をアタッチ
- Textにはデフォルトで "0" としておき、フォントサイズ・色を赤などに

---


✅ 動作チェックリスト（拡張）

- 弾が敵に当たると HP が減る
- 敵に HP バーをつける（任意） or 数値表示が出る
- HP が 0 になると敵が Destroy される
- キル数が UI に反映される
- 弾は敵や壁に当たると消える

## 🎨 補足：CanvasとUIの基本

### ✅ Canvasとは？

- **UI（ユーザーインターフェース）を表示するための仕組み**
- ボタン・HPバー・スコア表示などはすべて **Canvasの子オブジェクト** に配置される

### Canvasの表示モード（Render Mode）

| モード          | 特徴                                | 用途                        |
|-----------------|-------------------------------------|-----------------------------|
| Screen Space - Overlay | 画面の最前面に表示される（標準）     | スコア・HPバーなどの固定UI  |
| World Space     | ワールド上の座標に表示されるUI       | ダメージ数字・敵のHPバーなど |

### よく使うUI要素

| UI要素  | 用途                           |
|--------|--------------------------------|
| Slider | HPバーなどのバー表示に使う     |
| *Text   | 数字・スコアなどの表示に使う   |
| Image  | 背景・アイコンなどの表示に使う |

*今回の講義では取り扱わないですが、現場では「TextMeshPro」という拡張パッケージを使用することがほとんどです。

---


📝 課題
(バランス調整)

- 1.新しい「敵の種類」を作ろう
 L 新機のEnemyPrefabを作成し、HPやダメージを調整してみる

- 2.敵のHPをランダムに変化させるようにし、弱い敵（1発）〜強い敵（3発）などを混ぜて出現させてみよう

ヒント : ランダムで数値を出すやり方.
  
```csharp
_currentHp = Random.Range(1, 4); // HP1〜3
```

- 3.敵がダメージを受けるたびに、一瞬白く光る処理を追加してみよう 

ヒント１ : SpriteRenderer コンポーネントの色(color)を変えて見る

```csharp
[SerializeField] private SpriteRenderer _renderer;

 _renderer.color = Color.red;//赤色になる
```

ヒント2 : 「一瞬白く光る」を実現させるためには...「Coroutine」というキーワードをググってみる
