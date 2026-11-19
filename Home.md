> [!IMPORTANT]
> 後継の **SpriteStudio Player for wgpu** へ移行してください。C / C++ からは C API で使えます（[C / C++ ではじめる](https://cri-middleware.github.io/SSPlayerForWgpu/ja/start/cpp/)）。
>
> <https://github.com/cri-middleware/SSPlayerForWgpu>
>
> 移行の手順は [SS6Player for CPP からの移行](https://cri-middleware.github.io/SSPlayerForWgpu/ja/migration/from-ss6-cpp/) を参照してください。アセットの `.sspj` からの再変換と、ホストコードの書き換えが必要です。
>
> プラットフォームごとの Player とツールは [SpriteStudio Docs](https://cri-middleware.github.io/SpriteStudio-Docs/ja/) を参照してください。

# SpriteStudio 6 Player for CPP

## <a name="about">概要

SpriteStudio 6 Player for CPP は、OPTPiX SpriteStudio 6 で制作したアニメーションデータを再生するための汎用C++ライブラリです。  
本ライブラリでは[新しいコンバータ](https://github.com/SpriteStudio/Ss6ConverterVer2/wiki)で変換したランタイムデータ(ssfb2形式)を利用します。  
ランタイムデータのロード、アニメーションの計算、プラットフォーム非依存の描画API呼び出しをサポートしています。  
また描画APIのリファレンス実装としてOpenGLを利用したソースコードを含んでいるため、OpenGL類似のグラフィックライブラリによる実装が容易です。

## SS6ssbpLib との違い

1. アップデートコストが小さい。
   - 従来はデータ構造とパーサーが密になっていたため、情報の追加・変更があった場合に手動で書き換えが必要なコードが多く、ユーザー、メンテナーの修正コストがそれなりに発生していましたが、この対応が軽減されます。
1. プラットフォーム実装が容易
   - メインロジックはC++標準ライブラリのみ。
   - データフォーマットはFlatBuffersを利用。
   - レンダラ等のプラットフォーム固有実装が明確に分離されており新規プラットフォームの対応が容易になっています。
1. データサイズ削減による変化
   - 高速に補間計算が可能な線形・加速・減速補間はデータにベイクされないためランタイムで計算します。
   - ただし、エフェクトデータも全て事前計算では無くなったためランタイムの処理負荷が幾分上昇します。

## <a name="license">ライセンス

本プログラムのライセンスについては[LICENSE](https://github.com/SpriteStudio/SS6PlayerForCpp/blob/master/LICENSE)をご覧ください。  
本プログラムが依存しているサードパーティライブラリのライセンスについては[ThirdPartyLicenses](ThirdPartyLicenses)をご覧ください。

## <a name="environment">動作環境

- Windows 10 (x64) 上でビルド及び動作を確認しています。
- C++標準ライブラリ及び、FlatBuffersが生成するヘッダファイルをコンパイルできる環境であれば多くの環境で利用可能と考えられます。

## 使用データ
- [Ss6ConverterVer2 v1.1.0](https://github.com/SpriteStudio/Ss6ConverterVer2/wiki) の出力するデータ

## <a name="download">ダウンロード

[releases](https://github.com/SpriteStudio/SS6PlayerForCpp/releases) からアーカイブ(AssetsのSource code(zip))をダウンロードしてください。

最新版は [こちら](https://github.com/SpriteStudio/SS6PlayerForCpp/releases/latest) です。

## <a name="usage">マニュアル

- [概要～導入手順](Usage)
- [プラットフォーム実装](RemodelPlatform)
- [APIリファレンス](APIReference)

## <a name="compatibility">互換性

#### SpriteStudio エディタとの互換性

- v1.1.0: SpriteStudio Ver.6.6.0 までの機能に対応しています。
- 再現可能な機能の詳細については[互換性一覧](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/edit#gid=957117457&range=G8:G92)をご覧ください。

#### SpriteStudio コンバータとの互換性

- Ss6ConverterVer2 v1.1.0 が出力するデータに対応しています。

## <a name="knownissues">既知の問題

- 2021/03/31：CMake を実行するとリンクエラーが発生する問題があります。ビルドにはVisualStudioのソリューションファイル SS6PlayerForCpp.sln をご利用下さい。

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。

========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。