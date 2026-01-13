---
title: UE5 执行计算类
tags:
  - UE5
  - GAS
categories:
  - UE5/GAS
date: 2025-12-03 17:58:57
description: 通过执行计算类实现强大的自定义属性计算逻辑
---

## Execution Claculation 执行计算类 | Aura学习笔记

### 1. UGameplayEffectExecutionCalculation
执行计算类是 GameplayEffect 的一种自定义计算类型，是修改属性最强大的一种方式，也是最具自定义性的方式。

**特点：**
1）能够捕获属性
2）能够改变多个属性
3）可编程
**限制：**
1）不能预测
2）只有 Instant 和 Periodic 效果能够使用
3）捕获属性时不会运行 **PreAttributeChange** ,任何该函数中的数值限制必须重新执行
4）只能运行在服务器上，由网络执行策略为 **Local Predicted/Server Initiated/Server Only** 的游戏效果触发

捕获属性时，可以选择是否进行快照：
**Snapshotting(Source)**
&ensp;-快照：当 GameplayEffec Effect Spec 被**创建**时捕获属性
&ensp;-非快照：当 GameplayEffec Effect Spec 被**应用**时捕获属性

对于 Target ,属性只能在应用时捕获。

### 2. 使用执行计算类
以ExecClac_Damage为例：

1）以**UGameplayEffectExecutionCalculation**为父类，新建C++类 **ExecClac_Damage**
2）添加构造函数，重写函数**Execute_Implementation**
```CPP
public:
    UExecCalc_Damage();

    virtual void Execute_Implementation(const FGameplayEffectCustomExecutionParameters& ExecutionParams,
    FGameplayEffectCustomExecutionOutput& OutExecutionOutput) const override;
```

3）捕获属性

在CPP文件中定义静态结构体，用于储存捕获的属性：
```CPP
struct AuraDamageStatics //不需要前缀F，也不许要引擎管理
{
    //以捕获Armor为例
    DECLARE_ATTRIBUTE_CAPTUREDEF(Armor);
    AuraDamageStatics()
    {
    	DEFINE_ATTRIBUTE_CAPTUREDEF(UAuraAttributeSet,Armor,Target,false);
    }
};

//通过静态函数获取，保证获取到同一结构体
static const AuraDamageStatics& DamageStatics()
{
    static AuraDamageStatics DStatics;
    return DStatics;
}
```
这里使用的两个宏 **DECLARE_ATTRIBUTE_CAPTUREDEF** 和 **DEFINE_ATTRIBUTE_CAPTUREDEF** 可以方便的创建属性和属性捕获定义：
```CPP
// GameplayEffectExecutionCalculation.h
// -------------------------------------------------------------------------
//	Helper macros for declaring attribute captures 
// -------------------------------------------------------------------------

#define DECLARE_ATTRIBUTE_CAPTUREDEF(P) \
    FProperty* P##Property; \
    FGameplayEffectAttributeCaptureDefinition P##Def; \

#define DEFINE_ATTRIBUTE_CAPTUREDEF(S, P, T, B) \
{ \
    P##Property = FindFieldChecked<FProperty>(S::StaticClass(), GET_MEMBER_NAME_CHECKED(S, P)); \
    P##Def = FGameplayEffectAttributeCaptureDefinition(P##Property, EGameplayEffectAttributeCaptureSource::T, B); \
}
```
S：捕获属性所属的类
P：要捕获的属性
T：从GameplayEffet的Source还是Target捕获
B：是否进行快照

定义好要捕获的属性后，在构造函数中加入要捕获的属性数组：
```CPP
UExecCalc_Damage::UExecCalc_Damage()
{
    RelevantAttributesToCapture.Add(DamageStatics().ArmorDef);
}
```


4）在 **Execute_Implementation** 中完成计算逻辑

```CPP
void UExecCalc_Damage::Execute_Implementation(const FGameplayEffectCustomExecutionParameters& ExecutionParams,
	FGameplayEffectCustomExecutionOutput& OutExecutionOutput) const
{
    //获取基本信息
    const UAbilitySystemComponent* SourceASC = ExecutionParams.GetSourceAbilitySystemComponent();
    const UAbilitySystemComponent* TargetASC = ExecutionParams.GetTargetAbilitySystemComponent();

    const AActor* SourceAvatar = SourceASC ? SourceASC->GetAvatarActor() : nullptr;
    const AActor* TargetAvatar = TargetASC ? TargetASC->GetAvatarActor() : nullptr;

    const FGameplayEffectSpec& Spec = ExecutionParams.GetOwningSpec();

    //定义评估变量，获取属性值时作为参数
    FAggregatorEvaluateParameters EvaluateParameters;
    EvaluateParameters.SourceTags = SourceTags;
    EvaluateParameters.TargetTags = TargetTags;

    float Armor = 0.f;//保存属性值的本地变量
    //尝试获取属性值
    ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(DamageStatics().ArmorDef,EvaluateParameters,Armor);
    Armor = FMath::Max(0.f,Armor);

    //计算逻辑
    ++Armor;

    //根据计算后的数据生成修饰符
    const FGameplayModifierEvaluatedData EvaluatedData(DamageStatics().ArmorProperty,EGameplayModOp::Additive,Armor);
    
    //将修饰符增加到输出数据
    OutExecutionOutput.AddOutputModifier(EvaluatedData);
}

```
5）在GE_Damage中新增执行符，选择自定义的执行计算类**ExecClac_Damage**
