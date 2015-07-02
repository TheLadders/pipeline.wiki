SSH
ssh -i ~/.ssh/flux-capacitor.pem ubuntu@52.27.56.210
scp -i ~/.ssh/flux-capacitor.pem -v -r sparkafterdark.com ubuntu@52.27.56.210:/home/ubuntu/apache/html/

Java
sudo apt-get install default-java

ZooKeeper (2181, 2812)
nohup ./bin/zookeeper-server-start ./etc/kafka/zookeeper.properties &
./bin/zookeeper-shell localhost:2181

# Cleanup
rm -rf /var/cust-eng/zookeeper/data/singleNode
rm -rf /var/cust-eng/kafka/data/?  (remove .lock, as well)

Kafka (9092, 9093, 8082)
# Start Kafka Brokers
jps
nohup ./bin/kafka-server-start ./etc/kafka/server0.properties &
nohup ./bin/kafka-server-start ./etc/kafka/server1.properties &

# Start Schema Regsitry
nohup ./bin/schema-registry-start ./etc/schema-registry/schema-registry.properties &

# Start Rest Server
nohup ./bin/kafka-rest-start ./etc/kafka-rest/kafka-rest.properties &

# Create Topic
# ./bin/kafka-topics --zookeeper localhost:2181 --create --topic likes --partitions 1 --replication-factor 1

# Remove Topic
./bin/kafka-topics --zookeeper localhost:2181 --delete --topic likes
./bin/kafka-console-producer --broker-list 52.27.56.210:9092,52.27.56.210:9093 --topic likes --property value.schema='{"type":"record","name":"myrecord","fields":[{"name":"f1","type":"string"}]}'

{"f1": "value1"}
{"f1": "value2"}
{"f1": "value3"}

./bin/kafka-console-consumer --topic sad_likes \
             --zookeeper localhost:2181 \
             --from-beginning

# Test Services
curl "http://52.27.56.210:8082/topics"
telnet 52.27.56.210 9092

# Put Data on Kafka Topic
curl -X POST -H "Content-Type: application/vnd.kafka.v1+json" \
  --data '{"records":[{"value":"1234"}]}' "http://52.27.56.210:8082/topics/likes"

# Create a Consumer Group Instance
curl -X POST -H "Content-Type: application/vnd.kafka.v1+json" \
  --data '{"format":"binary"}' "http://52.27.56.210:8082/consumers/test-consumer"

# Retrieve Data from Consumer Group Instance
curl -H "Accept: application/vnd.kafka.binary.v1+json" \
  "http://52.27.56.210:8082/consumers/test-consumer/instances/[consumer-group-instance]/topics/likes"

# Clean up
rm -rf /var/cust-eng/kafka/data/server0


ElasticSearch (9200, 9201)
** Make sure dynamic groovy is disabled!!
*** Hackers!!

nohup ./bin/elasticsearch es.config=./config/elasticsearch0.yml &
nohup ./bin/elasticsearch es.config=./config/elasticsearch1.yml &

curl '52.27.56.210:9200'
curl '52.27.56.210:9201'
curl '52.27.56.210:9200/_cat/health?v'
curl '52.27.56.210:9201/_cat/health?v'

Cassandra (9160, 9042)
jps

./bin/cqlsh

DROP KEYSPACE IF EXISTS sparkafterdark;
CREATE KEYSPACE sparkafterdark WITH REPLICATION = { 'class': 'SimpleStrategy',  'replication_factor':1};
use sparkafterdark;

#TODO:  Add time of actual rating (not batch time)
DROP TABLE IF EXISTS likes;
CREATE TABLE likes (fromAndToUserId string PRIMARY KEY, fromUserId int, toUserId int);
INSERT INTO likes (fromUserId, toUserId) VALUES (“100200”, 100, 200);
INSERT INTO likes (fromUserId, toUserId) VALUES (“101201”, 101, 201);

Apache (80)
https://help.ubuntu.com/lts/serverguide/httpd.html
Config:  /etc/apache2/apache2.conf
Spark After Dark config:  /etc/apache2/sites-available/sparkafterdark.conf
Enable a site:  a2ensite sparkafterdark

Enable a module:  a2enmod proxy
Enable a module:  a2enmod proxy_http

Test config:  apache2ctl configtest

Start:  sudo service apache2 start
Restart:  sudo service apache2 restart

Route 53
sparkafterdark.com.    

Before:
Alias = YES
A Record:  s3-website-us-east-1.amazonaws.com.
Alias Hosted Zone ID: Z3AQBSTGFYJSTF

After:
52.27.56.210

Spark (Master 7077, Master UI:  8080, Worker UI:  8081)
$SPARK_HOME/spark-shell --master local[4] --jars ~/Downloads/spark-streaming-kafka-assembly_2.10-1.4.1.jar

Single node with Master and Worker:
Test if you can ssh localhost
If not, run the following:
ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa
	cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys
