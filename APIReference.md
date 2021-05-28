# SS6Player for CPP クラス機能リファレンス

<a id="本文書について"></a>

## 本文書について

本文書は、「SS6Player for CPP」のアニメーションオブジェクトなどを操作する上でのクラス構成やそれらのメンバ関数・変数などについて解説しています。  

<br />

----
<a id="クラス構成"></a>

## クラス構成

アプリケーションから見た場合、SS6PCppは大きく下記のクラスで構成されています。  
  
- [プロジェクト](#Overview-Project)
- [アニメーション](#Overview-Animation)
   - [動的パーツカラー](#Function-AdditionalColor)  
- [アニメーション複製描画](#Overview-AnimationReplicate)
- エフェクト
   - ※エフェクト単体で再生する機能を試験的に実装中ですが現在非公開にしております。
- [シーケンサ](#Overview-Sequencer)
- [テクスチャ](#Overview-Texture)

<br />

----
<a id="機能群概要"></a>

## 機能群概要

<a id="Overview-Project"></a>

### ▼プロジェクト（SpriteStudio6::Project）

再生に必要なアニメーションデータを管理するためのクラス「SpriteStudio6::Project」は、大きく下記の機能を持っています。  

- プロジェクト管理  
    ssfb2（SpriteStudio6のsspjファイルに相当）を本クラスに設定して管理可能にしたり、管理終了して（sspjファイルが読み込まれている）メモリを解放できるようにするための機能群です。  
    - [本クラスの起動（実行用初期化）](#Function-Project-BootUp)
    - [本クラスの終了（未使用化）](#Function-Project-ShutDown)

- セルマップ情報取得  
    アニメーションなどの再生で使用しているセルマップ（SpriteStudio6のssceファイルに相当）の情報を取得するための機能群です。  
    - [セルマップ数を取得](#Function-Project-CountGetCellMap)
    - [名前からセルマップのインデックスを取得](#Function-Project-IndexGetCellMap)

- テクスチャ管理  
    セルマップと一対のテクスチャデータを管理するための機能群です。  
    再生されているアニメーションデータが使用するテクスチャの（ランタイムでの）マスタデータになります。  
    - [テクスチャ枚数を取得](#Function-Project-CountGetTexture)
    - [テクスチャ名を取得](#Function-Project-NameGetTexture)
    - [テクスチャを設定（外部起動テクスチャ）](#Function-Project-TextureBootUp)
    - [テクスチャを設定（外部起動テクスチャ）](#Function-Project-TextureSet)
    - [テクスチャを設定（本クラス内部生成テクスチャ）](#Function-Project-TextureSet2)
    - [現在割り当たっているテクスチャを取得](#Function-Project-TextureGet)

- アニメーション情報取得  
    再生に必要なアニメーションパックとアニメーション（SpriteStudio6のssaeファイルに相当）の情報を取得するための機能群です。  
    - [アニメーションパック数を取得](#Function-Project-CountGetAnimationPack)
    - [名前からアニメーションパックのインデックスを取得](#Function-Project-IndexGetAnimationPack)

- シーケンス情報取得  
    シーケンスデータ（SpriteStudio6のssqeファイルに相当）再生に必要なアニメーションパックとアニメーションの情報を取得するための機能群です。  
    - [シーケンスパック数を取得](#Function-Project-CountGetSequencePack)
    - [名前からシーケンスパックのインデックスを取得](#Function-Project-IndexGetSequencePack)

<br />

上記以外で、現在未搭載（今後で実装予定）の機能には下記があります。  
- エフェクト情報取得  

<br />

<a id="Overview-Animation"></a>

### ▼アニメーション（SpriteStudio6::Entity）

単独のアニメーションオブジェクトの再生状態を管理するためのクラス「SpriteStudio6::Entity」は、大きく下記の機能を持っています。  

- オブジェクト全体管理機能
    - [本クラスの起動（初期起動）](#Function-Entity-BootUp)
    - [本クラスの終了（未使用化）](#Function-Entity-ShutDown)
    - [再生状態の定常更新](#Function-Entity-Update)
    - [アニメーションの描画](#Function-Entity-Draw)
    - [本クラスが有効かの取得](#Function-Entity-IsValid)
    - [本クラスが使用可能（BootUpが済んでいるか）かの取得](#Function-Entity-StatustGetValidBootUp)
    - [アニメーションパックを設定（パーツモデルの設定）](#Function-Entity-PackSet)
    - [アニメーションパックを取得](#Function-Entity-PackGet)
    - [アニメーションパックで使用する最大描画頂点数を取得](#Function-Entity-CountGetVertexDraw)
    - [パーツ数の取得](#Function-Entity-CountGetParts)
    - [パーツIDの取得](#Function-Entity-IDGetParts)
    - [パーツ名の取得](#Function-Entity-IDGetParts)

- アニメーション再生・再生トラック  
    アニメーションの再生や停止・一時停止などを行うことができます。  
    再生トラックは、アニメーションの再生管理に使用され、1トラックで1つのアニメーションの再生を管理します。  
    通常の再生は1つの再生トラックで事足りますが、複数の再生トラックを使用することで「アニメーション合成」や「トラックトランジション」などの機能を使用して複雑で多様なアニメーションの表現が可能です。  

    - [再生状態を取得](#Function-Entity-StatusGetPlay)
    - [一時停止状態を取得](#Function-Entity-StatusGetPause)
    - [アニメーション数の取得](#Function-Entity-CountGetAnimation)
    - [アニメーション番号の取得](#Function-Entity-IndexGetAnimation)
    - [アニメーション再生の開始](#Function-Entity-AnimationPlay)
    - [アニメーション再生の停止](#Function-Entity-AnimationStop)
    - [アニメーション再生の一時停止](#Function-Entity-AnimationPause)
    - [再生トラック数の取得](#Function-CountGetTrack)
    - [再生トラック数の変更](#Function-Entity-TrackReboot)
    - [トラックで再生中のアニメーション番号の取得](#Function-Entity-IndexGetAnimation)
    - [再生の速度変更](#Function-Entity-RateTimeSet)
    - [再生の速度取得](#Function-Entity-RateTimeGet)
    - [残り再生（ループ）回数の取得](#Function-PlayTimesGetRemain)
    - [パーツの強制非表示設定](#Function-Entity-HideSet)
    - [パーツの追加反転状態の設定](#Function-Entity-FlipSetParts)
    - [パーツの追加反転状態の取得](#Function-Entity-FlipGetParts)

- アニメーション合成（複数アニメーションの同時適用）  
    複数の再生トラックを使用している場合、アニメーションの各パーツに対して「どのトラックの再生アニメーションを適用するか」を設定することが可能です。  
    この機能を使用することで、同じアニメーションデータ（元データはssae）に含まれている複数のアニメーションを合成して再生することが可能です。  
    例えば、「上半身では武器毎のアニメーション」「下半身でダッシュや歩きなどの移動アニメーション」をそれぞれ別々に管理しながら、合成したアニメーションとして出力するなどが可能になります。

    - [再生トラックをパーツに接続](#Function-Entity-TrackConnectParts)
    - [パーツに接続されているトラック番号の取得](#Function-IndexGetTrack)

- トラックトランジション（アニメーションのフェード）  
    複数の再生トラックを使用している場合、1つのトラックに対して別の1つのトラックのアニメーションへ指定時間でブレンドしながら遷移をさせることが可能です（2つのアニメーション描画結果のフェードではありません）。  
    例えば、「歩き」から「走り」のアニメーションの「つなぎのアニメーション」を作ることなく・スムーズに遷移させることが可能です。  
    この機能は、「アニメーション合成」と併用が可能で、かつブレンドされる2つのトラックはそれぞれ再生中でも一時停止中でも構いません。  
    ただし、ブレンドが可能なのは（SpriteStudio6上のアトリビュートで）「X/Y/Z座標」「X/Y/Z軸回転」「X/Yスケール（ローカルスケールは含みません）」のみですので、他のアトリビュート（例えば「参照セル」や「頂点変形」など）については、ブレンドの対象になりません。

    - [トラックトランジション開始](#Function-TrackTransition)
    - [スレーブトラック番号の取得](#Function-Entity-IndexGetTrackSlave)

- 各種コールバック  
    アニメーション全体や再生トラックの再生終了やユーザーデータの検知・当たり判定の接触などの際に、関数を登録することでコールバックを受け取ることができます。  
    様々な同期処理に使用することが可能です。  
    - [再生終了検知](#Variable-Entity-CallBackPlayEnd)
    - [トラック再生終了検知](#Variable-Entity-CallBackPlayEndTrack)
    - [ユーザーデータ検知](#Variable-Entity-CallBackUserData)

- 動的セル・セルマップ変更  
    再生しているアニメーションのパーツが使用している参照セルをリアルタイムで変更可能です。  
    また、ランタイム上で作成したり・他のアニメーションが持っているセルマップ（セルの集合で、1つのssceファイルと等価です）をアニメーションに割り当てることも可能です（SpriteStudio6で例えると、ssaeで使用しているssceそのものを差し替えるような機能です）。  
    - [パーツで描画使用中のセルを変更](#Function-Entity-CellChangeParts)

- 動的インスタンス・エフェクト変更  
    再生しているアニメーションのインスタンスパーツやエフェクトパーツが管理しているソースアニメーション（呼び出しているアニメーションオブジェクト）を変更することが可能です。
    - [インスタンスパーツの持つ子エンティティを取得](#Function-Entity-InstanceGet)
    - [インスタンスパーツが持つ子エンティティを変更](#Function-Entity-InstanceGet)
    - [インスタンスパーツの持つ子エンティティに設定するアニメーションを指定](#Function-Entity-AnimationChangeInstance)
    - [エフェクトパーツの持つ子エンティティを取得](#Function-Entity-InstanceGet)

- 動的パーツカラー変更（追加カラー）  
    再生しているアニメーションの全ての「スプライト」「メッシュ」パーツの色合成を変更することが可能です（アトリビュート「パーツカラー」と同じ効果をリアルタイムで全ての「スプライト」「メッシュ」パーツに適用する機能です）。  
    だたし現時点仕様では、インスタンスアニメーションやエフェクトなどの子アニメーションへは適用されませんので、注意してください。  
    - [動的パーツカラーパラメータの生成](#Function-Entity-AdditionalColorCreate)
    - [動的パーツカラーパラメータの生成](#Function-Entity-AdditionalColorRelease)
    - [動的パーツカラー指定](#Function-AdditionalColor)で使用する機能  
        - [全頂点で同じ色を設定](#Function-AdditionalColor-SetOverall)
        - [四隅の頂点に異なる色を指定](#Function-AdditionalColor-SetVertex)

- ユーティリティ系機能
    - [最親エンティティを取得](#Function-Entity-EntityGetParentHighest)
    - [パーツのカラーラベル種別の取得](#Function-FormGetColorLabel)
    - [パーツのカラーラベル色の取得](#Function-ColorGetColorLabel)
    - [セルマップ数の取得](#Function-Entity-CountGetCellMap)
    - [セルマップ番号の取得](#Function-Entity-IndexGetCellMap)
    - [セルマップ番号から名前を取得](#Function-Entity-NameGetCellMap)
    - [セルマップ情報の取得](#Function-Entity-DataGetCellMap)
    - [セルマップ情報の設定](#Function-Entity-DataSetCellMap)
    - [セル数の取得](#Function-Entity-CountGetCell)
    - [セルのインデックス取得](#Function-Entity-IndexGetCell)
    - [セル情報の取得](#Function-Entity-DataGetCell)
    - [TRSリフレッシュのキャンセル](#Function-Entity-RefreshCancelTransform)

<br />

<a id="Overview-Sequencer"></a>

### ▼シーケンサ（SpriteStudio6::Sequencer）

単独のシーケンスオブジェクトの再生状態を管理するためのクラス「SpriteStudio6::Seuencer」は、大きく下記の機能を持っています。  

- オブジェクト全体管理機能
    - [本クラスの起動（実行用初期化）](#Function-Sequencer-BootUp)
    - [本クラスの終了（未使用化）](#Function-Sequencer-ShutDown)
    - [再生状態の定常更新](#Function-Sequencer-Update)
    - [シーケンスの描画](#Function-Sequencer-Draw)
    - [本クラスが有効かの取得](#Function-Sequencer-IsValid)

- シーケンス再生  
    シーケンス（一連のアニメーションの再生リスト）の再生や停止・一時停止などを行うことができます。  
    本クラスは、アニメーション再生（SpriteStudio6::Entity）クラスを内包しており、シーケンスを再生するためにアニメーション再生クラスを別個に管理する必要はありません。  
    - [シーケンスパック数の取得](#Function-Sequencer-CountGetPack)
    - [名前からシーケンスパックのインデックスを取得](#Function-Sequencer-IndexGetPack)
    - [シーケンスパックを設定](#Function-Sequencer-PackSet)
    - [シーケンスパック内のシーケンス数を取得](#Function-Sequencer-PackGet)
    - [名前からシーケンスのインデックスを取得](#Function-Sequencer-IndexGetSequence)
    - [指定シーケンスのステップ数を取得](#Function-Sequencer-CountGetStep)
    - [シーケンスの再生開始](#Function-Sequencer-Play)
    - [シーケンスの再生停止](#Function-Sequencer-Stop)
    - [シーケンスの再生一時停止状態の設定](#Function-Sequencer-PauseSet)
    - [シーケンスの再生ステップの設定](#Function-Sequencer-StepSet)
    - [再生中かのステータスを取得](#Function-Sequencer-StatusGetPlaying)
    - [一時停止中かのステータスを取得](#Function-Sequencer-StatusGetPausing)

- 各種コールバック  
    「シーケンスの再生終了」時や「シーケンスの再生ステップ更新」時に、関数を登録することでコールバックを受け取ることができます。  
    様々な同期処理に使用することが可能です。  
    - [再生終了検知](#Variable-Sequencer-CallBackPlayEnd)
    - [ステップ更新時検知](#Variable-Sequencer-CallBackDecodeStep)

<br />

<a id="Overview-AnimationReplicate"></a>

### ▼アニメーション複製描画（SpriteStudio6::EntityReplicate）

クラス「SpriteStudio6::EntityReplicate」は、現在再生しているアニメーション（SpriteStudio6::Entity）の複製描画を行うための機能です。  
個別に「ワールド行列」「ビュー行列」「プロジェクション行列」を与えることができますので、画面内の同一アニメーションオブジェクトを効率的に管理することが可能です。  
> ※現状での実装はGPUインスタンシングではありませんので、頂点データの転送やプリミティブの描画は各オブジェクト毎で発生します。  
- オブジェクト全体管理機能
    - [本クラスの起動（初期起動）](#Function-EntityReplicate-BootUp)  
    - [本クラスの終了（未使用化）](#Function-EntityReplicate-ShutDown)  
    - [アニメーションの描画](#Function-EntityReplicate-Draw)  

<br />

<a id="Overview-Texture"></a>

### ▼テクスチャ（SpriteStudio6::Texture）

クラス「SpriteStudio6::Texture」は、テクスチャの定義と解放を担当するクラスです。  
原則として、本クラスは下記の流れで使用します。  

- 起動（テクスチャファイルの設定）  
- プロジェクト（SpriteStudio6::Project）への設定  
- 解放（テクスチャファイルの設定解除）  

本クラスが持つ機能群は下記になります。  

- オブジェクト全体管理機能
    - [テクスチャを設定（静的テクスチャ・起動）](#Function-Texture-BootUp。  
    - [レンダリングターゲットテクスチャを設定（起動）](#Function-Texture-BootUp2)
    - [テクスチャを解放（終了）](#Function-Texture-ShutDown)
    - [本クラスが有効かの取得](#Function-Texture-IsValid)
    - [テクスチャの横ピクセルサイズを取得](#Function-Texture-SizeGetPixelX)
    - [テクスチャの縦ピクセルサイズを取得](#Function-Texture-SizeGetPixelY)
    - [ディスクリプタスロット番号を取得](#Function-Sequencer-IndexGetSlotDiscriptor)
    - [レンダリング用テクスチャビューを取得](#Function-Sequencer-ViewGetRenderTarget)
- 静的関数（テクスチャキャッシュ管理）  
    - [レンダリング用テクスチャビューを取得](#Function-Sequencer-CacheStore)
    - [テクスチャデータのメモリポインタからキャッシュキーを取得](#Function-Sequencer-KeyGetCache)
    - [キャッシュから削除（テクスチャデータのGPUから奪還）](#Function-Sequencer-KeyGetCache)

<br />

----
<br />

<a id="Function-Project"></a>

# 関数解説 : SpriteStudio6::Project  

本クラスに搭載されている関数や変数などの詳細を記載します。  
主に本クラスは「再生するために必要なデータの管理」を行うための機能群を持っています。  

<br />

<a name="Function-Project-BootUp"></a>
## 本クラスの起動（実行用初期化）

### 関数（動的）  
````
bool BootUp(
        const void* data
    )
````

### 引数  
- data : ssfb2データのメモリポインタ

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
本クラスにアニメーションデータを設定して・起動します。  
本クラスにデータを設定後、アニメーションが再生できるまでに下記の手順が必要になります。  
1. [NameGetTexture](#Function-Project-NameGetTexture)・[TextureSet](#Function-Project-TextureSet)関数を使用して、本クラスに使用テクスチャを割り当てる  
2. エンティティ（ないしはシーケンサ）の起動時に本クラスを設定する  

単体の本クラスの実体を複数のエンティティに割り当てるようなことも可能です。

<br />

----
<br />

<a name="Function-Project-ShutDown"></a>
## 本クラスの終了（未使用化）

### 関数（動的）  
````
void ShutDown(void)
````

### 引数  

### 返値  

### 解説  
本クラスの使用を終了します。  
また、本クラスをShutDown後であっても、使用していたテクスチャ群は裏で並列動作中の描画スレッドでGPUが使用している可能性が高いため、テクスチャなどの解放タイミングには注意してください。  
> ※描画で使用しているテクスチャを解放した場合、最悪GPUがハングアップします。

<br />

----
<br />

<a name="Function-Project-CountGetTexture"></a>
## テクスチャ枚数を取得

### 関数（動的）  
````
int CountGetTexture(void)
````

### 引数  

### 返値  
テクスチャ枚数  
-1 ... 失敗（エラー）  

### 解説  
使用している（ssfb2）が要求するテクスチャ枚数を取得します。  
原則として、データを作成する時に使用した（SpriteStudio6の）sspjファイル内に定義されているテクスチャ枚数になります（同一のテクスチャファイルを複数のssceで共有している場合がありえますので、必ずしもssce数と同じである保証はありません）。  

<br />

----
<br />

<a name="Function-Project-NameGetTexture"></a>
## テクスチャ名を取得

### 関数（動的）  
````
const char* NameGetTexture(
        int index
    )
````

### 引数  
- index : テクスチャ番号  

### 返値  
テクスチャ名（文字エンコード: UTF-8）  
nullptr == 失敗（エラー）  

### 解説  
番号に対応したテクスチャ名を取得します。  
テクスチャ名は、原則としてSpriteStudio6のsspj（プロジェクト）内に登録されているssce群が利用しているテクスチャファイルのボディ名です。  

indexは「0～(CountGetTexture()-1)」の範囲である必要があります。  

<br />

----
<br />

<a name="Function-Project-TextureBootUp"></a>
## テクスチャを設定（外部起動テクスチャ）

### 関数（動的）  
````
bool TextureBootUp(
        SpriteStudio6::Texture** tableTexture,
        Sint16* tableIndexTexture
    )
````

### 引数  
- tableTexture : テクスチャテーブル
- tableIndexTexture : セルマップ→テクスチャ番号変換テーブル

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
プロジェクトテクスチャのデータを指定領域に複製します。  
tableTexture・tableIndexTextureの実体は必ずCountGetTexture個の配列である必要があります。  

本関数は必ず、本クラスのBootUp後に呼んでください。  
> ※ただし、本関数は、主にSpriteStudio6::Entityなどから呼ばれる内部処理用的な側面が強く、アプリケーション側から使用する機会はあまり多くないかと思われます（実用上TextureSet関数を使用する方が、余程通常と思われます）。  

<br />

----
<br />

<a name="Function-Project-TextureSet"></a>
## テクスチャを設定（外部起動テクスチャ）  

### 関数（動的）  
````
bool TextureSet(
        int index,
        SpriteStudio6::Texture& texture
    )
````

### 引数  
- index : テクスチャ番号
- texture : テクスチャ情報  

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
番号に対応したテクスチャを設定します。  
本関数は、外部で起動したテクスチャを設定するための関数です（他のオンメモリのプロジェクトとテクスチャを共有したりする際に使用してください）。  
	
本関数で設定されたテクスチャは、[ShutDown](#Function-Project-TextureSet)が実行された時でも（与えられた）テクスチャ管理クラス（SpriteStudio6::Texture）はShutDownされませんので注意してください。

indexは「0～([CountGetTexture](#Function-Project-CountGetTexture)()-1)」の範囲である必要があります。  
textureは初期起動が終了した（Texture::Set後＝Texture::IsValidがtrueである）状態である必要があります。  

<br />

----
<br />

<a name="Function-Project-TextureSet2"></a>
## テクスチャを設定（本クラス内部生成テクスチャ）

### 関数（動的）  
````
bool TextureSet(
        int index,
        void* dataTexture
    )
````

### 引数  
- index : テクスチャ番号
- dataTexture : テクスチャデータ

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
番号に対応したテクスチャを設定します。  
本関数は、本クラス内部にテクスチャ管理クラスの実体を持つ形で初期化するための関数です（テクスチャのキャッシュへの登録なども行われます）。  
> ※特段の事由がなければ、（[外部起動版TextureSet](#Function-Project-TextureSet)関数よりも）本関数を使用する方が様々な管理が楽になるはずです。  

本関数で設定されたテクスチャは、[ShutDown](#Function-Project-ShutDown)が実行された時に内部的に保持していたテクスチャ管理クラスもShutDownされ・テクスチャキャッシュからも解放されます。  

indexは「0～(CountGetTexture()-1)」の範囲である必要があります。  

> ※dataTextureがconst void*でないのは、プラットフォームによってはテクスチャデータのメモリイメージを書き換えるライブラリ処理があるのでconstが保障できないことが理由です。  

<br />

----
<br />

<a name="Function-Project-TextureGet"></a>
## 現在割り当たっているテクスチャを取得

### 関数（動的）  
````
SpriteStudio6::Texture* TextureGet(
        int index
    )
````

### 引数  
- index : テクスチャ番号

### 返値  
テクスチャ管理クラスのポインタ  
nullptr ... 割り当たっていない（もしくはエラー）  

### 解説  
番号に対応したテクスチャのテクスチャ管理クラスを取得します。  
  
indexは「0～([CountGetTexture](#Function-Project-CountGetTexture)()-1)」の範囲である必要があります。  

運用上融通が利くように、関数値にconstを付けていませんが、アニメーション中などにテクスチャの内容などを操作した場合にアニメーション再生状態が不安定になったり・何らかの障害が出る可能性があることに注意してください。  

<br />

----
<br />

<a name="Function-Project-CountGetCellMap"></a>
## セルマップ数を取得

### 関数（動的）  
````
int CountGetCellMap(void)
````

### 引数  

### 返値  
セルマップ数  
-1 == 失敗（エラー）  

### 解説  
保有しているセルマップ数を取得します。  
この「セルマップ」は、SpriteStudio6でのssceファイルに相当します。  

<br />

----
<br />

<a name="Function-Project-IndexGetCellMap"></a>
## 名前からセルマップのインデックスを取得

### 関数（動的）  
````
int IndexGetCellMap(
        const char* name
    )
````

### 引数  
- name : 検索するセルマップ名  

### 返値  
セルマップのインデックス  
-1 == 失敗（エラー）  

### 解説  
保有しているセルマップから指定名のセルマップのインデックスを返します。  
このセルマップ名は、SpriteStudio6上のssceファイルのファイルボディ名と同じです。  

<br />

----
<br />

<a name="Function-Project-CountGetAnimationPack"></a>
## アニメーションパック数を取得

### 関数（動的）  
````
int CountGetAnimationPack(void)
````

### 引数  

### 返値  
アニメーションパック数  
-1 == 失敗（エラー）  

### 解説  
保有しているアニメーションパック数を取得します。  
この「アニメーションパック」は、SpriteStudio6でのssaeファイルに相当します。  

<br />

----
<br />

<a name="Function-Project-IndexGetAnimationPack"></a>
## 名前からアニメーションパックのインデックスを取得

### 関数（動的）  
````
int IndexGetAnimationPack(
        const char* name
    )
````

### 引数  
- name : 検索するアニメーションパック名  

### 返値  
アニメーションパックのインデックス  
-1 == 失敗（エラー）  

### 解説  
保有しているアニメーションパックの中から指定名のアニメーションパックのインデックスを返します。  
このセルマップ名は、SpriteStudio6上のssaeファイルのファイルボディ名と同じです。  

<br />

----
<br />

<a name="Function-Project-CountGetSequencePack"></a>
## シーケンスパック数を取得  

### 関数（動的）  
````
int CountGetSequencePack(void)
````

### 引数  

### 返値  
シーケンスパック数  
-1 == 失敗（エラー）  

### 解説  
保有しているシーケンスパック数を取得します。  
この「シーケンスパック」は、SpriteStudio6でのssqeファイルに相当します。  

<br />

----
<br />

<a name="Function-Project-IndexGetSequencePack"></a>
## 名前からシーケンスパックのインデックスを取得

### 関数（動的）  
````
int IndexGetSequencePack(
        const char* name
    )
````

### 引数  
- name : 検索するシーケンスパック名  

### 返値  
シーケンスパックのインデックス  
-1 == 失敗（エラー）  

### 解説  
保有しているシーケンスパックの中から指定名のアニメーションパックのインデックスを返します。  
このセルマップ名は、SpriteStudio6上のssqeファイルのファイルボディ名と同じです。  

<br />

----
<br />

<a id="Function-Entity"></a>

# 関数解説 : SpriteStudio6::Entity  

本クラスに搭載されている関数や変数などの詳細を記載します。  
主に本クラスは「再生する・再生中のアニメーションオブジェクト（エンティティ）の操作」を行うための機能群を持っています。  

<br />

<a name="Function-Entity-BootUp"></a>
## 本クラスの起動（初期起動）

### 関数（動的）  
````
bool BootUp(
        Project& project,
        int countTrack=1,
        Entity* entityParent=nullptr
    )
````

### 引数  
- project : プロジェクトデータ（の管理クラス）  
- countTrack : 初期状態で設置する再生トラック数  
    省略時: 1
- entityParent : 親のエンティティ  
    nullptr == 自分が最親エンティティ（通常使用時）  
    省略時: nullptr  

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
本クラスにプロジェクトデータを設定して・起動します。  
本関数を使用するには、事前に[SpriteStudio6::Project](#Function-Entity)クラスの[BootUp](#Function-Entity-BootUp)関数（及びテクスチャの初期化）が済んでいる必要があります。  
  
本関数を使用後に下記の処理を追加で行うことでアニメーションが（AnimationPlay関数で）再生可能になります。  
- PackSet関数で再生するアニメーションパック（ssaeに相当）を設定する  

通常では、entityParentは省略して（記述しないで）使用してください。
> ※本値に有効なポインタが入る場合は、原則として子アニメーション（SpriteStudio6のインスタンス機能）として、内部処理から呼ばれる場合専用です。  

<br />

----
<br />

<a name="Function-Entity-ShutDown"></a>
## 本クラスの終了（未使用化）

### 関数（動的）  
````
void ShutDown(void)
````

### 引数  

### 返値  

### 解説  
本クラスの使用を終了し・解放可能な内部のワークエリアなどを全て解放します。  
本関数終了後は（再度BootUpからの手順を行うことなしに）アニメーションを扱うことはできません。  
また、本クラスをShutDown後であっても、使用していたテクスチャ群は裏で並列動作中の描画スレッドでGPUが使用している可能性が高いため、テクスチャなどの解放タイミングには注意してください。  
> ※描画で使用しているテクスチャを解放した場合、最悪GPUがハングアップします。  
  
<br />

----
<br />

<a name="Function-Entity-Update"></a>
## 再生状態の定常更新

### 関数（動的）  
````
bool Update(
        float timeElapsed,
        SpriteStudio6::Library::KindMasking::Kind masking
    )
````

### 引数  
- timeElapsed : 前のフレームからの時間経過（1秒=1.0f）  
- masking : 適用するマスキング種別  
    通常は、SpriteStudio6::Library::KindMasking::FOLLOW_DATAを与えてください。  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
アニメーションの表示状態の更新を行います。  
必ず定常の1処理ループで1回呼び出す必要があります（1つのEntityのインスタンスで複数回呼ばないでください）。  

<br />

----
<br />

<a name="Function-Entity-Draw"></a>
## アニメーションの描画

### 関数（動的）  
````
SpriteStudio6::TypeDrawCommandList Draw(
        SpriteStudio6::TypeDrawCommandList commandList,
        const SpriteStudio6::CPU::Matrix4x4& matrixProjection,
        const SpriteStudio6::CPU::Matrix4x4& matrixView,
        const SpriteStudio6::CPU::Matrix4x4& matrixWorld
    )
````

### 引数  
- commandList : 描画情報を書き込むためのコマンドリスト  
- matrixProjection : 描画するためのプロジェクション行列  
- matrixView : 描画するためのビュー行列  
- matrixWorld : 描画するためのローカル→ワールド変換行列  

### 返値  
更新されたコマンドリストのポインタ（通常、commandListと同じ値が返ってきます）  
SpriteStudio6::DrawCommandListInvalid（実体はnullptr） ... 失敗（エラー）

### 解説  
本クラスで再生中のアニメーションの状態を描画します。  
必ず描画（コマンドリストの定義）のタイミングで1回呼び出す必要があります（1つのEntityのインスタンスで複数回呼ばないでください）。  

SpriteStudio6::TypeDrawCommandList型は、NintendoSwitch環境においては、「nn::gfx::CommandBuffer*」型をvoid*にキャストしたものです。  

<br />

----
<br />

<a name="Function-Entity-IsValid"></a>
## 本クラスが有効かの取得

### 関数（動的）  
````
bool IsValid(void)
````

### 引数  

### 返値  
true ... 有効  
false ... 無効  

### 解説  
本クラスが描画用として使用可能かを返します。  
具体的には、下記条件を全て満たす時にtrueを返します。  
- BootUpが済んでいる  
- PackSetされている  

<br />

----
<br />

<a name="Function-Entity-StatustGetValidBootUp"></a>
## 本クラスが使用可能（BootUpが済んでいるか）かの取得

### 関数（動的）  
````
bool StatustGetValidBootUp(void)
````

### 引数  

### 返値  
true ... BootUpが終了している（使用可能）  
false ... BootUpされていない（or 失敗）  

### 解説  
エンティティがBootUpして使用可能な状態にあるかを取得します。  
ただし、本関数はBootUpが終了しているかだけをチェックしますので、[PackSet](#Function-Entity-PackSet)の実行後か（アニメーションデータの設定も終わって再生可能な状態にあるか）を取得したい場合は、[IsValid](Function-Entity-IsValid)関数を使用してください。
> ※つまり、本関数は「PackSet」を実行することが可能であるかの取得に使用します。

<br />

----
<br />

<a name="Function-Entity-PackSet"></a>
## アニメーションパックを設定（パーツモデルの設定）

### 関数（動的）  
````
bool PackSet(int index)
````

### 引数  
- index : アニメーションパック番号  
    -1 == 現在割り当たっているパックの解放

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
エンティティで再生管理を行うアニメーションパック（SpriteStudio6のssaeデータに相当）を設定します。

実態として、アニメーションパックに定義されているアニメーションパーツの管理情報（モデル情報）を元に本エンティティのアニメーションパーツ構造を設定します。  
本関数はエンティティ内部の構成を再構成しますので、メモリの再配置と多少のランニングコストがかかることに注意してください。  

----
<br />

<a name="Function-Entity-PackGet"></a>
## アニメーションパックを取得

### 関数（動的）  
````
int PackGet(void)
````

### 引数  

### 返値  
現在割り当たっているアニメーションパック番号  
-1 == 設定されていない

### 解説  
現在エンティティに割り当たっているアニメーションパック（SpriteStudio6のssaeデータに相当）のインデックスを取得します。

<br />

----
<br />

<a name="Function-Entity-CountGetVertexDraw"></a>
## アニメーションパックで使用する最大描画頂点数を取得

### 関数（動的）  
````
int CountGetVertexDraw(
        int* countFragmentMax,
        int index
    )
````

### 引数  
- countFragmentMax : 最大マテリアル（SpriteStudio6::PrimitiveBatcher::Fragment）数の格納先
- index : アニメーションパック番号

### 返値  
最大頂点数  
-1 == 失敗（エラー）  

- countFragmentMax : 最大マテリアル（SpriteStudio6::PrimitiveBatcher::Fragment）数  
    ※関数値が-1の場合、値は不定になります。

### 解説  
現在設定されているアニメーションプロジェクト内の指定アニメーションパックで描画使用される最大の頂点数を計算します。  
子のインスタンス・エフェクトの分も加算して計算します。  
  
publicにはなっていますが、原則として外部から本関数を使用しないでください。  
> ※PackSetの際のPrimitiveBatcherの初期化処理用に特化した算出方法であることと・本関数の内部処理ですでに踏んでなくてはならない初期化工程があるため、それらを満たしていない場合には正常動作しません。

> ※「PrimitiveBatcher」は、SS6PCpp内に存在している「描画プリミティブを、マテリアル（テクスチャやブレンド設定などの総称）毎に整理して、マテリアルの切り替えと描画コマンドの発行回数を最低限に止める」ための機能です。この内上記の「Fragment」は「マテリアルの切り替えを行う単位」と解釈してください。  

<br />

----
<br />

<a name="Function-Entity-CountGetAnimation"></a>
## アニメーション数の取得

### 関数（動的）  

````
int CountGetAnimation(void)
````

### 引数  

### 返値  
アニメーション数  
-1 ... 失敗（エラー）

### 解説  
所有しているアニメーション数を取得します。  

<br />

----
<br />

<a name="Function-Entity-IndexGetAnimation"></a>
## アニメーション番号の取得

### 関数（動的）  
````
int IndexGetAnimation(const char* name)
````

### 引数  
- name : アニメーション名 （文字エンコード: UTF-8）

### 返値  
アニメーション番号
-1 ... 失敗（エラー）

### 解説  
アニメーション名からアニメーション番号を取得します。  
アニメーションの再生開始で、必ずこの値が必要になります。  
  
アニメーションのオブジェクト（シーン上の実体に限らず、その元になっているプレハブなど）が同一である限り、アニメーション名とアニメーション番号は静的に一対になっています（元のデータが再インポートなどで変わらない限り、名前に対応したアニメーション番号が変わることはありません）。  
そのため、使用する頻度が高いアニメーションの場合、目的のアニメーション番号をキャッシュ（最初に取得して、その値を保持）しておくことを推奨します。  
  
アニメーション番号は、「0 ～ CountGetAnimation-1」の値をとります。  

<br />

----
<br />

<a name="Function-Entity-AnimationPlay"></a>
## アニメーション再生の開始

### 関数（動的）  
````
bool AnimationPlay(
        int indexTrack,
        int indexAnimation = -1,
        int timesPlay = -1,
        int frameOffset=INT_MIN,
        float rateTime=std::numeric_limits<float>::quiet_NaN(),
        SpriteStudio6::Library::KindStylePlay::Kind style=Library::KindStylePlay::NO_CHANGE,
        const char* labelRangeStart = nullptr,
        int frameRangeOffsetStart = int.MinValue,
        const char* labelRangeEnd = nullptr,
        int frameRangeOffsetEnd = int.MaxValue,
        int framePerSecond = 0
    )
````

### 引数  
- indexTrack : トラック番号
- indexAnimation : アニメーション番号
- timesPlay : 再生回数
- frameOffset : 再生開始オフセットフレーム
- rateTime : 再生速度
- style : 再生スタイル
- labelRangeStart : 再生区間先頭ラベル
- frameRangeOffsetStart : 再生区間先頭オフセット
- labelRangeEnd : 再生区間終端ラベル
- frameRangeOffsetEnd : 再生区間終端オフセット
- framePerSecond : 再生FPS（※常に本引数は省略してください）

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定したトラックでアニメーションの再生を開始します。  
引数の省略記載設定値（引数の後ろに=で書かれている値）は「同じトラックで直前に再生した時の設定のまま」を意味します。  

indexTrackに「-1」を設定すると、「現在再生している全てのトラックのアニメーション再生を停止し・トラック0で再生を開始」します。  
特に再生トラックが1つしかない場合は、本引数は0もしくは-1で構いません。  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  
  
indexAnimationは[IndexGetAnimation関数](#Function-Entity-IndexGetAnimation)で取得された0オリジンのアニメーション番号です。  
  
再生区間は「labelRangeStartが示すフレーム+frameRangeOffsetStart」～「labelRangeEndが示すフレーム+frameRangeOffsetEnd」で、ループ時も本区間が適用されます（ただし、指定された開始・終端位置がアニメーションの有効フレーム外の場合、有効フレーム内に修正されます）。  
frameStartがアニメーション中に発見できない場合、再生区間の先頭基準位置は指定アニメーションの有効フレーム区間先頭になります。  
frameEndがアニメーション中に発見できない場合、再生区間の終端基準位置は指定アニメーションの有効フレーム区間終端になります。  
frameOffset～は、再生区間の先頭からのオフセットフレーム数です（ただし、再生区間外のフレームを指定することはできません）。  
  
rateTimeは再生速度の係数（倍率）で、2.0fなら倍速、0.5fなら半分速になります。
また、本値に負数を設定すると逆再生を行います。
  
timesPlayは「再生回数」で、1を指定するとループしない・0を指定すると無限ループ指定となります。  
指定された再生回数を再生終了すると、再生終了時のコールバックが行われます。  
  
styleは、SpriteStudio6::Library::KindStylePlayに定義される再生方法種別で、「NORMAL」なら単方向再生・「PINGPONG」なら往復再生を行います。  
本値にPINGPONGを指定した場合、「区間を1往復したら、再生回数1回」とカウントされます。  
  
framePerSecondは再生時の基準FPSを設定できますが、常に省略してください（主にインスタンスアニメーションの内部制御のために設置されている引数です。この引数は予告なく削除される可能性があります）。  
  
本関数は再生できないようなパラメータを与えられた場合（アニメーション番号が不正など）にエラーを返します。

<br />

----
<br />

<a name="Function-Entity-AnimationStop"></a>
## アニメーション再生の停止

### 関数（動的）  
````
void AnimationStop(
        int indexTrack,
        bool flagJumpEnd = false,
        bool flagEngageTransition = false
    )
````

### 引数  
- indexTrack : トラック番号
- flagJumpEnd : 停止後のマスタトラックフレームの扱い   
- flagEngageTransition : 停止時のトランジションの扱い

### 返値  
（なし）

### 解説  
指定トラックのアニメーション再生を停止します。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  
  
indexTrackに「-1」を設定すると、「全てのトラックのアニメーション再生を停止」します。  
  
flagJumpEndは、「true時はフレームを終端にジャンプさせる」「false時は停止時点フレームのまま」の動作となります（Ver.0.9.5までは、第3引数がスレーブをジャンプさせるかどうかの指定でしたが、仕様変更になりました）。  
アニメーションが「インスタンス」アニメーションや「エフェクト」アニメーションを持っている場合、それらのフレーム状況も追従します。  
> ※再生していたアニメーションが有限ループ指定の場合には、残りループ回数を考慮してジャンプします。無限ループ指定の場合には、ループ回数は考慮せず直近の再生区間終了フレームにジャンプします。  
  
flagEngageTransitionは、「トランジションを行っていた場合に、トランジションを終了（キャンセルではありません）させるか」の指定で、「true時はトランジションを終了させる」「false時はトランジションは続行する」の動作となります。  
トランジションを終了させた場合、（通常時でのトランジションが満了した時と同様に）スレーブトラックの再生状態がマスタトラックに移動し、マスタトラックの内容が破棄されます。  
ただし、スレーブトラックの再生フレームはトランジション終端にジャンプせず・本関数が実行されたフレームのまま、トランジションが終了することになります（この場合マスタトラックは、スレーブトラックの再生状態を引き継いで再生を続行します）。  
> ※[TrackTransition関数](#Function-Entity-TrackTransition)のindexTrackSlaveに-1を与えた状態が「トランジションを無効にした停止（キャンセル）」で、本関数のflagEngageTransitionにtrueを与えた場合が「トランジションを満了した停止（スキップ）」となります。  
  
本値の指定でフレームを終端にジャンプさせた場合、その区間中にあるユーザーデータは検知されません（区間中のユーザーデータのコールバックは行われません）。  
同様に、本関数でアニメーションを停止した場合、[トランジション終了とトラック再生完了のコールバック](#Variable-Entity-CallBackPlayEndTrack)および、[再生完了検知コールバック](#Variable-Entity-CallBackPlayEnd)は行われません。  
  
本関数で再生を停止した場合、停止した状態から再度再生復帰することはできません（そのような停止の場合、原則としてAnimationPauseを使用してください）。

<br />

----
<br />

<a name="Function-Entity-AnimationPause"></a>
## アニメーション再生の一時停止

### 関数（動的）  
````
bool AnimationPause(
        int indexTrack,
        bool flagSwitch
    )
````

### 引数  
- indexTrack : トラック番号
- flagSwitch : 一時停止状態  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定トラックのアニメーション再生を停止します。  
再生していないトラックに対して本関数を使用すると、falseを返します。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  
  
indexTrackに「-1」を設定すると、「全てのトラックのアニメーション再生を停止」します。  
その際の返値は「全ての（再生中）トラックへの設定に成功」した時にtrueを返します。  
  
flagSwitchは、「true時は一時停止」「false時は一時停止解除」の動作となります。  


<br />

----
<br />

<a name="Function-Entity-StatusGetPlay"></a>
## 再生状態を取得

### 関数（動的）  
````
bool StatusGetPlay(int indexTrack)
````

### 引数  
- indexTrack : トラック番号

### 返値  
true ... 再生状態  
false ... エラー / 停止状態

### 解説  
再生トラックがアニメーションを再生しているかを取得します。  
具体的には、AnimationPlayが行われた後に、アニメーションが終了するか・AnimationStopされるまでの間であるか……となります。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  
indexTrackに「-1」を指定すると、アニメーションオブジェクトそのものが再生状態にあるかを取得します。  
  
<br />

----
<br />

<a name="Function-Entity-StatusGetPause"></a>
## 一時停止状態を取得

### 関数（動的）  
````
bool StatusGetPause(int indexTrack)
````

### 引数  
- indexTrack : トラック番号

### 返値  
true ... 一時停止状態  
false ... エラー / 一時停止していない / 再生状態にない

### 解説  
再生トラックがアニメーションを（再生中かつ）一時停止状態であるかを取得します。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  
indexTrackに「-1」を指定すると、「全ての再生しているトラックが一時停止状態」である場合にtrueを返します（この状態をアニメーション全体が一時停止状態だと解釈します。トランジション中であっても全ての再生状態のトラックが一時停止であればアニメーション全体が一時停止と解釈します）。  

<br />

----
<br />

<a name="Function-CountGetTrack"></a>
## 再生トラック数の取得

### 関数（動的）  
````
int CountGetTrack(void)
````

### 引数  

### 返値  
トラック数  
-1 ... 失敗（エラー）

### 解説  
現在の再生トラック数を取得します。  
アニメーションの再生管理は再生トラックで行われるため、再生トラック数は同時に再生管理できるアニメーションの最大数とほぼ同義になります。  

<br />

----
<br />

<a name="Function-Entity-TrackReboot"></a>
## 再生トラック数の変更

### 関数（動的）  
````
bool TrackReboot(int count)
````

### 引数  
- count : トラック数

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
現在の再生トラック数を変更します。  
  
countに0以下の値を与えないでください（明確にトラック数を指定する必要があります）。  
もし、現在のトラック数とcountが同じなら、本関数は何も変更しません。  
  
また、変更前の再生管理情報なども持ち越されますが、トラック数が増減した場合は下記の動作特性があります。 
- トラックが増えた場合  
    増えた分のトラックは停止状態になっており、増えたトラックに割り当たっているパーツは存在しません。
- トラックが減った場合  
    減った分のトラックの情報は消失し（再生していたアニメーションの情報も消失します）、消失したトラックに接続されていたパーツは「どのトラックにも割り当たっていない状態（どの再生中アニメーションも反映しない）」になります。  
    ただし、消失したトラックに接続されていたパーツをそのまま未割当のままにすることは、アニメーションの最終結果が不安定になりがちですので、推奨しません（なるだけ速やかに再割当を行ってください）。  
  
また、トラックが増減する時は必ず「トラック及びそれに関連する情報群のワークエリアの再取得と状態以降の処理が発生する」ため、頻繁にトラック数の増減を行うことは推奨しません（そのような運用の有用性は非常に乏しいと思われる他、デメリットのみが現出することになるかと思われます）。  
> ※原則、「初期設置時などに必要十分なトラック数を確保する」ことを推奨します。  

<br />

----
<br />

<a name="Function-Entity-TrackConnectParts"></a>
## 再生トラックをパーツに接続

### 関数（動的）  
````
bool TrackConnectParts(
        int idParts,
        int indexTrack,
        bool flagInvolveChildren = false
    )
````

### 引数  
- idParts : パーツID
- indexTrack : トラック番号
- flagInvolveChildren : 子パーツの扱い

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定パーツに、指定トラックの再生アニメーションを反映するように設定します。  
この機能を使用することで、1つのアニメーションオブジェクトに対して、複数のアニメーションを合成して反映することができます。  
1つのパーツに指定することができる再生トラックは、常に1つになります（トラックトランジション中のみが例外）。  
  
idPartに「-1」を設定すると、全てのパーツに対してindexTrackを設定します（「idPart=0・flagChildParts=true」と同じ動作を行います）。  
パーツIDは、[IDGetParts関数](#Function-Entity-IDGetParts)で取得してください。  
  
indexTrackは「0 ～ CountGetTrack-1」の値である必要があります（0オリジンの番号です）。  
  
flagInvolveChildrenは、「true時はidPartsの子パーツにもindexTrackを設定」「false時はidPartsのみにindexTrackを設定」の動作となります。  
  
他のアニメーションから呼び出されているインスタンスアニメーション（子アニメーション）への設定を行った場合の正常動作は保証しません（仕様範囲外の運用です。親アニメーションのインスタンス「パーツ」までが正常動作保証範囲です）。  
無理をすればインスタンスアニメーションの各パーツへの設定を行うことは可能（許容するという意味ではなく、「（関数群を組み合わせれば）不可能ではない」という意味）ですが、インスタンスアニメーションは「親アニメーションから制御される」前提のものですので、その制御から外れたインスタンスアニメーションのパーツ群がどのような振る舞いをするかについては「不定」が仕様です（また、親のアニメーションからの制御も子アニメーションが複数トラックで親パーツ以外からも制御されることは、仕様範疇にしていません）。  

<br />

----
<br />

<a name="Function-TrackTransition"></a>
## トラックトランジション開始

### 関数（動的）  
````
bool TrackTransition(
        int indexTrack,
        int indexTrackSlave,
        float time,
        bool flagCancelPauseAfterTransition
    )
````

### 引数  
- indexTrack : トラック番号（マスタ）
- indexTrackSlave: トラック番号（スレーブ）
- time: 遷移時間
- flagCancelPauseAfterTransition: 遷移後の一時停止状態の扱い

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
トラックトランジション（アニメーションのクロスフェード）を開始します。  
  
indexTrack（マスタトラック）のアニメーションに対して、indexTrackSlave（スレーブトラック）のアニメーションを、時間経過に比例してブレンドしながら遷移（トランジション）します。  
移行はtime秒で終了し、移行後はスレーブでの再生状況はそのままマスタに移行し・スレーブは未再生状態になります（その時点で、直前までのマスタの再生状況は廃棄されます）。  
  
すでにトランジション状態にあるマスタトラックに対して「2つ目のスレーブトラックを指定（多重トランジション）」を行うことはできません（常にマスタとスレーブは一対一の関係である必要があります）。  
また、スレーブトラックに対して、別のトラックをスレーブに指定することもできません（多段トランジションも行うことはできません）。  
ただし、複数のトランジションを同時に実行することは可能です。  
> ※例えば、「1がマスタで2がスレーブ」のトランジションと・「3がマスタで0がスレーブ」のトランジションは同時に実行することは可能です。その場合には、表示状態としては「1のパーツに接続されているパーツが、1と2のトランジションを」「3のパーツに接続されているパーツが、3と0のトランジションを」反映することになります。  
  
加えて、「スレーブ側で指定したトラックは、いずれのパーツに対しても[TrackConnectParts関数](#Function-Entity-TrackConnectParts)で接続されていてはならない」ことが必須事項として挙げられます（そういった指定を行った場合の正常動作は保証しません。あくまでパーツ群はマスタトラックに接続してください）。  
  
indexTrackは移行前の（元）アニメーションで、indexTrackSlaveは移行後のアニメーションを再生するトラック番号です。  
indexTrackとindexTrackSlaveは、（後述のトランジションのキャンセルでない限り）「0 ～ CountGetTrack-1」の値である必要があります（0オリジンの番号です）。  
双方のトラックは、本関数の実行前（寸前で構いません）までに[AnimationPlay関数](#Function-Entity-AnimationPlay)でそれぞれのアニメーションが再生されている必要があります。  
マスタとスレーブ双方とも再生していても・一時停止していても構いません。  
> ※つまり、双方のトラックとも再生状態であれば「アニメーションが動きながらブレンド」しますし、双方のトラックとも一時停止していれば「マスタの一時停止したフレームからスレーブの先頭フレームへの補間」という動きになります（無論、どちらかが再生状態でどちらかが一時停止状態でも、相応のブレンドを行います）。  
  
ただし、最低でもスレーブトラックでアニメーションが再生状態（未再生でなく・かつ[AnimationStop状態](#Function-Entity-AnimationStop)でない。一時停止状態は問題ありません）にある必要があります。  
  
indexTrackSlaveに「-1」を指定すると、マスタトラックで実行されているトランジションを強制的に解除（キャンセル）します。  
キャンセルした場合、「トランジション自体がキャンセル」されますので、「スレーブの影響を一切受けない状態」になりますので注意してください（トランジションの影響を残したままキャンセルすることはできませんので、そういう挙動を望む場合はスレーブのトラックのアニメーションを一時停止か停止して後・トランジション終了を待つなりしてください。またトランジションを満了して終了させる場合[AnimationStop関数](#Function-Entity-AnimationStop)を使用してください）。  
indexTrackに「-1」を設定することができるのは、「全トラックのトランジションを解除する」場合のみで、その際にはindexTrackSlaveは必ず「-1」である必要があります。  
  
timeの単位は秒で、1.0で1秒を表します。  
このtimeは、トラックの再生速度（[AnimationPlay関数](#Function-Entity-AnimationPlay)などで与えたrateTime）の影響を受けません。  
  
トランジションは「必ずtimeで終了」し、その最中にマスタまたはスレーブのアニメーション再生が終了状態になっても、必ず遷移にはtime秒の時間を要します（その期間、アニメーションもトランジションも終了したことにはなりません。つまり、後述のトランジション終了のコールバックは、必ず本関数からtime後に起こることになります）。  
マスタとスレーブで再生されているアニメーションのブレンド率は、「本関数実行からの経過時間 / time」の値（0.0～1.0）になります。  
> ※トランジション中には、アニメーション全体の再生終了コールバック（FunctionPlayEnd）も働きません。再生終了コールバックは、全てのトラックでアニメーションが終了しており・全てのトランジションも終了している段階で発行されます。  

> ※「FunctionTimeElapse」を定義し・同デリゲート関数が、Time.deltaTimeと異なる時間経過を返している場合については、FunctionTimeElapseが返した値の累積がtimeになるまでの期間、トランジションが働きます。  
  
flagCancelPauseAfterTransitionは、大半の場合スレーブ側が一時停止状態にあった場合に有効な指定で「trueの場合、トランジションが終了した段階で、トラックの一時停止状態を解除」「falseの場合、トラックの一時停止状態を保持」します（つまりスレーブが一時停止していない状態では、どちらの設定でも挙動が変わらないことになります）。  
> ※単にトランジション終了時に一時停止解除のためだけにコールバックを受け取るのは面倒だろう……との目的で設置されています（逆に、動きながらブレンドしているアニメーションをトランジション終了時に一時停止するというシチュエーションについては、望まれる動きがアプリケーションの都合に左右される面が大きいと思われますため、コールバック同期で行うようにしてください）。  
  
トランジション終了のタイミングは、マスタトラックのFunctionPlayEndTrackに登録されている関数でコールバックを受けることができます（トラック再生終了コールバック受領関数と同じになりますが、トランジション終了の場合スレーブトラック情報なども渡されますので、明確にどちらかの判別がつきます）。  
  
トラックトランジションの対象は（SpriteStudio6上のアトリビュートで）「X/Y/Z座標」「X/Y/Z軸回転」「X/Yスケール（ローカルスケールは含みません）」のみです。  
それ以外のアトリビュートはトランジションの対象になりません。  
  
また、他のアニメーションから呼び出されているインスタンスアニメーション（子アニメーション）そのものは、トランジションの対象となりません（親のインスタンス「パーツ」までが正常動作保証範囲です）。  
通常の手段ではトランジションを子アニメーションに適用することはできませんが、そのような運用をした場合の動作は「不定」が仕様です（仕様外動作となります）。  

<br />

----
<br />

<a name="Function-Entity-IndexGetAnimation"></a>
## トラックで再生中のアニメーション番号の取得

### 関数（動的）  
````
int IndexGetAnimation(int indexTrack)
````

### 引数  
- indexTrack : トラック番号

### 返値  
トラックで再生しているアニメーション番号  
-1 ... エラー

### 解説  
指定トラックで再生しているアニメーション番号を取得します。  
再生していないトラックに対して本関数を使用すると、最近の再生アニメーション番号を返します。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  

<br />

----
<br />

<a name="Function-IndexGetTrack"></a>
## パーツに接続されているトラック番号の取得

### 関数（動的）  
````
int IndexGetTrack(int idParts)
````

### 引数  
- idParts : パーツ番号

### 返値  
パーツに接続されているトラック番号  
-1 ... エラー / 未接続

### 解説  
指定パーツに接続されている再生トラック番号を取得します。  
  
idPartsは[IDGetParts関数](#Function-Entity-IDGetParts)を使用して取得してください。

<br />

----
<br />

<a name="Function-Entity-IndexGetTrackSlave"></a>
## スレーブトラック番号の取得

### 関数（動的）  
````
int IndexGetTrackSlave(int indexTrack)
````

### 引数  
- indexTrack : トラック番号

### 返値  
スレーブトラック番号（0オリジン）  
-1 ... 失敗（エラー）・トランジション中ではない

### 解説  
トラックがトランジション中である場合に、スレーブトラックの番号を返します（つまりこの関数の返値が「-1」かどうかでトランジション状態であるかの判別もつきます）。  
indexTrackは「0 ～ CountGetTrack-1」の値である必要があります（0オリジンの番号です）。  
  
ただし、スレーブ側のトラックを指定して、マスタ側のトラック番号を取得することはできませんので、注意してください。  

<br />

----
<br />

<a name="Function-Entity-RateTimeSet"></a>
## 再生の速度変更

### 関数（動的）  
````
bool RateTimeSet(
        int indexTrack,
        float rateTime
    )
````

### 引数  
- indexTrack : トラック番号
- rateTime : 再生速度  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定トラックの再生アニメーションの再生速度を変更します。  
再生していないトラックに対して本関数を使用すると、falseを返します。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  
  
indexTrackに「-1」を設定すると、「全ての再生しているトラックのアニメーション再生速度を変更」します。  
  
再生速度をアプリケーションの都合で変更する方法には、下記の2つが存在します。  
1. 本関数を使用してトラックのアニメーション再生速度を変更する方法（[AnimationPlay](#Function-Entity-AnimationPlay)関数のrateTimeもこちらで作用しています）  
2. Update関数に与える時間を変更する方法

> ※この2つの方法はそれぞれ独立して動作させることが可能です。  
  
大きな違いは下記になります。  
- 1は、トラックで再生しているアニメーションに対して効果する  
- 2は、常に全てのトラックに対して効果する  
  
似た機能ではあるので、アプリケーションの実装を考慮して・設計と実装が混乱しないように留意してください。  

<br />

----
<br />

<a name="Function-Entity-RateTimeGet"></a>
## 再生の速度取得

### 関数（動的）  
````
float RateTimeGet(int indexTrack)
````

### 引数  
- indexTrack : トラック番号

### 返値  
現在の再生速度（1.0で等速）  
quiet_NaN ... エラー

### 解説  
指定トラックの現在の再生速度を取得します。  
再生していないトラックに対して本関数を使用すると、最近の再生速度を返します。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  

<br />

----
<br />

<a name="Function-PlayTimesGetRemain"></a>
## 残り再生（ループ）回数の取得

### 関数（動的）  
````
int PlayTimesGetRemain(int indexTrack)
````

### 引数  
- indexTrack : トラック番号

### 返値  
残りの再生回数  
0 ... 無限ループ（終らない）  
-1 ... エラー

### 解説  
指定トラックの残りの再生回数を取得します。  

1が「現在の再生区間」を指しますので、「残りのループ回数」は「本関数-1」になります。  
  
indexTrackは、0オリジンのトラック番号で、現状の最大数は[CountGetTrack関数](#Function-Entity-CountGetTrack)で取得可能です（ですので、トラック番号は「0 ～ CountGetTrack-1」の値をとります）。  

<br />

----
<br />

<a name="Function-Entity-CountGetParts"></a>
## パーツ数の取得

### 関数（動的）  
````
int CountGetParts()
````

### 引数  

### 返値  
パーツ数  
-1 ... 失敗（エラー）

### 解説  
アニメーションで使用されているパーツ数を取得します。  

<br />

----
<br />

<a name="Function-Entity-IDGetParts"></a>
## パーツIDの取得

### 関数（動的）  
````
int IDGetParts(const char* name)
````

### 引数  
- name : パーツ名 （文字エンコード: UTF-8）

### 返値  
パーツID  
-1 ... 失敗（エラー）

### 解説  
アニメーションで使用されているパーツを示すIDを取得します。  
アニメーションを制御する際でパーツを扱う場合、必ずこの値が必要になります。  
  
アニメーションのオブジェクト（シーン上の実体に限らず、その元になっているプレハブなど）が同一である限り、パーツ名とIDは静的に一対になっています（元のデータが再インポートなどで変わらない限り、名前に対応したパーツIDが変わることはありません）。  
そのため、使用する頻度が高いパーツの場合、目的のパーツIDをキャッシュ（最初に取得して、その値を保持）しておくことを推奨します。  
  
パーツIDは、「0 ～ [CountGetParts](#Function-Entity-CountGetParts)-1」の値をとります。  


<br />

----
<br />

<a name="Function-Entity-IDGetParts"></a>
## パーツ名の取得

### 関数（動的）  
````
const char* NameGetParts(int idParts)
````

### 引数  
- idParts : パーツID

### 返値  
パーツ名 （文字エンコード: UTF-8）  
nullptr ... 失敗（エラー）

### 解説  
指定IDのパーツの名前を取得します（[IDGetParts](#Function-Entity-IDGetParts)の逆関数です）。  

<br />

----
<br />

<a name="Function-Entity-HideSet"></a>
## パーツの強制非表示設定

### 関数（動的）  
````
bool HideSet(
        int idParts,
        bool flagSwitch,
        bool flagInvolveChildren=false
    )
````

### 引数  
- idParts : パーツID
- flagSwitch : 非表示状態
- flagInvolveChildren : 子パーツへの設定の扱い

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
パーツの強制的な非表示状態を設定します。  
本関数で非表示を設定すると、アニメーションのデータの如何を問わず、パーツが非表示になります。  
  
パーツIDは、[IDGetParts関数](#Function-Entity-IDGetParts)を使用して取得してください。  
  
idPartsに「-1」を指定すると、「アニメーションオブジェクト自体に非表示状態を設定」します。  
一見すると、「idPartsを0・flagInvolveChildrenをtrue」を指定した場合と同じように見えます（そして結果もほぼ同じになります）が、用途が明確に異なるので注意してください。  
※「パーツIDが0」は常に「Rootパーツ」で・全てのアニメーションパーツは「Rootパーツの子パーツ」なので、「idPartsを0・flagInvolveChildrenをtrue」は、すなわち「全てのパーツ」の指定になります。  
  
idPartsを-1にした場合は「アニメーション全体の非表示設定」となり、有効なidParts（0 ～ CountGetParts-1）での指定と別に働きます（優先度としては最上位なります）。  
一方「idPartsを0・flagInvolveChildrenをtrue」は「全てのパーツに非表示状態を設定」します。  
そのため、idPartsを「-1」に指定した設定を再設定するには（同様に）idPartsに「-1」を指定して再設定する必要があります（同様に、「idPartsを0・flagInvolveChildrenをtrue」の場合は、「idPartsを0・flagInvolveChildrenをtrue」か「（forループなどで）全てのパーツに対して」再設定を行う必要があります）。  
  
flagInvolveChildrenに「true」に指定すると、idPartsが示すパーツの子パーツに対しても、flagSwitchを設定します。  

flagSwitchは「trueで強制的に非表示」「falseでアニメーションデータでの指定に従う（表示）」動作になります。  

<br />

----
<br />

<a name="Function-FormGetColorLabel"></a>
## パーツのカラーラベル種別の取得

### 関数（動的）  
````
SpriteStudio6::Library::Data::Parts::Animation::ColorLabel::KindForm FormGetColorLabel(
        int idParts
    )
````

### 引数  
- idParts : パーツID

### 返値  
パーツに設定されているカラーラベルの種別  
-1 ... 失敗（エラー）

### 解説  
パーツに設定されているカラーラベルの種別を取得します。  
  
パーツIDは、[IDGetParts関数](#Function-IDGetParts)を使用して取得してください。  
  
取得できる種類はSpriteStudio6で設定できる内容と同じで、現在は下記になります（型はSpriteStudio6::Library::Data::Parts::Animation::ColorLabel::KindFormです）。
- NON : なし（カラーラベルが設定されていない）
- RED : レッド（赤）
- ORANGE : オレンジ（橙）
- YELLOW : イエロー（黄）
- GREEN : グリーン（緑）
- BLUE : ブルー（青）
- VIOLET : ヴァイオレット（菫）
- GRAY : グレー（灰）
- CUSTOM : カスタム（任意）
  
また、SpriteStudio6上で、「カスタム色」設定で定型色と同じ成分を設定した（例えば「レッド」のRGBと同じ値）を設定した場合、本関数で取得される値は「CUSTOM」になります。  
  
設定された色の実際の色成分を取得したい場合、[ColorGetColorLabel関数]((#Function-Entity-ColorGetColorLabel))を使用してください。

<br />

----
<br />

<a name="Function-ColorGetColorLabel"></a>
## パーツのカラーラベル色の取得

### 関数（動的）  
````
bool ColorGetColorLabel(
        SpriteStudio6::CPU::Color* color,
        int idParts
    )
````

### 引数  
- color : 色の格納先  
- idParts : パーツID

### 返値  
true ... 成功  
false ... 失敗（エラー）

*color : パーツに設定されているカラーラベルの実際の色成分  

### 解説  
パーツに設定されているカラーラベルの実際の色成分を取得します。  
  
パーツIDは、[IDGetParts関数](#Function-Entity_IDGetParts)を使用して取得してください。  
  
SpriteStudio6で設定したパーツのカラーラベルの設定方法（標準カラー群・カスタム）に関わらず、実際の色を取得できます（主にカスタム色での設定時の色を取得する目的で使用します）。  
  
パーツカラーが指定されていない（FormGetColorLabelがNONを返す）パーツに対して本関数を使用した場合、本関数はfalseを返します。

SpriteStudio6ではカラーラベルの不透明度（A）成分を指定することはできませんが、本関数は色が設定されている場合に不透明度成分を常に1.0fとした色を返します。  

<br />

----
<br />

<a name="Function-Entity-FlipSetParts"></a>
## パーツの追加反転状態の設定

### 関数（動的）  
````
bool FlipSetParts(
        int idParts,
        bool flagFlipX,
        bool flagFlipY,
        bool flagFlipImageX,
        bool flagFlipImageY,
        bool flagInvolveChildren=false
    )
````

### 引数  
- idParts : パーツID  
- flagFlipX  
    true == 描画パーツそのものを横方向反転  
    false == 描画パーツそのものを横方向反転しない  
- flagFlipY  
    true == 描画パーツそのものを縦方向反転  
    false == 描画パーツそのものを縦方向反転しない  
- flagFlipImageX  
    true == 描画パーツの中のセル画像を横方向反転
    false == 描画パーツの中のセル画像を横方向反転しない
- flagFlipImageY  
    true == 描画パーツの中のセル画像を縦方向反転  
    false == 描画パーツの中のセル画像を縦方向反転しない  
- flagInvolveChildren  
    true == 指定パーツの子パーツにも設定
    false == 指定パーツのみに設定
    省略時: false

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定パーツの追加反転表示状態を設定します。  
本設定は再生中のアニメーションに、追加で描画パーツの反転状態に影響を与えます（アニメーションデータ状態に対する上書ではありません）。  
  
それぞれがSpriteStudio6の各アトリビュートに対応しています。  
- flagFlipX: 左右反転  
- flagFlipY: 上下反転  
- flagFlipImageX: イメージ左右反転  
- flagFlipImageY: イメージ上下反転  

本関数は、「通常」「マスク」のどちらかのパーツにのみ使用可能です（非描画パーツ及び「メッシュ」「インスタンス」「エフェクト」パーツには使用できません）。  
  
idPartsが-1の時、flagInvolveChildrenは無視されます。  

<br />

----
<br />

<a name="Function-Entity-FlipGetParts"></a>
## パーツの追加反転状態の取得

### 関数（動的）  
````
bool FlipGetParts(
        bool* flagFlipX,
        bool* flagFlipY,
        bool* flagFlipImageX,
        bool* flagFlipImageY,
        int idParts
    )
````

### 引数  
- flagFlipX : 描画パーツそのものを横方向反転状態の格納先  
- flagFlipY : 描画パーツそのものを縦方向反転状態の格納先  
- flagFlipImageX : 描画パーツの中のセル画像を横方向反転状態の格納先  
- flagFlipImageY : 描画パーツの中のセル画像を縦方向反転状態の格納先  
- idParts : パーツID  

### 返値  
true ... 成功  
false ... 失敗（エラー）

- *flagFlipX : 描画パーツそのものを横方向反転状態  
- *flagFlipY : 描画パーツそのものを縦方向反転状態  
- *flagFlipImageX : 描画パーツの中のセル画像を横方向反転状態  
- *flagFlipImageY : 描画パーツの中のセル画像を縦方向反転状態  

### 解説  
指定パーツの追加反転表示状態を取得します。  
本関数はは再生中のアニメーションに対して、追加で与えている反転状態を取得するものですので、アニメーションデータそのものの反転状態・実際に表示されている反転状態を取得する役割ではありません。

本関数は、「通常」「マスク」のどちらかのパーツにのみ使用可能です（非描画パーツ及び「メッシュ」「インスタンス」「エフェクト」パーツには使用できません）。

<br />

----
<br />

<a name="Function-Entity-EntityGetParentHighest"></a>
## 最親エンティティを取得

### 関数（動的）  
````
SpriteStudio6::Entity* EntityGetParentHighest(void)
````

### 引数  

### 返値  
最親のエンティティ  
nullptr ... 呼出元が最親・失敗（エラー）

### 解説  

エンティティが所属する最親エンティティを取得します。  
> ※呼出元が最親エンティティである場合にthisを返さないのは、EntityEffectからも本関数を呼び出せるため、（Rootを返すことで）キャストミスが起こることを避けるためです。

<br />

----
<br />

<a name="Function-Entity-CountGetCellMap"></a>
## セルマップ数の取得

### 関数（動的）  
````
int CountGetCellMap(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse : 現在使用中のセルマップテーブルか？

### 返値  
セルマップテーブルに内包されているセルマップ数  
-1 ... 失敗（エラー）

### 解説  
アニメーションに割り当たっているセルマップテーブル（セルマップ情報の配列）に内包されているセルマップ数（セルマップテーブルの配列長）を取得します。  
> ※現在flagInUseについては、機能していません（後にアニメーションが使用するセルマップの情報の動的置換機能を実装した時に効果するようになります）、現在は常にfalse指定と同じ挙動をします。

<br />

----
<br />

<a name="Function-Entity-IndexGetCellMap"></a>
## セルマップ番号の取得

### 関数（動的）  
````
int IndexGetCellMap(
        const char* name,
        bool flagInUse=true
    )
````

### 引数  
- name : セルマップ名 （文字エンコード: UTF-8）
- flagInUse : 現在使用中のセルマップテーブルか？

### 返値  
指定セルマップ名のセルマップ番号  
-1 ... 発見できず（エラー）

### 解説  
アニメーションに割り当たっているセルマップテーブル（セルマップ情報の配列）に内包されているセルマップから、指定の名称を持ったセルマップの番号（インデックス）を取得します。  
> ※現在flagInUseについては、機能していません（後にアニメーションが使用するセルマップの情報の動的置換機能を実装した時に効果するようになります）、現在は常にfalse指定と同じ挙動をします。

<br />

----
<br />

<a name="Function-Entity-NameGetCellMap"></a>
## セルマップ番号から名前を取得

### 関数（動的）  
````
const char* NameGetCellMap(
        int indexCellMap,
        bool flagInUse=true
    )
````

### 引数  
- indexCellMap : セルマップ番号
- flagInUse : 現在使用中のセルマップテーブルか？

### 返値  
指定セルマップのセルマップ名（文字エンコード: UTF-8）  
nullptr ... 失敗（エラー）

### 解説  
セルマップ番号からセルマップ名を返します（[IndexGetCellMap](#Function-Entity-IndexGetCellMap)の逆関数です）。  
> ※現在flagInUseについては、機能していません（後にアニメーションが使用するセルマップの情報の動的置換機能を実装した時に効果するようになります）、現在は常にfalse指定と同じ挙動をします。

<br />

----
<br />

<a name="Function-Entity-DataGetCellMap"></a>
## セルマップ情報の取得

### 関数（動的）  
````
const SpriteStudio6::Library::Data::CellMap::Body* DataGetCellMap(
        SpriteStudio6::Library::Data::CellMap::Body* dataCellMap,
        int indexCellMap,
        bool flagInUse=true
    )
````

### 引数  
- dataCellMap : セルマップ情報格納先
- indexCellMap : セルマップ番号

### 返値  
セルマップ情報（※dataCellMapと同値です）  
nullptr ... 失敗（エラー）  
  
- *dataCellMap : セルマップ情報  

### 解説  
セルマップの情報を扱うための情報をcellMapに格納します。  
indexCellMapは必ず、「0 ～ (CountGetCellMap()-1)」の値である必要があります。  
> ※現在flagInUseについては、機能していません（後にアニメーションが使用するセルマップの情報の動的置換機能を実装した時に効果するようになります）、現在は常にfalse指定と同じ挙動をします。

<br />

----
<br />

<a name="Function-Entity-DataSetCellMap"></a>
## セルマップ情報の設定  

### 関数（動的）  
````
bool DataSetCellMap(
        int indexCellMap,
        SpriteStudio6::Library::Data::CellMap::Body& dataCellMap
    )
````

### 引数  
- indexCellMap : セルマップ番号  
- dataCellMap : セルマップ情報  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定番号のセルマップ（スロット）にセルマップデータを設定します。  
本関数を実行することでアニメーションで使用しているセルマップデータを変更することができます。  
> ※セルマップで使用しているテクスチャまで変更する場合は、別途TextureSet関数も使用する必要があります。

本関数で設定したセルマップの変更は、設定されているプロジェクト（元データ）にまで変更が及ぶことはありません（つまり、変更が適用されるのは、実行したEntityのみに限られます）。  

> ※本関数は現在機能しません（常にfalseを返します）。予約関数です。「～CellMap」（セルマップ関連の）関数で、引数の「flagInUse」が効果していないものについては、本関数の処理を実装した時に同時に効果するようになります。  

<br />

----
<br />

<a name="Function-Entity-CountGetCell"></a>
## セル数の取得  

### 関数（動的）  
````
int CountGetCell(
        int indexCellMap,
        bool flagInUse=true
    )
````

### 引数  
- indexCellMap : セルマップ番号  

### 返値  
セルマップが持っているセル数
-1 ... 失敗（エラー）

### 解説  
現在設定されているセルマップデータの指定セルマップに格納されているセル数を取得します。  

> ※現在flagInUseについては、機能していません（後にアニメーションが使用するセルマップの情報の動的置換機能を実装した時に効果するようになります）、現在は常にfalse指定と同じ挙動をします。

<br />

----
<br />

<a name="Function-Entity-IndexGetCell"></a>
## セルのインデックス取得

※本関数は、2021年2/17以前は「IndexGetCellMap」関数でした（関数名の間違い）。

### 関数（動的）  
````
int IndexGetCell(
        SpriteStudio6::Library::Data::CellMap::Body& dataCellMap,
        const char* nameCell
    );
````

### 引数  
- dataCellMap : セルマップ情報  
- nameCellMap : セル名（文字エンコード: UTF-8）  

### 返値  
セルのインデックス
-1 ... 発見できず・失敗（エラー）

### 解説  
dataCellMap中に格納されているセルから指定名のセルを検索し、番号を返します。  

<br />

----
<br />

<a name="Function-Entity-DataGetCell"></a>
## セル情報の取得

### 関数（動的）  
````
const SpriteStudio6::Library::Data::CellMap::Cell* DataGetCell(
        SpriteStudio6::Library::Data::CellMap::Cell* dataCell,
        SpriteStudio6::Library::Data::CellMap::Body& dataCellMap,
        int indexCell
    )
````

### 引数  
- dataCell : セルマップ情報の格納先  
- dataCellMap : セルマップ情報  
- indexCell : セル番号

### 返値  
セル情報（※dataCellと同値です）
nullptr ... 失敗（エラー）  
  
- *dataCell : セル情報  

### 解説  
dataCellMap中に格納されているセルの情報群を取得するための情報をdataCellに格納します。  
indexは必ず、「0 ～ ([CountGetCellMap](#Function-Entity-CountGetCellMap)()-1)」の値である必要があります。  

<br />

----
<br />

<a name="Function-Entity-CellChangeParts"></a>
## パーツで描画使用中のセルを変更

### 関数（動的）  
````
const SpriteStudio6::Library::Data::CellMap::Cell* DataGetCell(
        SpriteStudio6::Library::Data::CellMap::Cell* dataCell,
        SpriteStudio6::Library::Data::CellMap::Body& dataCellMap,
        int indexCell
    )
````

### 引数  
- idParts : パーツID  
- indexCellMap : セルマップ番号  
    -1 == アニメーションデータでの参照セルに戻す  
- indexCell : セルマップ内）セル番号
- ignoreAttribute : 変更有効期間  
    SpriteStudio6::Library::KindIgnoreAttribute::NON == 次に更新されるまで  
    SpriteStudio6::Library::KindIgnoreAttribute::NOW_ANIMATION == 現在のアニメーションが変更されるまで  
    SpriteStudio6::Library::KindIgnoreAttribute::PERMANENT == 恒久的  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
現在再生中のアニメーションでパーツが描画に使用しているセルを強制変更します。  
  
ignoreAttributeがNONの場合、本関数実行直後から最初にパーツのアニメーションデータ上で参照セルが更新されると、本関数での設定はアニメーションデータで上書きされます。  
PERMANENTの場合、アニメーションを変更しても本関数での指定が持ち越されますが、本クラスをShutDownしたり・PackSetしたりした場合には、解除されます。  
本関数を実行した場合、その前に本関数を実行した時に指定したignoreAttributeの値に関わらず、状態を上書きできます。  
  
本関数でのセル変更を元に戻す（アニメーションデータでの参照セルを適用する）には、indexCellMapに-1を指定してください。  

<br />

----
<br />

<a name="Function-Entity-AdditionalColorCreate"></a>
## 動的パーツカラーパラメータの生成

### 関数（動的）  
````
SpriteStudio6::Library::Control::AdditionalColor* AdditionalColorCreate(
        bool flagInvolveChildren=true
    )
````

### 引数  
- flagInvolveChildren :  
    true == 子エンティティ群も同じパラメータを使用する  
    false == 本パラメータで操作できるのは本エンティティのみ  
    省略時: true  

### 返値  
動的パーツカラーのポインタ  
nullptr ... 失敗（エラー）  

### 解説  
動的パーツカラーのバッファを作成して、そのポインタを返します。  
原則として、動的パーツカラーは、各アニメーションエンティティ毎に1つのみ持つことが可能で・エンティティの種類によって挙動が若干異なります（ただし、本関数のflagInvolveChildrenにtrueを与えた場合、子エンティティ群とパラメータを共有するような設定を行います）。  

- Entityクラス（アニメーション）  
    アニメーションが持つすべてのパーツに本値がパーツカラーとして適用されます。
    アニメーションデータの「パーツカラー」を持っているパーツの場合には、そのデータへの上書き（差し替え）で適用されます。
    データと本値が同時に効果するわけではありませんので、注意してください。

- EntityEffectクラス（エフェクト）  
    エフェクトが発生させている全てのパーティクルに本値が乗算適用されます（つまり、「なし」か「乗算」しか有効ではありません）。
    また、色の設定は頂点毎には行えず・SetOverallのみでの設定になります（SetVertexで設定した場合、左上の色が適用されます）。
    > ※本機能については、現状非対応です。  

<br />

動的パーツカラーが必要なくなった場合、AdditionalColorReleaseでパラメータを解放してください。  
一時的に使用しない場合はAdditionalColorReleaseではなく、本パラメータの合成方法にNONを与えて設定することで一時的に動的パーツカラーの効果を無効にできます。  

動的パーツカラーを使い続ける限り、本関数が返すパラメータは静的に確保されており、ポインタが変わることはありません。

本関数は複数回アクセスしても、（作成済かつ解放されていなければ）同じパラメータ（ポインタ）を返します。  

<br />

----
<br />

<a name="Function-Entity-AdditionalColorRelease"></a>
## 動的パーツカラーパラメータの生成

### 関数（動的）  
````
void AdditionalColorRelease(void)
````

### 引数  

### 返値  

### 解説  
AddtionalColorCreateで取得したパラメータを解放（破棄）します。  
子エンティティ群で同じパラメータを共用しているものも同時に解放します。  
必ず、AdditionalColorCreateを行ったエンティティから行ってください（エンティティが異なる場合、メモリの解放ミスを起こしますので、最悪例外やハングアップなどの障害が出る可能性があります）。  

AdditionalColorCreateで最初に作成したパラメータは、最終的に本関数で解放しないと、メモリリークを起こしますので注意してください。  
> ※解放タイミングについては、原則的にPackSet(nullptr)の前です。ただし、AdditionalColorCreate(true)で取得した場合には、最親エンティティのShutDown()前に廃棄されていれば問題ありません。

<br />

----
<br />

<a name="Function-Entity-RefreshCancelTransform"></a>
## TRSリフレッシュのキャンセル

### 関数（動的）  
````
bool RefreshCancelTransform(
        int idParts,
        bool flagPosition,
        bool flagRotation,
        bool flagScaling
    )
````

### 引数  
- idParts : パーツID  
    -1 == 全パーツ対象  
- flagPosition :    
    true == 「X/Y/Z座標」のリフレッシュを行わない  
    false == 通常動作（リフレッシュを行う）  
- flagRotation  
    true == 「X/Y/Z軸回転」のリフレッシュを行わない  
    false == 通常動作（リフレッシュを行う）  
- flagScaling  
    true == 「X/Yスケール」のリフレッシュを行わない  
    false == 通常動作（リフレッシュを行う）  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定パーツのアニメーションが変更された場合などに起こる、下記のアトリビュートのリフレッシュを抑制する設定を行います。  
- X/Y/Z座標  
- X/Y/Z軸回転  
- X/Yスケール  

これらのリフレッシュ動作はアニメーションを安定動作させるために必要な処理になっています。  
ただし、アニメーションの再生状態によっては、それらのリフレッシュが邪魔になる場合があります。  
そういった場合に使用する機能であり、かなり特殊な運用である場合が大半ではあります。
> ※現在対応を検討中ではありますが、「例えば外部から各パーツのTRSなどを設定できる」と言った機能が実装された場合に、その外部からの設定値とアニメーションデータとの挙動の帳尻を合わせるためなどに使用します。  

<br />

----
<br />

<a name="Function-Entity-InstanceGet"></a>
## インスタンスパーツの持つ子エンティティを取得

### 関数（動的）  
````
SpriteStudio6::Entity* InstanceGet(
        int idParts
    )
````

### 引数  
- idParts : パーツID  

### 返値  
インスタンスパーツの持つ子エンティティ  
nullptr ... エンティティを持っていない（もしくは失敗）  

### 解説  
インスタンスパーツが持っている子エンティティの制御クラス（SpriteStudio6::Entity）のポインタを取得します。  
  
本関数がnullptrを返す場合、下記の主な理由が考えられます。  
- 指定パーツがインスタンスパーツでない  
- 子エンティティが作成されていない（データが不正）  
- 本クラスがBootUpとPackSetされていない  

<br />

----
<br />

<a name="Function-Entity-InstanceGet"></a>
## インスタンスパーツが持つ子エンティティを変更

### 関数（動的）  
````
bool InstanceChange(
        int idParts,
        SpriteStudio6::Project* project,
        const char* namePack
    )

bool InstanceChange(
        int idParts,
        SpriteStudio6::Project* project,
        int indexPack
    )
````

### 引数  
- idParts : パーツID  
- project : 設定するプロジェクト  
    nullptr == 現在設定されているプロジェクトと同じ  
- namePack : 設定するアニメーションパック名（文字エンコード: UTF-8）  
- indexPack : 設定するアニメーションパック番号  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
インスタンスパーツが制御下に置いている子エンティティに対して再生を割り当てるアニメーションパックを変更します。  
名称での設定版（第3引数がconst char*のもの）とインデックスでの設定版（第3引数がintのもの）がありますが、指定する値が異なるだけで、機能自体は同じです。  

本関数を使用する場合、本関数の後に[AnimationChangeInstance](#Function-Entity-InstanceGet)関数を使用する必要があります（本関数が使用された直後だと無条件に0番のアニメーションが割当されています）。  

本関数は、内部的に使用している様々なワークエリア（特に描画データ用バッファ）などを再構成するため、非常に重い処理であることに注意してください。  

また、差し替える子アニメーションパックは（AnimationChangeInstanceで設定するアニメーションも含めて）指定インスタンスパーツが指定している再生状態を満たすデータでなくてはなりません（本関数ではそれらの差替先のアニメーションパックのデータ内容の妥当性は判定しません）。  

<br />

----
<br />

<a name="Function-Entity-AnimationChangeInstance"></a>
## インスタンスパーツの持つ子エンティティに設定するアニメーションを指定

### 関数（動的）  
````
bool AnimationChangeInstance(
        int idParts,
        const char* nameAnimation,
        SpriteStudio6::Library::KindIgnoreAttribute::Kind ignoreAttribute,
        bool flagStartImmediate=false,
        int timesPlay=1,
        float rateTime=1.0f,
        SpriteStudio6::Library::KindStylePlay::Kind style=SpriteStudio6::Library::KindStylePlay::NORMAL,
        const char* labelRangeStart=nullptr,
        int frameRangeOffsetStart=0,
        const char* labelRangeEnd=nullptr,
        int frameRangeOffsetEnd=0
    )

bool AnimationChangeInstance(
        int idParts,
        int indexAnimation,
        SpriteStudio6::Library::KindIgnoreAttribute::Kind ignoreAttribute,
        bool flagStartImmediate=false,
        int timesPlay=1,
        float rateTime=1.0f,
        SpriteStudio6::Library::KindStylePlay::Kind style=SpriteStudio6::Library::KindStylePlay::NORMAL,
        const char* labelRangeStart=nullptr,
        int frameRangeOffsetStart=0,
        const char* labelRangeEnd=nullptr,
        int frameRangeOffsetEnd=0
    )
````

### 引数  
- idParts : パーツID  
- nameAnimation : アニメーション名 （文字エンコード: UTF-8）  
- indexAnimation : アニメーションのインデックス  
- ignoreAttribute :   
    NON == アニメーションデータ上で次の「インスタンス」キーが出現したら再生開始  
    NOW_ANIMATION == 新しいアニメーションが変更されるまで変更が有効  
    PERMANENT == 本クラスがShutDownされるまで有効  
- flagStartImmediate :   
    true == アニメーションを即時再生開始  
    false == 次の「インスタンス」キーが検知された時点から再生開始  
- timesPlay :   
    0 == 無限ループ  
    1 == ループしない（1回再生）  
    2 <= 指定回数再生  
    省略時: 1  
- rateTime : 再生速度（経過時間倍率）  
    負数を与えると逆再生します。  
    省略時: 1.0f  
- style : 再生方向  
    Library::KindStylePlay::NOMAL == 通常再生  
    Library::KindStylePlay::PINGPONG == ピンポン再生  
    省略時: Library::KindStylePlay::NORMAL  
- labelRangeStart : 再生区間開始位置ラベル名  
    nullptr・空文字列・"_start" == アニメーションの先頭（_startはSS6の予約ラベル名）  
    省略時: nullptr  
    ※空文字の指定にはSpriteStudio6::TextEmptyを使用してください。  
- frameRangeOffsetStart : 再生区間開始ラベルからのオフセットフレーム値  
    ※実際の再生区間開始フレームはlabelRangeStart+frameRangeOffsetStartになります。  
    省略時: 0  
- labelRangeEnd : 再生区間終了位置ラベル名  
    nullptr・空文字列・"_end" == アニメーションの終端（_endはSS6の予約ラベル名）  
    省略時: nullptr  
    ※空文字の指定にはSpriteStudio6::TextEmptyを使用してください。  
- frameRangeOffsetEnd : 再生区間終了ラベルからのオフセットフレーム値  
    ※実際の再生区間終端フレームはlabelRangeEnd+frameRangeOffsetEndになります。
    省略時: 0

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定されたインスタンスパーツが制御下に置いている子エンティティを変更します。  
名称での設定版（第2引数がconst char*のもの）とインデックスでの設定版（第2引数がintのもの）がありますが、指定する値が異なるだけで、機能自体は同じです。  

子エンティティのアニメーションを変更するには、子エンティティのAnimationPlayを直接実行しないで、本関数を使用してください。  
> ※直接実行すると、親エンティティ側の持つ情報との不整合が起き、正常な実行結果が得られません。

原則として、殆どの引数はAnimationPlayと同じ内容になりますが、「前回と同じ再生状態（再生パラメータを変更しない）」の指定がないことに注意してください。  
> ※ignoreAttributeのみを変更する場合が例外となりますが、その場合timesPlay以降の引数は省略記載をすることを推奨します。  

nameAttributeが設定されている場合、flagStartImmediateとの関係は下記になります。  
- flagStartImmediate == true  
    子エンティティ（インスタンス）のアニメーションがすぐに再生されます。  
    この場合、SpriteStudio6の「インスタンス」キーの「独立再生」	がtrue（チェックされている）の時と同じ動作をします。  

- flagStartImmediate == false  
    子エンティティのアニメーションは、アニメーションデータ上で「インスタンス」キーが発見された時に、キーの指定に従って再生を開始します。  
    この場合に、timesPlay以降の引数は無視され・アニメーションのキーの内容を採用します（ので、flagStartImmediateがfalseの時には、timesPlay以降は省略記載してください）。

<br />

----
<br />

<a name="Function-Entity-InstanceGet"></a>
## エフェクトパーツの持つ子エンティティを取得

### 関数（動的）  
````
SpriteStudio6::EntityEffect* EffectGet(
        int idParts
    )
````

### 引数  
- idParts : パーツID  

### 返値  
エフェクトパーツの持つ子エンティティ  
nullptr ... エンティティを持っていない（もしくは失敗）  

### 解説  
エフェクトパーツが持っている子エンティティの制御クラス（SpriteStudio6::EntityEffect）のポインタを取得します。  
  
本関数がnullptrを返す場合、下記の主な理由が考えられます。  
- 指定パーツがエフェクトスパーツでない  
- 子エンティティが作成されていない（データが不正）  
- 本クラスがBootUpとDataSetされていない  

<br />

----
<br />

<a name="Variable-Entity-CallBackPlayEnd"></a>
## 再生終了検知

### 変数（動的）  
````
SpriteStudio6::Library::Control::CallBack<TypeFunctionPlayEnd> CallBackPlayEnd
````

### 定義関数型
````
void (*TypeFunctionPlayEnd)(
        SpriteStudio6::Entity& entity, 
        void* pointer
    );
````

### 定義関数引数  
- entity : 呼出元のエンティティ  
- pointer : コールバック設定時に設定した任意ポインタ  

### 定義関数返値  

### 解説  
アニメーションオブジェクト自体が再生終了した時に発行されるコールバックの受領関数を設定します。  
設定には「CallBackPlayEnd.Set」関数を使用し、第1引数にコールバック受領関数ポインタ、第2引数に任意ポインタ（本ポインタはSS6PCppは関知しません）を設定します。  
第1引数にnullptr設定するとコールバックは発行されません。  
  
アニメーションの終了の条件は下記の条件が全て成立したタイミングになります。  
- 単数ないしは複数の再生トラックでアニメーションを再生している状態（何も再生していないアニメーションオブジェクトは終了検知の対象にはなりません）
- 全ての再生トラックの再生が終了した
- 全てのトランジションが終了した（ないしはトランジション未使用である）
  
本コールバックは、[Update](#Function-Entity-Update)関数の処理中のタイミングで発生します。  
アニメーション処理内のコールバックの詳細タイミングについては、[こちらを参照してください](#Cycle-Entity-CallBack)。  
    
原則、本コールバックはアニメーションの1処理サイクル分の処理が終了したタイミングで発生しますので、[トラックの再生終了検知](#Variable-Eitity-FunctionPlayEndTrack)やユーザーデータ検知のコールバックに比べて、いくらかは呼出元の再生状態に影響を与える処理を行っても大丈夫です。  
ただ、あまり他のオブジェクトなどへの更新状態に影響のある処理をするべきではないと考えます（各更新タイミングや順序などの関係が複雑になりすぎ、処理サイクルのずれでの想定外動作などの原因になります）。  
できるだけ簡素な処理（次の定常処理のオブジェクト更新時などで処理をする内容を設定する）だけに留めることを推奨します。  
  
<br />

----
<br />

<a name="Variable-Entity-CallBackPlayEndTrack"></a>
## トラック再生終了検知

### 変数（動的）  
````
Library::Control::CallBack<TypeFunctionControlEndTrackPlay> CallBackPlayEndTrack[]

※「FunctionPlayEndTrack[トラック番号] 」でのアクセスです。
　「FunctionPlayEndTrack」は配列へのポインタなので変更しないでください（正常動作の保証をしません）。
````

### 定義関数型
````
void (*TypeFunctionControlEndTrackPlay)(
       SpriteStudio6::Entity& entity,
       void* pointer,
       int indexTrackPlay,
       int indexTrackSlave,
       int indexAnimation,
       int indexAnimationSlave
    )
````

### 定義関数引数  
- entity : 呼出元のエンティティ
- pointer : コールバック設定時に設定した任意ポインタ  
- indexTrackPlay : マスタトラック番号
- indexTrackSlave : スレーブトラック番号
- indexAnimation : マスタトラックの再生アニメーション番号
- indexAnimationSlave : スレーブトラックの再生アニメーション番号

### 定義関数返値  
（なし）

### 解説  
トラックの再生が終了した時に発行されるコールバックの受領関数（デリゲート）を設定します。  
[（トラック）トランジション](#Function-Entity-TrackTransition)の終了時にもこの関数が呼び出されます。  
設定には「CallBackPlayEndTrack[n].Set」関数を使用し、第1引数にコールバック受領関数ポインタ、第2引数に任意ポインタ（本ポインタはSS6PCppは関知しません）を設定します。  
  
アニメーション処理内のコールバックの詳細タイミングについては、[こちらを参照してください](#Cycle-Entity-CallBack)。  
  
コールバック受領関数のindexTrackSlaveとindexAnimationSlaveは、トラックトランジション終了時のコールバック時にのみ有効な値（0以上の値）が入ってきます。  
> ※indexTrackSlaveが0以上時には、常にトラックトランジション終了のコールバックだと判定してください。  
  
通常のトラック再生終了時のコールバックでは、（[「再生終了検知」コールバック](#Variable-FunctionPlayEnd)のように）トランジションの終了を待つことは行いません。  
> ※トランジション中でも、そのトラックのアニメーションが再生停止した時点を取得することができます。  
  
原則、本コールバックはアニメーションの1処理サイクル分の処理が終了したタイミングで発生しますが、特に後続のトラックの再生終了コールバックやアニメーション再生終了コールバックなどの処理が残っていますので、特に他のトラック等に対する再生状態に影響を与える処理を行わないことを推奨します。  
できるだけ簡素な処理（次のUpdateなどで処理をする内容を設定する）だけに留めることを推奨します。  

<br />

----
<br />

<a name="Variable-Entity-CallBackUserData"></a>
## ユーザーデータ検知

### 変数（動的）  
````
SpriteStudio6::Library::Control::CallBack<TypeFunctionUserData> CallBackUserData
````

### 定義関数型
````
void (*TypeFunctionUserData)(
        SpriteStudio6::Entity& entity,
        void* pointer,
        const char* nameParts,
        int idParts,
        int indexAnimation,
        int frameDecode,
        int frameKeyData,
        const SpriteStudio6::Library::Data::Animation::Attribute::UserData& userData,
        bool flagWayBack
    )
````

### 定義関数引数  
- entity : 呼出元のエンティティ
- pointer : コールバック設定時に設定した任意ポインタ  
- nameParts : 検知されたパーツ名 （文字エンコード: UTF-8）  
- indexParts : 検知されたパーツID（namePartsのパーツID）
- indexAnimation : 再生アニメーション番号
- frameDecode : デコードした時の再生フレーム
- frameKeyData : ユーザーデータが定義されているフレーム
- userData : ユーザーデータ
- flagWayBack : 往復再生時の往路・復路の種別

### 定義関数返値  
（なし）

### 解説  
パーツのユーザーデータを検知した時に発行されるコールバックの受領関数を設定します。  
設定には「CallBackUserData.Set」関数を使用し、第1引数にコールバック受領関数ポインタ、第2引数に任意ポインタ（本ポインタはSS6PCppは関知しません）を設定します。  
第1引数にnullptr設定するとコールバックは発行されません。  
  
本コールバックは、MonoBehaviour.LateUpdateのタイミングで発生します。  
本コールバックは、インスタンスアニメーション内のユーザーデータはコールバックしません（子アニメーションはユーザーデータの検知処理が行われません。子アニメーションの本コールバックを設定しても、検知処理自体がスキップされますので実効しません）。  
アニメーション処理内のコールバックの詳細タイミングについては、[こちらを参照してください](#Cycle-Entity-CallBack)。  
  
原則、**本コールバックはアニメーションのパーツ更新処理の途中で発生しますので、再生状態に影響を与える処理を行わないでください**。  
できるだけ簡素な処理（次のUpdateなどで処理をする内容を設定する）だけに留めてください。  
  
本コールバック受領関数のuserDataからは、下記の内容を取得可能です。  
- userData.Number : ユーザーデータに格納されている数値をuintで取得  
    事前にIsNumber()がtrueであることで存在を確認することを推奨します。  
- userData.NumberInt : ユーザーデータに格納されている数値をintで取得  
    事前にuserData.IsNumber()がtrueであることで存在を確認することを推奨します。  
- userData.Rectangle : ユーザーデータに格納されている矩形情報をSpriteStudio6::CPU::Rectで取得  
    事前にuserData.IsRectangle()がtrueであることで存在を確認することを推奨します。  
- userData.Coordinate : ユーザーデータに格納されている座標情報をSpriteStudio6::CPU::Vector2で取得  
    事前にuserData.IsCoordinate()がtrueであることで存在を確認することを推奨します。  
- userData.Text : ユーザーデータに格納されているテキストをconst char*で取得  
    事前にuserData.IsText()がtrueであることで存在を確認することを推奨します。  
    > ※文字列のエンコードはUTF-8です。  

注意点として、userDataはアニメーションのマスタデータ内に保持しているユーザーデータの参照です。  
一応constを付けてありますが、（内容を変更すると）アニメーションのマスタデータを書き換えてしまうため、userDataの内容は行わないようにしてください。  
  
再生中にフレームスキップが起こって、複数フレーム分のユーザーデータが通知される場合、下記の順序で通知が発生します。  
1. パーツIDが若いものから
2. 対象区間内の再生フレーム順

つまり、フレーム順が最上位優先ではなく・パーツIDが最優先となります。  
そのため、フレームスキップが起きた場合に「常にフレーム順でコールバックされる」わけではないことに注意してください。  
  
基本的に、ユーザーデータは検知処理に（他のアトリビュートよりも）CPU負荷を要するため、
- できる限り1つのパーツにまとめて配置する

ことを推奨します（ユーザーデータが設置されているパーツが少ない程パフォーマンスの助けになる上、フレームスキップ時の優先性を気にしなくてすみます）。  

<br />

----
<br />

<a id="Function-AdditionalColor"></a>

# 関数解説 : SpriteStudio6::Library::Control::AdditionalColor

SpriteStudio6::EntityやSpriteStudio6::EntityEffectクラスなどから使用する「動的パーツカラー」を設定するためのクラスです。  
> ※SpriteStudio6::EntityEffectでの本機能のサポートは、現在未対応です（後日対応予定です）。  

本クラスのインスタンスは、[SpriteStudio6::Entity::AdditionalColorCreate](#Function-Entity-AdditionalColorCreate)関数から受け取ってください。  

<br />

<a name="Function-AdditionalColor-SetOverall"></a>
## 全頂点で同じ色を設定

### 関数（動的）  
````
void SetOverall(
        SpriteStudio6::Library::KindOperationBlend::Kind operation,
        const SpriteStudio6::CPU::Color& color
    )
````

### 引数  
- operation : ブレンド種別(NON/MIX/ADD/SUB/MUL)
    NON == アニメーションデータを使用する（動的パーツカラーを一時的に使用しないようにする）
- color : 設定する色  
    ColorClear[operationBlend]: 効果なしの色を設定

### 返値  

### 解説  
全ての頂点に同じ色を設定します。  
  
operationBlendはNON・MIX・ADD・SUB・MULのみ使用可能です。  
それ以外の合成方法を与えると設定を無視しますので、注意してください。  
  
また、ColorClearを使用する場合の配列添字にはMIX・ADD・SUB・MUL以外を与えないでください（不正メモリを参照します）。  

<br />

----
<br />

<a name="Function-AdditionalColor-SetVertex"></a>
## 四隅の頂点に異なる色を指定

### 関数（動的）  
````
void SetVertex(
        SpriteStudio6::Library::KindOperationBlend::Kind operation,
        const SpriteStudio6::CPU::Color& colorLU,
        const SpriteStudio6::CPU::Color& colorRU,
        const SpriteStudio6::CPU::Color& colorRD,
        const SpriteStudio6::CPU::Color& colorLD
    )
````

### 引数  
- operation : ブレンド種別(NON/MIX/ADD/SUB/MUL)
    NON == アニメーションデータを使用する（動的パーツカラーを一時的に使用しないようにする）
- colorLU : 左上の頂点色  
- colorRU : 右上の頂点色  
- colorRD : 右下の頂点色  
- colorLD : 左下の頂点色  

### 返値  

### 解説  
四隅の頂点に別々の色を設定します。  

operationBlendはNON・MIX・ADD・SUB・MULのみ使用可能です。  
それ以外の合成方法を与えると設定を無視しますので、注意してください。  

また、ColorClearを使用する場合の配列添字にはMIX・ADD・SUB・MUL以外を与えないでください（不正メモリを参照します）。  

<br />

----

<a id="Function-EntityReplicate"></a>

# 関数解説 : SpriteStudio6::EntityReplicate

本クラスは、SpriteStudio6::Entityの持つ状態を、複製して描画だけを行うためのクラスです。  
例えばUIの各項目の下地など、別に個別にアニメーションを更新する必要のない（1つだけ状態を更新しておき、その複製で良い）ような場合に使用する特殊なクラスです。  
原則として、表示用行列と参照元を描画時に指定するだけで、あとは特段の管理が必要ありません。  

<br />

----
<br />

<a name="Function-EntityReplicate-BootUp"></a>
## 本クラスの起動（初期起動）

### 関数（動的）  
````
bool BootUp(void)
````

### 引数  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
本クラスを起動します。  
> ※複製元のEntityの指定などは、Drawで行いますので、原則必要ありません。

<br />

----
<br />

<a name="Function-EntityReplicate-ShutDown"></a>
## 本クラスの終了（未使用化）

### 関数（動的）  
````
void ShutDown(void)
````

### 引数  

### 返値  

### 解説  
本クラスの使用を終了し・解放可能な内部のワークなどを全て解放します。  
本関数終了後は（再度BootUpからの手順を行うことなしに）アニメーションを扱うことはできません。  
本クラスを終了したとしても、複製元のEntityなどは連動して終了しませんので、注意してください。  

<br />

----
<br />

<a name="Function-EntityReplicate-Draw"></a>
## アニメーションの描画

### 関数（動的）  
````
SpriteStudio6::TypeDrawCommandList Draw(
        SpriteStudio6::TypeDrawCommandList commandList,
        const SpriteStudio6::CPU::Matrix4x4& matrixProjection,
        const SpriteStudio6::CPU::Matrix4x4& matrixView,
        const SpriteStudio6::CPU::Matrix4x4& matrixWorld,
        SpriteStudio6::Entity& entityOriginal
    )
````

### 引数  
- commandList : 描画情報を書き込むためのコマンドリスト  
- matrixProjection : 描画するためのプロジェクション行列  
- matrixView : 描画するためのビュー行列  
- matrixWorld : 描画するためのローカル→ワールド変換行列  
- entityOriginal : 複製元のエンティティ

### 返値  
更新されたコマンドリストのポインタ（通常、commandListと同じ値が返ってきます）  
SpriteStudio6::DrawCommandListInvalid（実体はnullptr） ... 失敗（エラー）

### 解説  
本クラスを使用して、複製元のエンティティを複製描画します。  
実用上、本クラスが（起動と終了以外で）持っている唯一の実行用関数で、本関数で表示位置などの情報や・表示する元のエンティティを指定します。  

コマンドリスト生成の処理スレッドから呼び出してください。  
複製元のエンティティは、下記の状態である必要があります。  
- 他のエンティティの子であってはならない（必ず最親であること）。  
- 本関数を呼び出す前に正常にBootUp・PackSetが終了している。  
- 本関数を呼び出す前にUpdateが終了してる。  
- 本関数を呼び出す前にShutDownされていない。  

<br />

----
<br />

<a id="Function-Sequencer"></a>

# 関数解説 : SpriteStudio6::Sequencer

本クラスは、SpriteStudio6のシーケンス（ssqeデータ）を再生するために使用する、専用の再生機能です。  
基本的にアニメーションオブジェクト操作クラス（エンティティ・SpriteStudio6::Entity）と類似の方法で扱えるようになっています。  

<br />

<a name="Function-Sequencer-BootUp"></a>
## 本クラスの起動（実行用初期化）

### 関数（動的）  
````
bool BootUp(
        Project& project,
        int countTrack=1
    )
````

### 引数  
- project : プロジェクトデータ（の管理クラス）  
- countTrack : 初期状態で設置する再生トラック数  
    省略時: 1

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
本クラスにプロジェクトデータを設定して・起動します。  
本関数を使用するには、事前に[SpriteStudio6::Project](#Function-Entity)クラスの[BootUp](#Function-Entity-BootUp)関数（及びテクスチャの初期化）が済んでいる必要があります。  
  
本関数を使用後に下記の処理を追加で行うことでアニメーションが（Play関数で）再生可能になります。  
- PackSet関数で再生するアニメーションパック（ssaeに相当）を設定する  

<br />

----
<br />

<a name="Function-Sequencer-ShutDown"></a>
## 本クラスの終了（未使用化）

### 関数（動的）  
````
void ShutDown(void)
````

### 引数  

### 返値  

### 解説  
本クラスの使用を終了し・解放可能な内部のワークエリアなどを全て解放します。  
本関数終了後は（再度BootUpからの手順を行うことなしに）アニメーションを扱うことはできません。  
また、本クラスをShutDown後であっても、使用していたテクスチャ群は裏で並列動作中の描画スレッドでGPUが使用している可能性が高いため、テクスチャなどの解放タイミングには注意してください。  
> ※描画で使用しているテクスチャを解放した場合、最悪GPUがハングアップします。  
  
<br />

----
<br />

<a name="Function-Sequencer-Update"></a>
## 再生状態の定常更新

### 関数（動的）  
````
bool Update(
        float timeElapsed
    )
````

### 引数  
- timeElapsed : 前のフレームからの時間経過（1秒=1.0f）  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
アニメーションの表示状態の更新を行います。  
必ず定常の1処理ループで1回呼び出す必要があります（1つのEntityのインスタンスで複数回呼ばないでください）。  

<br />

----
<br />

<a name="Function-Sequencer-Draw"></a>
## シーケンスの描画

### 関数（動的）  
````
SpriteStudio6::TypeDrawCommandList Draw(
        SpriteStudio6::TypeDrawCommandList commandList,
        const SpriteStudio6::CPU::Matrix4x4& matrixProjection,
        const SpriteStudio6::CPU::Matrix4x4& matrixView,
        const SpriteStudio6::CPU::Matrix4x4& matrixWorld
    )
````

### 引数  
- commandList : 描画情報を書き込むためのコマンドリスト  
- matrixProjection : 描画するためのプロジェクション行列  
- matrixView : 描画するためのビュー行列  
- matrixWorld : 描画するためのローカル→ワールド変換行列  

### 返値  
更新されたコマンドリストのポインタ（通常、commandListと同じ値が返ってきます）  
SpriteStudio6::DrawCommandListInvalid（実体はnullptr） ... 失敗（エラー）

### 解説  
本クラスで再生中のアニメーションの状態を描画します。  
必ず描画（コマンドリストの定義）のタイミングで1回呼び出す必要があります（1つのEntityのインスタンスで複数回呼ばないでください）。  

本関数を実行した場合、本クラスが保持している再生用のエンティティを個別にDrawする必要はありません（むしろ行わないでください）。  
  
SpriteStudio6::TypeDrawCommandList型は、NintendoSwitch環境においては、「nn::gfx::CommandBuffer*」型をvoid*にキャストしたものです。  

<br />

----
<br />

<a name="Function-Sequencer-IsValid"></a>
## 本クラスが有効かの取得

### 関数（動的）  
````
bool IsValid(void)
````

### 引数  

### 返値  
true ... 有効  
false ... 無効  

### 解説  
本クラスが描画用として使用可能かを返します。  
具体的には、下記条件を全て満たす時にtrueを返します。  
- BootUpが済んでいる  
- PackSetされている  

<br />

----
<br />

<a name="Function-Sequencer-CountGetPack"></a>
## シーケンスパック数の取得

### 関数（動的）  
````
int CountGetPack(void)
````

### 引数  

### 返値  
シーケンスパック数  
-1 ... 失敗

### 解説  
現在（BootUp関数で）設定されているプロジェクトに格納されているシーケンスパック（SpriteStudio6上のssqeに相当）数を取得します。  

<br />

----
<br />

<a name="Function-Sequencer-IndexGetPack"></a>
## 名前からシーケンスパックのインデックスを取得  

### 関数（動的）  
````
int IndexGetPack(const char* name)
````

### 引数  
- name : シーケンスパック名（文字エンコード: UTF-8）

### 返値  
シーケンスパックの番号  
-1 ... 発見できず（または失敗）

### 解説  
現在（BootUp関数で）設定されているプロジェクトに格納されているシーケンスパック（SpriteStudio6上のssqeに相当）から指定名を持つシーケンスパックのインデックスを取得します。  

インデックスは「0～([CountGetPack](#Function-Sequencer-CountGetPack)() - 1)」の範囲の値になります。

<br />

----
<br />

<a name="Function-Sequencer-PackSet"></a>
## シーケンスパックを設定

### 関数（動的）  
````
bool PackSet(int index)
````

### 引数  
- index : シーケンスパック番号  

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
現在設定されているプロジェクトに含まれるシーケンスパックの指定番号のシーケンスパックを本クラスに設定します。  
  
実際のシーケンスを再生（[Play](#Function-Sequencer-Play)関数を実行）する以前に、本関数で使用するシーケンスパックを設定しておく必要があります。  

<br />

----
<br />

<a name="Function-Sequencer-PackGet"></a>
## シーケンスパック内のシーケンス数を取得

### 関数（動的）  
````
int CountGetSequence(void)
````

### 引数  

### 返値  
シーケンス数  
-1 ... 失敗

### 解説  
現在設定されているプロジェクト内シーケンスパックに含まれるシーケンス数を取得します（SpriteStudio6上のssqe内の各シーケンスに相当）。  

<br />

----
<br />

<a name="Function-Sequencer-IndexGetSequence"></a>
## 名前からシーケンスのインデックスを取得

### 関数（動的）  
````
int IndexGetSequence(const char* name)
````

### 引数  
- name : シーケンス名（文字エンコード: UTF-8）

### 返値  
シーケンスの番号  
-1 ... 発見できず（または失敗）

### 解説  
現在設定されているプロジェクト内シーケンスパックに含まれる指定名を持つシーケンスのインデックスを取得します。

本関数で得られた値は、[Play](#Function-Sequencer-Play)関数などに与えるシーケンス番号になります。
本関数で得られる値は、あくまでシーケンスパック内のインデックスとなります（設定しているシーケンスパックを本値取得後に切り替えた場合、Play関数で再生されるシーケンスは、新規に設定したシーケンスパック内の該当インデックスのシーケンスになります）。  

インデックスは「0～([CountGetSequence](#Function-Sequencer-IndexGetSequence)() - 1)」の範囲の値になります。

<br />

----
<br />

<a name="Function-Sequencer-CountGetStep"></a>
## 指定シーケンスのステップ数を取得

### 関数（動的）  
````
int CountGetStep(int indexSequence)
````

### 引数  
- indexSequence : シーケンス番号  

### 返値  
ステップ数  
-1 ... 失敗

### 解説  
現在設定されているプロジェクト内シーケンスパックに含まれる指定シーケンスの持つステップ数（データ中にいくつの再生命令が記載されているか）を取得します。  

<br />

----
<br />

<a name="Function-Sequencer-Play"></a>
## シーケンスの再生開始

### 関数（動的）  
````
bool Play(
        int indexSequence,
        float rateTime=1.0f,
        int step=0
    )
````

### 引数  
- indexSequence : シーケンス番号
- rateTime : 再生速度係数（1.0f: 等速）  
    省略時: 1.0f
- step : 開始するステップ番号  
    省略時: 0

### 返値  
true ... 有効  
false ... 無効  

### 解説  
シーケンスを再生開始します。  

<br />

----
<br />

<a name="Function-Sequencer-Stop"></a>
## シーケンスの再生停止

### 関数（動的）  
````
void Stop(
        bool flagJumpEndStep=false,
        bool flagJumpEndFrame=false
    )
````

### 引数  
- flagJumpEndStep  
    true == 再生停止状態をシーケンスの末尾のシーケンスにする  
    false == 現状位置で停止する  
- flagJumpEndFrame  
    true == 再生停止状態をステップの末尾にする  
    false == 現状位置で停止する  

### 返値  

### 解説  
シーケンスを再生開始します。  

再生しているシーケンスの再生を停止します。  
（一時停止ではないので）再生停止からの復帰はできません。  

本関数で再生を停止した場合、再生終了コールバックは発行されません（FunctionPlayEndに設定されている関数は呼ばれません）。  

flagJumpEndStepがtrueの場合、flagJumpEndFrameの指定は無視され、末尾ステップの末尾フレームまでジャンプします。  

<br />

----
<br />

<a name="Function-Sequencer-PauseSet"></a>
## シーケンスの再生一時停止状態の設定

### 関数（動的）  
````
bool PauseSet(bool flagSwitch)
````

### 引数  
- flagSwitch  
    true == 再生を一時停止する  
    false == 再生の一時停止を解除する（再開）  

### 返値  
true ... 有効  
false ... 無効  

### 解説  
現在再生しているシーケンスの再生の一時停止状態を設定します。  

<br />

----
<br />

<a name="Function-Sequencer-StepSet"></a>
##  シーケンスの再生ステップの設定

### 関数（動的）  
````
bool StepSet(
        int step
    )
````

### 引数  
- step : 再生ステップ  
    -1 == 末尾ステップ

### 返値  
true ... 有効  
false ... 無効  

### 解説  
現在再生しているシーケンスの再生位置（シーケンスに登録されている再生命令単位）を変更します。  

<br />

----
<br />

<a name="Function-Sequencer-StatusGetPlaying"></a>
##  再生中かのステータスを取得

### 関数（動的）  
````
bool StatusGetPlaying(void)
````

### 引数  

### 返値  
true ... 再生中  
false ... 再生中でない（もしくはエラー） 

### 解説  
現在シーケンスを再生中かのステータスを取得します。  

<br />

----
<br />

<a name="Function-Sequencer-StatusGetPausing"></a>
##  一時停止中かのステータスを取得

### 関数（動的）  
````
bool StatusGetPausing(void)
````

### 引数  

### 返値  
true ... 一時停止中  
false ... 一時停止中ではない（もしくはエラー） 

### 解説  
現在シーケンスの再生が一時停止中かのステータスを取得します。  

<br />

----
<br />

<a name="Variable-Sequencer-CallBackPlayEnd"></a>
## 再生終了検知

### 変数（動的）  
````
SpriteStudio6::Library::Control::CallBack<TypeFunctionPlayEnd> CallBackPlayEnd;
````

### 定義関数型
````
void (*TypeFunctionPlayEnd)(
        SpriteStudio6::Sequencer& sequencer,
        void* pointer
    )
````

### 定義関数引数  
- sequencer : 呼出元のシーケンサ  
- pointer : コールバック設定時に設定した任意ポインタ  

### 定義関数返値  

### 解説  
シーケンスオブジェクト自体が再生終了した時に発光されるコールバックの受領関数を設定します。
設定には「CallBackPlayEnd.Set」関数を使用し、第1引数にコールバック受領関数ポインタ、第2引数に任意ポインタ（本ポインタはSS6PCppは関知しません）を設定します。  
第1引数にnullptr設定するとコールバックは発行されません。  

コールバック受領関数の中でアニメーションの再設定などは行わないでください（再生状態が不安定になる場合があります）。  
> ※コールバックのタイミングは、[Update](#Function-Sequencer-Update)の中です。

<br />

----
<br />

<a name="Variable-Sequencer-CallBackDecodeStep"></a>
## ステップ更新時検知  

### 変数（動的）  
````
SpriteStudio6::Library::Control::CallBack<TypeFunctionPlayEnd> CallBackDecodeStep;
````

### 定義関数型
````
int (*TypeFunctionDecodeStep)(
        DataStep& data,
        Sequencer& sequencer,
        int step,
        void* pointer
    )
````

### 定義関数引数  
- data : デコードされた再生情報（入出力）  
- sequencer : 呼出元のシーケンサ  
- step : シーケンスデータ内の何番目のデータか
- pointer : コールバック設定時に設定した任意ポインタ  

### 定義関数返値  
ジャンプするステップ番号  
-1 ... ステップを変更しない  

### 解説  
シーケンスの新しいステップをデコードした際に、新しい再生情報が適用される寸前でコールバックを行います。  
  
コールバック関数内でdataの内容を変更して返すことで、次に再生するアニメーションの内容を強制変更することができます。  
dataをCleanUp()して返すと、その時点でアニメーションの再生を停止することができます（一時停止ではないので……復帰するには、Play関数から呼び出しなおす必要があります）。  
dataを変更した場合、その有効性（正しく再生可能な情報であるか？）の内容については頓着しませんので、不正な値を設定した場合例外などが出る可能性が高いので、その旨注意してください。  
  
コールバック関数が0以上の関数値を返すと、そのステップに強制的に移動します。  
dataの内容を変更すると同時に・関数値も返した場合、関数値の方が優先され・dataへの変更設定は無視されます。  
> ※コールバックのタイミングは、[Update](#Function-Sequencer-Update)の中です。

<br />

----

<a id="Function-Texture"></a>

# 関数解説 : SpriteStudio6::Texture

SS6PCppでテクスチャを使用する時の管理クラスです。  
常用の範囲では大きくは下記のステップになり、数関数しか使わないと思いますが、その他の機能についても解説しています。  
1. [SpriteStudio6::Texture::CacheStore](#Function-Texture-CacheStore)関数（静的）を使用して、テクスチャデータをSS6PCpp内のキャッシュに登録します。  
    NintendoSwitchでは、本処理でテクスチャをGPUから利用可能にする初期化処理が行われます。  
2. [BootUp](#Function-Texture-BootUp)関数を使用して、本クラスに（1で取得した）テクスチャのキャッシュキーを与えて、SS6PCppで使用可能にします。  
3. （2が終了した本クラスを、SpriteStudio6::Projectなどに登録して、アニメーションの描画に使用します）
4. 使用が終了した本クラスは[ShutDown](#Function-Texture-ShutDown)関数で終了します。

<br />

<a name="Function-Texture-BootUp"></a>
## テクスチャを設定（静的テクスチャ・起動）

### 関数（動的）  
````
bool BootUp(
        SpriteStudio6::TypeKeyCacheTexture keyTexture
    )
````

### 引数  
- keyTexture : テクスチャのキャッシュキー  

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
指定されたテクスチャキャッシュのキーを使用して本クラスと実際のテクスチャを結びつけます。  
読取専用（純粋に表示用）としてのテクスチャの使用を開始します。  

テクスチャキャッシュのキーと本クラスの実体とは1対1である必要はなく、同一のテクスチャキャッシュのキーを複数の本クラスの実体と共用してもかまいません。  
  
テクスチャキャッシュのキーは必ず[CacheStore](#Function-Texture-CacheStore)静的関数を使用して取得されたテクスチャキーを使用してください。

<br />

----

<br />

<a name="Function-Texture-BootUp2"></a>
## レンダリングターゲットテクスチャを設定（起動）  

### 関数（動的）  
````
bool BootUpTarget(
        SpriteStudio6::Texture::KindTypePixel type,
        Sint16 sizePixelX,
        Sint16 sizePixelY
    )
````

### 引数  
- type : ピクセルの種別  
- sizePixelX : 作成するテクスチャのピクセル幅横  
- sizePixelY : 作成するテクスチャのピクセル幅縦  

### 返値  
true ... 成功  
false ... 失敗（エラー）  

### 解説  
指定されたピクセルサイズ・ピクセル種別のレンダリングターゲット用のテクスチャを作成して、本クラスと結び付けます。  
> ※本機能は実装してありますが、現在はレンダリングテクスチャを使用した機能群は作成されておりません（機能追加を検討中です）。そのため、まだ現状では本初期化を使用するケースは存在しないと思われます。  

本関数を使用してテクスチャを作成する場合、（BootUp関数で行うような）先にテクスチャのキャッシュキーを取得する必要はありません（本クラス内でテクスチャを作成し・テクスチャキャッシュに登録します）。  
  
また、sizePixelX・sizePixelYは原則正の2のn乗（POT）の必要があります。  
  
typeにKindTypePixel::BUFFER_TESTを指定した場合、（深度・ステンシル）テスト用バッファを作成しますので、そのテクスチャを色ターゲット用には（原則として）使用不可能です。  
また、KindTypePixel::COLOR_SDRとKindTypePixel::COLOR_HDRの差は下記のようになっています。  
- ピクセルのデータが整数（SDR）であるか浮動小数（HDR）である。
- 各輝度範囲の最小～最大の幅でクリッピングされるか否か（SDRは値領域でクリッピングされますが、HDRはクリッピングされないため、特に加算・減算時で値領域を超えた場合の挙動が異なります）。  
- メモリの使用サイズ  

> ※後に本関数の仕様を（キャッシュ登録時にテクスチャを生成する手順に）変更して、BootUp関数を統一化するかもしれません。

<br />

----
<br />

<a name="Function-Texture-ShutDown"></a>
## テクスチャを解放（終了）

### 関数（動的）  
````
void ShutDown(
        bool flagReleaseCache=false
    )
````

### 引数  
- flagReleaseCache :  
    true == キャッシュも解放する  
    false == キャッシュは解放しない  

### 返値  

### 解説  
本クラスと実際のテクスチャとの連動を切ります（本クラスを未使用状態にします）。  
  
flagReleaseCacheをtrueにした場合、本クラスが持っているキー（[BootUp](#Function-Texture-BootUp)関数実行時に与えたkeyTexture）をテクスチャキャッシュからも解放します（内部的に[CacheRelease](#Function-Texture-CacheRelease)を呼び出します）。
> ※同一のテクスチャキーを複数の本クラスの実体で共有している場合には注意してください（ManagerResourceCacheクラスの実装を変更していない限り、複数からの参照を考慮しないで解放するため）。  

> ※また、描画使用中のテクスチャをflagReleasseCache=trueで解放した場合には例外が発生したり（最悪ハングアップ）しますので、注意してください。

<br />

----
<br />

<a name="Function-Texture-IsValid"></a>
## 本クラスが有効かの取得

### 関数（動的）  
````
bool IsValid(void) const
````

### 引数  

### 返値  
true ... 有効  
false ... 無効  

### 解説  
本クラスが描画用として使用可能かを返します。  

<br />

----
<br />

<a name="Function-Texture-SizeGetPixelX"></a>
## テクスチャの横ピクセルサイズを取得

### 関数（動的）  
````
SpriteStudio6::Sint16 SizeGetPixelX(void) const
````

### 引数  

### 返値  
テクスチャの横ピクセルサイズ  
-1 ... 失敗（エラー）  

### 解説  
本クラスが管理しているテクスチャの横ピクセルサイズを取得します。  

<br />

----
<br />

<a name="Function-Texture-SizeGetPixelY"></a>
## テクスチャの縦ピクセルサイズを取得

### 関数（動的）  
````
SpriteStudio6::Sint16 SizeGetPixelY(void) const
````

### 引数  

### 返値  
テクスチャの横ピクセルサイズ  
-1 ... 失敗（エラー）  

### 解説  
本クラスが管理しているテクスチャの縦ピクセルサイズを取得します。  

<br />

----
<br />

<a name="Function-Sequencer-IndexGetSlotDiscriptor"></a>
## ディスクリプタスロット番号を取得

### 関数（動的）  
````
Sint32 IndexGetSlotDiscriptor(void) const
````

### 引数  

### 返値  
ディスクリプタスロット番号  
-1 ... エラー

### 解説  
本クラスのテクスチャが定義されているディスクリプタスロットを返します。  

> ※様々な都合から、publicになっていますが、本来的にはprivateで宣言する方が妥当ではある関数です。基本として、Platform部内でしか使われません（原則、ss6player_renderer.cpp・.hからしか使用されていないかと思います）。実装で本関数を使用しない場合は、常に-1を返す実装で構いません。
<br />

----
<br />

<a name="Function-Sequencer-ViewGetRenderTarget"></a>
## レンダリング用テクスチャビューを取得

### 関数（動的）  
````
SpriteStudio6::TypeViewTextureRenderTarget ViewGetRenderTarget(void)
````

### 引数  

### 返値  
テクスチャビュー  
SpriteStudio6::ViewTextureRenderInvalid（実値はnullptr） ... 失敗（エラー）

### 解説  
テクスチャが持つレンダリングターゲット用のビューを取得します。  
このビュー情報は各プラットフォームで扱いが異なる、レンダラにビュー情報を渡すための情報体になります（つまり実体が何になるかはプラットフォーム毎で異なり、元型情報のポインタをreinterpret_castした値になっています）。  

> ※様々な都合から、publicになっていますが、本来的にはprivateで宣言する方が妥当ではある関数です。Commonの中から使用しておらず、原則Renderer::SectionTargetからしか使われない関数なので、Renderer::SectionTargetの実装で本関数を使用しない場合は、常にViewTextureRenderInvalidを返すような空関数実装で構いません。	

<br />

----
<br />

<a name="Function-Sequencer-CacheStore"></a>
## レンダリング用テクスチャビューを取得

### 関数（静的）  
````
static SpriteStudio6::TypeKeyCacheTexture CacheStore(
        bool* flagExistCache,
        void* dataTexture
    )
````

### 引数  
- flagExistCache : 定義された際にキャッシュに既存だったかの状態格納先  
    nullptr == 本値はいらない（返さないための指定）  
- dataTexture :  テクスチャデータのメモリポインタ  

### 返値  
キャッシュキー  
SpriteStudio6::KeyCacheTextureInvalid ... 登録失敗/データが受付不可テクスチャ  

### 解説  
キャッシュにテクスチャのメモリポインタをキャッシュします。  
同時にdataTextureをGPUが描画に使用可能な状態に初期化します。  

同じメモリポインタがキャッシュされていた場合、処理を終了したふりをして既存キーを返して正常終了します（その時にはflagExistCacheの値がtrueになります）。  

dataTextureがconst void*でないのは、本メモリに格納されているテクスチャは（ライブラリが）直接データの一部をクラスの実体としているため、内容が書き換えられるためconstが保障されないためです。  
dataTextureはSpriteStudio::AlignmentMemory::FILE_BUFFERでアライメントされている必要があります。  

<br />

----
<br />

<a name="Function-Sequencer-KeyGetCache"></a>
## テクスチャデータのメモリポインタからキャッシュキーを取得  

### 関数（静的）  
````
static SpriteStudio6::TypeKeyCacheTexture KeyGetCache(
        const void* dataTexture
    )
````

### 引数  
- dataTexture :  テクスチャデータのメモリポインタ  

### 返値  
キャッシュキー  
SpriteStudio6::KeyCacheTextureInvalid ... そのメモリポインタはキャッシュされていない/データが受付不可テクスチャ  

### 解説  
キャッシュから与えられたメモリポインタを持つテクスチャのキーを検索してキーを返します。  

<br />

----
<br />

<a name="Function-Sequencer-KeyGetCache"></a>
## キャッシュから削除（テクスチャデータのGPUから奪還）  

### 関数（静的）  
````
static void CacheRelease(
        SpriteStudio6::TypeKeyCacheTexture keyCache
    )
````

### 引数  
- keyCache : テクスチャデータのキャッシュキー  

### 返値  

### 解説  
指定されたキャッシュキーに対応すメモリポインタにあるテクスチャをGPU使用状態から奪還してメモリから消去可能にします。  
  
描画使用中のテクスチャを解放した場合には例外が発生したり（最悪ハングアップ）しますので、注意してください。  

<br />

----
<br />

<a id="Cycle-Entity-CallBack"></a>

# 付録 : （動作仕様）アニメーション内部処理の順序  

アニメーションの処理は、SpriteStudio6::Entity・SpriteStudio6::EntityEffect・SpriteStudio6::SequencerのUpdate関数（定常更新）のタイミングで行われます。  
時に（特に複数のコールバックを連動させるような場合）、処理の順序の認識が必要になる場合があります。  
  
下記に内部処理の順序を記載します。  
> ※原則、上から下への順列で行われますが、パーツ・トラックの処理は、「パーツ・トラック毎のインデックス順列のループ」で処理されます。  

> ※また、 描画（本描画前描画も含む）は、描画対象パーツのみ処理されます（非表示や描画対象外のパーツなどは処理の対象から外れています。ただしインスタンスパーツとエフェクトパーツは子オブジェクトの更新が絡むため、常時処理対象になっています）。  


1. 経過時間処理（最親アニメーションのみ）  
1. 再生トラック更新処理（再生フレームの確定）
    - トラックの再生終了検知（終了検知コールバック処理のリクエスト）  
	    ※このタイミングではコールバックは行われません（内部的にコールバック要求が生じるだけです）。  
1. 各パーツ更新処理  
1. 描画用データ・合成メッシュ作成（最親アニメーションのみ・描画の確定）
    1. 描画対象マスクの本描画前描画（PreDraw）
    1. 描画対象パーツ・マスクの描画（Draw）  
    1. 従属アニメーション（子アニメーション・子エフェクト）のLateUpdate呼出  
1. 各トラック再生終了最終判定
    1. [トラックトランジション用 FunctionPlayEndTrack コールバック発生](#Variable-Entity-CallBackPlayEndTrack)
    1. [トラック再生終了用 FunctionPlayEndTrack コールバック発生](#Variable-Entity-CallBackPlayEndTrack)
1. 再生終了最終判定
    - [FunctionPlayEnd コールバック発生](#Variable-Entity-CallBackPlayEnd)

<br />
