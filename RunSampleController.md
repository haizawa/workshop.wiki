RunSampleController

# Restを使用したコントローラ作成例

### コンポーネント構成図
<pre>
  ---------------------------
   * Component & Connection Image :

    [AggregatedNetwork(Network)]
              |
        [Aggregator(Logic)]
              |
    [OriginalNetwork(Network)]
              |
      [DummyDriver(Driver)]
  ---------------------------
</pre>

### 実施手順
1. Networkのインスタンスを生成する.  (2つ)
<pre>
curl http://localhost:10080/systemmanager/components/OriginalNetwork \
-X PUT -d '{"type": "Network", "id": "OriginalNetwork"}'
curl http://localhost:10080/systemmanager/components/AggregatedNetwork \
-X PUT -d '{"type": "Network", "id": "AggregatedNetwork"}'
</pre>

1. Aggregator(Logic)のインスタンスを生成する.
<pre>

</pre>
1. DummyDriver(Driver)のインスタンスを生成する.
<pre>

</pre>
1. Connectionを行う.
<pre>

</pre>
