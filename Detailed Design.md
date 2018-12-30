# Detailed Design (详细设计规约)

- [x] 时序图
- [x] 包图/类图
- [ ] 算法设计（没有可以直接删掉）

## Process Flow Design （过程流设计）

#### 用例: 上传 yaml 部署文件

![uploadYaml](./images/detailed-design/sequence/seq_uploadYaml.png)

#### 用例：上传 json 服务调用关系文件

![uploadYaml](./images/detailed-design/sequence/seq_uploadJson.png)

#### 用例：上传 csv 数据集文件

![uploadYaml](./images/detailed-design/sequence/seq_uploadCsv.png)

#### 用例：手工输入

![uploadYaml](./images/detailed-design/sequence/seq_inputRelation.png)

#### 用例：查看实体/关系信息

![uploadYaml](./images/detailed-design/sequence/seq_viewER.png)

#### 用例：查看时间序列图

![uploadYaml](./images/detailed-design/sequence/seq_viewTimeSerial.png)

## Algorithm Design (算法设计)

In some projects there will be some complicated algorithms. This section is used for the specification of the algorithm including the following information (all of these items are optional) :

- backgroud (surveys or proto-algorithm introduction)
- algorithm framework (flowchart of pseudocde)
- dataset
- dimensions & weight
- key steps

## Class Design (类设计)

### Package Diagram

![package](./images/detailed-design/class/package.png)



### File Upload Module



![cla_upload](images/detailed-design/class/cla_upload.png)

### FileUploadController

*controller*

_public class **FileUploadController**_

The uploading file controller in the system.

#### Fields

| Modifier and Type | Field | Description |
| :-- | :-- | :-- |
| *private Neo4jController* | neo4jController | neo4j database controller |

#### Methods

> dealYamlFile

*public void dealYamlFile(File yaml, String systemName)*

Deal the yaml format file.

**returns**

void

**parameters**

File yaml, String systemName

> dealCsvFile

*pubic void dealCsvFile(File csv, String systemName)*

Deal the csv format file.

**returns**

void

**parameters**

File csv, String systemName

> dealJsonFile

*pubic void dealJsonFile(File json, String systemName)*

Deal the json format file.

**returns**

void

**parameters**

File json, String systemName

------

### Neo4jController

*neo4jcontroller*

_public class **Neo4jController**_

The neo4j database controller in the system.

#### Fields

| Modifier and Type     | Field       | Description                 |
| :-------------------- | :---------- | :-------------------------- |
| *private NodeDAO*     | nodeDAO     | Node data access object     |
| *private RelationDAO* | relationDAO | Relation data access object |

#### Methods

> addDeploymentNode

*public int addDeploymentNode(String label, String  controllerPort, String name, String nameSpace, String image)*

Add deployment node.

**returns**

node ID

**parameters**

String label, String  controllerPort, String name, String nameSpace, String image

> addContainertNode

*public int addContainerNode(String label, String name, String volumeMount, ArrayList arrListAdd, ArrayList arrListDrop)*

Add container node.

**returns**

node ID

**parameters**

String label, String name, String volumeMount, ArrayList arrListAdd, ArrayList arrListDrop

> addServiceNode

*public int addServiceNode(String label, String port, String name, String nameSpace, String targetPort)*

Add service node.

**returns**

node ID

**parameters**

String label, String port, String name, String nameSpace, String targetPort

> addSystemNode

*public int addSystemNode(String name)*

Add system node.

**returns**

node ID

**parameters**

String name

> addYamlRelation

*public HashMap<String, Object> addYamlRelation(int deploymentID, int containnerID, int serviceID, int systemID)*

Add relation of node included in yaml file.

**returns**

information of relation

**parameters**

int deploymentID, int containnerID, int serviceID, int systemID

> addMetricNode

*public HashMap addMetricNode(String type, String  podName, String metricName, String dataName, String relationName) *

Add metric node.

**returns**

node information

**parameters**

String type, String  podName, String metricName, String dataName, String relationName

> addMetricRelation

*public HashMap<String, Object> addMetricRelation(int sourceID, int targetID, String relationship)*

Add metric relation.

**returns**

relation information

**parameters**

int sourceID, int targetID, String relationship

> addDataSetNode

*public Boolean addDataSetNode(String filePath, String name, String system)*

Add data set node.

**returns**

node information

**parameters**

String filePath, String name, String system

> addServiceRelation

*public Boolean addServiceRelation(String name, ArrayList\<String> arrList)*

Add service relation.

**returns**

relation information

**parameters**

String name, ArrayList\<String> arrList

> getLable

*public HashMap<String, List<HasMap<String, Object>>> getLable(String label)*

Get.

**returns**

All nodes which have the same label and their relations.

**parameters**

String label

> csvOperationData

*public HashMap<String, ArrayList> csvOperationData(String filePath)*

Get operation data time serial diagram needs.

**returns**

All operation data.

**parameters**

String filePath

> podToMetric

*public Boolean podToMetric(String type, int ID, String podName)*

add pod to metric relation.

**returns**

success/fail

**parameters**

String type, int ID, String podName

> metricToDataset

*public Boolean metricToDataset(int ID, String dataBaseName, String, resultName)*

add metric to dataset relation.

**returns**

success/fail

**parameters**

int ID, String dataBaseName, String, resultName

------

### Relation Input Module

![iputre](./images/detailed-design/class/cla_inputRelation.png)

### InputRelController

*controller*

_public class **InputRelController**_

The relation input controller in the system.

#### Fields

| Modifier and Type         | Field           | Description               |
| :------------------------ | :-------------- | :------------------------ |
| *private Neo4jController* | neo4jController | neo4j database controller |

#### Methods

> addMetric

*public HashMap addMetric(String type, String podName, String metricName, String datasetName, String relationName)*

Add the metric node.

**returns**

The information of the newly added metric node. 

**parameters**

String type, String podName, String metricName, String datasetName, String relationName

----

### View Information Module

![view](./images/detailed-design/class/cla_view.png)

### ViewController

*controller*

_public class **ViewController**_

The information view controller in the system.

#### Fields

| Modifier and Type         | Field           | Description               |
| :------------------------ | :-------------- | :------------------------ |
| *private Neo4jController* | neo4jController | neo4j database controller |

#### Methods

> getEntitiesAndRelations

*public HashMap<String, List<HasMap<String, Object>>> getEntitiesAndRelations(String entityName)*

Get all nodes which have the same label.

**returns**

All nodes which have the same label and their relations.

**parameters**

String entityName

> addMetric

*public HashMap<String, List<HasMap<String, List>>> getOperationData(String datasetName)*

Get operation data time serial diagram needs.

**returns**

All operation data.

**parameters**

String datasetName

------

### RelationDAO

*DAO*

_public class **RelationDAO**_

The relation access object in the system.

#### Methods

> addRelation

*public HashMap<String, Object> addRelation(int, int, int, int)*

*public Boolean addRelation(String name, ArrayList<String> arrList)*

*public Map<String, Object> addRelation(int, int, String)*

*public List<Map<String, Object>> getRelationsByLabel(String label)*

Add relation.

------

### NodeDAO

*DAO*

_public class **NodeDAO**_

The node access object in the system.

#### Methods

> addNode

*public int addNode(String ... args)*

*public int addNode(String, String, String, List, List)*

Add node.

>getNodesByLabel

*public List<Map<String, Object>> getNodesByLabel(String label)*