### LogicコンポーネントはNetworkの情報を演算するクラスです。  
### Networkが管理するデータを操作したり、ある Networkのデータを取得・加工して別の Networkのデータを生成します。
### ODENOSでは標準で４つの Logicコンポーネントを提供しています。

*** 

### Aggregator

 Aggregator は、ある Networkを入力として、その Topology を1つの Node に集約した別の Networkを作成する機能を持つコンポーネント。

 [AggregatorのAPI](https://github.com/o3project/odenos/blob/develop/doc/api/Aggregator.md)

　![Aggregator](https://github.com/o3project/odenos/blob/develop/doc/api/images/Aggregator.jpg)


***
### Slicer

　Slicer は、ある Networkを共有して複数の Network を作成する機能を持つコンポーネント。  

 [SlicerのAPI](https://github.com/o3project/odenos/blob/develop/doc/api/Slicer.md)

　![Slicer](https://github.com/o3project/odenos/blob/develop/doc/api/images/Slicer.jpg)

***
### Federator

  Federator は複数の Network を1つの Network に統合する機能を持つコンポーネント。  

 [FederatorのAPI](https://github.com/o3project/odenos/blob/develop/doc/api/Federator.md)

　![Federator](https://github.com/o3project/odenos/blob/develop/doc/api/images/Federator.jpg)


***
### LinkLayerizer

　LinkLayerizer は、レイヤの異なる2つの Network を入力として、低レイヤの Network の Flow から 高レイヤのLink を作成し、高レイヤの Network の Topology と結合する機能を持つコンポーネント。

 [LinkLayerizerのAPI](https://github.com/o3project/odenos/blob/develop/doc/api/LinkLayerizer.md)

　![LinkLayerizer](https://github.com/o3project/odenos/blob/develop/doc/api/images/LinkLayerizer.jpg)

***

### Others ... 用途に合わせて、基本Logicコンポーネントの拡張、更には独自のLogicコンポーネントを開発しましょう！ 