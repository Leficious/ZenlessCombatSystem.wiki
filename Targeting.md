# Overview

Zenless Zone Zero features 2 types of distinct "layers" of targeting systems. There is a "hard-lock" mode where a target is selected based on user input and the camera's control is forfeited by the player to always center on the target. There is also a "soft-lock" mode where a target is automatically selected when no "hard-lock" target is available upon users triggering actions that require a target (attacks, skills, ultimate, etc.); soft-lock mode does not override user control of the camera.

# Initial Scan

Upon initially triggering auto-lock behavior via input a _SphereTraceMulti_ is casted to determine all enemy targets with [TargetableInterface.cpp](https://github.com/Leficious/ZenlessCombatSystem/blob/main/Source/ZZZ_Combat/Private/Interfaces/TargetableInterface.cpp) and then put into a TArray. The targets are then sorted based on the following formula: (WeightDistance * NormalizedDist) + (WeightAngle * AnglePenalty).
```cpp
FVector PlayerLoc = GetActorLocation();
FVector CamDir = Camera->GetForwardVector();
float WeightDist = 1.f;
float WeightAngle = 3.f;
	
auto GetScore = [&](const AActor* Target) -> float
{
	if (!Target) return TNumericLimits<float>::Max();
			
	// gets + normalizes distance using limits of traceradius
	float Dist = FVector::Dist(PlayerLoc, Target->GetActorLocation());
	float NormDist = FMath::Clamp(Dist/LockOnTraceRadius, 0.f, 1.f);
			
	// if dot = 1 (exactly parallel) then no penalty is applied, otherwise apply 
	FVector Dir = (Target->GetActorLocation() - PlayerLoc).GetSafeNormal2D();
	float AnglePenalty = 1.f - FVector::DotProduct(CamDir, Dir);
			
	// lesser scores are higher priority
	return (WeightDist * NormDist) + (WeightAngle * AnglePenalty);
};
	
// calculates and sorts targets based on distance and angular directional difference
InTargets.Sort([&](const AActor& A, const AActor& B) -> bool
{
	return GetScore(&A) < GetScore(&B);
});
```
The distance and angular penalties are both normalized to 1 for simplicity. The dot product value for angular difference can be used directly for scaling the penalty. The _weight_ variables can be adjusted to prioritize distance or angular accuracy in targeting depending on the desired game-feel. These variables are also inheritable so different archetypes may tune them differently; a ranged character may prioritize angular accuracy whereas a hack-n-slash brawler may prefer proximity.

Assuming that there was a valid target, the camera locks onto the target and a mapping context is added that overrides the standard Mouse2D _LookAction_ input that controls the camera. The Mouse2D input values are instead fed to _TargetFlickAction_, which controls target shifting.

# Target Shifting

Switching targets is done simply by shifting the Mouse left or right. Upon a significant enough shift another _SphereTraceMulti_ is run and the next target (closest in angular difference from the current target) is selected in the direction of the shift.
```cpp
void ACPP_ZZZCharacter::HandleMouseFlick(float FlickDirection)
{
	APlayerController* PC = Cast<APlayerController>(GetController());
	if (!PC || !CurrentTarget) return;
	
	// initialize camera values
	FVector CameraLoc;
	FRotator CameraDir;
	PC->GetPlayerViewPoint(CameraLoc, CameraDir);
	
	// new multicast to find targets + ignore current target
	AutolockSearch();
	Targets.Remove(CurrentTarget);

	// ridiculously large number to make sure first loop doesnt fail
	float BestScore = TNumericLimits<float>::Max();
	AActor* BestFlickTarget = nullptr;
	
	// vector direction of current target to camera on XY plane
	FVector DirToCurrent = (CurrentTarget->GetActorLocation() - CameraLoc).GetSafeNormal2D();
	
	for (AActor* PotentialTarget : Targets)
	{
		// in case a target dies/becomes invalid mid-search
		if (!PotentialTarget) continue;
		FVector DirToNext = (PotentialTarget->GetActorLocation() - CameraLoc).GetSafeNormal2D();
		
		// Calculate cross product to find screen-space side orientation
		// Since it's all 2D, right always means up (positive) and left always means down (negative)
		// the magnitude isnt relevant, only using it as left/right filter relative to current target
		FVector Cross = FVector::CrossProduct(DirToNext, DirToCurrent);
		
		// the input value direction must always match the cross direction so when multiplied should always been positive
		// could also be written like: (FlickDirection > 0.f && Cross.Z > 0.0f) || (FlickDirection < 0.f && Cross.Z < 0.0f)
		if ((FlickDirection * Cross.Z) > 0.f)
		{
			// gets angular difference from dot product
			float AngleDiff = FMath::Abs(FMath::Acos(FVector::DotProduct(DirToCurrent, DirToNext)));
			
			// the smaller the angular different among targets, the better
			if (AngleDiff < BestScore)
			{
				BestScore = AngleDiff;
				BestFlickTarget = PotentialTarget;
			}
		}
	}
	
	if (BestFlickTarget)
	{
		CurrentTarget = BestFlickTarget;
		IsTargetLocked = true;
	}
}
```
The initial input itself is handled through checking a user-defined threshold variable in the header file. A cooldown timer runs based on a delay variable as well to prevent multiple procs or spamming/jittering. To prevent "half procs" that build up to a faulty proc, a decay on _AccumulatedMouseX_ is also in the tick function. 
```cpp
void ACPP_ZZZCharacter::TargetFlick(const FInputActionValue& Value)
{
	if (FlickCooldownTimer > 0.f) return;
	FVector2D FlickVector = Value.Get<FVector2D>();
	AccumulatedMouseX += FlickVector.X;
	
	if (FMath::Abs(AccumulatedMouseX) >= MouseFlickThreshold)
	{
		float FlickDirection = FMath::Sign(AccumulatedMouseX);
		HandleMouseFlick(FlickDirection);
		AccumulatedMouseX = 0.f;
		FlickCooldownTimer = FlickResetDelay;
	}
}
```