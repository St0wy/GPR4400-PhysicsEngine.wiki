# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`algo`](#namespacealgo) | 
`class `[`CollisionWorld`](#class_collision_world) | 
`class `[`DynamicsWorld`](#class_dynamics_world) | 
`class `[`ImpulseSolver`](#class_impulse_solver) | 
`class `[`SmoothPositionSolver`](#class_smooth_position_solver) | 
`class `[`Solver`](#class_solver) | 
`struct `[`AabbCollider`](#struct_aabb_collider) | 
`struct `[`BoxCollider`](#struct_box_collider) | 
`struct `[`CircleCollider`](#struct_circle_collider) | 
`struct `[`Collider`](#struct_collider) | 
`struct `[`Collision`](#struct_collision) | 
`struct `[`CollisionBody`](#struct_collision_body) | 
`struct `[`Manifold`](#struct_manifold) | 
`struct `[`Rigidbody`](#struct_rigidbody) | 
`struct `[`Simplex`](#struct_simplex) | 
`struct `[`Transform`](#struct_transform) | 
`struct `[`Vector2`](#struct_vector2) | 

# namespace `algo` {#namespacealgo}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Manifold`](#struct_manifold)` `[`FindCircleCirlceCollisionPoints`](#namespacealgo_1a66404ab31a0bea62576eb1d682581036)`(const `[`CircleCollider`](#struct_circle_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`CircleCollider`](#struct_circle_collider)` * b,const `[`Transform`](#struct_transform)` * tb)`            | 
`public `[`Manifold`](#struct_manifold)` `[`FindCircleBoxCollisionPoints`](#namespacealgo_1a6538cee0aa7782042e89217c3c7cf685)`(const `[`CircleCollider`](#struct_circle_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`BoxCollider`](#struct_box_collider)` * b,const `[`Transform`](#struct_transform)` * tb)`            | 
`public `[`Manifold`](#struct_manifold)` `[`FindBoxCircleCollisionPoints`](#namespacealgo_1a6f037c00e1deb152e9562f11f1fff32d)`(const `[`BoxCollider`](#struct_box_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`CircleCollider`](#struct_circle_collider)` * b,const `[`Transform`](#struct_transform)` * tb)`            | 
`public `[`Manifold`](#struct_manifold)` `[`FindBoxBoxCollisionPoints`](#namespacealgo_1a7d46e91fbc0666a9c270bc707aaefd76)`(const `[`BoxCollider`](#struct_box_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`BoxCollider`](#struct_box_collider)` * b,const `[`Transform`](#struct_transform)` * tb)`            | 
`public `[`Manifold`](#struct_manifold)` `[`FindAabbAabbCollisionPoints`](#namespacealgo_1aad5212147d65ff0180eb21c140f07c14)`(const `[`AabbCollider`](#struct_aabb_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`AabbCollider`](#struct_aabb_collider)` * b,const `[`Transform`](#struct_transform)` * tb)`            | 
`public `[`Manifold`](#struct_manifold)` `[`FindAabbCircleCollisionPoints`](#namespacealgo_1aeb70d8c2e46f3f91785d2081a5cd598e)`(const `[`AabbCollider`](#struct_aabb_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`CircleCollider`](#struct_circle_collider)` * b,const `[`Transform`](#struct_transform)` * tb)`            | 
`public `[`Vector2`](#struct_vector2)` `[`Support`](#namespacealgo_1aa5f5b4dd52d8422a46bfcced1a559119)`(const `[`Collider`](#struct_collider)` * colliderA,const `[`Transform`](#struct_transform)` * transformA,const `[`Collider`](#struct_collider)` * colliderB,const `[`Transform`](#struct_transform)` * transformB,const `[`Vector2`](#struct_vector2)` & direction)`            | 
`public `[`Manifold`](#struct_manifold)` `[`Gjk`](#namespacealgo_1a34a3296784a267eddf53938cddee43b8)`(const `[`Collider`](#struct_collider)` * colliderA,const `[`Transform`](#struct_transform)` * transformA,const `[`Collider`](#struct_collider)` * colliderB,const `[`Transform`](#struct_transform)` * transformB)`            | 
`public bool `[`NextSimplex`](#namespacealgo_1a297a7ed0d068e9700f2119013dc79a04)`(const `[`Simplex`](#struct_simplex)` & points,`[`Vector2`](#struct_vector2)` & direction)`            | 
`public bool `[`SameDirection`](#namespacealgo_1afbfae8c60be2a027e0da89dab8fc0d1b)`(`[`Vector2`](#struct_vector2)` direction,`[`Vector2`](#struct_vector2)` ao)`            | 
`public bool `[`Line`](#namespacealgo_1ac64c65624e582944a34ecb6d25abbb92)`(const `[`Simplex`](#struct_simplex)` & points,`[`Vector2`](#struct_vector2)` & direction)`            | 
`public bool `[`Triangle`](#namespacealgo_1ac9b5b437fcf3aa886b7336335215b557)`(const `[`Simplex`](#struct_simplex)` & points,`[`Vector2`](#struct_vector2)` & direction)`            | 
`public `[`Manifold`](#struct_manifold)` `[`Epa`](#namespacealgo_1a9fbd6001615a41dd1d22d8a0c2549091)`(const `[`Simplex`](#struct_simplex)` & simplex,const `[`Collider`](#struct_collider)` * colliderA,const `[`Transform`](#struct_transform)` * transformA,const `[`Collider`](#struct_collider)` * colliderB,const `[`Transform`](#struct_transform)` * transformB)`            | 

## Members

#### `public `[`Manifold`](#struct_manifold)` `[`FindCircleCirlceCollisionPoints`](#namespacealgo_1a66404ab31a0bea62576eb1d682581036)`(const `[`CircleCollider`](#struct_circle_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`CircleCollider`](#struct_circle_collider)` * b,const `[`Transform`](#struct_transform)` * tb)` {#namespacealgo_1a66404ab31a0bea62576eb1d682581036}

#### `public `[`Manifold`](#struct_manifold)` `[`FindCircleBoxCollisionPoints`](#namespacealgo_1a6538cee0aa7782042e89217c3c7cf685)`(const `[`CircleCollider`](#struct_circle_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`BoxCollider`](#struct_box_collider)` * b,const `[`Transform`](#struct_transform)` * tb)` {#namespacealgo_1a6538cee0aa7782042e89217c3c7cf685}

#### `public `[`Manifold`](#struct_manifold)` `[`FindBoxCircleCollisionPoints`](#namespacealgo_1a6f037c00e1deb152e9562f11f1fff32d)`(const `[`BoxCollider`](#struct_box_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`CircleCollider`](#struct_circle_collider)` * b,const `[`Transform`](#struct_transform)` * tb)` {#namespacealgo_1a6f037c00e1deb152e9562f11f1fff32d}

#### `public `[`Manifold`](#struct_manifold)` `[`FindBoxBoxCollisionPoints`](#namespacealgo_1a7d46e91fbc0666a9c270bc707aaefd76)`(const `[`BoxCollider`](#struct_box_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`BoxCollider`](#struct_box_collider)` * b,const `[`Transform`](#struct_transform)` * tb)` {#namespacealgo_1a7d46e91fbc0666a9c270bc707aaefd76}

#### `public `[`Manifold`](#struct_manifold)` `[`FindAabbAabbCollisionPoints`](#namespacealgo_1aad5212147d65ff0180eb21c140f07c14)`(const `[`AabbCollider`](#struct_aabb_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`AabbCollider`](#struct_aabb_collider)` * b,const `[`Transform`](#struct_transform)` * tb)` {#namespacealgo_1aad5212147d65ff0180eb21c140f07c14}

#### `public `[`Manifold`](#struct_manifold)` `[`FindAabbCircleCollisionPoints`](#namespacealgo_1aeb70d8c2e46f3f91785d2081a5cd598e)`(const `[`AabbCollider`](#struct_aabb_collider)` * a,const `[`Transform`](#struct_transform)` * ta,const `[`CircleCollider`](#struct_circle_collider)` * b,const `[`Transform`](#struct_transform)` * tb)` {#namespacealgo_1aeb70d8c2e46f3f91785d2081a5cd598e}

#### `public `[`Vector2`](#struct_vector2)` `[`Support`](#namespacealgo_1aa5f5b4dd52d8422a46bfcced1a559119)`(const `[`Collider`](#struct_collider)` * colliderA,const `[`Transform`](#struct_transform)` * transformA,const `[`Collider`](#struct_collider)` * colliderB,const `[`Transform`](#struct_transform)` * transformB,const `[`Vector2`](#struct_vector2)` & direction)` {#namespacealgo_1aa5f5b4dd52d8422a46bfcced1a559119}

#### `public `[`Manifold`](#struct_manifold)` `[`Gjk`](#namespacealgo_1a34a3296784a267eddf53938cddee43b8)`(const `[`Collider`](#struct_collider)` * colliderA,const `[`Transform`](#struct_transform)` * transformA,const `[`Collider`](#struct_collider)` * colliderB,const `[`Transform`](#struct_transform)` * transformB)` {#namespacealgo_1a34a3296784a267eddf53938cddee43b8}

#### `public bool `[`NextSimplex`](#namespacealgo_1a297a7ed0d068e9700f2119013dc79a04)`(const `[`Simplex`](#struct_simplex)` & points,`[`Vector2`](#struct_vector2)` & direction)` {#namespacealgo_1a297a7ed0d068e9700f2119013dc79a04}

#### `public bool `[`SameDirection`](#namespacealgo_1afbfae8c60be2a027e0da89dab8fc0d1b)`(`[`Vector2`](#struct_vector2)` direction,`[`Vector2`](#struct_vector2)` ao)` {#namespacealgo_1afbfae8c60be2a027e0da89dab8fc0d1b}

#### `public bool `[`Line`](#namespacealgo_1ac64c65624e582944a34ecb6d25abbb92)`(const `[`Simplex`](#struct_simplex)` & points,`[`Vector2`](#struct_vector2)` & direction)` {#namespacealgo_1ac64c65624e582944a34ecb6d25abbb92}

#### `public bool `[`Triangle`](#namespacealgo_1ac9b5b437fcf3aa886b7336335215b557)`(const `[`Simplex`](#struct_simplex)` & points,`[`Vector2`](#struct_vector2)` & direction)` {#namespacealgo_1ac9b5b437fcf3aa886b7336335215b557}

#### `public `[`Manifold`](#struct_manifold)` `[`Epa`](#namespacealgo_1a9fbd6001615a41dd1d22d8a0c2549091)`(const `[`Simplex`](#struct_simplex)` & simplex,const `[`Collider`](#struct_collider)` * colliderA,const `[`Transform`](#struct_transform)` * transformA,const `[`Collider`](#struct_collider)` * colliderB,const `[`Transform`](#struct_transform)` * transformB)` {#namespacealgo_1a9fbd6001615a41dd1d22d8a0c2549091}

# class `CollisionWorld` {#class_collision_world}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`AddCollisionBody`](#class_collision_world_1aece70c9058e004f0cf52bdfca739d551)`(`[`CollisionBody`](#struct_collision_body)` * body)` | 
`public void `[`RemoveCollisionBody`](#class_collision_world_1acdb6781db6fe00f16a21b8c72fc4f596)`(`[`CollisionBody`](#struct_collision_body)` * body)` | 
`public void `[`AddSolver`](#class_collision_world_1ac5e98b7b7d034564418807cfe564a497)`(`[`Solver`](#class_solver)` * solver)` | 
`public void `[`RemoveSolver`](#class_collision_world_1a13c695d42ef95c1be34cde9606d8d17b)`(`[`Solver`](#class_solver)` * solver)` | 
`public void `[`SetCollisionCallback`](#class_collision_world_1a01b16bf7c208386a160f40b084a8ced4)`(const std::function< void(`[`Collision`](#struct_collision) &, float)`> & callback)` | 
`public void `[`SolveCollisions`](#class_collision_world_1a240631da475b62b5c21e31da56659702)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime) const` | 
`public void `[`SendCollisionCallbacks`](#class_collision_world_1a0c1cafc3f85e7ab2ce94958c8ab10ef2)`(std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime) const` | 
`public void `[`ResolveCollisions`](#class_collision_world_1a6813dd73cd0dd33cce8e281dede99591)`(float deltaTime) const` | 
`protected std::vector< `[`CollisionBody`](#struct_collision_body)` * > `[`_bodies`](#class_collision_world_1a4913ced0ba207b3b3e6443f1c6942741) | 
`protected std::vector< `[`Solver`](#class_solver)` * > `[`_solvers`](#class_collision_world_1acf51dd3fcb6bef0413f9c6a97eafe0a9) | 
`protected std::function< void(`[`Collision`](#struct_collision) &, float)`> `[`_onCollision`](#class_collision_world_1a0cec4dcb10188c6c8dbf08ba41ebe2d6) | 

## Members

#### `public void `[`AddCollisionBody`](#class_collision_world_1aece70c9058e004f0cf52bdfca739d551)`(`[`CollisionBody`](#struct_collision_body)` * body)` {#class_collision_world_1aece70c9058e004f0cf52bdfca739d551}

#### `public void `[`RemoveCollisionBody`](#class_collision_world_1acdb6781db6fe00f16a21b8c72fc4f596)`(`[`CollisionBody`](#struct_collision_body)` * body)` {#class_collision_world_1acdb6781db6fe00f16a21b8c72fc4f596}

#### `public void `[`AddSolver`](#class_collision_world_1ac5e98b7b7d034564418807cfe564a497)`(`[`Solver`](#class_solver)` * solver)` {#class_collision_world_1ac5e98b7b7d034564418807cfe564a497}

#### `public void `[`RemoveSolver`](#class_collision_world_1a13c695d42ef95c1be34cde9606d8d17b)`(`[`Solver`](#class_solver)` * solver)` {#class_collision_world_1a13c695d42ef95c1be34cde9606d8d17b}

#### `public void `[`SetCollisionCallback`](#class_collision_world_1a01b16bf7c208386a160f40b084a8ced4)`(const std::function< void(`[`Collision`](#struct_collision) &, float)`> & callback)` {#class_collision_world_1a01b16bf7c208386a160f40b084a8ced4}

#### `public void `[`SolveCollisions`](#class_collision_world_1a240631da475b62b5c21e31da56659702)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime) const` {#class_collision_world_1a240631da475b62b5c21e31da56659702}

#### `public void `[`SendCollisionCallbacks`](#class_collision_world_1a0c1cafc3f85e7ab2ce94958c8ab10ef2)`(std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime) const` {#class_collision_world_1a0c1cafc3f85e7ab2ce94958c8ab10ef2}

#### `public void `[`ResolveCollisions`](#class_collision_world_1a6813dd73cd0dd33cce8e281dede99591)`(float deltaTime) const` {#class_collision_world_1a6813dd73cd0dd33cce8e281dede99591}

#### `protected std::vector< `[`CollisionBody`](#struct_collision_body)` * > `[`_bodies`](#class_collision_world_1a4913ced0ba207b3b3e6443f1c6942741) {#class_collision_world_1a4913ced0ba207b3b3e6443f1c6942741}

#### `protected std::vector< `[`Solver`](#class_solver)` * > `[`_solvers`](#class_collision_world_1acf51dd3fcb6bef0413f9c6a97eafe0a9) {#class_collision_world_1acf51dd3fcb6bef0413f9c6a97eafe0a9}

#### `protected std::function< void(`[`Collision`](#struct_collision) &, float)`> `[`_onCollision`](#class_collision_world_1a0cec4dcb10188c6c8dbf08ba41ebe2d6) {#class_collision_world_1a0cec4dcb10188c6c8dbf08ba41ebe2d6}

# class `DynamicsWorld` {#class_dynamics_world}

```
class DynamicsWorld
  : public CollisionWorld
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`AddRigidbody`](#class_dynamics_world_1abf5bc9fbe4be94332e08fa9fdb691559)`(`[`Rigidbody`](#struct_rigidbody)` * rigidbody)` | 
`public void `[`ApplyGravity`](#class_dynamics_world_1a5f79713bf05015294493ba35a5294d9d)`() const` | 
`public void `[`MoveBodies`](#class_dynamics_world_1aeb8c32dec7f89f85cd1f19b85228e237)`(float deltaTime) const` | 
`public void `[`Step`](#class_dynamics_world_1af5d960f927eb4a9667529577999f734a)`(float deltaTime) const` | 
`public void `[`SetWorldGravity`](#class_dynamics_world_1af66ea94ee4f214be1f9bf53d1afc65bb)`(`[`Vector2`](#struct_vector2)` gravity)` | 

## Members

#### `public void `[`AddRigidbody`](#class_dynamics_world_1abf5bc9fbe4be94332e08fa9fdb691559)`(`[`Rigidbody`](#struct_rigidbody)` * rigidbody)` {#class_dynamics_world_1abf5bc9fbe4be94332e08fa9fdb691559}

#### `public void `[`ApplyGravity`](#class_dynamics_world_1a5f79713bf05015294493ba35a5294d9d)`() const` {#class_dynamics_world_1a5f79713bf05015294493ba35a5294d9d}

#### `public void `[`MoveBodies`](#class_dynamics_world_1aeb8c32dec7f89f85cd1f19b85228e237)`(float deltaTime) const` {#class_dynamics_world_1aeb8c32dec7f89f85cd1f19b85228e237}

#### `public void `[`Step`](#class_dynamics_world_1af5d960f927eb4a9667529577999f734a)`(float deltaTime) const` {#class_dynamics_world_1af5d960f927eb4a9667529577999f734a}

#### `public void `[`SetWorldGravity`](#class_dynamics_world_1af66ea94ee4f214be1f9bf53d1afc65bb)`(`[`Vector2`](#struct_vector2)` gravity)` {#class_dynamics_world_1af66ea94ee4f214be1f9bf53d1afc65bb}

# class `ImpulseSolver` {#class_impulse_solver}

```
class ImpulseSolver
  : public Solver
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`Solve`](#class_impulse_solver_1a1ab7dd0437924b305ebd20e7c554e6f5)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime)` | 

## Members

#### `public virtual void `[`Solve`](#class_impulse_solver_1a1ab7dd0437924b305ebd20e7c554e6f5)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime)` {#class_impulse_solver_1a1ab7dd0437924b305ebd20e7c554e6f5}

# class `SmoothPositionSolver` {#class_smooth_position_solver}

```
class SmoothPositionSolver
  : public Solver
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`Solve`](#class_smooth_position_solver_1a4d4c8613738f9774df5387621822fc34)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime)` | 

## Members

#### `public virtual void `[`Solve`](#class_smooth_position_solver_1a4d4c8613738f9774df5387621822fc34)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime)` {#class_smooth_position_solver_1a4d4c8613738f9774df5387621822fc34}

# class `Solver` {#class_solver}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`Solve`](#class_solver_1ac0f3792c7b16a64b9033cb902500a3ca)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime)` | 

## Members

#### `public void `[`Solve`](#class_solver_1ac0f3792c7b16a64b9033cb902500a3ca)`(const std::vector< `[`Collision`](#struct_collision)` > & collisions,float deltaTime)` {#class_solver_1ac0f3792c7b16a64b9033cb902500a3ca}

# struct `AabbCollider` {#struct_aabb_collider}

```
struct AabbCollider
  : public Collider
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Vector2`](#struct_vector2)` `[`center`](#struct_aabb_collider_1a8c2516e1e2dc0aa64ef125c7d17a3955) | 
`public float `[`halfWidth`](#struct_aabb_collider_1ab9539bf2300ff299325e96a42104f4c1) | 
`public float `[`halfHeight`](#struct_aabb_collider_1a46ee43b5d0f006a8cfbdeaa4a0b0b3c9) | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1ac4519a24cb67ca50a108ad0e57dbeefc)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1a64c58cfb82cd1e3e097961ebd84b75a5)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1a70c028b959147da0a29f0349f20d9220)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1a2067111397fc60befd3544e940663318)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * aabbTransform) const` | 
`public virtual `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_aabb_collider_1a2c5cebac684b0e986635a40411de8d00)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` | 

## Members

#### `public `[`Vector2`](#struct_vector2)` `[`center`](#struct_aabb_collider_1a8c2516e1e2dc0aa64ef125c7d17a3955) {#struct_aabb_collider_1a8c2516e1e2dc0aa64ef125c7d17a3955}

#### `public float `[`halfWidth`](#struct_aabb_collider_1ab9539bf2300ff299325e96a42104f4c1) {#struct_aabb_collider_1ab9539bf2300ff299325e96a42104f4c1}

#### `public float `[`halfHeight`](#struct_aabb_collider_1a46ee43b5d0f006a8cfbdeaa4a0b0b3c9) {#struct_aabb_collider_1a46ee43b5d0f006a8cfbdeaa4a0b0b3c9}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1ac4519a24cb67ca50a108ad0e57dbeefc)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` {#struct_aabb_collider_1ac4519a24cb67ca50a108ad0e57dbeefc}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1a64c58cfb82cd1e3e097961ebd84b75a5)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` {#struct_aabb_collider_1a64c58cfb82cd1e3e097961ebd84b75a5}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1a70c028b959147da0a29f0349f20d9220)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` {#struct_aabb_collider_1a70c028b959147da0a29f0349f20d9220}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_aabb_collider_1a2067111397fc60befd3544e940663318)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * aabbTransform) const` {#struct_aabb_collider_1a2067111397fc60befd3544e940663318}

#### `public virtual `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_aabb_collider_1a2c5cebac684b0e986635a40411de8d00)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` {#struct_aabb_collider_1a2c5cebac684b0e986635a40411de8d00}

# struct `BoxCollider` {#struct_box_collider}

```
struct BoxCollider
  : public Collider
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Vector2`](#struct_vector2)` `[`center`](#struct_box_collider_1a45e14ce519af74a2d3c65fc9b5c0dd34) | 
`public float `[`halfWidth`](#struct_box_collider_1a4563696a66eca56544e5d4c38bcd0c75) | 
`public float `[`halfHeight`](#struct_box_collider_1a4a6eadbbd5ba325b7f0ca3414cd9b3f6) | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1a6947f04de1aef8d3346a453163bae99d)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1aa8a189631f35f5e5d4e28e9f22300726)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1a662a840d273382df6d8915f225d0bd0c)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1a363733f404fc45904992c5983e94a1a0)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` | 
`public virtual `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_box_collider_1a0319dbd11c7ae6193cd058b238d77508)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` | 
`public std::array< `[`Vector2`](#struct_vector2)`, 4 > `[`GetTransformedVertices`](#struct_box_collider_1a4de8dc78104f9528f621f7e2db3521e4)`(const `[`Transform`](#struct_transform)` & transform) const` | 
`public std::array< `[`Vector2`](#struct_vector2)`, 4 > `[`GetVertices`](#struct_box_collider_1a5593e6e71de76587d9d6b29acb3e23d9)`() const` | 

## Members

#### `public `[`Vector2`](#struct_vector2)` `[`center`](#struct_box_collider_1a45e14ce519af74a2d3c65fc9b5c0dd34) {#struct_box_collider_1a45e14ce519af74a2d3c65fc9b5c0dd34}

#### `public float `[`halfWidth`](#struct_box_collider_1a4563696a66eca56544e5d4c38bcd0c75) {#struct_box_collider_1a4563696a66eca56544e5d4c38bcd0c75}

#### `public float `[`halfHeight`](#struct_box_collider_1a4a6eadbbd5ba325b7f0ca3414cd9b3f6) {#struct_box_collider_1a4a6eadbbd5ba325b7f0ca3414cd9b3f6}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1a6947f04de1aef8d3346a453163bae99d)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` {#struct_box_collider_1a6947f04de1aef8d3346a453163bae99d}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1aa8a189631f35f5e5d4e28e9f22300726)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` {#struct_box_collider_1aa8a189631f35f5e5d4e28e9f22300726}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1a662a840d273382df6d8915f225d0bd0c)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` {#struct_box_collider_1a662a840d273382df6d8915f225d0bd0c}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_box_collider_1a363733f404fc45904992c5983e94a1a0)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` {#struct_box_collider_1a363733f404fc45904992c5983e94a1a0}

#### `public virtual `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_box_collider_1a0319dbd11c7ae6193cd058b238d77508)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` {#struct_box_collider_1a0319dbd11c7ae6193cd058b238d77508}

#### `public std::array< `[`Vector2`](#struct_vector2)`, 4 > `[`GetTransformedVertices`](#struct_box_collider_1a4de8dc78104f9528f621f7e2db3521e4)`(const `[`Transform`](#struct_transform)` & transform) const` {#struct_box_collider_1a4de8dc78104f9528f621f7e2db3521e4}

#### `public std::array< `[`Vector2`](#struct_vector2)`, 4 > `[`GetVertices`](#struct_box_collider_1a5593e6e71de76587d9d6b29acb3e23d9)`() const` {#struct_box_collider_1a5593e6e71de76587d9d6b29acb3e23d9}

# struct `CircleCollider` {#struct_circle_collider}

```
struct CircleCollider
  : public Collider
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Vector2`](#struct_vector2)` `[`center`](#struct_circle_collider_1ad41f41abe611c41f67c3b08a3edd07ba) | 
`public float `[`radius`](#struct_circle_collider_1a60da2a858fc57a2eb4c82745d012ca60) | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1a53ee12a6b82bcb65e974c9dedd44974b)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1ae02af9e4c5d8f48a95edd9858aa41ea5)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1acf7743ddf33b46f8a74c710236e7a1d9)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` | 
`public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1aa9f4528cbd09d8db65b440dc1a3aa8dd)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * aabbTransform) const` | 
`public virtual `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_circle_collider_1a464f476fa6f60976ee9e9b0747c3edcc)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` | 

## Members

#### `public `[`Vector2`](#struct_vector2)` `[`center`](#struct_circle_collider_1ad41f41abe611c41f67c3b08a3edd07ba) {#struct_circle_collider_1ad41f41abe611c41f67c3b08a3edd07ba}

#### `public float `[`radius`](#struct_circle_collider_1a60da2a858fc57a2eb4c82745d012ca60) {#struct_circle_collider_1a60da2a858fc57a2eb4c82745d012ca60}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1a53ee12a6b82bcb65e974c9dedd44974b)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` {#struct_circle_collider_1a53ee12a6b82bcb65e974c9dedd44974b}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1ae02af9e4c5d8f48a95edd9858aa41ea5)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` {#struct_circle_collider_1ae02af9e4c5d8f48a95edd9858aa41ea5}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1acf7743ddf33b46f8a74c710236e7a1d9)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` {#struct_circle_collider_1acf7743ddf33b46f8a74c710236e7a1d9}

#### `public virtual `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_circle_collider_1aa9f4528cbd09d8db65b440dc1a3aa8dd)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * aabbTransform) const` {#struct_circle_collider_1aa9f4528cbd09d8db65b440dc1a3aa8dd}

#### `public virtual `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_circle_collider_1a464f476fa6f60976ee9e9b0747c3edcc)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` {#struct_circle_collider_1a464f476fa6f60976ee9e9b0747c3edcc}

# struct `Collider` {#struct_collider}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Collider`](#struct_collider_1ab55111a0e01b0a1f809aeb8ef776412d)`() = default` | 
`public  `[`Collider`](#struct_collider_1a13d56cc4e4b6fd93b94da84e6ea1c1ab)`(`[`Collider`](#struct_collider)` && col) = default` | 
`public virtual  `[`~Collider`](#struct_collider_1a7b43c72a6424d8c11dec965d166953d3)`() = default` | 
`public `[`Collider`](#struct_collider)` & `[`operator=`](#struct_collider_1adb2a5510e10bd560d2678b9784eeb08d)`(`[`Collider`](#struct_collider)` && col) = default` | 
`public `[`Collider`](#struct_collider)` & `[`operator=`](#struct_collider_1ad9aaf9885fd6e2fccfc4afd212c03726)`(const `[`Collider`](#struct_collider)` & col) = default` | 
`public  `[`Collider`](#struct_collider_1a6b1928fd14b27a65926cb06fa73475f9)`(const `[`Collider`](#struct_collider)` & col) = default` | 
`public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1af305c50dfe7802d1bf89e174032e57f1)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` | 
`public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1ad657edd5001c2fedc42b4601fbc8d7a5)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` | 
`public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1af3bdca6d92dba7ff13c8775f7c17d212)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` | 
`public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1a24c76534d5304efa7181a03cc566a3f8)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` | 
`public `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_collider_1a74bb6d5110ff84b664bc3101ebf86d23)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` | 

## Members

#### `public  `[`Collider`](#struct_collider_1ab55111a0e01b0a1f809aeb8ef776412d)`() = default` {#struct_collider_1ab55111a0e01b0a1f809aeb8ef776412d}

#### `public  `[`Collider`](#struct_collider_1a13d56cc4e4b6fd93b94da84e6ea1c1ab)`(`[`Collider`](#struct_collider)` && col) = default` {#struct_collider_1a13d56cc4e4b6fd93b94da84e6ea1c1ab}

#### `public virtual  `[`~Collider`](#struct_collider_1a7b43c72a6424d8c11dec965d166953d3)`() = default` {#struct_collider_1a7b43c72a6424d8c11dec965d166953d3}

#### `public `[`Collider`](#struct_collider)` & `[`operator=`](#struct_collider_1adb2a5510e10bd560d2678b9784eeb08d)`(`[`Collider`](#struct_collider)` && col) = default` {#struct_collider_1adb2a5510e10bd560d2678b9784eeb08d}

#### `public `[`Collider`](#struct_collider)` & `[`operator=`](#struct_collider_1ad9aaf9885fd6e2fccfc4afd212c03726)`(const `[`Collider`](#struct_collider)` & col) = default` {#struct_collider_1ad9aaf9885fd6e2fccfc4afd212c03726}

#### `public  `[`Collider`](#struct_collider_1a6b1928fd14b27a65926cb06fa73475f9)`(const `[`Collider`](#struct_collider)` & col) = default` {#struct_collider_1a6b1928fd14b27a65926cb06fa73475f9}

#### `public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1af305c50dfe7802d1bf89e174032e57f1)`(const `[`Transform`](#struct_transform)` * transform,const `[`Collider`](#struct_collider)` * collider,const `[`Transform`](#struct_transform)` * colliderTransform) const` {#struct_collider_1af305c50dfe7802d1bf89e174032e57f1}

#### `public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1ad657edd5001c2fedc42b4601fbc8d7a5)`(const `[`Transform`](#struct_transform)` * transform,const `[`BoxCollider`](#struct_box_collider)` * collider,const `[`Transform`](#struct_transform)` * boxTransform) const` {#struct_collider_1ad657edd5001c2fedc42b4601fbc8d7a5}

#### `public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1af3bdca6d92dba7ff13c8775f7c17d212)`(const `[`Transform`](#struct_transform)` * transform,const `[`CircleCollider`](#struct_circle_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` {#struct_collider_1af3bdca6d92dba7ff13c8775f7c17d212}

#### `public `[`Manifold`](#struct_manifold)` `[`TestCollision`](#struct_collider_1a24c76534d5304efa7181a03cc566a3f8)`(const `[`Transform`](#struct_transform)` * transform,const `[`AabbCollider`](#struct_aabb_collider)` * collider,const `[`Transform`](#struct_transform)` * circleTransform) const` {#struct_collider_1a24c76534d5304efa7181a03cc566a3f8}

#### `public `[`Vector2`](#struct_vector2)` `[`FindFurthestPoint`](#struct_collider_1a74bb6d5110ff84b664bc3101ebf86d23)`(const `[`Transform`](#struct_transform)` * transform,const `[`Vector2`](#struct_vector2)` & direction) const` {#struct_collider_1a74bb6d5110ff84b664bc3101ebf86d23}

# struct `Collision` {#struct_collision}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`CollisionBody`](#struct_collision_body)` * `[`bodyA`](#struct_collision_1a954d15a80d8d58276e2260942274ade6) | 
`public `[`CollisionBody`](#struct_collision_body)` * `[`bodyB`](#struct_collision_1a396154b373bceb7bfae282947a21abbf) | 
`public `[`Manifold`](#struct_manifold)` `[`manifold`](#struct_collision_1a274e4a4de252423306f217e043e8b6ea) | 

## Members

#### `public `[`CollisionBody`](#struct_collision_body)` * `[`bodyA`](#struct_collision_1a954d15a80d8d58276e2260942274ade6) {#struct_collision_1a954d15a80d8d58276e2260942274ade6}

#### `public `[`CollisionBody`](#struct_collision_body)` * `[`bodyB`](#struct_collision_1a396154b373bceb7bfae282947a21abbf) {#struct_collision_1a396154b373bceb7bfae282947a21abbf}

#### `public `[`Manifold`](#struct_manifold)` `[`manifold`](#struct_collision_1a274e4a4de252423306f217e043e8b6ea) {#struct_collision_1a274e4a4de252423306f217e043e8b6ea}

# struct `CollisionBody` {#struct_collision_body}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Transform`](#struct_transform)` * `[`Trans`](#struct_collision_body_1a3c7fa400d6376214005acc6d43e86b36)`()` | 
`public void `[`SetTransform`](#struct_collision_body_1a4d836f1668e9c49425b0ffa8f30b9557)`(const `[`Transform`](#struct_transform)` & transform)` | 
`public `[`Collider`](#struct_collider)` * `[`Col`](#struct_collision_body_1a87cfaf648e060c8394e0ea50edc1559d)`() const` | 
`public void `[`SetCollider`](#struct_collision_body_1a61f830e3c0593447fe1301c0c0858be6)`(`[`Collider`](#struct_collider)` * collider)` | 
`public bool `[`IsTrigger`](#struct_collision_body_1ab14bd14aebef7e2e59ee412ee88ab77a)`() const` | 
`public void `[`SetIsTrigger`](#struct_collision_body_1a66f9385cbb4429f77b92365d293bc499)`(bool isTrigger)` | 
`public void `[`SetCollisionCallback`](#struct_collision_body_1ac4e347ec4e406124067401fc5ae3a5aa)`(const std::function< void(const `[`Collision`](#struct_collision) &, float)`> & callback)` | 
`public void `[`OnCollision`](#struct_collision_body_1a6f588bb55e24c3b5a9a49860b1920404)`(const `[`Collision`](#struct_collision)` & collision,float deltaTime) const` | 
`public const `[`Vector2`](#struct_vector2)` & `[`Position`](#struct_collision_body_1ae9d88dbea0ca0e556a5abf86cab2c371)`() const` | 
`public void `[`SetPosition`](#struct_collision_body_1a360ba6867d42b9ba9f0d7287a80cea2a)`(const `[`Vector2`](#struct_vector2)` & position)` | 
`public bool `[`IsKinematic`](#struct_collision_body_1a9ff2d3e40a49f0999c1e7b245a93d337)`() const` | 
`public void `[`SetIsKinematic`](#struct_collision_body_1a9fa5a77f6edf9bcb66c1e8451a4ca5db)`(bool isKinematic)` | 
`public bool `[`IsDynamic`](#struct_collision_body_1a775ec3d3a47bd2dbfd534c3914d3ab0b)`() const` | 
`protected `[`Transform`](#struct_transform)` `[`_transform`](#struct_collision_body_1aa7a96cbb48bb20ece098b83ca8f4b9ec) | 
`protected `[`Transform`](#struct_transform)` `[`_lastTransform`](#struct_collision_body_1a32e8ef19c764ac7acb5a8b6ae32b904c) | 
`protected `[`Collider`](#struct_collider)` * `[`_collider`](#struct_collision_body_1ab660d41f1fe071be51e52603ed6dcc50) | 
`protected bool `[`_isTrigger`](#struct_collision_body_1a69430a4c3e81e3ba35555402e4d8b6b9) | 
`protected bool `[`_isKinematic`](#struct_collision_body_1aa742d6cf1ae7672caf843420d8e87555) | 
`protected bool `[`_isDynamic`](#struct_collision_body_1a3e538f592b6dcec7bf0a3f8364b56ec6) | 
`protected std::function< void(const `[`Collision`](#struct_collision) &, float)`> `[`_onCollisions`](#struct_collision_body_1a354989ed5ab66e8983bbea9c4baf469c) | 

## Members

#### `public `[`Transform`](#struct_transform)` * `[`Trans`](#struct_collision_body_1a3c7fa400d6376214005acc6d43e86b36)`()` {#struct_collision_body_1a3c7fa400d6376214005acc6d43e86b36}

#### `public void `[`SetTransform`](#struct_collision_body_1a4d836f1668e9c49425b0ffa8f30b9557)`(const `[`Transform`](#struct_transform)` & transform)` {#struct_collision_body_1a4d836f1668e9c49425b0ffa8f30b9557}

#### `public `[`Collider`](#struct_collider)` * `[`Col`](#struct_collision_body_1a87cfaf648e060c8394e0ea50edc1559d)`() const` {#struct_collision_body_1a87cfaf648e060c8394e0ea50edc1559d}

#### `public void `[`SetCollider`](#struct_collision_body_1a61f830e3c0593447fe1301c0c0858be6)`(`[`Collider`](#struct_collider)` * collider)` {#struct_collision_body_1a61f830e3c0593447fe1301c0c0858be6}

#### `public bool `[`IsTrigger`](#struct_collision_body_1ab14bd14aebef7e2e59ee412ee88ab77a)`() const` {#struct_collision_body_1ab14bd14aebef7e2e59ee412ee88ab77a}

#### `public void `[`SetIsTrigger`](#struct_collision_body_1a66f9385cbb4429f77b92365d293bc499)`(bool isTrigger)` {#struct_collision_body_1a66f9385cbb4429f77b92365d293bc499}

#### `public void `[`SetCollisionCallback`](#struct_collision_body_1ac4e347ec4e406124067401fc5ae3a5aa)`(const std::function< void(const `[`Collision`](#struct_collision) &, float)`> & callback)` {#struct_collision_body_1ac4e347ec4e406124067401fc5ae3a5aa}

#### `public void `[`OnCollision`](#struct_collision_body_1a6f588bb55e24c3b5a9a49860b1920404)`(const `[`Collision`](#struct_collision)` & collision,float deltaTime) const` {#struct_collision_body_1a6f588bb55e24c3b5a9a49860b1920404}

#### `public const `[`Vector2`](#struct_vector2)` & `[`Position`](#struct_collision_body_1ae9d88dbea0ca0e556a5abf86cab2c371)`() const` {#struct_collision_body_1ae9d88dbea0ca0e556a5abf86cab2c371}

#### `public void `[`SetPosition`](#struct_collision_body_1a360ba6867d42b9ba9f0d7287a80cea2a)`(const `[`Vector2`](#struct_vector2)` & position)` {#struct_collision_body_1a360ba6867d42b9ba9f0d7287a80cea2a}

#### `public bool `[`IsKinematic`](#struct_collision_body_1a9ff2d3e40a49f0999c1e7b245a93d337)`() const` {#struct_collision_body_1a9ff2d3e40a49f0999c1e7b245a93d337}

#### `public void `[`SetIsKinematic`](#struct_collision_body_1a9fa5a77f6edf9bcb66c1e8451a4ca5db)`(bool isKinematic)` {#struct_collision_body_1a9fa5a77f6edf9bcb66c1e8451a4ca5db}

#### `public bool `[`IsDynamic`](#struct_collision_body_1a775ec3d3a47bd2dbfd534c3914d3ab0b)`() const` {#struct_collision_body_1a775ec3d3a47bd2dbfd534c3914d3ab0b}

#### `protected `[`Transform`](#struct_transform)` `[`_transform`](#struct_collision_body_1aa7a96cbb48bb20ece098b83ca8f4b9ec) {#struct_collision_body_1aa7a96cbb48bb20ece098b83ca8f4b9ec}

#### `protected `[`Transform`](#struct_transform)` `[`_lastTransform`](#struct_collision_body_1a32e8ef19c764ac7acb5a8b6ae32b904c) {#struct_collision_body_1a32e8ef19c764ac7acb5a8b6ae32b904c}

#### `protected `[`Collider`](#struct_collider)` * `[`_collider`](#struct_collision_body_1ab660d41f1fe071be51e52603ed6dcc50) {#struct_collision_body_1ab660d41f1fe071be51e52603ed6dcc50}

#### `protected bool `[`_isTrigger`](#struct_collision_body_1a69430a4c3e81e3ba35555402e4d8b6b9) {#struct_collision_body_1a69430a4c3e81e3ba35555402e4d8b6b9}

#### `protected bool `[`_isKinematic`](#struct_collision_body_1aa742d6cf1ae7672caf843420d8e87555) {#struct_collision_body_1aa742d6cf1ae7672caf843420d8e87555}

#### `protected bool `[`_isDynamic`](#struct_collision_body_1a3e538f592b6dcec7bf0a3f8364b56ec6) {#struct_collision_body_1a3e538f592b6dcec7bf0a3f8364b56ec6}

#### `protected std::function< void(const `[`Collision`](#struct_collision) &, float)`> `[`_onCollisions`](#struct_collision_body_1a354989ed5ab66e8983bbea9c4baf469c) {#struct_collision_body_1a354989ed5ab66e8983bbea9c4baf469c}

# struct `Manifold` {#struct_manifold}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Vector2`](#struct_vector2)` `[`a`](#struct_manifold_1ac3357070860fc2802d431863a77fbce3) | 
`public `[`Vector2`](#struct_vector2)` `[`b`](#struct_manifold_1aa88e5c77b415afc3b64560f094c00f40) | 
`public `[`Vector2`](#struct_vector2)` `[`normal`](#struct_manifold_1abbefec300fd7ebd7fb82234009a2e627) | 
`public float `[`depth`](#struct_manifold_1a8647d3f91af1f138d47df40f618943ec) | 
`public bool `[`hasCollision`](#struct_manifold_1a4a0f1e8ad3debf9047b60879b6852307) | 
`public  `[`Manifold`](#struct_manifold_1a01d3b078cdca1cab10cf99baba6888cb)`(const `[`Vector2`](#struct_vector2)` & a,const `[`Vector2`](#struct_vector2)` & b,const `[`Vector2`](#struct_vector2)` & normal,float depth)` | 
`public  `[`Manifold`](#struct_manifold_1a459aea9338364d252ac252a0670839a2)`(const `[`Vector2`](#struct_vector2)` & normal,float depth)` | 
`public  `[`Manifold`](#struct_manifold_1a9b0beb3b248f3ca00c089ec52d2f73ba)`()` | 

## Members

#### `public `[`Vector2`](#struct_vector2)` `[`a`](#struct_manifold_1ac3357070860fc2802d431863a77fbce3) {#struct_manifold_1ac3357070860fc2802d431863a77fbce3}

#### `public `[`Vector2`](#struct_vector2)` `[`b`](#struct_manifold_1aa88e5c77b415afc3b64560f094c00f40) {#struct_manifold_1aa88e5c77b415afc3b64560f094c00f40}

#### `public `[`Vector2`](#struct_vector2)` `[`normal`](#struct_manifold_1abbefec300fd7ebd7fb82234009a2e627) {#struct_manifold_1abbefec300fd7ebd7fb82234009a2e627}

#### `public float `[`depth`](#struct_manifold_1a8647d3f91af1f138d47df40f618943ec) {#struct_manifold_1a8647d3f91af1f138d47df40f618943ec}

#### `public bool `[`hasCollision`](#struct_manifold_1a4a0f1e8ad3debf9047b60879b6852307) {#struct_manifold_1a4a0f1e8ad3debf9047b60879b6852307}

#### `public  `[`Manifold`](#struct_manifold_1a01d3b078cdca1cab10cf99baba6888cb)`(const `[`Vector2`](#struct_vector2)` & a,const `[`Vector2`](#struct_vector2)` & b,const `[`Vector2`](#struct_vector2)` & normal,float depth)` {#struct_manifold_1a01d3b078cdca1cab10cf99baba6888cb}

#### `public  `[`Manifold`](#struct_manifold_1a459aea9338364d252ac252a0670839a2)`(const `[`Vector2`](#struct_vector2)` & normal,float depth)` {#struct_manifold_1a459aea9338364d252ac252a0670839a2}

#### `public  `[`Manifold`](#struct_manifold_1a9b0beb3b248f3ca00c089ec52d2f73ba)`()` {#struct_manifold_1a9b0beb3b248f3ca00c089ec52d2f73ba}

# struct `Rigidbody` {#struct_rigidbody}

```
struct Rigidbody
  : public CollisionBody
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Rigidbody`](#struct_rigidbody_1ab8cee0caf46b950a921acdb6bee1cfe2)`()` | 
`public const `[`Vector2`](#struct_vector2)` & `[`GravityForce`](#struct_rigidbody_1ab05b1eb68253699b3e000a17cad00ce5)`() const` | 
`public void `[`SetGravityForce`](#struct_rigidbody_1a0db5be92109bd41124eb71ced0e93323)`(const `[`Vector2`](#struct_vector2)` & gravityForce)` | 
`public const `[`Vector2`](#struct_vector2)` & `[`Force`](#struct_rigidbody_1aa52d48cfa5f5845fb92f76c0ee84f4f1)`() const` | 
`public void `[`ApplyForce`](#struct_rigidbody_1a0027880c120bba10e14da3f2bfeb99c8)`(const `[`Vector2`](#struct_vector2)` & addedForce)` | 
`public void `[`SetForce`](#struct_rigidbody_1aeec28116e1a4cfc3fcee99e46c7901cd)`(const `[`Vector2`](#struct_vector2)` & force)` | 
`public const `[`Vector2`](#struct_vector2)` & `[`Velocity`](#struct_rigidbody_1afa03d7e4d7604ea6993ac07c81e709f2)`() const` | 
`public void `[`SetVelocity`](#struct_rigidbody_1aae281729cbab9a494023a9f036df91b3)`(const `[`Vector2`](#struct_vector2)` & velocity)` | 
`public float `[`Mass`](#struct_rigidbody_1ae7befdecc454ad4a9b333ebb8a741469)`() const` | 
`public float `[`InvMass`](#struct_rigidbody_1aa6db22694c4ee65c4afc180932704fec)`() const` | 
`public void `[`SetMass`](#struct_rigidbody_1ad6af2ee21a3e0c6b97492823668f53bd)`(float mass)` | 
`public bool `[`TakesGravity`](#struct_rigidbody_1a6b897b39be3e53af79e3a5ae8b17af8e)`() const` | 
`public void `[`SetTakesGravity`](#struct_rigidbody_1a17f2538acbc6fd04c22652dbee61cf8f)`(bool takesGravity)` | 
`public float `[`StaticFriction`](#struct_rigidbody_1a9a26cf6f2f0d0d35b60909ab2a061250)`() const` | 
`public void `[`SetStaticFriction`](#struct_rigidbody_1a8c3170168be9ac707233b822f05b30fa)`(float staticFriction)` | 
`public float `[`DynamicFriction`](#struct_rigidbody_1acd960b198ad33fd178679c06c65558a8)`() const` | 
`public void `[`SetDynamicFriciton`](#struct_rigidbody_1a1b0155a9fec77c76b48e4ac77a07ccd1)`(float dynamicFriciton)` | 
`public float `[`Restitution`](#struct_rigidbody_1a72a5f0c41b10e447b045bb7d6229d067)`() const` | 
`public void `[`SetRestitution`](#struct_rigidbody_1a326d338504932b129aba3522045e0c1f)`(float restitution)` | 

## Members

#### `public  `[`Rigidbody`](#struct_rigidbody_1ab8cee0caf46b950a921acdb6bee1cfe2)`()` {#struct_rigidbody_1ab8cee0caf46b950a921acdb6bee1cfe2}

#### `public const `[`Vector2`](#struct_vector2)` & `[`GravityForce`](#struct_rigidbody_1ab05b1eb68253699b3e000a17cad00ce5)`() const` {#struct_rigidbody_1ab05b1eb68253699b3e000a17cad00ce5}

#### `public void `[`SetGravityForce`](#struct_rigidbody_1a0db5be92109bd41124eb71ced0e93323)`(const `[`Vector2`](#struct_vector2)` & gravityForce)` {#struct_rigidbody_1a0db5be92109bd41124eb71ced0e93323}

#### `public const `[`Vector2`](#struct_vector2)` & `[`Force`](#struct_rigidbody_1aa52d48cfa5f5845fb92f76c0ee84f4f1)`() const` {#struct_rigidbody_1aa52d48cfa5f5845fb92f76c0ee84f4f1}

#### `public void `[`ApplyForce`](#struct_rigidbody_1a0027880c120bba10e14da3f2bfeb99c8)`(const `[`Vector2`](#struct_vector2)` & addedForce)` {#struct_rigidbody_1a0027880c120bba10e14da3f2bfeb99c8}

#### `public void `[`SetForce`](#struct_rigidbody_1aeec28116e1a4cfc3fcee99e46c7901cd)`(const `[`Vector2`](#struct_vector2)` & force)` {#struct_rigidbody_1aeec28116e1a4cfc3fcee99e46c7901cd}

#### `public const `[`Vector2`](#struct_vector2)` & `[`Velocity`](#struct_rigidbody_1afa03d7e4d7604ea6993ac07c81e709f2)`() const` {#struct_rigidbody_1afa03d7e4d7604ea6993ac07c81e709f2}

#### `public void `[`SetVelocity`](#struct_rigidbody_1aae281729cbab9a494023a9f036df91b3)`(const `[`Vector2`](#struct_vector2)` & velocity)` {#struct_rigidbody_1aae281729cbab9a494023a9f036df91b3}

#### `public float `[`Mass`](#struct_rigidbody_1ae7befdecc454ad4a9b333ebb8a741469)`() const` {#struct_rigidbody_1ae7befdecc454ad4a9b333ebb8a741469}

#### `public float `[`InvMass`](#struct_rigidbody_1aa6db22694c4ee65c4afc180932704fec)`() const` {#struct_rigidbody_1aa6db22694c4ee65c4afc180932704fec}

#### `public void `[`SetMass`](#struct_rigidbody_1ad6af2ee21a3e0c6b97492823668f53bd)`(float mass)` {#struct_rigidbody_1ad6af2ee21a3e0c6b97492823668f53bd}

#### `public bool `[`TakesGravity`](#struct_rigidbody_1a6b897b39be3e53af79e3a5ae8b17af8e)`() const` {#struct_rigidbody_1a6b897b39be3e53af79e3a5ae8b17af8e}

#### `public void `[`SetTakesGravity`](#struct_rigidbody_1a17f2538acbc6fd04c22652dbee61cf8f)`(bool takesGravity)` {#struct_rigidbody_1a17f2538acbc6fd04c22652dbee61cf8f}

#### `public float `[`StaticFriction`](#struct_rigidbody_1a9a26cf6f2f0d0d35b60909ab2a061250)`() const` {#struct_rigidbody_1a9a26cf6f2f0d0d35b60909ab2a061250}

#### `public void `[`SetStaticFriction`](#struct_rigidbody_1a8c3170168be9ac707233b822f05b30fa)`(float staticFriction)` {#struct_rigidbody_1a8c3170168be9ac707233b822f05b30fa}

#### `public float `[`DynamicFriction`](#struct_rigidbody_1acd960b198ad33fd178679c06c65558a8)`() const` {#struct_rigidbody_1acd960b198ad33fd178679c06c65558a8}

#### `public void `[`SetDynamicFriciton`](#struct_rigidbody_1a1b0155a9fec77c76b48e4ac77a07ccd1)`(float dynamicFriciton)` {#struct_rigidbody_1a1b0155a9fec77c76b48e4ac77a07ccd1}

#### `public float `[`Restitution`](#struct_rigidbody_1a72a5f0c41b10e447b045bb7d6229d067)`() const` {#struct_rigidbody_1a72a5f0c41b10e447b045bb7d6229d067}

#### `public void `[`SetRestitution`](#struct_rigidbody_1a326d338504932b129aba3522045e0c1f)`(float restitution)` {#struct_rigidbody_1a326d338504932b129aba3522045e0c1f}

# struct `Simplex` {#struct_simplex}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Simplex`](#struct_simplex_1a6111f5657ca04b243a5823b645b70bc6)`()` | 
`public `[`Simplex`](#struct_simplex)` & `[`operator=`](#struct_simplex_1abf4720e433d1b6ac1d5072ad07a59b15)`(std::initializer_list< `[`Vector2`](#struct_vector2)` > list)` | 
`public `[`Vector2`](#struct_vector2)` `[`operator[]`](#struct_simplex_1a3dffebee1841d19bf3a7621a9f3aeb75)`(std::size_t i) const` | 
`public void `[`PushFront`](#struct_simplex_1a26cd4b8398e352057618be4027ad724f)`(`[`Vector2`](#struct_vector2)` point)` | 
`public std::size_t `[`Size`](#struct_simplex_1a2993b307bf05c7dc1da4279251f3eade)`() const` | 
`public std::array< `[`Vector2](#struct_vector2), [MAX_SIZE`](#struct_simplex_1aedd179af754c3ec9d96615481daab860)` >::const_iterator `[`Begin`](#struct_simplex_1a1ce9fda6844f2311bd0c9a754de18d77)`() const` | 
`public std::array< `[`Vector2](#struct_vector2), [MAX_SIZE`](#struct_simplex_1aedd179af754c3ec9d96615481daab860)` >::const_iterator `[`End`](#struct_simplex_1a4e23e764496f67f1320e24744b335de3)`() const` | 
`public void `[`IncrementSize`](#struct_simplex_1aae293bae2b5cf2f4a273062ef0179f80)`()` | 

## Members

#### `public inline  `[`Simplex`](#struct_simplex_1a6111f5657ca04b243a5823b645b70bc6)`()` {#struct_simplex_1a6111f5657ca04b243a5823b645b70bc6}

#### `public `[`Simplex`](#struct_simplex)` & `[`operator=`](#struct_simplex_1abf4720e433d1b6ac1d5072ad07a59b15)`(std::initializer_list< `[`Vector2`](#struct_vector2)` > list)` {#struct_simplex_1abf4720e433d1b6ac1d5072ad07a59b15}

#### `public `[`Vector2`](#struct_vector2)` `[`operator[]`](#struct_simplex_1a3dffebee1841d19bf3a7621a9f3aeb75)`(std::size_t i) const` {#struct_simplex_1a3dffebee1841d19bf3a7621a9f3aeb75}

#### `public void `[`PushFront`](#struct_simplex_1a26cd4b8398e352057618be4027ad724f)`(`[`Vector2`](#struct_vector2)` point)` {#struct_simplex_1a26cd4b8398e352057618be4027ad724f}

#### `public std::size_t `[`Size`](#struct_simplex_1a2993b307bf05c7dc1da4279251f3eade)`() const` {#struct_simplex_1a2993b307bf05c7dc1da4279251f3eade}

#### `public std::array< `[`Vector2](#struct_vector2), [MAX_SIZE`](#struct_simplex_1aedd179af754c3ec9d96615481daab860)` >::const_iterator `[`Begin`](#struct_simplex_1a1ce9fda6844f2311bd0c9a754de18d77)`() const` {#struct_simplex_1a1ce9fda6844f2311bd0c9a754de18d77}

#### `public std::array< `[`Vector2](#struct_vector2), [MAX_SIZE`](#struct_simplex_1aedd179af754c3ec9d96615481daab860)` >::const_iterator `[`End`](#struct_simplex_1a4e23e764496f67f1320e24744b335de3)`() const` {#struct_simplex_1a4e23e764496f67f1320e24744b335de3}

#### `public void `[`IncrementSize`](#struct_simplex_1aae293bae2b5cf2f4a273062ef0179f80)`()` {#struct_simplex_1aae293bae2b5cf2f4a273062ef0179f80}

# struct `Transform` {#struct_transform}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Vector2`](#struct_vector2)` `[`position`](#struct_transform_1a083771bf2b9de623261153dc1b7a6514) | 
`public `[`Vector2`](#struct_vector2)` `[`scale`](#struct_transform_1a7972419ad29c9634bfdbe14a2f16ddcd) | 
`public float `[`rotation`](#struct_transform_1ac67a2ceb0bd5a73a9360dbcfec232bb3) | 

## Members

#### `public `[`Vector2`](#struct_vector2)` `[`position`](#struct_transform_1a083771bf2b9de623261153dc1b7a6514) {#struct_transform_1a083771bf2b9de623261153dc1b7a6514}

#### `public `[`Vector2`](#struct_vector2)` `[`scale`](#struct_transform_1a7972419ad29c9634bfdbe14a2f16ddcd) {#struct_transform_1a7972419ad29c9634bfdbe14a2f16ddcd}

#### `public float `[`rotation`](#struct_transform_1ac67a2ceb0bd5a73a9360dbcfec232bb3) {#struct_transform_1ac67a2ceb0bd5a73a9360dbcfec232bb3}

# struct `Vector2` {#struct_vector2}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`x`](#struct_vector2_1a046bb8d17a876acc49415128dc0502f2) | 
`public float `[`y`](#struct_vector2_1a0e07bad05f01ed811b909a2eef97f9e2) | 
`public inline  `[`Vector2`](#struct_vector2_1a22104d1809be26a419ef1f959e3761bf)`()` | 
`public inline  `[`Vector2`](#struct_vector2_1ad2627dc96707a74ae925145c3bbe9d8d)`(const float x,const float y)` | 
`public float `[`Magnitude`](#struct_vector2_1a16b13aa4859a54eaec1a76ae2ca4f94d)`() const` | 
`public float `[`SqrMagnitude`](#struct_vector2_1af96e796e20fe3af56c495bedb8f4fc14)`() const` | 
`public `[`Vector2`](#struct_vector2)` `[`Normalized`](#struct_vector2_1a34aead675305c3de65455935d3bfcf8d)`() const` | 
`public float `[`Dot`](#struct_vector2_1a23ceee12380716c9cb3458c6e0b86c90)`(const `[`Vector2`](#struct_vector2)` & other) const` | 
`public float `[`Distance`](#struct_vector2_1ac18df2fbdf4c1e297c43e06ce7ba5736)`(const `[`Vector2`](#struct_vector2)` & other) const` | 
`public float `[`Angle`](#struct_vector2_1a99d12dfbc69edfbf0cc310ca806b1281)`(const `[`Vector2`](#struct_vector2)` & other) const` | 
`public float `[`Major`](#struct_vector2_1a034384ad890b6ceeaa7da3d88d566b5d)`() const` | 
`public `[`Vector2`](#struct_vector2)` `[`PositivePerpendicular`](#struct_vector2_1a520a801e368bec42889c511e6dbd7593)`() const` | 
`public `[`Vector2`](#struct_vector2)` `[`NegativePerpendicular`](#struct_vector2_1ad3d1aec20b1ba958b60dc86e8df9cc6c)`() const` | 
`public void `[`SetMagnitude`](#struct_vector2_1a9efc9a927e6a26034a471ff58b91c987)`(float newMagnitude)` | 
`public void `[`RotateAround`](#struct_vector2_1a745c1b2d41e9f92fab739c3e24a684ce)`(const `[`Vector2`](#struct_vector2)` & center,float angle)` | 
`public std::string `[`ToString`](#struct_vector2_1a82954202994563f3cdcac400fc100bbf)`() const` | 
`public `[`Vector2`](#struct_vector2)` `[`operator+`](#struct_vector2_1a53bdaa4ea8e1504f8a78ac78e6f151bf)`(const `[`Vector2`](#struct_vector2)` & other) const` | 
`public `[`Vector2`](#struct_vector2)` `[`operator-`](#struct_vector2_1a9f6650ee1529209532c14fc0e4e97a6a)`(const `[`Vector2`](#struct_vector2)` & other) const` | 
`public `[`Vector2`](#struct_vector2)` `[`operator+=`](#struct_vector2_1a838b25e337a7152b253a3d8c20e55ee2)`(const `[`Vector2`](#struct_vector2)` & other)` | 
`public `[`Vector2`](#struct_vector2)` `[`operator-=`](#struct_vector2_1aabc12aeb4c45fcac3d5f319c502a3beb)`(const `[`Vector2`](#struct_vector2)` & other)` | 
`public `[`Vector2`](#struct_vector2)` `[`operator+=`](#struct_vector2_1abf65cbeccacdac7c8428fb1aec4f8631)`(float scalar)` | 
`public `[`Vector2`](#struct_vector2)` `[`operator-=`](#struct_vector2_1a3c91fcabc0a1e1134f0d1591123d9de0)`(float scalar)` | 
`public `[`Vector2`](#struct_vector2)` `[`operator*=`](#struct_vector2_1a7b7689746185f4642bd0cadf0cc2bba3)`(float scalar)` | 
`public `[`Vector2`](#struct_vector2)` `[`operator/=`](#struct_vector2_1a8d726d242c8ebba24be6525528675785)`(float scalar)` | 
`public bool `[`operator==`](#struct_vector2_1a6348c4bbf3585c0f9720f36923881882)`(const `[`Vector2`](#struct_vector2)` & scalar) const` | 
`public `[`Vector2`](#struct_vector2)` `[`operator-`](#struct_vector2_1a66c2a54ca378d0d665bbb1115b2576f7)`() const` | 

## Members

#### `public float `[`x`](#struct_vector2_1a046bb8d17a876acc49415128dc0502f2) {#struct_vector2_1a046bb8d17a876acc49415128dc0502f2}

#### `public float `[`y`](#struct_vector2_1a0e07bad05f01ed811b909a2eef97f9e2) {#struct_vector2_1a0e07bad05f01ed811b909a2eef97f9e2}

#### `public inline  `[`Vector2`](#struct_vector2_1a22104d1809be26a419ef1f959e3761bf)`()` {#struct_vector2_1a22104d1809be26a419ef1f959e3761bf}

#### `public inline  `[`Vector2`](#struct_vector2_1ad2627dc96707a74ae925145c3bbe9d8d)`(const float x,const float y)` {#struct_vector2_1ad2627dc96707a74ae925145c3bbe9d8d}

#### `public float `[`Magnitude`](#struct_vector2_1a16b13aa4859a54eaec1a76ae2ca4f94d)`() const` {#struct_vector2_1a16b13aa4859a54eaec1a76ae2ca4f94d}

#### `public float `[`SqrMagnitude`](#struct_vector2_1af96e796e20fe3af56c495bedb8f4fc14)`() const` {#struct_vector2_1af96e796e20fe3af56c495bedb8f4fc14}

#### `public `[`Vector2`](#struct_vector2)` `[`Normalized`](#struct_vector2_1a34aead675305c3de65455935d3bfcf8d)`() const` {#struct_vector2_1a34aead675305c3de65455935d3bfcf8d}

#### `public float `[`Dot`](#struct_vector2_1a23ceee12380716c9cb3458c6e0b86c90)`(const `[`Vector2`](#struct_vector2)` & other) const` {#struct_vector2_1a23ceee12380716c9cb3458c6e0b86c90}

#### `public float `[`Distance`](#struct_vector2_1ac18df2fbdf4c1e297c43e06ce7ba5736)`(const `[`Vector2`](#struct_vector2)` & other) const` {#struct_vector2_1ac18df2fbdf4c1e297c43e06ce7ba5736}

#### `public float `[`Angle`](#struct_vector2_1a99d12dfbc69edfbf0cc310ca806b1281)`(const `[`Vector2`](#struct_vector2)` & other) const` {#struct_vector2_1a99d12dfbc69edfbf0cc310ca806b1281}

#### `public float `[`Major`](#struct_vector2_1a034384ad890b6ceeaa7da3d88d566b5d)`() const` {#struct_vector2_1a034384ad890b6ceeaa7da3d88d566b5d}

#### `public `[`Vector2`](#struct_vector2)` `[`PositivePerpendicular`](#struct_vector2_1a520a801e368bec42889c511e6dbd7593)`() const` {#struct_vector2_1a520a801e368bec42889c511e6dbd7593}

#### `public `[`Vector2`](#struct_vector2)` `[`NegativePerpendicular`](#struct_vector2_1ad3d1aec20b1ba958b60dc86e8df9cc6c)`() const` {#struct_vector2_1ad3d1aec20b1ba958b60dc86e8df9cc6c}

#### `public void `[`SetMagnitude`](#struct_vector2_1a9efc9a927e6a26034a471ff58b91c987)`(float newMagnitude)` {#struct_vector2_1a9efc9a927e6a26034a471ff58b91c987}

#### `public void `[`RotateAround`](#struct_vector2_1a745c1b2d41e9f92fab739c3e24a684ce)`(const `[`Vector2`](#struct_vector2)` & center,float angle)` {#struct_vector2_1a745c1b2d41e9f92fab739c3e24a684ce}

#### `public std::string `[`ToString`](#struct_vector2_1a82954202994563f3cdcac400fc100bbf)`() const` {#struct_vector2_1a82954202994563f3cdcac400fc100bbf}

#### `public `[`Vector2`](#struct_vector2)` `[`operator+`](#struct_vector2_1a53bdaa4ea8e1504f8a78ac78e6f151bf)`(const `[`Vector2`](#struct_vector2)` & other) const` {#struct_vector2_1a53bdaa4ea8e1504f8a78ac78e6f151bf}

#### `public `[`Vector2`](#struct_vector2)` `[`operator-`](#struct_vector2_1a9f6650ee1529209532c14fc0e4e97a6a)`(const `[`Vector2`](#struct_vector2)` & other) const` {#struct_vector2_1a9f6650ee1529209532c14fc0e4e97a6a}

#### `public `[`Vector2`](#struct_vector2)` `[`operator+=`](#struct_vector2_1a838b25e337a7152b253a3d8c20e55ee2)`(const `[`Vector2`](#struct_vector2)` & other)` {#struct_vector2_1a838b25e337a7152b253a3d8c20e55ee2}

#### `public `[`Vector2`](#struct_vector2)` `[`operator-=`](#struct_vector2_1aabc12aeb4c45fcac3d5f319c502a3beb)`(const `[`Vector2`](#struct_vector2)` & other)` {#struct_vector2_1aabc12aeb4c45fcac3d5f319c502a3beb}

#### `public `[`Vector2`](#struct_vector2)` `[`operator+=`](#struct_vector2_1abf65cbeccacdac7c8428fb1aec4f8631)`(float scalar)` {#struct_vector2_1abf65cbeccacdac7c8428fb1aec4f8631}

#### `public `[`Vector2`](#struct_vector2)` `[`operator-=`](#struct_vector2_1a3c91fcabc0a1e1134f0d1591123d9de0)`(float scalar)` {#struct_vector2_1a3c91fcabc0a1e1134f0d1591123d9de0}

#### `public `[`Vector2`](#struct_vector2)` `[`operator*=`](#struct_vector2_1a7b7689746185f4642bd0cadf0cc2bba3)`(float scalar)` {#struct_vector2_1a7b7689746185f4642bd0cadf0cc2bba3}

#### `public `[`Vector2`](#struct_vector2)` `[`operator/=`](#struct_vector2_1a8d726d242c8ebba24be6525528675785)`(float scalar)` {#struct_vector2_1a8d726d242c8ebba24be6525528675785}

#### `public bool `[`operator==`](#struct_vector2_1a6348c4bbf3585c0f9720f36923881882)`(const `[`Vector2`](#struct_vector2)` & scalar) const` {#struct_vector2_1a6348c4bbf3585c0f9720f36923881882}

#### `public `[`Vector2`](#struct_vector2)` `[`operator-`](#struct_vector2_1a66c2a54ca378d0d665bbb1115b2576f7)`() const` {#struct_vector2_1a66c2a54ca378d0d665bbb1115b2576f7}

Generated by [Moxygen](https://sourcey.com/moxygen)