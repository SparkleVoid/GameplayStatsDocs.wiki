A robust, lightweight, and production-ready **Gameplay Statistics System** for Unreal Engine 5. Built entirely with performance and modularity in mind, this plugin provides a clean C++ and Blueprint-friendly framework to manage live runtime actor attributes (e.g., Health, Mana, Stamina, Attack Power) clamped securely within custom boundaries.

* **Data-Driven Architecture:** Pre-configure base statistics through reusable `UDataAsset` containers.

* **Native Gameplay Tags Integration:** Stats are identified globally via C++ and Blueprint-optimized `FGameplayTag` bindings, maximizing performance and eliminating string-literal errors.

* **Flexible Bound Constraints:** Supports dynamic `MinValue` and `MaxValue` configurations per statistic.  
Clamping boundaries can be safely modified at runtime to accommodate buffs, debuffs, or permanent stat upgrades.

* **Blazing Fast Runtime Queries:** Live statistics are managed internally through optimized lookup tables (`TMap`), ensuring high-performance read/write operations during gameplay.

* **Robust Thread-Safe Event Model:** Features decoupled multi-cast delegates (`FOnStatChangedSignature` and `FOnStatsInitializedSignature`) allowing UI elements, VFX managers, and logic systems to easily bind and respond to changes.

* **Defensive Asset Validation:** Overrides `IsDataValid` within the editor environment to catch duplicate tags, invalid tag structures, or out-of-range boundary math before runtime.

<img width="381" height="365" alt="image" src="https://github.com/user-attachments/assets/1f0db808-3a6b-4039-a6f7-823c73450246" />


