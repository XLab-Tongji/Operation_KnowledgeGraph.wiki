# High-level Design (概要设计规约)

## Prototype Design (原型设计)

- Home Page

![image-20181105170051077](./images/mockup-main.png)

- Signed Page

![image-20181105170123596](./images/mockup-signed.png)

- Sidebar

![image-20181105170133997](./images/mockup-sidebar.png)

- Sidebar

![image-20181112213235889](./images/mockup-newsidebar.png)

- Knowledge Graph

![image-20181105185311561](./images/mockup-graph.png)

- Data Set Graph

![image-20181112213111277](./images/mockup-TimeSeries.png)

## Business Architecture (业务架构)

![business architecture](./images/BusinessArchitecture.png)


## Technology Architecture (技术架构)

![technology architecture](images/TechnologyArchitecture.png)

## Deployment Topology (部署结构)

![deployment topology](images/DeploymentTopology.png)

## Data Models (数据建模)

### Entity-Relation Design (实体-关系设计)



![](images/ER_Deploy.png)





<center><img src="images/ER_Causation.png" width="460px"></center>



### Database Design (数据库设计)

基于图形数据库 **Neog4j** 进行数据库设计，以“节点空间”来表达领域数据——相对于传统的模型表、行和列来说，节点空间是很多节点、关系和属性（键值对）构成的网络。

#### Service_Node:

|   Column   |  Type  | Description  |
| :--------: | :----: | :----------: |
|    name    | String | name of node |
| nameSpace  | String |              |
|    port    | String | port of node |
| targetPort | String |              |
|    type    | String | type of node |

#### Container_Node


|    Column     |  Type  | Description  |
| :-----------: | :----: | :----------: |
|     name      | String | name of node |
| ArrayListAdd  | String |              |
| ArrayListDrop | String |              |
|  volumeMount  | String |              |
|     type      | String | type of node |

#### Deployment_Node


|    Column     |  Type  |    Description    |
| :-----------: | :----: | :---------------: |
|     name      | String |   name of node    |
|   nameSpace   | String |                   |
| containerPort | String | port of container |
|     image     | String |                   |
|     type      | String |   type of node    |

#### Relation

| Column |  Type  |   Description    |
| :----: | :----: | :--------------: |
|  type  | String | type of relation |

#### Causation_Node

| Column |  Type  | Description  |
| :----: | :----: | :----------: |
|  name  | String | name of node |
|  type  | String | type of node |


#### Dateset

| Column |  Type  |      Description      |
| :----: | :----: | :-------------------: |
|  name  | String |     name of node      |
|  type  | String |     type of node      |
|  path  | String | path of the .csv file |
|  from  | String |                       |
|   to   | String |                       |

#### Metric

| Column |  Type  | Description  |
| :----: | :----: | :----------: |
|  name  | String | name of node |

#### System

| Column |  Type  | Description  |
| :----: | :----: | :----------: |
|  name  | String | name of node |
|  type  | String | type of node |

## Interface Specifications （接口规约）

### 1 *api/k8s/availableNodes*   

#### Description (接口描述)

返回所有可用的节点。

|                |          |
| -------------- | -------- |
| Request Method | Get      |
| Authorization  | Required |

#### Parameters (参数)

None

#### Responses (返回结果)

| Code | Description         | Schema           |
| :--: | :------------------ | :--------------- |
| 200  | Successful response | nodes : [String] |

#### Request Sample (示例请求)

```
api/k8s/availableNodes
```

#### Response Sample (示例结果)

```
{

  "nodes" : [
      {
          "node_id": "";
          "node_name": "";
      }
  ]

}

```

------

### 2 *api/k8s/getServices*   

#### Description (接口描述)

返回所有正在进行的服务。

|                |          |
| -------------- | -------- |
| Request Method | Get      |
| Authorization  | Required |

#### Parameters (参数)

None

#### Responses (返回结果)

| Code | Description         | Schema              |
| :--: | :------------------ | :------------------ |
| 200  | Successful response | services : [String] |

#### Request Sample (示例请求)

```
api/k8s/getServices
```

#### Response Sample (示例结果)

```
{

  "services" : [
      {
          "service_id" : "";
          "service_name" : "";
      }
  ]

}

```

------

### 3 *api/k8s/getService_Node*   

#### Description (接口描述)

获取某一节点上正在运行的服务。

|                |          |
| -------------- | -------- |
| Request Method | Get      |
| Authorization  | Required |

#### Parameters (参数)

| Name | Located in | Description | Required | Schema |
| :--: | :--------: | :---------- | :------: | :----- |
|  id  |   query    | node id     |   Yes    | String |

#### Responses (返回结果)

| Code | Description         | Schema              |
| :--: | :------------------ | :------------------ |
| 200  | Successful response | services : [String] |

#### Request Sample (示例请求)

```
api/k8s/getService_Node/:id
```

#### Response Sample (示例结果)

```
{

  "services" : [
      {
          "service_id" : "";
          "service_name" : "";
      }
  ]

}

```

------