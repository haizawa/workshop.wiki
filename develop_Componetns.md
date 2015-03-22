# 拡張例１

* LearningSwitchのマッチ条件にVLANIDを含める拡張例

　基本となるLearningSwitchは、mac学習のみでVLANIDは考慮しない。  
　ここではIn_packetにVLANが含まれている場合はflowのマッチ条件にVLANIDを付与する拡張を行っている。  
　Flowを設定するメソッドcreateOFPFlowを改造するだけでVLAN対応のLearningSwitchが出来上がる。  

https://github.com/o3project/odenos/blob/develop/src/main/java/org/o3project/odenos/component/learningswitch/LearningSwitchVlan.java

#　拡張例2
* Attribute による拡張例


