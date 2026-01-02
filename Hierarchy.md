# Hierarchy（GameScene）

```
GameScene
├─ GameManager
│   └─ (GameManager.cs)
│
├─ Player
│   ├─ Sprite (任意：見た目)
│   ├─ (Rigidbody2D)
│   ├─ (CapsuleCollider2D か BoxCollider2D)
│   ├─ PlayerController2D.cs
│   └─ PlayerCombat.cs
│
├─ Ground
│   ├─ (BoxCollider2D) ※isTrigger OFF
│   └─ (SpriteRenderer) ※床の見た目
│
├─ Spawners
│   ├─ SpawnPointLeft   (空のGameObject：位置だけ)
│   ├─ SpawnPointRight
│   └─ SpawnPointAir    (空のGameObject：空中敵用、後で使う)
│
├─ Enemies (空：スポーン先の親)
│
├─ Projectiles (空：弾の親)
│
├─ Canvas (Screen Space - Overlay)
│   ├─ TitlePanel
│   │   ├─ StartButton (Button)
│   │   └─ TitleText
│   ├─ HUD
│   │   ├─ HpText
│   │   ├─ MpText
│   │   ├─ LvText
│   │   ├─ ExpText
│   │   ├─ WaveText
│   │   └─ AttackModeText (近接/遠距離)
│   ├─ LevelUpPanel
│   │   ├─ HpUpButton
│   │   ├─ MpUpButton
│   │   └─ AtkUpButton
│   ├─ GameOverPanel
│   │   ├─ RetryButton
│   │   └─ TitleButton
│   └─ ClearPanel
│       ├─ RetryButton
│       └─ TitleButton
│
└─ EventSystem（Canvas作成時に自動）
```

# Prefabs（Projectビューで作る）

* `Enemy.prefab`

  * SpriteRenderer
  * Rigidbody2D（GravityScale 0〜1：好み）
  * Collider2D（Box/Capsule）
  * Enemy.cs
* `Boss.prefab`（EnemyよりHP高いだけでもOK）

  * Enemy.cs（isBoss=trueで扱う）
* `Projectile.prefab`（遠距離弾 / ボス弾 / 風弾などに流用）

  * SpriteRenderer
  * CircleCollider2D（isTrigger ON）
  * Rigidbody2D（GravityScale 0）
  * Projectile.cs
* `MeleeHitbox.prefab`（近接用当たり判定）

  * BoxCollider2D（isTrigger ON）
  * MeleeHitbox.cs
    ※プレイヤーの子に一瞬だけ出す