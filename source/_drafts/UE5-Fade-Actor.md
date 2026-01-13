---
title: UE5 Fade Actor
tags:
    - UE5
categories:
    - UE5/development
description: 通过材质不透明遮罩实现对物体的虚化效果，实现角色始终可见
---
## Fade Actor 实现物体虚化 | Aura 学习笔记

很多情况下，玩家操控的角色与摄像机之间可能会闯入某些物体，阻挡了视野，或者让弹簧臂不停伸缩，让人烦心。因而，我们希望有一种方法，既不影响弹簧臂（视野不变），又能够看到角色。

### 1.透明材质

