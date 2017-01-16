1) zookeeper, kafka

step1 : zookeeper 설치 확인
> 알아서 설치하거나 kafka에서 제공하는 embedded zookeeper 이용

step2 : kafka install

kafka 설치 서버에 쌓일 데이터와 로그를 감안해 디스크 크기를 설정하는 게 좋음. 

data 및 log 관련 디렉토리는 별도의 disk를 이용하는 게 관리에 용이함.

초당 최대 100MB의 메시지 전송을 위한 설정..

> memory : 4G 이상(2G도 가능) : Default Heap Memory Size -Xmx1G -Xms1G

> Disk : 많을수록 좋음. 성능 up을 위해서는 mount point가 다른 디스크를 이용하는 편이 좋음

> CPU : 별도 제한은 없음(Kafka가 cpu를 많이 사용하는 편은 아님) 

> Network Bandwith : 1Gbits/sec (초당 100MB 전송 가능한 네트웍 대역)

> JDK : 1.7 이상


step3 : kafka install

> 1. download tar ball

>> kafka_scalaverstion-kafkaversion.taz : kafka_2.10-0.9.0.1.tgz / kafka_2.10-0.10.1.1.tgz

>> wget https://www.apache.org/dyn/closer.cgi?path=/kafka/0.9.0.1/kafka_2.10-0.9.0.1.tgz

>> `http://www.joinc.co.kr/w/man/1/wget`

>> `-o, --output-file=FILE (message를 지정한 file에 남김)`

>> `-a, --append-output=FILE (message를 지정한 file에 addpend 형태로 남김)`

> 2. check zookeeper (embedded zookeeper의 경우 zookeeper.properties 수정)

>> zookeeper.properties(주요설정) : dataDir, clientPort, maxClientCnxns, initLimit, syncLimit, server.{id}

>> server.properties(kafka, 주요설정) : broker.id, listeners, log.dirs, zookeeper.connect, zookeeper.connection.timeout.ms, log.retention.hours. log.retention.bytes, message.max.bytes, replica.fetch.max.bytes, auto.create.topics.enable, num.partitions, default.replacation.factor, delete.topic.enable

> 3. Start/Stop Kafka(zkp in kafka)

>> zkp start : nohub ./zookeeper-server-start.sh ./config/zookeeper.properties &

>> zkp stop : ./zookeeper-server-stop.sh

>> kafka start : nohup ./ kafka-server-start.sh ./config/server.properties & 

>> kafak stop : ./kafka-server-stop.sh

2) wso2cep

3) influxDB, grafana

script 1 - default system : selected mode

> 1 : already installed zookeeper, kafka, wso2cep

> 2 : embedded zookeeper in kafka, kafka, wso2cep

> 3 : new zookeeper, kafka, wso2cep

script 2 - additional system

influxDB, grafana, collectD, kafka-manager


`
var i = 0;
`
