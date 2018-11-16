# Requirement Specification (需求规约)

**修订历史记录：**

| 编写日期 | SEPG | 版本 | 说明 | 作者 | 评审时间 | 评审参与人员 | 评审后修改批准日期 | 确认签字人员 |
| -------- | ---- | ---- | ---- | ---- | -------- | ------------ | ------------------ | ------------ |
|          |      |      |      |      |          |              |                    |              |
|          |      |      |      |      |          |              |                    |              |
|          |      |      |      |      |          |              |                    |              |

>课堂笔记：
>
>SEPG：软件工程过程组——对规约进行评审的人员，一般不属于这个项目组，对项目质量进行控制、批准参与。
>
>评审人员：对规约有模糊的点进行修改。

## Project Introduction (项目介绍)

>课堂笔记：
>
>项目介绍包括目的、项目范围等，项目范围包括功能、非功能、接口。

The detailed introduction of the project, the following information are required to mentioned:

- background
- purpose of the project
- target users
- boundary of the project (what to project will do and what the project won't do)

## 整体描述

>课堂笔记：
>
>项目特点、特色、运行环境等

## 系统与其他系统的接口



## Rquirement Analysis (项目需求分析)

Using a KAOS diagram to decompose the project form high-level goals to user scenarios. 

![KAOS](./images/RS_KAOS.png)

## Use Case Analysis (用例分析)



![Use Case](./images/RS_UseCase.png)

------

### 用例名称: _输入信息_

#### 用例编号

InputDataUC1

#### Description

该用例允许管理员向系统中输入信息

#### Participants

管理员

#### Pre-condition 

管理员成功登入系统

#### Process Flow

##### Basic Flow

1. 如果管理员选择自动化信息输入，跳转到用例“自动化信息输入”
2. 否则跳转到用例“手工输入”

##### Alternative Flow

1. 管理员可以在任意时刻退出系统

#### Post-Condition

无

#### Exceptions (Optional)

无

------

### 用例名称: _自动化信息输入_

#### 用例编号

InputDataUC2

#### Description

该用例允许管理员使用自动化信息输入

#### Participants

管理员

#### Pre-condition 

管理员成功登入系统

#### Process Flow

##### Basic Flow

1. 管理员选择通过文件输入，跳转到用例“文件输入”

##### Alternative Flow

1. 管理员可以在任意时刻退出系统

#### Post-Condition

无

#### Exceptions (Optional)

无

## 非功能需求描述



## 其他需求等