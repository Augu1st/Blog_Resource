### 添加/移除GameplayTag时触发事件

在ASC头文件中，给出了“添加或移除Tag”的委托，并给出了注册函数

```cpp 
//AbilitySystemComponent.h

DECLARE_MULTICAST_DELEGATE_TwoParams(FOnGameplayEffectTagCountChanged, const FGameplayTag, int32);

/** Allow events to be registered for specific gameplay tags being added or removed */
FOnGameplayEffectTagCountChanged& RegisterGameplayTagEvent(FGameplayTag Tag, EGameplayTagEventType::Type EventType=EGameplayTagEventType::NewOrRemoved);

//AbilitySystemComponent.cpp
FOnGameplayEffectTagCountChanged& UAbilitySystemComponent::RegisterGameplayTagEvent(FGameplayTag Tag, EGameplayTagEventType::Type EventType)
{
    return GameplayTagCountContainer.RegisterGameplayTagEvent(Tag, EventType);
}

```
本质上调用了GameplayTagCountContainer的同名函数

```cpp
//GameplayEffectTypes.cpp

FOnGameplayEffectTagCountChanged& FGameplayTagCountContainer::RegisterGameplayTagEvent(const FGameplayTag& Tag, EGameplayTagEventType::Type EventType)
{
    FDelegateInfo& Info = GameplayTagEventMap.FindOrAdd(Tag);

    if (EventType == EGameplayTagEventType::NewOrRemoved)
    {
        return Info.OnNewOrRemove;
    }

    return Info.OnAnyChange;
}

//GameplayEffectTypes.h
struct FDelegateInfo
{
    FOnGameplayEffectTagCountChanged	OnNewOrRemove;
    FOnGameplayEffectTagCountChanged	OnAnyChange;
};
```
EGameplayTagEventType: 事件类型
**NewOrRemoved** 当Tag数量从 1->0 或 0->1 时触发；
**AnyCountChange** 任何数量变化都会触发

例子：通过GameplayTag触发敌人受击反应

```cpp
//AuraEnemy.cpp
void BeginPlay(){
    //...
    AbilitySystemComponent->RegisterGameplayTagEvent(
	    FAuraGameplayTags::Get().Effects_HitReact,EGameplayTagEventType::NewOrRemoved).AddUObject(
            this,&AAuraEnemy::HitReactTagChanged);
    //...
}

void AAuraEnemy::HitReactTagChanged(const FGameplayTag CallbackTag, int32 NewCount)
{
    //完成受击反应的相应逻辑
}
```
