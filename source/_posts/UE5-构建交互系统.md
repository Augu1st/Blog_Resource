---
title: UE5-构建交互系统
date: 2025-10-22 18:50:31
tags: 
 - UE5
categories: 
 - UE5/交互
description: 
 理解交互系统的核心需求，进而在UE5中搭建一个简单的交互系统
---
## UE5-构建交互系统 | 笔记

### 1. 什么是交互?

> 定义： 由玩家发起的，与游戏中的物体或角色产生的事件或动作

例子：  
&ensp;**1.魔兽世界**  
&emsp;①点击NPC开始对话
&emsp;②使用 ！/ ？ 引导
&emsp;③使用粒子效果提示可以互动 
&ensp;**2.霍格沃茨之遗**
&emsp;提示系统：①互动对象 ②对象状态 ③如何互动
***
### 2.交互系统的核心需求    

&ensp;**①通用且可拓展**
&emsp; *可以提供提示：对象信息；互动方式...*
&ensp;**②单独的按钮来启动交互**
&ensp;**③每个对象都能自定义交互方式**

***
### 3.检测交互范围

&emsp; 一般来说，角色会有一个交互范围，进入该范围的可交互对象会显示提示、交互UI等。因此需要以某种方式决定交互范围并持续检测。

#### (1) Trace: 检测场景中两个点/形状之间是否存在物体 
**按检测形状分:**<font color=blue size=3>Line Trace / Sphere Trace / Capsule Trace / Box Trace</font>
**按检测通道分：**
<center>
    <font color=blue size=3>
Visibility Channel（可见性通道）<br>
Camera Channel（摄像机通道）<br>
自定义Object Channels（对象通道）<br>
自定义Trace Channels（追踪通道）
    </font>
</center>
<br>

&emsp;  但是，Trace常用于检测线性范围内是否存在物体，例如用线性检测模拟子弹，不适合用于范围检测

#### (2) Collision Volumes: 检测某个体积与其他对象的碰撞情况
**按体积形状分**
<center>
<font color=blue size=3>
 盒体体积 / 球体体积 / 胶囊体体积 / 凸包体积 / 网格体体积
</font>
</center>
<br>
&emsp;  利用碰撞体积可以很好地检测某个范围内的各种对象（前提是正确处理检测通道 😂）<br>

>**蓝图：** 调用 OnComponentBeginOverlap / OnComponentEndOverlap

>**C++：** 实现以下两个动态多播委托的回调函数并绑定（以Sphere为例）
```cpp
DECLARE_DYNAMIC_MULTICAST_SPARSE_DELEGATE_SixParams( 
FComponentBeginOverlapSignature, UPrimitiveComponent, OnComponentBeginOverlap, 
UPrimitiveComponent*, OverlappedComponent, AActor*, OtherActor, UPrimitiveComponent*, OtherComp, 
int32, OtherBodyIndex, bool, bFromSweep, const FHitResult &, SweepResult);

DECLARE_DYNAMIC_MULTICAST_SPARSE_DELEGATE_FourParams( 
FComponentEndOverlapSignature, UPrimitiveComponent, OnComponentEndOverlap, 
UPrimitiveComponent*, OverlappedComponent, AActor*, OtherActor, UPrimitiveComponent*, OtherComp, 
int32, OtherBodyIndex);

UFUNCTION()
virtual void OnSphereOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);

UFUNCTION()
virtual void OnSphereEndOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex);

//绑定回调函数到委托
Sphere->OnComponentBeginOverlap.AddDynamic(this, &AItem::OnSphereOverlap);
Sphere->OnComponentEndOverlap.AddDynamic(this, &AItem::OnSphereEndOverlap);
```
<br>

***
### 4.交互方式

&emsp; 能够检测到可交互对象后，角色需要某种方式来触发与该对象的交互。而符合上述的核心需求的实现方式，非接口莫属。
&emsp; 在C++中，以UInterface为基类，创建新的接口InteractInterface:
```cpp
UINTERFACE(MinimalAPI)
class UInteractInterface : public UInterface
{
    GENERATED_BODY()
};

class SLASH_API IInteractInterface
{
    GENERATED_BODY()

    /* 交互接口 */
    UFUNCTION(BlueprintNativeEvent) //C++/蓝图均可实现
    virtual void Interact();

    virtual void ShowPromptWigdet();//显示交互UI

    virtual void HidePromptWidget();//隐藏交互UI
    //其他可实现的接口...
}
```
&emsp; 通过这种方式，可交互物体可以在C++或蓝图中自由地实现交互事件的逻辑，角色只需要想办法调用接口即可，从而实现了核心需求中的通用性和可拓展性。
&emsp; 关于角色如何调用接口，最简单的实现就是绑定一个输入，专门用来调用交互接口：
```CPP
//我的游戏Demo Slash中的源码
void ASlashCharacter::Interact()
{
    //InteractTarget：当前可交互对象
	if (InteractTarget) {
		IInteractInterface::Execute_Interact(InteractTarget,this);
	}
}
```
***
### 5.交互系统设计

&ensp; 有了上述理论的支撑，现在我们可以着手设计一个逻辑简单，但具有高泛用性和扩展性的交互系统了：
<center>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/2025/10/22/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F%E7%A4%BA%E6%84%8F%E5%9B%BE.png?raw=true width=600>
</center>

&ensp; 如图所示，系统定义了两个距离：**交互提示距离**，**可交互距离**
&ensp; <font color=red>交互提示距离：</font>进入该范围的可交互对象，会出现外观/UI上的变化，提示角色该对象是可交互的。如：边缘高光、闪光点等（图中以边缘红色轮廓线表示）
&ensp; <font color=red>可交互距离：</font>进入该范围的可交互对象，会显示交互UI,如：交互对象名称、交互按键等（图中以斜体文字表示）
&ensp; 这两个距离分别是两个 Sphere Collision的半径。

**例子**
&ensp;我的游戏Demo Slash中：
&ensp;以黄色闪光提示可交互对象：
<center>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/2025/10/22/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/hint.png?raw=true width=600><br>
图1
</center><br>
&ensp; 进入交互距离的对象会显示UI:
<center><br>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/2025/10/22/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/prompt1.png?raw=true width=500><br>
图2
</center>
<center>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/2025/10/22/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/prompt2.png?raw=true width=500><br>
图3
</center><br>

><font color=red>注意</font> 理论上角色可以同时和进入交互距离内的所有对象互动，但从游玩的合理性考虑，角色最好只能和最近的对象互动(图2只有中间的药剂显示了交互UI)。当然，针对不同的对象设计不同的交互数量也是很好的思路。
***

&ensp; 至此，一个简单的交互系统就成型了。虽说简单，但只要我们稍微回想一下，就会发现很多游戏中都用着同样或类似的系统，足以证明这套交互系统的强大。关于具体的实现，比如查找最近的可交互物体、显示/隐藏UI等，等以后有时间再写吧(懒)。<br>

&ensp; 鸣潮和刺客信条影中的交互提示：
<center>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/images/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/WW_HINT.png?raw=true height=300>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/images/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/WW_Prompt.png?raw=true height=300>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/images/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/ASS_Hint.png?raw=true width=400>
</center><br>


&ensp; *本文内容参考自Udemy课程 UE5:构建交互系统（RPG、魂类游戏）*
>&ensp; Augu1st: 作为本博客的第一篇文章，还是很有纪念意义的😎可喜可贺，再接再厉！
