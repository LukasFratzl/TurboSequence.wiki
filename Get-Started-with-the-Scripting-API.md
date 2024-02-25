# Most Minimal Setup

Most Projects with Turbo Sequence require a custom Animation Controller which is invoking animations, IK and Root Motion or more.
In order to get started, here is the most minimal basic setup which every Animation Controller needs:

.h:
```cpp
#pragma once

#include "CoreMinimal.h"
#include "TurboSequence_MinimalData_Lf.h"
#include "GameFramework/Actor.h"
#include "TurboSequence_MeshTester_Lf.generated.h"

UCLASS()
class TURBOSEQUENCE_LF_API ATurboSequence_MeshTester_Lf : public AActor
{
	GENERATED_BODY()

public:
	// Sets default values for this actor's properties
	ATurboSequence_MeshTester_Lf();

protected:
	// Called when the game starts or when spawned
	virtual void BeginPlay() override;

public:
	// Called every frame
	virtual void Tick(float DeltaTime) override;

	UPROPERTY(EditAnywhere, Category="Mesh Tester")
	// The spawn data to give spawn info in the Actor Details panel
	FTurboSequence_MeshSpawnData_Lf SpawnData;

	UPROPERTY(EditAnywhere, Category="Mesh Tester")
	// The Animation to Play
	TObjectPtr<UAnimSequence> MeshAnimation;

	UPROPERTY(EditAnywhere, Category="Mesh Tester")
	// The Animation settings to play
	FTurboSequence_AnimPlaySettings_Lf MeshAnimationSettings = FTurboSequence_AnimPlaySettings_Lf();
};
```

.cpp:
```cpp
#include "TurboSequence_MeshTester_Lf.h"

#include "TurboSequence_Manager_Lf.h"


// Sets default values
ATurboSequence_MeshTester_Lf::ATurboSequence_MeshTester_Lf()
{
	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;
}

// Called when the game starts or when spawned
void ATurboSequence_MeshTester_Lf::BeginPlay()
{
	Super::BeginPlay();

	// Create the Instance
	const FTurboSequence_MinimalMeshData_Lf& Instance = ATurboSequence_Manager_Lf::AddSkinnedMeshInstance_GameThread(SpawnData, GetActorTransform(), GetWorld());
	// When the Mesh Instance is valid, do stuff with it..
	if (Instance.IsMeshDataValid())
	{
		// Add it so an Update Group to solve it later in groups
		ATurboSequence_Manager_Lf::AddInstanceToUpdateGroup_Concurrent(0, Instance);

		// PLay an animation with the settings
		const FTurboSequence_AnimMinimalCollection_Lf& Animation = ATurboSequence_Manager_Lf::PlayAnimation_Concurrent(Instance, MeshAnimation, MeshAnimationSettings);
	}
}

// Called every frame
void ATurboSequence_MeshTester_Lf::Tick(float DeltaTime)
{
	Super::Tick(DeltaTime);

	// Create an Update Context
	FTurboSequence_UpdateContext_Lf UpdateContext = FTurboSequence_UpdateContext_Lf();
	// Sometimes it makes sense to collect garbage, more info in the docs
	UpdateContext.bCollectGarbage = true;
	// Here we use the same index we specified when creating the instance, more info about update groups in the docs
	UpdateContext.GroupIndex = 0;

	// Solve this group
	ATurboSequence_Manager_Lf::SolveMeshes_GameThread(DeltaTime, GetWorld(), UpdateContext);
}
```