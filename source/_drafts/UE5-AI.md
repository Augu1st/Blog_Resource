---
title: UE5 AI
tags:
    - UE5
    - AI
categories:
    - UE5/AI
---
## UE5 AI 相关

### BehaviorTree 行为树

#### Selector 选择器

从左到右依次执行子节点，直到有子节点成功，向父节点返回成功状态

#### Service 服务

按一定间隔时间执行，可以添加到节点上

#### Decoractor 装饰器

#### Sequence 序列
从左到右依次执行子节点直到子节点失败

#### Task 任务

### BlackBoard 黑板
用于储存行为树需要的某些关键信息

#### BlackBoard Key Selector 黑板键选择器

用于接收黑板传入的键值


### Environment Query System 环境查询系统

在查询者周围生成一些点，对这些点进行测试并打分，剔除不符合需求的点，选出得分最佳的点