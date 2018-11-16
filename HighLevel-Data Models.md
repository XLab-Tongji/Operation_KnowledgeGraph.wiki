# High-level Design (概要设计规约)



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

