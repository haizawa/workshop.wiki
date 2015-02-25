# Architecture


![Architecture.jpg](https://github.com/o3project/odenos/blob/develop/doc/api/images/Architecture.jpg)


ODENOSのアーキテクチャは大きく、リモートオブジェクト（メッセージクライアント）とODENOSコアに分かれます。  

## ODENOSコア  

### RemoteObject  
 RemoteObject は、ODENOSの中で最も基本となるオブジェクトです。  
 ODENOSコア上で動く全てのコンポーネントは、RemoteObjectクラスを継承しています。  
 各 RemoteObject はそれぞれ固有のリソースを管理しており、そのリソースは別の RemoteObject から操作することができます。  
 このリソースがネットワーク資源に、また、操作がネットワーク管理・制御に対応します。  
 従って、RemoteObject の組み合わせによって、様々なネットワーク管理・制御機能を実現できることになります。

 RemoteObject の操作は以下を指定することで行います。  

### RemoteObject の操作(Request)  

 * システム内で一意なリソース位置を示す URI  
 * URI に対する Method (POST/GET/PUT/DELETE)  
 * 操作に対して与える Parameter  

### RemoteObject の操作結果の通知(Event)  

 上記の方法でリソースを操作された RemoteObject は、その内容を Event として配信することが可能できます。  
 その際、RemoteObject は EventManager に対して Event を publish します。  
 すると、subscribe している RemoteObject にその Event が通知されます。  
 subscribe したい Event はフィルタリングできます。  

ODENOSはRemoteObjectを組み合わせて、RemoteObject間の**RequestとEventのみ**でネットワークを制御します。  
シンプルなアークテクチャゆえにシンプルに制御させる事が可能となります。  
  


## リモートオブジェクト(メッセージクライアント)
