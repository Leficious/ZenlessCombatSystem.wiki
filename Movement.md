# Locomotion

Standard directional movement that orients character rotation to movement. Running is the default state while walking can be toggled. The toggle for running is also the dash/dodge input. [CPP_ZZZ_PlayerCharacter.cpp](https://github.com/Leficious/ZenlessCombatSystem/blob/main/Source/ZZZ_Combat/Public/Core/CPP_ZZZ_PlayerCharacter.h) is the parent class that contains all information regarding montages, inputs, and animation variables (ground speed, combo count, cooldown, etc.). These are not class-specific and are meant to be overridden in inherited character classes.

# Animation & Character States

To manage the animation system, a UENUM is stored in [CPP_ZZZ_BaseCharacter](https://github.com/Leficious/ZenlessCombatSystem/blob/main/Source/ZZZ_Combat/Public/Core/CPP_ZZZ_BaseCharacter.h) for idle, walking, running, etc. This class is the parent of [CPP_ZZZ_PlayerCharacter.cpp](https://github.com/Leficious/ZenlessCombatSystem/blob/main/Source/ZZZ_Combat/Public/Core/CPP_ZZZ_PlayerCharacter.h) and CPP_ZZZ_EnemyCharacter. It holds shared functionality for playing animations and states while the inherited enemy class holds AI logic and the player class holds input logic. For the ECharacterState UENUM a custom setter function is also present to tie logic directly to the states themselves.
```cpp
void ACPP_ZZZ_BaseCharacter::SetCharacterState(ECharacterState NewState)
{
	if (CurrentState == NewState) return;
	if (CurrentState == ECharacterState::Dead) return;
	CurrentState = NewState;
	
	switch (CurrentState)
	{
	case ECharacterState::Idle:
		GetCharacterMovement()->MaxWalkSpeed = RunSpeed; // Default movement
		break;

	case ECharacterState::Walking:
		GetCharacterMovement()->MaxWalkSpeed = WalkSpeed;
		break;
		
	case ECharacterState::Running:
		GetCharacterMovement()->MaxWalkSpeed = RunSpeed;
		break;

	case ECharacterState::Attacking:
		GetCharacterMovement()->MaxWalkSpeed = RunSpeed; // Default movement
		break;
		
	case ECharacterState::HitStunned:
		GetCharacterMovement()->MaxWalkSpeed = 0.f; 
		break;

	case ECharacterState::Dead:
		GetCharacterMovement()->DisableMovement();
		break;
	}
}
```