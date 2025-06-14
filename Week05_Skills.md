# Week05 - 自動攻撃システムの実装

---

## 🎯 ゴール

- プレイヤーが一定間隔で自動的に攻撃（弾）を撃てるようにする
- 攻撃間隔（クールタイム）の制御方法を理解する
- 複数の攻撃スキルを同時に持ち、違う方向・速度・発射間隔で発動できるようにする
- 自動攻撃システムの拡張に備えた柔軟な設計を学ぶ
- ScriptableObjectに触れてみる

---

## 📚 授業ステップ

### ✅ ステップ①：単一スキルの自動攻撃

#### 📄 PlayerAutoAttack.cs（単発バージョン）

```csharp
using UnityEngine;

public class PlayerAutoAttack : MonoBehaviour
{
   
}

```

ここで一旦動作確認

✅ ステップ②：複数スキル対応


#### 📄  AutoAttackSkill.cs

```csharp

[CreateAssetMenu(fileName = "SkillData", menuName = "Skills/AutoAttackSkill")]
public class AutoAttackSkill : ScriptableObject
{
    public string name;
    public GameObject bulletPrefab;
    public float interval;
    public float speed;
    public Vector2 direction;
}

```

📄 PlayerAutoAttack.cs（複数スキル対応）

```csharp

public class PlayerAutoAttack : MonoBehaviour
{
   
}


```

🔍 補足・Tips・参考リンク

---

🕒 Time.deltaTime とは？

- 各フレームにかかる実時間（秒）を表す
- フレームレートに依存せず、正確な「時間経過処理」を行うために使用する
- タイマー制御・アニメーション・移動・攻撃間隔の計測などに活用できる

---

💾 ScriptableObjectとは？

- データだけを保持するための特殊なUnityオブジェクト。MonoBehaviourと異なり、Sceneに置かずに使える「アセット化されたデータ」。
- スキルデータ、敵の設定、武器パラメータなどを再利用・共有しやすい
- デザイナーや非エンジニアが Inspector 上で設定・調整可能
- プログラムとデータの分離ができ、保守しやすい

- 使い方例（スキルを ScriptableObject にする）

🔧 Inspector設定例（複数スキル）
- スキル①：前方に1秒間隔で弾を発射（speed: 10）
- スキル②：左右に2秒間隔で同時発射（direction: left/right）
- スキル③：斜め・広範囲・低速の大ダメージ弾など


---

✅ 動作確認チェックリスト
- 弾が自動で一定間隔に発射される
- 複数スキルの弾が異なる方向・速度で発射される
- スキルごとに独立したタイマーが動作している

---

📝 課題


- 1.スキルを3つ登録し、異なる設定（方向・速度・間隔）で同時発射できるようにしよう。
- 2.スキルに「最大発射回数（maxShots）」を設定し、使い切ったら削除されるようにしよう。