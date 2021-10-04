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

### <a href="https://github.com/SpriteStudio/SS6PlayerForCpp/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SS6PlayerForCpp/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS6PlayerForCpp/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS6PlayerForCpp/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 本コンバータ以外のツールに関する質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">こちら</a>からお問い合わせください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SS6PlayerForCpp/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
  - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS6PlayerForCpp]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
  - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
  - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。