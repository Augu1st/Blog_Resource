---
title: UE5-自定义增强输入组件
tags:
  - UE5
  - 游戏开发
  - GAS
categories:
  - UE5/GAS
description: 使用 DataAsset 管理 InputAction 与 GameplayTag 的映射；自定义增强输入组件，使用模板函数灵活绑定回调函数。
date: 2025-11-05 19:54:37
---

## UE5 自定义增强输入组件 | Aura课程笔记

### 1. AuraInputConfig

以 DataAsset 为父类，创建 AuraInputConfig ,用于配置输入（InputAction）与Tag的映射关系。

#### 1.1 FAuraInputAction

用于绑定单个 InputAction 与 GameplayTag 的映射关系：
```cpp
USTRUCT(BlueprintType)
struct FAuraInputAction
{
	GENERATED_BODY()

	UPROPERTY(EditDefaultsOnly)
	const class UInputAction* InputAction = nullptr;

	UPROPERTY(EditDefaultsOnly)
	FGameplayTag InputTag = FGameplayTag();
};
```
#### 1.2 UAuraInputConfig

使用数组储存上述映射关系：

```cpp
UCLASS()
class AURA_API UAuraInputConfig : public UDataAsset
{
	GENERATED_BODY()
public:
	UPROPERTY(EditDefaultsOnly,BlueprintReadOnly)//可以在编辑器中配置
	TArray<FAuraInputAction> AbilityInputActions;
};
```

#### 1.3 InputTag

在 FAuraGameplyTags 中添加InputTag(与Input Action对应),并初始化为 Native Gameplay Tag。
```CPP
//FAuraGameplyTags.h
    // InputTag Begins
    FGameplayTag InputTag_LMB;
    FGameplayTag InputTag_RMB;
    FGameplayTag InputTag_1;
    FGameplayTag InputTag_2;
    FGameplayTag InputTag_3;
    FGameplayTag InputTag_4;
    // InputTAg Ends

//FAuraGameplyTags.cpp InitializeNativeGameplayTags()
    GameplayTags.InputTag_LMB=UGameplayTagsManager::Get().AddNativeGameplayTag(
        FName("InputTag.LMB"),
        FString("Input Tag for Left Mouse Button"));
    //...
```
#### 1.4 在编辑器中绑定

创建以UAuraInputConfig为父类的数据资产蓝图，在蓝图中绑定输入动作与Tag的映射：
<center>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/2025/10/22/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/%E7%BB%84%E4%BB%B6/AuraInputConfig.png?raw=true width=300>
</center>

### 2 AuraInputComponent

以 EnhancedInputComponent 为父类，创建 AuraInputComponent 类。

#### 2.1 BindAbilityActions
声明函数BindAbilityActions，用于绑定（与GameplayAbility相关的） InputAction 的回调函数，并将 InputAction 的Tag作为回调函数的参数，便于后续逻辑的处理。
```cpp
public:
    template<class UserClass,typename PressedFuncType,typename ReleasedFuncType,typename HeldFuncType>
    void BindAbilityActions(const UAuraInputConfig* InputConfig,UserClass* Object,PressedFuncType PressedFunc,ReleasedFuncType ReleasedFunc,HeldFuncType HeldFunc);
```

**UserClass\* Object** 绑定回调函数的对象
**PressedFuncType PressedFunc** 按下键 调用的函数
**ReleasedFuncType ReleasedFunc** 释放键 调用的函数
**HeldFuncType HeldFunc** 持续按键 调用的函数

```cpp
//UAuraInputCompoent.cpp
template <class UserClass, typename PressedFuncType, typename ReleasedFuncType, typename HeldFuncType>
void UAuraInputComponent::BindAbilityActions(const UAuraInputConfig* InputConfig, UserClass* Object,
    PressedFuncType PressedFunc, ReleasedFuncType ReleasedFunc, HeldFuncType HeldFunc)
{
    check(InputConfig);
    // 遍历输入映射配置
    for (const FAuraInputAction& Action : InputConfig->AbilityInputActions)
    {
        if (Action.InputAction && Action.InputTag.IsValid())
    	{
    	    if (PressedFunc)
    	    {
                //绑定回调函数，设置触发事件。紧跟在函数名后的参数会作为回调函数的参数
    	    	BindAction(Action.InputAction,ETriggerEvent::Started,Object,PressedFunc,Action.InputTag);
    	    }
    	    if (ReleasedFunc)
    	    {
    	    	BindAction(Action.InputAction,ETriggerEvent::Completed,Object,ReleasedFunc,Action.  InputTag);
    	    }
    	    if (HeldFunc)
    	    {
    	    	BindAction(Action.InputAction,ETriggerEvent::Triggered,Object,HeldFunc,Action.InputTag);
    	    }
    	}
    }
}
```

### 3 AuraPlayerController

在 AuraPlayerController 中绑定输入的回调函数

#### 3.1 添加私有变量
```cpp
    UPROPERTY(EditDefaultsOnly, Category = "Input")
    TObjectPtr<UAuraInputConfig> InputConfig;
```
在编辑器中选择对应的蓝图类。
#### 3.2 增加回调函数
```cpp
    void AbilityInputTagPressed(FGameplayTag InputTag);//按下键的回调函数
    void AbilityInputTagReleased(FGameplayTag InputTag);//释放键的回调函数
    void AbilityInputTagHeld(FGameplayTag InputTag);//持续按键的回调函数
```
在这三个函数中，根据Tag处理对应的实现逻辑。
#### 3.3 绑定回调函数

```cpp
void AAuraPlayerController::SetupInputComponent()
{
    Super::SetupInputComponent();
    //将增强输入组件转换为自定义输入组件
    UAuraInputComponent* AuraInputComponent = CastChecked<UAuraInputComponent>(InputComponent);

    AuraInputComponent->BindAction(MoveAction,ETriggerEvent::Triggered,this,&AAuraPlayerController::Move);

    //绑定 Ability Input
    AuraInputComponent->BindAbilityActions(InputConfig,this,&ThisClass::AbilityInputTagPressed,&ThisClass::AbilityInputTagReleased,&ThisClass::AbilityInputTagHeld);
}
```
绑定好之后，在上述回调函数中编写相关的逻辑，利用Tag处理GameplayAbility的调用。
注意，需要在设置中将默认输入组件类设置为自定义输入组件类：**编辑-项目设置-输入-默认类-默认输入组件类**
<center>
<img src=https://github.com/Augu1st/Augu1st.github.io/blob/main/2025/10/22/UE5-%E6%9E%84%E5%BB%BA%E4%BA%A4%E4%BA%92%E7%B3%BB%E7%BB%9F/%E7%BB%84%E4%BB%B6/ProjectSetting.png?raw=true width=700 >
</center>