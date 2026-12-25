---
id: ACNL-F0887
aliases: []
title: "地形の曲げ済み頂点は、行列や DefaultShader の uniform では平らに伸ばせない"
summary: "地形の頂点は円筒に沿って曲げ済み。区画の行列とシェーダーの uniform は位置へのアフィン変換と射影だけなので、曲がりは伸ばせない。"
date: 2026-12-25
category: render
build: acnl_jpn_v15
confidence: MEDIUM          # LOW / MEDIUM / HIGH
tool: IDA
addresses: [0x4DBFE8, 0x6CF4DC, 0x6CFA44]
tags: ["map", "model"]
supersedes: []
# ── 管理項目（編集しない。kb.py と仕上げが書く）──
by: opus-5.6
original_by: ""
reviewed_by: []
state: active            # active / consolidated / superseded / duplicate
consolidated_into: ""
duplicate_of: ""
superseded_by: ""
corrected_by: []
---
## 結論

- 区画の行列(`0x4DBFE8`)は 1 区画に 1 つのアフィン変換。変えても、区画の中の弧は残る。できるのは、弧のままの区画を平らに並べる近似まで。
- 材質は全部 `DefaultShader` を使う(F0848)。その頂点シェーダーの uniform で位置に効く物は、次のアフィン変換と射影だけで、角度や曲げの項は無い。
- したがって、頂点を書き換えずに行列か uniform だけで平らにすることはできない。残る道は、頂点の書き換え(F0883 の (3))か、全モデルが共用するシェーダー本体の差し替え。
- 確度は MEDIUM(uniform の名前と範囲の表、行列の作り方から判断)。

## 根拠

- `Shader/nwgfx_DefaultShader.bcsdr` の頂点シェーダーは 4 つ(DVLE 0〜3)。命令は 481 語を共用する。
- 位置に効く uniform: PosOffs=c6、IrScale=c7〜c8、WrldMtx=c0〜c2、UnivReg(骨の行列)=c25〜c84、ViewMtx=c90〜c92、ProjMtx=c86〜c89。
- ほかの uniform: NormMtx=c3〜c5、TexcMap=c10、TexMtx0=c11〜c13、TexMtx1=c14〜c16、TexMtx2=c17〜c18、TexTran=c19、MatAmbi=c20、MatDiff=c21、HslGCol=c22、HslSCol=c23、HslSDir=c24。
- 真偽値: IsSmoSk=b1、IsRgdSk=b2、IsHemiL=b5、IsHemiO=b6、IsVertA=b7、IsBoneW=b8、UvMap0〜2=b9〜b11、IsVertL=b12、IsTex1=b13、IsTex2=b14、IsQuate=b15。整数: LightCt=i0。
- 入力: aPosition=v0、aNormal=v1、aTangent=v2、aColor=v3、aTexCoord0〜2=v4〜v6、aBoneIndex=v7、aBoneWeight=v8、aUserAttribute0〜2=v9〜v11。

## 反証条件・未確認点

- シェーダーの命令は逆アセンブルしていない。命令の中に位置の非線形な計算があれば、この結論は崩れる。
- 骨の行列で区画を細かく分けて曲げを近似する道は、地形のモデルに骨の重みが要る。未確認。
