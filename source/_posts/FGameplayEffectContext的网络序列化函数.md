---
title: FGameplayEffectContext的网络序列化函数
tags:
  - UE5
  - GAS
categories:
  - UE5/GAS
description: 分析UE5的游戏效果上下文的网络序列化函数，并自定义新的序列化函数
date: 2025-12-24 18:09:59
---

## FGameplayEffectContext的网络序列化函数解析 | Aura学习笔记

### 1.自定义Gameplay效果上下文

为了自定义游戏效果上下文，添加我们想要保存的信息，需要以 **FGameplayEffectContext** 父类创建子类；其中有两个函
数必须重写：**GetScriptStruct** 和 **NetSerialize**
新版本要重写 **Duplicate** ，将其中的Context换成自定义的类型

```CPP
//GameplayEffectTypes.h
USTRUCT()
struct GAMEPLAYABILITIES_API FGameplayEffectContext
{
public:
    //...

    /** Returns the actual struct used for serialization, subclasses must override this! */
    virtual UScriptStruct* GetScriptStruct() const override
    {
    	return FGameplayEffectContext::StaticStruct();
    }

	/** Creates a copy of this context, used to duplicate for later modifications */
	virtual FAuraGameplayEffectContext* Duplicate() const override
	{
		FAuraGameplayEffectContext* NewContext = new FAuraGameplayEffectContext();
		*NewContext = *this;
		if (GetHitResult())
		{
			// Does a deep copy of the hit result
			NewContext->AddHitResult(*GetHitResult(), true);
		}
		return NewContext;
	}

    /** Custom serialization, subclasses must override this */
    virtual bool NetSerialize(FArchive& Ar, class UPackageMap* Map, bool& bOutSuccess) override;
}

```

### 2.重写NetSerialize

首先分析该函数的三个参数：
#### 1 FArchive& Ar
FArchive 是UE5 中的核心序列化类，负责数据的读写、序列化和反序列化操作。它是许多引擎功能（如保存/加载、网络复制、资源管理等）的基础。
FArchive重载了大量的 << 符号，可以写入/写出数据
```cpp
//Archive.h
//部分写入的重载
virtual FArchive& operator<<(FName& Value)
{
	return *this;
}

/**
* Serializes an FText value from or into an archive.
*
* @param Ar The archive to serialize from or to.
* @param Value The value to serialize.
*/
CORE_API virtual FArchive& operator<<(FText& Value);

/**
* Serializes an UObject value from or into this archive.
*
* This operator can be implemented by sub-classes that wish to serialize UObject instances.
*
* @param Value The value to serialize.
* @return This instance.
*/
virtual FArchive& operator<<(UObject*& Value)
{
	return *this;
}

/**
* Serializes a Field value from or into this archive.
*
* This operator can be implemented by sub-classes that wish to serialize UObject instances.
*
* @param Value The value to serialize.
* @return This instance.
*/
virtual FArchive& operator<<(FField*& Value)
{
	return *this;
}


//部分写出的重载
FORCEINLINE friend FArchive& operator<<(FArchive& Ar, ANSICHAR& Value)
{
#if DEVIRTUALIZE_FLinkerLoad_Serialize
	if (!Ar.FastPathLoad<sizeof(Value)>(&Value))
#endif
	{
		Ar.Serialize(&Value, 1);
	}
	return Ar;
}

/**
	* Serializes a WIDECHAR value from or into an archive.
	*
	* @param Ar The archive to serialize from or to.
	* @param Value The value to serialize.
	*/
FORCEINLINE friend FArchive& operator<<(FArchive& Ar, WIDECHAR& Value)
{
#if DEVIRTUALIZE_FLinkerLoad_Serialize
	if (!Ar.FastPathLoad<sizeof(Value)>(&Value))
#endif
	{
		Ar.ByteOrderSerialize(&Value, sizeof(Value));
	}
	return Ar;
}

/**
	* Serializes an unsigned 8-bit integer value from or into an archive.
	*
	* @param Ar The archive to serialize from or to.
	* @param Value The value to serialize.
	*/
FORCEINLINE friend FArchive& operator<<(FArchive& Ar, uint8& Value)
{
#if DEVIRTUALIZE_FLinkerLoad_Serialize
	if (!Ar.FastPathLoad<sizeof(Value)>(&Value))
#endif
	{
		Ar.Serialize(&Value, 1);
	}
	return Ar;
}

FORCEINLINE friend FArchive& operator<<( FArchive& Ar, float& Value)
{
#if DEVIRTUALIZE_FLinkerLoad_Serialize
	if (!Ar.FastPathLoad<sizeof(Value)>(&Value))
#endif
	{
		static_assert(sizeof(float) == sizeof(uint32), "Expected float to be 4 bytes to swap as uint32");
		Ar.ByteOrderSerialize(reinterpret_cast<uint32&>(Value));
	}
	return Ar;
}

/**
	* Serializes a double precision floating point value from or into an archive.
	*
	* @param Ar The archive to serialize from or to.
	* @param Value The value to serialize.
	*/
FORCEINLINE friend FArchive& operator<<(FArchive& Ar, double& Value)
{
#if DEVIRTUALIZE_FLinkerLoad_Serialize
	if (!Ar.FastPathLoad<sizeof(Value)>(&Value))
#endif
	{
		static_assert(sizeof(double) == sizeof(uint64), "Expected double to be 8 bytes to swap as uint64");
		Ar.ByteOrderSerialize(reinterpret_cast<uint64&>(Value));
	}
	return Ar;
}
```

#### 2 UPackageMap* Map
*DeepSeek对UPackageMap的解释：*
>UPackageMap 是 虚幻引擎网络复制系统的核心组件，负责在网络序列化过程中处理对象引用（UObject指针）的映射和解析。
**基本概念**
UPackageMap 解决了一个关键问题：如何在网络传输中高效地表示和重建UObject引用，因为直接发送内存指针在网络上是无效的。
**主要职责**
**1.对象引用映射**
将UObject指针映射为网络可传输的标识符（NetGUID）
在接收端根据NetGUID重建对象引用
管理本地和远程对象的对应关系
**2.网络序列化优化**
减少对象引用传输的数据量
缓存已发送的对象映射，避免重复传输
支持动态/静态对象的区分处理

#### 3 bool& bOutSuccess
是否成功输出，即网络传输是否成功

#### 4 分析函数体

```CPP
//GameplayEffectTypes.cpp
bool FGameplayEffectContext::NetSerialize(FArchive& Ar, class UPackageMap* Map, bool& bOutSuccess)
{
	uint8 RepBits = 0; //复制掩码
	//保存数据
	if (Ar.IsSaving())
	{
		// 按一定的顺序记录上下文中数据是否需要储存
		if (bReplicateInstigator && Instigator.IsValid())
		{
			RepBits |= 1 << 0;
			//RepBits = RepBits | (1<<0)
			//将RepBits的第0位写为1
			//即，如果Instigator有效，则保存该数据，且序号为0
		}
		if (bReplicateEffectCauser && EffectCauser.IsValid() )
		{
			RepBits |= 1 << 1;
		}
		if (AbilityCDO.IsValid())
		{
			RepBits |= 1 << 2;
		}
		if (bReplicateSourceObject && SourceObject.IsValid())
		{
			RepBits |= 1 << 3;
		}
		if (Actors.Num() > 0)
		{
			RepBits |= 1 << 4;
		}
		if (HitResult.IsValid())
		{
			RepBits |= 1 << 5;
		}
		if (bHasWorldOrigin)
		{
			RepBits |= 1 << 6;
		}
	}
	
	Ar.SerializeBits(&RepBits, 7);//序列化

	//如果在保存数据，则将数据写入Ar
	//如果在加载数据，则将Ar中的数据写出
	//顺序必须与前面相同
	if (RepBits & (1 << 0))//如果第0位已记录
	{
		Ar << Instigator;
	}
	if (RepBits & (1 << 1))
	{
		Ar << EffectCauser;
	}
	if (RepBits & (1 << 2))
	{
		Ar << AbilityCDO;
	}
	if (RepBits & (1 << 3))
	{
		Ar << SourceObject;
	}
	if (RepBits & (1 << 4))
	{
		SafeNetSerializeTArray_Default<31>(Ar, Actors);
	}
	if (RepBits & (1 << 5))
	{
		if (Ar.IsLoading())
		{
			if (!HitResult.IsValid())
			{
				HitResult = TSharedPtr<FHitResult>(new FHitResult());
			}
		}
		HitResult->NetSerialize(Ar, Map, bOutSuccess);
	}
	if (RepBits & (1 << 6))
	{
		Ar << WorldOrigin;
		bHasWorldOrigin = true;
	}
	else
	{
		bHasWorldOrigin = false;
	}

	if (Ar.IsLoading())
	{
		AddInstigator(Instigator.Get(), EffectCauser.Get()); // Just to initialize InstigatorAbilitySystemComponent
	}	
	
	bOutSuccess = true;
	return true;
}

```

自定义上下文类 AuraGameplayEffectContext

```cpp
//.h
//在头文件中增加想要传输的字段，并设置默认值（不进行序列化）
UPROPERTY()
bool bIsBlockedHit = false;

UPROPERTY()
bool bIsCriticalHit = false;

UPROPERTY()
bool bIsSuccessfulDebuff = false;

UPROPERTY()
float DebuffDamage = 0.f;

UPROPERTY()
float DebuffDuration = 0.f;

UPROPERTY()
float DebuffFrequency = 0.f;

TSharedPtr<FGameplayTag> DamageType;

UPROPERTY()
FVector DeathImpulse = FVector::ZeroVector;

UPROPERTY()
FVector KnockBackForce = FVector::ZeroVector;

//.cpp
bool FAuraGameplayEffectContext::NetSerialize(FArchive& Ar, class UPackageMap* Map, bool& bOutSuccess)
{
	// 因为需要记录的字段变多了，所以掩码位数也要增加
	uint32 RepBits = 0;
	if (Ar.IsSaving())
	{
		if (bReplicateInstigator && Instigator.IsValid())
		{
			RepBits |= 1 << 0;
		}
		//...
		// Custom
		//根据默认值判断是否需要序列化
		if (bIsBlockedHit)
		{
			RepBits |= 1 << 7;
		}
		if (bIsCriticalHit)
		{
			RepBits |= 1 << 8;
		}
		if (bIsSuccessfulDebuff)
		{
			RepBits |= 1 << 9;
		}
		if (DebuffDamage > 0.f)
		{
			RepBits |= 1 << 10;
		}
		if (DebuffDuration > 0.f)
		{
			RepBits |= 1 << 11;
		}
		if (DebuffFrequency > 0.f)
		{
			RepBits |= 1 << 12;
		}
		if (DamageType.IsValid())
		{
			RepBits |= 1 << 13;
		}
		if (!DeathImpulse.IsZero())
		{
			RepBits |= 1 << 14;
		}
		if (!KnockBackForce.IsZero())
		{
			RepBits |= 1 << 15;
		}
	}

	Ar.SerializeBits(&RepBits, 16);//注意需要序列化的长度

	if (RepBits & (1 << 0))
	{
		Ar << Instigator;
	}
	// ...
	// Custom
	if (RepBits & (1 << 7))
	{
		Ar << bIsBlockedHit;
	}
	if (RepBits & (1 << 8))
	{
		Ar << bIsCriticalHit;
	}
	if (RepBits & (1 << 9))
	{
		Ar << bIsSuccessfulDebuff;
	}
	if (RepBits & (1 << 10))
	{
		Ar << DebuffDamage;
	}
	if (RepBits & (1 << 11))
	{
		Ar << DebuffDuration;
	}
	if (RepBits & (1 << 12))
	{
		Ar << DebuffFrequency;
	}
	if (RepBits & (1 << 13))
	{
		if (Ar.IsLoading())
		{
			if (!DamageType.IsValid())
			{
				DamageType = TSharedPtr<FGameplayTag>(new FGameplayTag());
			}
		}
		DamageType->NetSerialize(Ar, Map, bOutSuccess);
	}
	if (RepBits & (1 << 14))
	{
		DeathImpulse.NetSerialize(Ar, Map, bOutSuccess);
	}
	if (RepBits & (1 << 15))
	{
		KnockBackForce.NetSerialize(Ar, Map, bOutSuccess);
	}

	if (Ar.IsLoading())
	{
		AddInstigator(Instigator.Get(), EffectCauser.Get()); // Just to initialize InstigatorAbilitySystemComponent
	}	
	
	bOutSuccess = true;
	return true;
}
```