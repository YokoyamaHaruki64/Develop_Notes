# Jolt Physics 組み込み設計案

> **状態:** 検討中・未実装（2026-11-30）。今回の議論の記録であり、未決定事項を確定仕様として実装しない。

## 1. 目的・基本方針

- 物理演算、衝突判定・解決、空間分割、拘束演算は Jolt Physics に任せる。
- Hestia は ECS と Jolt の接続、Body の寿命、Transform 同期、ゲーム向け API を担当する。
- Unity の全挙動を再現する必要はない。Jolt の構造に合う単純な仕様を優先する。
- 明示していない挙動を独自に保証しない。エッジケースは必要性を確認してから対応する。
- LEIR の大量の敵の移動・押し合い・攻撃判定は、必要に応じてゲーム側の専用 ECSProcess で処理する。

## 2. Component 構成

物理設定と形状データを分離する方向。名前・フィールドは仮。

| Component | 責務 |
| --- | --- |
| Physics | MotionType、CollisionMode、質量、重力、摩擦等の Body 共通設定 |
| BoxCollider | HalfExtents |
| SphereCollider | Radius |
| CapsuleCollider | Radius、HalfHeight |
| MeshCollider | Mesh 等の形状アセット参照 |

形状別 Component にすることで、union / variant を使わず、ECS の既存のデータ管理・Editor・シリアライズの仕組みを利用する。Jolt の BodyID はランタイム情報として管理し、シリアライズしない。

### 物理移動と衝突の独立

- MotionType: Static / Kinematic / Dynamic
- CollisionMode: None / Trigger / Block（初期案）
- 当たり判定がない状態でも重力・速度による物理移動を許可する。
- 衝突の無効化は、衝突しないレイヤーや EmptyShape を利用する案。EmptyShape 使用時の質量・慣性、物理クエリのフィルターは別途確認する。

### 複合形状

1 Entity の Physics に対して 1 Jolt Body を対応させる。Body は 1 Shape を持つが、CompoundShape に複数の形状をまとめられる。

| Collider 数 | Jolt 側の形状（案） |
| --- | --- |
| 0 | EmptyShape |
| 1 | 単体 Shape（必要に応じて位置・回転を付加） |
| 2 以上 | StaticCompoundShape |

StaticCompoundShape は Body が Static という意味ではなく、形状構成が固定という意味。形状構成・設定を変える場合は再生成して SetShape で差し替える案とする。MutableCompoundShape の導入は必要になってから検討する。

形状別 Component を同一 Entity に複数種類付けることを想定する。同一種類の複数形状、子 Entity の Collider の自動収集、形状ごとの Trigger / Block は未決定。初期案は Body 単位の共通衝突設定。

## 3. Editor と Jolt のライフサイクル

Jolt の初期化・終了と物理シミュレーションの開始・停止を分ける。

| タイミング | 処理 |
| --- | --- |
| Engine 起動 | Jolt と PhysicsSystem を初期化 |
| Edit 中 | Body の管理・必要な座標同期。シミュレーション Update は実行しない |
| Play 開始 | シミュレーションを有効化 |
| Play 中 | 固定更新で Jolt Update を実行 |
| Play 終了 | Update を停止。シーン復元に伴う Body 変更は通常の管理処理に任せる方針 |
| Engine 終了 | Body 等を破棄し、Jolt を終了 |

Editor 中も Jolt を保持する。編集時の形状・設定変更は明示的な操作として受け取り、全 Body の変更を毎フレーム監視しない。Play 中に許可する変更の範囲は仕様表で決める。

## 4. Body の追加・削除・変更

ECS の構造変更時に即座に Jolt を操作せず、Entity と変更コマンドの組を蓄積する。物理更新前の安全なタイミングでまとめて反映する。

```cpp
// 概念例
enum class PhysicsCommandType
{
    Create,
    Destroy,
    UpdateShape,
    UpdateSettings
};

struct PhysicsCommand
{
    Entity entity;
    PhysicsCommandType type;
};
```

- Physics や Collider の追加・削除、設定変更はコマンドとして登録。
- 更新前に最終的な Component 構成を参照して Shape を構築する。追加順序による途中状態を毎回 Jolt に反映しない。
- 大量の生成・破棄には Jolt の一括 API（AddBodiesPrepare / AddBodiesFinalize、RemoveBodies / DestroyBodies）の利用を検討する。
- Edit 中にもコマンドを処理し、シミュレーションだけを停止する。
- Entity が先に破棄されても Body を解放できるようにする。削除コマンドへの BodyID 格納、または Entity → BodyID の管理表は候補。具体方式は未決定。

同一 Entity の複数コマンドの集約、Entity ID の再利用、Body 生成失敗時の扱い等は必要な契約を決めてから実装する。

## 5. Transform 同期

### Query

物理関連の走査は Transform と Physics の両方を持つ Entity に限定する。実際の Transform の分割・Query 構文は現行 Hestia の実装に合わせる。

```cpp
// 概念例: Jolt → ECS
Query<Write<Transform>, Read<Physics>>
```

Static / Kinematic は Transform から Jolt へ、Dynamic は Jolt から Transform へ反映する方向。MotionType を別 Component に分割するかは未決定。

### 物理演算後の World 反映

Dynamic Body の位置・回転について、物理演算後は Jolt の World 座標を正とする。

1. WorldTransform に Jolt の結果を反映する。
2. 対象 Entity 自身の Dirty を解除する。
3. 子孫側を Dirty にする。
4. 通常の TransformProcess で、更新が必要な子孫を処理する。

PhysicsProcess 自体は階層全体の座標計算を実装せず、既存の Transform 更新・Dirty 伝播を利用する。

親子双方が Dynamic Body の場合、Query の走査順に依存して親が子を再度 Dirty にすることを避ける必要がある。全 Body の World 反映・Dirty 伝播後に反映済み Body の Dirty を解除する方式等を候補とし、確定した物理 World を通常の階層更新が上書きしないことを保証する。現行の TransformProcess の再帰・Dirty 契約に合わせて処理順を決める。

LocalTransform の逆算が必要なタイミング、非物理 Entity を挟む階層の処理、親のゼロスケールや非一様スケールの扱いは未決定。Jolt は位置・回転を提供し、Scale は Hestia が管理する。

## 6. 親子関係と Constraint

Transform 階層、CompoundShape、Constraint は異なる概念。

- Transform 階層: 座標系の関係。
- CompoundShape: 複数形状からなる一つの剛体。
- Constraint: 独立した Body 同士の物理的な接続。

親子双方が Body を持つ場合は、物理的な接続を期待する用途が考えられる。距離・回転の拘束、バネ、関節、固定等は Jolt の Constraint を利用する方向。

| Constraint | 用途 |
| --- | --- |
| Fixed | 相対位置・回転を固定 |
| Distance | 距離制限・バネ的挙動 |
| Hinge / Point | 関節・振り子 |
| Slider | 一軸の移動 |
| SixDOF | 並進・回転の各軸の制限 |

固定拘束は Transform の追従と異なり、Dynamic Body 間で力が伝わり、拘束誤差も生じ得る。親子をそのまま Constraint の接続先として利用する案もあるが、暗黙の拘束生成の有無や既定の拘束種類は未決定。Constraint の寿命・Body 破棄時の解除方法も別途定義する。

## 7. PhysicsProcess の実行フロー（案）

```text
ECS 構造・設定変更
  → PhysicsCommand 蓄積
  → 物理更新前にコマンドを一括反映
  → Transform + Physics Query（Jolt への同期）
  → Jolt PhysicsSystem::Update（Play 中のみ）
  → Transform + Physics Query（World への結果反映）
  → Dirty の整理
  → 通常の TransformProcess
```

衝突イベントは Jolt の ContactListener から取得し、物理更新後にまとめて通知する案。コールバックから直接 ECS の構造を変更しない。Entity 単位の Enter / Stay / Exit の定義、SubShape 単位の通知の集約、イベントの通知フェーズは未決定。

## 8. 初期仕様表（方針整理）

| ID | 項目 | 方針 | 状態 |
| --- | --- | --- | --- |
| PHY-01 | 物理計算 | Jolt に委譲 | 方向性 |
| PHY-02 | ライフサイクル | Engine 起動中 Jolt を維持、Edit 中は Update を停止 | 方向性 |
| PHY-03 | Body 変更 | Entity と変更コマンドを蓄積し、物理更新前に一括反映 | 方向性 |
| PHY-04 | 物理移動と衝突 | 独立して制御 | 方向性 |
| PHY-05 | 形状 | 形状別 Component、複合形状は CompoundShape | 設計案 |
| PHY-06 | 結果反映 | Dynamic の World 位置・回転を正とする | 方向性 |
| PHY-07 | Dirty | 反映済み Body 自身は Clean、子孫側を更新対象とする | 方向性 |
| PHY-08 | Query | Transform + Physics に限定 | 方向性 |
| PHY-09 | 親子の物理接続 | Jolt Constraint を利用する案 | 検討中 |
| PHY-10 | 実行中の設定変更・階層変更 | 保証範囲を別途決定 | 未決定 |
| PHY-11 | レイキャスト・衝突イベント | Jolt の API を利用、公開契約は別途定義 | 設計案 |

未決定項目を自動的に対応必須と解釈しない。仕様の確定前に特殊処理や抽象化を追加しない。

## 参考

- [Jolt Physics](https://github.com/jrouwe/JoltPhysics)
- [Jolt API Reference](https://jrouwe.github.io/JoltPhysics/)
- [TransformProcess の並列化設計](TransformProcessParallelization.md)（以前の検討案。現行実装との整合は別途確認）
