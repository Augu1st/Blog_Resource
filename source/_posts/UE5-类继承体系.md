---
title: UE5 类继承体系
date: 2025-11-04 16:47:35
tags:
    - UE5
categories:
    - UE5/架构
description: 简单分析一下UE5的类继承体系
---
## UE5-类继承体系 | 笔记

### UObject : 类继承体系的根

UE5中几乎所有类都直接或间接继承自UObject，可以说是UE5的“奇点”。

特点：不能放置于关卡中

提供了最基础、最核心的服务：**垃圾回收、反射系统、序列化、网络复制、默认属性编辑器**

***

###  AActor 和 UActorComponent 演员和组件

从UObject出发，产生了两个最重要的分支：
&ensp; **AActor,可以直接放置在场景中，子类前缀均为A**
&ensp; **UActorComponent，不能独立放置于场景中，必须依附于某个AActor（或其子类）**

首先说明AActor及其部分子类

####  AActor
可以放置在场景中的实体

特点：
-拥有Transfrom（变换，即位置、旋转、缩放）
-拥有生命周期（BeginPlay,Tick,EndPlay）
-可以包含组件

#### APawn 

代表一个可以被控制的实体（玩家/AI）
特点：可以被一个AController拥有，并在场景中进行移动等操作

#### ACharacter

继承自APawn,专为“人形角色”设计的强化版
特点：内置了骨骼网格、运动组件、胶囊体组件，用于处理更复杂的运动的物理碰撞

```cpp
//Character.h
private:
	/** The main skeletal mesh associated with this Character (optional sub-object). */
	UPROPERTY(Category=Character, VisibleAnywhere, BlueprintReadOnly, meta=(AllowPrivateAccess = "true"))
	TObjectPtr<USkeletalMeshComponent> Mesh;

	/** Movement component used for movement logic in various movement modes (walking, falling, etc), containing relevant settings and functions to control movement. */
	UPROPERTY(Category=Character, VisibleAnywhere, BlueprintReadOnly, meta=(AllowPrivateAccess = "true"))
	TObjectPtr<UCharacterMovementComponent> CharacterMovement;

	/** The CapsuleComponent being used for movement collision (by CharacterMovement). Always treated as being vertically aligned in simple collision check functions. */
	UPROPERTY(Category=Character, VisibleAnywhere, BlueprintReadOnly, meta=(AllowPrivateAccess = "true"))
	TObjectPtr<UCapsuleComponent> CapsuleComponent;
```

#### AController

负责控制一个Pawn。本身没有实体，只是一个逻辑处理器。
**APlayerController**:代表玩家的输入和视角。处理鼠标、键盘输入，管理HUD。
**AAIController**:用于控制AI的行为，通常与行为树、黑板等AI模块配合使用。

#### AGameModeBase
定义了游戏的规则。只存在于服务器上，决定了关卡使用的地图、角色、控制器等等。

***

下面说明UActorComponent及部分子类

#### UActorComponent

鼓励开发者将功能拆分为一个个可复用的组件，像搭积木一样组装到Actor上，如：骨骼网格体组件、Gameplay能力组件、胶囊体组件等等。每个组件承担各自的功能，互不影响。降低系统的耦合性，提高代码的复用性、健壮性。

#### USceneComponent

场景组件，拥有Transfrom,可以构成层级关系，是其他许多可视化组件的基础。
通常一个Actor的RootComponent就是SceneComponent。

#### UPrimitiveComponent

继承自USceneComponent，是拥有**几何形状**和**碰撞** 的基础。
**UStaticMeshComponent**：静态网格体组件，用于放置一个静态的3D模型。
**USkeletalMeshComponen**：骨骼网格体组件，用于放置可以播放动画的角色模型。
**UBoxComponent/UCapsuleComponent/...** :盒体/胶囊体碰撞等组件，用于定义碰撞体积。

### 其他重要的顶层类

**UWorld**：代表一个关卡或一个世界场景。它包含了所有的Actor和它们之间的关系。
**UGameInstance**：游戏运行时最高级别的管理器，从游戏启动到关闭一直存在。适合存放全局的游戏状态，比如玩家档案、好友列表等。
**UDataAsset/UDataTable**：用于存储和管理游戏数据（如武器属性、角色属性）的纯数据类。



