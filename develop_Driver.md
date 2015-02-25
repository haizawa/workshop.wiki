## 1.BaseClassの決定  

* Driver.classを継承して実装する。(参考：DummyDriver)

## 2.connectionの実装ガイドライン  

* Conponent/Driverと"Network"のconnection 変化時(*)の処理を記載する.

(*)POST/PUT/DELETE \<base_uri>/connections が実施されたとき.

```
method                       | Note
-----------------------------|------------------------------
onConnectionChangedAddedPre  | Connectionが追加されたとき
onConnectionChangedUpdatePre | Connectionが更新されたとき
onConnectionChangedDeletePre | Connectionが削除されたとき

本メソッドにて,要求されたConnectionに対し,自Componentが接続（更新、削除）可能かチェックすること.
onConnectionChanged~Preを"true"で返すと、下記メソッドがコールされる.
(falseを返した場合は下記メソッドはコールされずにconnection処理が終了する)

method                       | Note
-----------------------------|------------------------------
onConnectionChangedAdded     | Connectionが追加されたとき
onConnectionChangedUpdate    | Connectionが更新されたとき
onConnectionChangedDelete    | Connectionが削除されたとき

本メソッドでは, connection時に実施する処理を記載する.
通常は,下記Event subscription処理を記載するこを想定している.
自Componentにてoverrideして実装すること.
```

## 3.Event subscriptionの設定ガイドライン  

* Event subscriptionでは、受信するイベントを登録します。  
  netwrokからの通知が必要なイベントを登録します。  


### networkのイベント一覧  
```
event            | Note
-----------------|------------------------------
NODE_CHANGED     | "NodeChanged"
PORT_CHANGED     | "PortChanged"
LINK_CHANGED     | "LinkChanged"
FLOW_CHANGED     | "FlowChanged"
IN_PACKET_ADDED  | "InPacketAdded"
OUT_PACKET_ADDED | "OutPacketAdded"

```

### subscription method
```
method                       | Note
---------------------|---------------
addEntryEventSubscription | イベント通知登録(add,delete)
updateEntryEventSubscription | イベント通知登録(update)  ArrayListに伝搬するattributesを指定する(nullを指定)
removeEventSubscription  | イベント通知解除(addEntryEventSubscription,updateEntryEventSubscriptionで登録したイベントの解除)
applyEventSubscription  | 登録したイベントを実際にeventManagerに反映する(~EventSubscriptionだけでは反映されないので本メソッドをコールすること)

イベントのActionとして "add","update","delete"がある。
\<nwcId>にnetwork のidを指定する（通常はconnectionのnetwork_idとなる）

```

