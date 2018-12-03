# High-level Design (概要设计规约)

## Prototype Design (原型设计)

![image-20181105170051077](./images/mockup-main.png)

![image-20181105170123596](./images/mockup-signed.png)

![image-20181105170133997](./images/mockup-sidebar.png)

![image-20181112213235889](./images/mockup-newsidebar.png)

![image-20181105185311561](./images/mockup-graph.png)

![image-20181112213111277](./images/mockup-TimeSeries.png)

## Business Architecture (业务架构)

![business architecture](./images/BusinessArchitecture.png)


## Technology Architecture (技术架构)

![technology architecture](images/TechnologyArchitecture.png)

## Deployment Topology (部署结构)

Deployment Topology shows how the whole project is deployed in the physical environment, including servers, VMs/containers, networks, key components, etc. A overview picture is required to show the topology. Here is a sample picture of Deployment Topology:

![deployment topology](images/outline_design/deployment_sample.png)

## Data Models (数据建模)

### Entity-Relation Design (实体-关系设计)

#### 1. 部署模块的实体-关系图



![](./images/ER_SCD_NoPK.png)



#### 2. 其他节点实体-关系图

##### 2.1 总体设计



![](./images/ER_Node.png)



##### 2.2 详细设计



![](./images/ER_ADR_Failure.png)



![](./images/ER_ADR_TestCase.png)



![](./images/ER_PR_NoPK.png)



![](./images/ER_Re_Failure.png)



![](./images/ER_RR_NoPK.png)



### Database Design (数据库设计)

基于图形数据库 **Neog4j** 进行数据库设计，以“节点空间”来表达领域数据——相对于传统的模型表、行和列来说，节点空间是很多节点、关系和属性（键值对）构成的网络。

#### Node: Deployment_Node, Container_Node, Service_Node

#### Relation: deploy

![deployment_container_service](./images/DB_Deploy.png)

#### Node: Re_Node, Performance_Node

#### Relation: rel

![](./images/DB_Perfomance_Re.png)

#### Node: TestCase_Node, ADR_Node

#### Relation: rel

![](./images/DB_TestCase_ADR.png)

>如果做得没错再继续做。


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