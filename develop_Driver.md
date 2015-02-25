

本項では、Driver実装にて必要となるメソッドとその実装方針を示す.
具体的な実装は"Aggregator","DummyDriver","LearningSwitch"の同メソッドを参照すること.

#### Index
* 1. BaseClassの決定
* 2. connection処理
* 3. Event subscription
* 4. Event method override
* 5. Request作成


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
## 4.Eventの実装ガイドライン

* networkのtopology,flow,packetが更新されると、イベントが通知される。処理が必要なメソッドをoverrideして処理を記述すること。  

```
          |  add method      |  upadate     | delete
----------|------------------|--------------|-------------
Node      | onNodeAdded      | onNodeUpdate | onNodeDelete
Port      | onPortAdded      | onPortUpdate | onPortDelete
Link      | onLinkAdded      | onLinkUpdate | onLinkDelete
Flow      | onFlowAdded      | onFlowUpdate | onFlowDelete
InPacket  | onInPacketadded  | -            | -
OutPacket | onOutPacketadded | -            | -
```

## 5.Requestの実装ガイドライン

* Driverに独自のREST IFを追加する場合の実装方法です。  
具体的な実装はAggregator,LearningSwitchなどを参照してください。  

<必要な処理>
* ①クラス変数として 下記parserを定義
```
   protected final RequestParser<IActionCallback> parser;
```

* ②コンストラクタにてparserを初期化
```
        parser = createParser();
```

* ③createParserメソッドにRequest処理を記載する。
　１．２．３．について必要分記載する。
```
        private RequestParser<IActionCallback> createParser() {
          return new RequestParser<IActionCallback>() { {
            addRule(Method.GET, 　<---１． Actinの指定(GET,POST,PUT,DELETE)
                    "fdb",        <---２． pathの指定
                    new IActionCallback() {
                    @Override
                    public Response process(
                      final RequestParser<IActionCallback>.
                      ParsedRequest parsed) throws Exception {
                        return getFdb(); <---３． 実処理を行うメソッドの記述
                      }
                   });
            }};
        }
```
* ④ onRequestメソッドをoverrideする。  
　③のメソッドをコールする  