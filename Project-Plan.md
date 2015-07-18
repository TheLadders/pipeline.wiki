## Deployment
### Docker-based 
* Owner = Fregly
* Still working through some final details of the Docker image in github.  Early version of the image already uploaded to DockerHub.  90% ready.
* Local DockerHub repo to avoid wifi congestion for 2-3GB image download

or

### Mesos/DDCOS + AWS/GCE
* Owner = Jason Swartz and Evan Chan
* Should strive for this if possible.  Everyone loves Mesos and DCOS!
* Requires pre-warming Mesos/DCOS+AWS for all students the day before given the long (and error-prone) provisioning process
* Mesos CLI requires python and a few python packages installed locally (this took me a while to undo my crappy installation of python - thanks, Jason Swartz!)
* Backup for CLI is Docker-based client with consistent python libraries installed.  However, this leads to potential boot2docker installation issues on individual laptops.  (Might as well just do everything in Docker?)

## Data Simulation Script
### Kafka Rest API (Owner = Ewen/Jesse)
* Currently works in Docker image
* DCOS+AWS does not install Kafka Rest Proxy with currently "dcos package install kafka" on Mesos
* Likely requires a separate service (marathon-based?) as well as public slaves
* Lots of existing training examples use Python/curl + REST

or

### Java API (Owner = Ewen/Jesse) ###
* Better suited to a Scala conference (thin Scala layer around Java API)

## Notebook Demos
* spark-notebook
* apache zeppelin
* or both!

## Workshop Talks

### Deployment
* Docker (Fregly/Ryan?)

and/or

* Mesos/DCOS + AWS/GCE (Jason/Evan?)

### Notebooks (60 mins)
* Spark-Notebook:  Andy will be in town to give his talk
* Apache Zeppelin - Moon Soo Lee (creator of Zeppelin) just moved to SF.  (I'm trying to get him to come talk.)

### Kafka (60 mins)
* Ewen and Jesse to demo and present technical deep dive of Kafka
* Ewen and Jesse to create Kafka producer against dating dataset

### Play Framework (30 mins)
* Nilanjan to demo and present technical deep dive of Play

### Job Server (30 mins)
* Evan to demo and present technical deep dive of Spark Job Server
* Demo submitting the live Kafka Spark Streaming app that we'll be using

### Kafka + Spark Streaming (30 mins)
* Fregly to demo and present technical deep dive of Spark Streaming, Kafka-Spark Streaming Connector, KafkaRDD

### Spark Core, Spark SQL/DataFrames (light), Spark MLlib/GraphX (30 mins)
* Fregly to present technical deep dive of Spark SQL and DataFrames API
* Lots of demos analyzing the data that comes in from the stream
* Summary statistics, Matrix Factorization, PageRank

### Cassandra + Spark SQL/DataFrames (heavy) and Data Sources API (60 mins)
* Ryan and Evan to present technical deep dive of Cassandra-Cassandra-Spark SQL Connector

## TODOs
### Jason Swartz
* Jason to document the Mesos/DCOS/AWS Setup Process more fully on the wiki - including web-based, public-facing Kafka REST API, Zeppelin, and spark-notebook 
* Jason to get the Mesos/DCOS/AWS deployment environment working
* Jason to hopefully get authorization from Mesosphere to sponsor the AWS costs for everyone (~50 students?)

### Chris Fregly
* Fregly to continue working on Docker deployment
* Fregly to finalize Zeppelin-based notebook demos
* Fregly to work with IBM to discuss Live Streaming (~500-1000 students?)
* Fregly to finalize Cassandra setup scripts (Keyspace, ColumnFamily, etc) 
* Fregly to work with Moon Soo Lee to come talk about Zeppelin

### Ewan and Jesse
* Ewen and Jesse to work with Jason to get Kafka REST Proxy 

### Andy
* Andy to work with Jason to get spark-notebook installed on Mesos/DCOS/AWS

### Evan Chan
* Evan to work with Jason to get public-facing connectivity to Cassandra 
* Evan to document setting up the Cassandra CLI to connect to Cassandra running on Mesos/DCOS/AWS
* Evan to finalize Spark Job Server, Spark SQL/DataFrames demo and training materials 

### Nilanjan
* Nilanjan to develop a small Play app against the demo dataset - perhaps a kafka topic/partition viewer?