# Directional LightのShadowMap生成

## 概要

カメラの視錐台のうち、影の描画が必要な範囲を覆うように、ライトのView・Projection行列を生成する。

以下、左手座標系・行ベクトル方式を前提とする。

## 1\. 視錐台の8頂点の算出

カメラのNear、Far、FOV、Aspectから視錐台の8頂点を求める。FarはカメラのFarとShadowDistanceの小さい方とする。

距離dにおける面の半分の高さ・幅は以下で求められる。

```cpp
halfHeight = d * tan(FovY / 2);
halfWidth  = halfHeight * Aspect;
```

Near面とFar面のそれぞれについて、以下の4頂点を取得する。

```cpp
(-halfWidth, -halfHeight, d)
(+halfWidth, -halfHeight, d)
(-halfWidth, +halfHeight, d)
(+halfWidth, +halfHeight, d)
```

これでカメラローカル空間における8頂点が求まる。

## 2\. ライト空間への変換

Directional Lightは平行光源なので、位置は原点として扱ってよい。

光の進行方向がZ\+となるLightView行列を生成し、視錐台の8頂点をライト空間に変換する。

```cpp
CameraToLight = CameraWorld(cameraView.inv) * LightView;
```

ライト空間ではすべての光線がZ軸と平行になる。

## 3\. ライト空間でのAABBの算出

変換した8頂点から、XYZ各成分のMin・Maxを求める。

```cpp
for (auto& corner : corners)
{
    auto p = TransformCoord(corner, CameraToLight);
    min = Min(min, p);
    max = Max(max, p);
}
```

このAABBがShadowMapの描画範囲となる。

|軸|描画範囲        |
|-|------------|
|X|Left ～ Right|
|Y|Bottom ～ Top|
|Z|Near ～ Far  |

変換した視錐台を内包するAABBの時点でライト空間の軸に沿っているため、XYは平面的に見たテクスチャ上の位置、Zは深度の幅になる。

## 4\. ShadowCasterを考慮した範囲の拡張

視錐台外のオブジェクトも視錐台内に影を落とす可能性があるため、MinZを光源側に拡張する。

```cpp
min.z -= CasterPadding;
```

ライト空間では光がZ方向にのみ進むため、XY範囲から完全に外れたオブジェクトが視錐台内に影を落とすことはない。

そのため、ShadowCasterを取り込む目的ではXY方向の拡張は不要。

## 5\. Projection行列の生成

ライト空間のAABBから正射影行列を生成する。

```cpp
LightProjection = OrthographicOffCenterLH(
    min.x, max.x,
    min.y, max.y,
    min.z, max.z
);
```

通常のOrthographicLHはXYの原点を中心とするが、OffCenterでは任意のMin・Maxを指定できる。

この関数は座標を変換するのではなく、以下の範囲に変換するための行列を生成する。頂点をViewでライト空間に変換したあと、同じライト空間で生成したprojectionをかけることで正しくNDCへの変換を行える

|軸|変換前        |変換後（NDC）|
|-|-----------|--------|
|X|MinX ～ MaxX|-1 ～ 1  |
|Y|MinY ～ MaxY|-1 ～ 1  |
|Z|MinZ ～ MaxZ|0 ～ 1   |

## 6\. ShadowMapの描画

各オブジェクトの頂点をShaderで変換する。

```hlsl
position = mul(position, World);
position = mul(position, LightView);
position = mul(position, LightProjection);
```

- World：ワールド空間への変換
- LightView：ライト空間への変換
- LightProjection：描画対象範囲の正規化

以降は通常の描画と同様に、クリッピング・ビューポート変換・ラスタライズが行われる。

ShadowMapには深度のみを記録する。

## 補足

- ShadowMapのテクスチャ解像度と正射影範囲は独立している。
- XYの描画範囲を広げると、影の空間解像度が低下する。
- Zの描画範囲を広げると、深度精度に影響する。
- ShadowMapの生成時と参照時には、同じLightViewProjection行列を使用する。
