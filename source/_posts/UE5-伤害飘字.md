---
title: UE5 伤害飘字
tags:
  - UE5
  - 游戏开发
categories:
  - UE5/Develpoment
date: 2025-11-16 10:32:51
description: 在UE5中实现伤害飘字
---

## UE5 伤害飘字 | Aura学习笔记

### 1.WBP_DamageText
1）在UI文件夹中新建用户控件 **WBP_DamageText** (以UserWidget为父类)；
2）添加 Overlay,在 Overlay 上添加 TextBlock ,命名为**Text_Damage**,并设为变量
3）将 Text_Damage 右上角设置从**填充屏幕**改为**自定义**
4）设置**Text_Damage**的字体、字号、轮廓等
5）添加动画轨道，给**Text_Damage**添加变换（平移、缩放）、不透明度等轨道，制作伤害漂字动画
6）增加函数，设置**Text_Damage**文本（注意浮点数的保留位数）
<center>
<img src=  width=400>
</center>
7）编辑事件蓝图，控件构建后播放动画


### 2. DamageTextComponent

制作好控件后，需要通过组件将其加入场景中。

1）在 UI/Widgets 中添加C++类： **DamageTextComponent** （父类：UserWidgetComponent）
2）声明蓝图实现函数,用于设置控件的伤害值文本：
```cpp
public:
    UFUNCTION(BlueprintImplementableEvent,BlueprintCallable)
    void SetDamageText(float Damage);
```
3）在编辑器中以**DamageTextComponent**为父类新增蓝图 **BP_DamageTextComponent**
&ensp;3.1 将控件类设置为 **WBP_DamageText**
&ensp;3.2 实现函数 *SetDamageText*：
<center>
<img src= width=500>
</center>

### 3.AuraPlayerController
使用**AuraPlayerController**生成伤害飘字

1）添加成员函变量**DamageTextComponentClass**，用于制定伤害飘字组件类
```cpp
private:
    UPROPERTY(EditDefaultsOnly)
    TSubclassOf<UDamageTextComponent> DamageTextComponentClass;
```
<br>

2）添加公共函数**ShowDamageText**，并在UFUNCTION宏中添加说明符Client,使该函数能够在客户端被调用

```cpp

//AuraPlayerController.h
public:
    UFUNCTION(Client,Reliable)
    void ShowDamageText(float DamageAmount,ACharacter* TargetCharacter);

//AuraPlayerController.cpp
//TargetCharacter：收到伤害的Actor
void AAuraPlayerController::ShowDamageText_Implementation(float DamageAmount,ACharacter* TargetCharacter)
{
	//IsValid会检查对象是否处于即将销毁状态
	if (IsValid(TargetCharacter) && DamageTextComponentClass)
	{
		UDamageTextComponent* DamageText = NewObject<UDamageTextComponent>(
            TargetCharacter,//外部对象
            DamageTextComponentClass);//生成的对象类
		DamageText->RegisterComponent();//注册组件，使得引擎可以管理
		DamageText->AttachToComponent(TargetCharacter->GetRootComponent(),FAttachmentTransformRules::KeepRelativeTransform);//依附于外部对象
		DamageText->DetachFromComponent(FDetachmentTransformRules::KeepWorldTransform);//再脱离外部对象
		DamageText->SetDamageText(DamageAmount);//设置文本内容
	}
}
```
<br>

3）在编辑器中设置 **DamageTextComponentClass** 为 **BP_DamageTextComponent**

### 4.在 AuraAttributeSet 中调用函数显示伤害飘字

```cpp
//AuraAttributeSet.cpp
void UAuraAttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
{
    //...

    if (Data.EvaluatedData.Attribute == GetIncomingDamageAttribute())
    {
    	const float LocalIncomingDamage = GetIncomingDamage();
    	SetIncomingDamage(0.f);
    	if (LocalIncomingDamage > 0)
    	{
    	    //处理受伤逻辑：受击/死亡
            //...
    	    //显示伤害飘字
    	    ShowFloatingText(EffectProps,LocalIncomingDamage);
    	}
    }
}

void UAuraAttributeSet::ShowFloatingText(const FEffectProperties& Props,float Damage)
{
    //自己受伤不显示飘字
	if (Props.TargetCharacter != Props.SourceCharacter)
	{
		if (AAuraPlayerController* PC = Cast<AAuraPlayerController>(Props.SourceController))
		{
			PC->ShowDamageText(Damage,Props.TargetCharacter);
		}
	}
}
```