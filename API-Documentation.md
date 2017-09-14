# class `Animation` {#class_animation}

```
class Animation
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Animation`](#class_animation_1a8b8018ff5fc9bcb18db13075ba694947)`(`[`GameObject`](#class_game_object)` * owner,`[`Image`](#class_image)` * image,bool playOnStart)` | 
`public inline void `[`SetHasExitTime`](#class_animation_1af3a689dd290d2e42fea86abfd7521a71)`(bool condition)` | 
`public inline void `[`SetFramesPerSecond`](#class_animation_1a60a6ce721b59a6f5111cf7b5bebb71e0)`(int frames)` | 
`public inline `[`Frame`](#class_frame)` * `[`GetCurrentFrame`](#class_animation_1af1ed423bc9f956d99d7971922ab463f9)`()` | 
`public virtual void `[`ComponentUpdate`](#class_animation_1a1cb2cebe8e79bfec452693a5d17d775d)`()` | that function is for update the componets of the [Animation](#class_animation). Check if is playing and draw the current frame.
`public virtual void `[`Start`](#class_animation_1a8be0a01ecc792c17879ccb06f9c6a2e1)`()` | The animation starts. Check if someone are playing and set it. False if there is something diferent of playing, true if playing.
`public void `[`SetPlaying`](#class_animation_1a1b1f9b5ed0454e39d8edf271359d8dd4)`(bool condition)` | 
`public void `[`SetLoop`](#class_animation_1a869550c7b7f360a5118e3bbb73f95145)`(bool condition)` | 
`public void `[`SetFlip`](#class_animation_1ad60fac82ee04b913bc2c9f48400ffd43)`(bool horizontal,bool vertical)` | Set the size of the image of the game based in horizontal and vertical.
`public void `[`AddFrame`](#class_animation_1a0c683c7277c30fe7ee16fe02f195039f)`(`[`Frame`](#class_frame)` * frame)` | that function is for add frame at the game. Check if there is something diferent of frame and ifs not, adds the frame.
`public void `[`DrawCurrentFrame`](#class_animation_1a99efb8e7622745e6be159db4be1832f4)`()` | 
`public inline virtual std::string `[`GetComponentName`](#class_animation_1a48a8fdfaab6b79069e51a148c4a2b05f)`()` | 
`public inline bool `[`IsPlaying`](#class_animation_1a79db19c05ad324b1b50ec788ea4e6553)`()` | 

## Members

#### `public  `[`Animation`](#class_animation_1a8b8018ff5fc9bcb18db13075ba694947)`(`[`GameObject`](#class_game_object)` * owner,`[`Image`](#class_image)` * image,bool playOnStart)` {#class_animation_1a8b8018ff5fc9bcb18db13075ba694947}

#### `public inline void `[`SetHasExitTime`](#class_animation_1af3a689dd290d2e42fea86abfd7521a71)`(bool condition)` {#class_animation_1af3a689dd290d2e42fea86abfd7521a71}

#### `public inline void `[`SetFramesPerSecond`](#class_animation_1a60a6ce721b59a6f5111cf7b5bebb71e0)`(int frames)` {#class_animation_1a60a6ce721b59a6f5111cf7b5bebb71e0}

#### `public inline `[`Frame`](#class_frame)` * `[`GetCurrentFrame`](#class_animation_1af1ed423bc9f956d99d7971922ab463f9)`()` {#class_animation_1af1ed423bc9f956d99d7971922ab463f9}

#### `public virtual void `[`ComponentUpdate`](#class_animation_1a1cb2cebe8e79bfec452693a5d17d775d)`()` {#class_animation_1a1cb2cebe8e79bfec452693a5d17d775d}

that function is for update the componets of the [Animation](#class_animation). Check if is playing and draw the current frame.

#### `public virtual void `[`Start`](#class_animation_1a8be0a01ecc792c17879ccb06f9c6a2e1)`()` {#class_animation_1a8be0a01ecc792c17879ccb06f9c6a2e1}

The animation starts. Check if someone are playing and set it. False if there is something diferent of playing, true if playing.

#### `public void `[`SetPlaying`](#class_animation_1a1b1f9b5ed0454e39d8edf271359d8dd4)`(bool condition)` {#class_animation_1a1b1f9b5ed0454e39d8edf271359d8dd4}

#### `public void `[`SetLoop`](#class_animation_1a869550c7b7f360a5118e3bbb73f95145)`(bool condition)` {#class_animation_1a869550c7b7f360a5118e3bbb73f95145}

#### `public void `[`SetFlip`](#class_animation_1ad60fac82ee04b913bc2c9f48400ffd43)`(bool horizontal,bool vertical)` {#class_animation_1ad60fac82ee04b913bc2c9f48400ffd43}

Set the size of the image of the game based in horizontal and vertical.

#### Parameters
* `the` horizontal size. 

* `the` vertical size.

#### `public void `[`AddFrame`](#class_animation_1a0c683c7277c30fe7ee16fe02f195039f)`(`[`Frame`](#class_frame)` * frame)` {#class_animation_1a0c683c7277c30fe7ee16fe02f195039f}

that function is for add frame at the game. Check if there is something diferent of frame and ifs not, adds the frame.

#### Parameters
* `[Frame](#class_frame)` pointer that points to the current frame.

#### `public void `[`DrawCurrentFrame`](#class_animation_1a99efb8e7622745e6be159db4be1832f4)`()` {#class_animation_1a99efb8e7622745e6be159db4be1832f4}

#### `public inline virtual std::string `[`GetComponentName`](#class_animation_1a48a8fdfaab6b79069e51a148c4a2b05f)`()` {#class_animation_1a48a8fdfaab6b79069e51a148c4a2b05f}

#### `public inline bool `[`IsPlaying`](#class_animation_1a79db19c05ad324b1b50ec788ea4e6553)`()` {#class_animation_1a79db19c05ad324b1b50ec788ea4e6553}

# class `Animator` {#class_animator}

```
class Animator
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Animator`](#class_animator_1a59ba04712bcabc789741f78d28b6d737)`(`[`GameObject`](#class_game_object)` * owner)` | [Animator](#class_animator) constructor.
`public void `[`AddAnimation`](#class_animator_1a91d3a3108935daf09d9ee02178ba2bc4)`(std::string name,`[`Animation`](#class_animation)` * animation)` | Add a animation to a map of [Animation](#class_animation) pointers.
`public void `[`PlayAnimation`](#class_animator_1af17f8f30b5da5c66d3e5909ce6f26226)`(std::string name)` | Search for a animation in the map to play it.
`public void `[`StopAnimation`](#class_animator_1a0f81945b6a9f383603621613ab8cb032)`(std::string name)` | Search for a animation in the map to stop it.
`public void `[`StopAllAnimations`](#class_animator_1af44db7f5f363bdb4bb5f01f5299879e4)`()` | Provides a way to stop all animations in the map at once.
`public bool `[`IsPlaying`](#class_animator_1abfa37a179296f707545782f782850271)`(std::string name)` | Verify if a animation of the map is playing.
`public `[`Animation`](#class_animation)` * `[`GetAnimation`](#class_animator_1a9642d68642a67a67a2e2ca3f257830ef)`(std::string name)` | Provides the pointer of an animation so that it can be used.
`public inline virtual std::string `[`GetComponentName`](#class_animator_1a611a0501c9b258afe4c416695bfc0fec)`()` | 

## Members

#### `public  `[`Animator`](#class_animator_1a59ba04712bcabc789741f78d28b6d737)`(`[`GameObject`](#class_game_object)` * owner)` {#class_animator_1a59ba04712bcabc789741f78d28b6d737}

[Animator](#class_animator) constructor.

#### Parameters
* `owner` 

* `C_DRAW` Enumerator from ComponentTypes.

#### `public void `[`AddAnimation`](#class_animator_1a91d3a3108935daf09d9ee02178ba2bc4)`(std::string name,`[`Animation`](#class_animation)` * animation)` {#class_animator_1a91d3a3108935daf09d9ee02178ba2bc4}

Add a animation to a map of [Animation](#class_animation) pointers.

#### Parameters
* `name` Key of the element. 

* `animation` Value of the element.

#### `public void `[`PlayAnimation`](#class_animator_1af17f8f30b5da5c66d3e5909ce6f26226)`(std::string name)` {#class_animator_1af17f8f30b5da5c66d3e5909ce6f26226}

Search for a animation in the map to play it.

#### Parameters
* `name` Key of the targeted animation.

#### `public void `[`StopAnimation`](#class_animator_1a0f81945b6a9f383603621613ab8cb032)`(std::string name)` {#class_animator_1a0f81945b6a9f383603621613ab8cb032}

Search for a animation in the map to stop it.

#### Parameters
* `name` Key of the targeted animation.

#### `public void `[`StopAllAnimations`](#class_animator_1af44db7f5f363bdb4bb5f01f5299879e4)`()` {#class_animator_1af44db7f5f363bdb4bb5f01f5299879e4}

Provides a way to stop all animations in the map at once.

#### `public bool `[`IsPlaying`](#class_animator_1abfa37a179296f707545782f782850271)`(std::string name)` {#class_animator_1abfa37a179296f707545782f782850271}

Verify if a animation of the map is playing.

#### Parameters
* `name` Key of the targeted animation. 

#### Returns
The playing status of the animation.

#### `public `[`Animation`](#class_animation)` * `[`GetAnimation`](#class_animator_1a9642d68642a67a67a2e2ca3f257830ef)`(std::string name)` {#class_animator_1a9642d68642a67a67a2e2ca3f257830ef}

Provides the pointer of an animation so that it can be used.

#### Parameters
* `name` Key of the targeted animation. 

#### Returns
pointer to an [Animation](#class_animation).

#### `public inline virtual std::string `[`GetComponentName`](#class_animator_1a611a0501c9b258afe4c416695bfc0fec)`()` {#class_animator_1a611a0501c9b258afe4c416695bfc0fec}

# class `AudioController` {#class_audio_controller}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`StartBossFight`](#class_audio_controller_1a463bc79362ed6f04df7815abf1367dbd)`()` | 
`public void `[`EndBossFight`](#class_audio_controller_1aacc2f0d5325e410f47c5697133da44a5)`()` | 
`public void `[`AddAudio`](#class_audio_controller_1a2b8703bd4f3610d19ad329c63bbbc541)`(`[`UISound`](#class_u_i_sound)` * sound)` | Initializes a sound object.
`public void `[`PlayAudio`](#class_audio_controller_1af17b0413b804d31acfd1d0e3900168df)`(string name,int loops)` | Plays pre existent sounds.
`public void `[`StopAudio`](#class_audio_controller_1adeaa93c72ee1bbf7733d46e56d80adae)`(string name)` | Stops a current playing sound.
`public void `[`PauseAudio`](#class_audio_controller_1ae38c41eb642a8b6ffc600bba69726754)`(string name)` | Pause a current playing sound.

## Members

#### `public void `[`StartBossFight`](#class_audio_controller_1a463bc79362ed6f04df7815abf1367dbd)`()` {#class_audio_controller_1a463bc79362ed6f04df7815abf1367dbd}

#### `public void `[`EndBossFight`](#class_audio_controller_1aacc2f0d5325e410f47c5697133da44a5)`()` {#class_audio_controller_1aacc2f0d5325e410f47c5697133da44a5}

#### `public void `[`AddAudio`](#class_audio_controller_1a2b8703bd4f3610d19ad329c63bbbc541)`(`[`UISound`](#class_u_i_sound)` * sound)` {#class_audio_controller_1a2b8703bd4f3610d19ad329c63bbbc541}

Initializes a sound object.

#### Parameters
* `sound` - the UI sound component.

#### `public void `[`PlayAudio`](#class_audio_controller_1af17b0413b804d31acfd1d0e3900168df)`(string name,int loops)` {#class_audio_controller_1af17b0413b804d31acfd1d0e3900168df}

Plays pre existent sounds.

#### Parameters
* `sound` - the name of the sound component. 

* `loops` - the number of times that the audio will play.

#### `public void `[`StopAudio`](#class_audio_controller_1adeaa93c72ee1bbf7733d46e56d80adae)`(string name)` {#class_audio_controller_1adeaa93c72ee1bbf7733d46e56d80adae}

Stops a current playing sound.

#### Parameters
* `sound` - the name of the sound component.

#### `public void `[`PauseAudio`](#class_audio_controller_1ae38c41eb642a8b6ffc600bba69726754)`(string name)` {#class_audio_controller_1ae38c41eb642a8b6ffc600bba69726754}

Pause a current playing sound.

#### Parameters
* `sound` - the name of the sound component.

# class `BulletCounterScript` {#class_bullet_counter_script}

```
class BulletCounterScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`BulletCounterScript`](#class_bullet_counter_script_1a60e084707ac0edd56c67983f8ebc75dc)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_bullet_counter_script_1a3e929892301208a3d1dcb7846c664d88)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_bullet_counter_script_1ac88df0cd7341f8d40e20dd60744706f8)`()` | 
`public virtual void `[`Start`](#class_bullet_counter_script_1ae8bb78766202b054cf8b67d694a429b4)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_bullet_counter_script_1a857cbb500d1daf836506a2045d06d8d8)`()` | 

## Members

#### `public  `[`BulletCounterScript`](#class_bullet_counter_script_1a60e084707ac0edd56c67983f8ebc75dc)`(`[`GameObject`](#class_game_object)` * owner)` {#class_bullet_counter_script_1a60e084707ac0edd56c67983f8ebc75dc}

#### `public inline virtual std::string `[`GetComponentName`](#class_bullet_counter_script_1a3e929892301208a3d1dcb7846c664d88)`()` {#class_bullet_counter_script_1a3e929892301208a3d1dcb7846c664d88}

#### `public virtual void `[`FixedComponentUpdate`](#class_bullet_counter_script_1ac88df0cd7341f8d40e20dd60744706f8)`()` {#class_bullet_counter_script_1ac88df0cd7341f8d40e20dd60744706f8}

#### `public virtual void `[`Start`](#class_bullet_counter_script_1ae8bb78766202b054cf8b67d694a429b4)`()` {#class_bullet_counter_script_1ae8bb78766202b054cf8b67d694a429b4}

#### `protected virtual void `[`ComponentUpdate`](#class_bullet_counter_script_1a857cbb500d1daf836506a2045d06d8d8)`()` {#class_bullet_counter_script_1a857cbb500d1daf836506a2045d06d8d8}

# class `CameraSystem` {#class_camera_system}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`currentZoom`](#class_camera_system_1ae4ced48396732526dd5e3a8f4eb2309e) | 
`public float `[`worldCameraX`](#class_camera_system_1aaac1faf1e98941cf83da883caf9a94ef) | 
`public float `[`worldCameraY`](#class_camera_system_1acdd70240c6ddf533e7541bae4d6c83fe) | 
`public void `[`MoveRight`](#class_camera_system_1a43e7dff1820ab8287c5f8c0b999f2c11)`(int speed,`[`Scene`](#class_scene)` * scene)` | 
`public void `[`MoveLeft`](#class_camera_system_1ab07e1ddabb8058bcdb2b2b138dd99927)`(int speed,`[`Scene`](#class_scene)` * scene)` | 
`public void `[`MoveUp`](#class_camera_system_1ad4e81a216de2602cb84c9d36c7fff0ef)`(int speed,`[`Scene`](#class_scene)` * scene)` | 
`public void `[`MoveDown`](#class_camera_system_1ab08c72a5dfec83b40ddc1b84d4063d78)`(int speed,`[`Scene`](#class_scene)` * scene)` | 
`public void `[`Reset`](#class_camera_system_1a0b4ba36a235f5948f3448dca800f9774)`()` | 
`public float `[`GetPositionX`](#class_camera_system_1aa9bc2da39bd052799f8d143cb888d0bb)`()` | 
`public float `[`GetPositionY`](#class_camera_system_1a06be3f34653f99f5cb9d81938a4553c8)`()` | 
`public int `[`GetCameraSpeed`](#class_camera_system_1a47a2d3590b6ffbb022541b8a977decb0)`()` | 
`public inline bool `[`IsLocked`](#class_camera_system_1afec3f0c64f097852f38fdadba44dad26)`()` | 
`public inline void `[`Lock`](#class_camera_system_1a0142ef5fda286d034f53a691b3002cd5)`()` | 
`public inline void `[`Unlock`](#class_camera_system_1a631c0ba4857f7b7e4e5366c4cf56128b)`()` | 
`public inline bool `[`IsLerping`](#class_camera_system_1a7266c781c7207ea81b305b9b3726dafa)`()` | 
`public void `[`SetCameraSpeed`](#class_camera_system_1a057f9a19c9a8ccd42acac3338e53da13)`(int speed)` | 
`public void `[`SetAndMovePos_x`](#class_camera_system_1a8021d85056efda9d614a00fb3eb8b146)`(float x)` | 
`public void `[`SetAndMovePos_y`](#class_camera_system_1acda270e8601f52b010918186646445d8)`(float y)` | 
`public inline bool `[`IsShaking`](#class_camera_system_1a320d3e6606341818f0e80e7a2bc8ecdd)`()` | 
`public void `[`CameraShake`](#class_camera_system_1a07971b7e9f839749ba1a08f71db87e1b)`(int intensity,float duration,`[`Scene`](#class_scene)` * scene)` | 
`public void `[`ZoomIn`](#class_camera_system_1ac4ef57d9415a2b13d6e89cf8ec28d39d)`(int zoomSpeed,`[`GameObject`](#class_game_object)` * objectToFollow,`[`Scene`](#class_scene)` * scene)` | 
`public void `[`ZoomOut`](#class_camera_system_1a1ea917e351bfbe59b2670d81bec625d4)`(int zoomSpeed,`[`GameObject`](#class_game_object)` * objectToFollow,`[`Scene`](#class_scene)` * scene)` | 

## Members

#### `public float `[`currentZoom`](#class_camera_system_1ae4ced48396732526dd5e3a8f4eb2309e) {#class_camera_system_1ae4ced48396732526dd5e3a8f4eb2309e}

#### `public float `[`worldCameraX`](#class_camera_system_1aaac1faf1e98941cf83da883caf9a94ef) {#class_camera_system_1aaac1faf1e98941cf83da883caf9a94ef}

#### `public float `[`worldCameraY`](#class_camera_system_1acdd70240c6ddf533e7541bae4d6c83fe) {#class_camera_system_1acdd70240c6ddf533e7541bae4d6c83fe}

#### `public void `[`MoveRight`](#class_camera_system_1a43e7dff1820ab8287c5f8c0b999f2c11)`(int speed,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1a43e7dff1820ab8287c5f8c0b999f2c11}

#### `public void `[`MoveLeft`](#class_camera_system_1ab07e1ddabb8058bcdb2b2b138dd99927)`(int speed,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1ab07e1ddabb8058bcdb2b2b138dd99927}

#### `public void `[`MoveUp`](#class_camera_system_1ad4e81a216de2602cb84c9d36c7fff0ef)`(int speed,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1ad4e81a216de2602cb84c9d36c7fff0ef}

#### `public void `[`MoveDown`](#class_camera_system_1ab08c72a5dfec83b40ddc1b84d4063d78)`(int speed,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1ab08c72a5dfec83b40ddc1b84d4063d78}

#### `public void `[`Reset`](#class_camera_system_1a0b4ba36a235f5948f3448dca800f9774)`()` {#class_camera_system_1a0b4ba36a235f5948f3448dca800f9774}

#### `public float `[`GetPositionX`](#class_camera_system_1aa9bc2da39bd052799f8d143cb888d0bb)`()` {#class_camera_system_1aa9bc2da39bd052799f8d143cb888d0bb}

#### `public float `[`GetPositionY`](#class_camera_system_1a06be3f34653f99f5cb9d81938a4553c8)`()` {#class_camera_system_1a06be3f34653f99f5cb9d81938a4553c8}

#### `public int `[`GetCameraSpeed`](#class_camera_system_1a47a2d3590b6ffbb022541b8a977decb0)`()` {#class_camera_system_1a47a2d3590b6ffbb022541b8a977decb0}

#### `public inline bool `[`IsLocked`](#class_camera_system_1afec3f0c64f097852f38fdadba44dad26)`()` {#class_camera_system_1afec3f0c64f097852f38fdadba44dad26}

#### `public inline void `[`Lock`](#class_camera_system_1a0142ef5fda286d034f53a691b3002cd5)`()` {#class_camera_system_1a0142ef5fda286d034f53a691b3002cd5}

#### `public inline void `[`Unlock`](#class_camera_system_1a631c0ba4857f7b7e4e5366c4cf56128b)`()` {#class_camera_system_1a631c0ba4857f7b7e4e5366c4cf56128b}

#### `public inline bool `[`IsLerping`](#class_camera_system_1a7266c781c7207ea81b305b9b3726dafa)`()` {#class_camera_system_1a7266c781c7207ea81b305b9b3726dafa}

#### `public void `[`SetCameraSpeed`](#class_camera_system_1a057f9a19c9a8ccd42acac3338e53da13)`(int speed)` {#class_camera_system_1a057f9a19c9a8ccd42acac3338e53da13}

#### `public void `[`SetAndMovePos_x`](#class_camera_system_1a8021d85056efda9d614a00fb3eb8b146)`(float x)` {#class_camera_system_1a8021d85056efda9d614a00fb3eb8b146}

#### `public void `[`SetAndMovePos_y`](#class_camera_system_1acda270e8601f52b010918186646445d8)`(float y)` {#class_camera_system_1acda270e8601f52b010918186646445d8}

#### `public inline bool `[`IsShaking`](#class_camera_system_1a320d3e6606341818f0e80e7a2bc8ecdd)`()` {#class_camera_system_1a320d3e6606341818f0e80e7a2bc8ecdd}

#### `public void `[`CameraShake`](#class_camera_system_1a07971b7e9f839749ba1a08f71db87e1b)`(int intensity,float duration,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1a07971b7e9f839749ba1a08f71db87e1b}

#### `public void `[`ZoomIn`](#class_camera_system_1ac4ef57d9415a2b13d6e89cf8ec28d39d)`(int zoomSpeed,`[`GameObject`](#class_game_object)` * objectToFollow,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1ac4ef57d9415a2b13d6e89cf8ec28d39d}

#### `public void `[`ZoomOut`](#class_camera_system_1a1ea917e351bfbe59b2670d81bec625d4)`(int zoomSpeed,`[`GameObject`](#class_game_object)` * objectToFollow,`[`Scene`](#class_scene)` * scene)` {#class_camera_system_1a1ea917e351bfbe59b2670d81bec625d4}

# class `CatchAllButtonScript` {#class_catch_all_button_script}

```
class CatchAllButtonScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CatchAllButtonScript`](#class_catch_all_button_script_1a0a920a8d083be1ce82febb2522aabd71)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public virtual void `[`Start`](#class_catch_all_button_script_1afd6abe7ab9aca375dc3848de82296ca4)`()` | 
`public virtual void `[`ComponentUpdate`](#class_catch_all_button_script_1a23571594bd6b2e64c5f9d9c3e46b29ef)`()` | 
`public inline virtual string `[`GetComponentName`](#class_catch_all_button_script_1ad5c59fa094902472570163968b574a37)`()` | 

## Members

#### `public  `[`CatchAllButtonScript`](#class_catch_all_button_script_1a0a920a8d083be1ce82febb2522aabd71)`(`[`GameObject`](#class_game_object)` * owner)` {#class_catch_all_button_script_1a0a920a8d083be1ce82febb2522aabd71}

#### `public virtual void `[`Start`](#class_catch_all_button_script_1afd6abe7ab9aca375dc3848de82296ca4)`()` {#class_catch_all_button_script_1afd6abe7ab9aca375dc3848de82296ca4}

#### `public virtual void `[`ComponentUpdate`](#class_catch_all_button_script_1a23571594bd6b2e64c5f9d9c3e46b29ef)`()` {#class_catch_all_button_script_1a23571594bd6b2e64c5f9d9c3e46b29ef}

#### `public inline virtual string `[`GetComponentName`](#class_catch_all_button_script_1ad5c59fa094902472570163968b574a37)`()` {#class_catch_all_button_script_1ad5c59fa094902472570163968b574a37}

# class `CentralLightScript1` {#class_central_light_script1}

```
class CentralLightScript1
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CentralLightScript1`](#class_central_light_script1_1a458a9df9a4a3716a0abd5561f147d505)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the classe [CentralLightScript1](#class_central_light_script1).
`public inline virtual std::string `[`GetComponentName`](#class_central_light_script1_1aa72cf2f3238b20e1751be4f3355a64e8)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_central_light_script1_1a072666a4c9e325a7c72bb563f3c3ac20)`()` | 
`public virtual void `[`Start`](#class_central_light_script1_1a7759c79bbf2ea2212ce1d86e9df9cd47)`()` | Sets the initial definitions when starting the animation.
`public inline void `[`Activate`](#class_central_light_script1_1abb94c623ce2cce730cd786549408e468)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_central_light_script1_1a8557f061c176284832ce85c254c78a5c)`()` | Handles with changes on the component.

## Members

#### `public  `[`CentralLightScript1`](#class_central_light_script1_1a458a9df9a4a3716a0abd5561f147d505)`(`[`GameObject`](#class_game_object)` * owner)` {#class_central_light_script1_1a458a9df9a4a3716a0abd5561f147d505}

Constructor for the classe [CentralLightScript1](#class_central_light_script1).

#### `public inline virtual std::string `[`GetComponentName`](#class_central_light_script1_1aa72cf2f3238b20e1751be4f3355a64e8)`()` {#class_central_light_script1_1aa72cf2f3238b20e1751be4f3355a64e8}

#### `public virtual void `[`FixedComponentUpdate`](#class_central_light_script1_1a072666a4c9e325a7c72bb563f3c3ac20)`()` {#class_central_light_script1_1a072666a4c9e325a7c72bb563f3c3ac20}

#### `public virtual void `[`Start`](#class_central_light_script1_1a7759c79bbf2ea2212ce1d86e9df9cd47)`()` {#class_central_light_script1_1a7759c79bbf2ea2212ce1d86e9df9cd47}

Sets the initial definitions when starting the animation.

#### `public inline void `[`Activate`](#class_central_light_script1_1abb94c623ce2cce730cd786549408e468)`()` {#class_central_light_script1_1abb94c623ce2cce730cd786549408e468}

#### `protected virtual void `[`ComponentUpdate`](#class_central_light_script1_1a8557f061c176284832ce85c254c78a5c)`()` {#class_central_light_script1_1a8557f061c176284832ce85c254c78a5c}

Handles with changes on the component.

# class `CentralLightScript2` {#class_central_light_script2}

```
class CentralLightScript2
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CentralLightScript2`](#class_central_light_script2_1a5868c12dd98734426284306c8e6b6204)`(`[`GameObject`](#class_game_object)` * owner)` | Initializes CentralLightScript instance.
`public inline virtual std::string `[`GetComponentName`](#class_central_light_script2_1a7f0d9a48ba72f34e8e1fdf2e1abe1a0a)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_central_light_script2_1a8388d13e66790eee7f5abe9f49d02cea)`()` | Updates the animator component.
`public virtual void `[`Start`](#class_central_light_script2_1a1b0154cc185863d14eb3e28816fa484c)`()` | Creates the animations in-game, with some of the gameobject properties.
`public inline void `[`Activate`](#class_central_light_script2_1a8881c9cdd16fcaa1ce0c96223d31b41e)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_central_light_script2_1a1c3c8c01a3dcb84b8eac308c7aa8f0e0)`()` | Updates the animator component by looking for a previous light animation.

## Members

#### `public  `[`CentralLightScript2`](#class_central_light_script2_1a5868c12dd98734426284306c8e6b6204)`(`[`GameObject`](#class_game_object)` * owner)` {#class_central_light_script2_1a5868c12dd98734426284306c8e6b6204}

Initializes CentralLightScript instance.

#### Parameters
* `[GameObject](#class_game_object)` *owner - owns the component.

#### `public inline virtual std::string `[`GetComponentName`](#class_central_light_script2_1a7f0d9a48ba72f34e8e1fdf2e1abe1a0a)`()` {#class_central_light_script2_1a7f0d9a48ba72f34e8e1fdf2e1abe1a0a}

#### `public virtual void `[`FixedComponentUpdate`](#class_central_light_script2_1a8388d13e66790eee7f5abe9f49d02cea)`()` {#class_central_light_script2_1a8388d13e66790eee7f5abe9f49d02cea}

Updates the animator component.

#### `public virtual void `[`Start`](#class_central_light_script2_1a1b0154cc185863d14eb3e28816fa484c)`()` {#class_central_light_script2_1a1b0154cc185863d14eb3e28816fa484c}

Creates the animations in-game, with some of the gameobject properties.

#### `public inline void `[`Activate`](#class_central_light_script2_1a8881c9cdd16fcaa1ce0c96223d31b41e)`()` {#class_central_light_script2_1a8881c9cdd16fcaa1ce0c96223d31b41e}

#### `protected virtual void `[`ComponentUpdate`](#class_central_light_script2_1a1c3c8c01a3dcb84b8eac308c7aa8f0e0)`()` {#class_central_light_script2_1a1c3c8c01a3dcb84b8eac308c7aa8f0e0}

Updates the animator component by looking for a previous light animation.

# class `CentralLightScript3` {#class_central_light_script3}

```
class CentralLightScript3
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CentralLightScript3`](#class_central_light_script3_1a2cfbecf5cda0912449384233e61f4303)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_central_light_script3_1a58f92130d102acf57e127df3768cffd8)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_central_light_script3_1a08edd117068a31aec26d3ee5a2a17461)`()` | 
`public virtual void `[`Start`](#class_central_light_script3_1a458c7d74e3344795e740c0571815bec9)`()` | 
`public inline void `[`Activate`](#class_central_light_script3_1a3d56b941729c6913f29085f956d10c09)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_central_light_script3_1ad92808f83ff2283f98a2d285b750972a)`()` | 

## Members

#### `public  `[`CentralLightScript3`](#class_central_light_script3_1a2cfbecf5cda0912449384233e61f4303)`(`[`GameObject`](#class_game_object)` * owner)` {#class_central_light_script3_1a2cfbecf5cda0912449384233e61f4303}

#### `public inline virtual std::string `[`GetComponentName`](#class_central_light_script3_1a58f92130d102acf57e127df3768cffd8)`()` {#class_central_light_script3_1a58f92130d102acf57e127df3768cffd8}

#### `public virtual void `[`FixedComponentUpdate`](#class_central_light_script3_1a08edd117068a31aec26d3ee5a2a17461)`()` {#class_central_light_script3_1a08edd117068a31aec26d3ee5a2a17461}

#### `public virtual void `[`Start`](#class_central_light_script3_1a458c7d74e3344795e740c0571815bec9)`()` {#class_central_light_script3_1a458c7d74e3344795e740c0571815bec9}

#### `public inline void `[`Activate`](#class_central_light_script3_1a3d56b941729c6913f29085f956d10c09)`()` {#class_central_light_script3_1a3d56b941729c6913f29085f956d10c09}

#### `protected virtual void `[`ComponentUpdate`](#class_central_light_script3_1ad92808f83ff2283f98a2d285b750972a)`()` {#class_central_light_script3_1ad92808f83ff2283f98a2d285b750972a}

# class `CentralLightScript4` {#class_central_light_script4}

```
class CentralLightScript4
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CentralLightScript4`](#class_central_light_script4_1af150362d6dc8deb0eb584cb02414ed9b)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_central_light_script4_1a825f22e61419abbcd795ddda5b3e0331)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_central_light_script4_1a0a866d57bf39a9a129e578e94caf62b8)`()` | 
`public virtual void `[`Start`](#class_central_light_script4_1ae58f90a3c2166b95662ee31f7932f823)`()` | 
`public inline void `[`Activate`](#class_central_light_script4_1af0a39265195a998f28063b91a716b212)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_central_light_script4_1ac9c4d7912a72ce1e7486347826cb080f)`()` | 

## Members

#### `public  `[`CentralLightScript4`](#class_central_light_script4_1af150362d6dc8deb0eb584cb02414ed9b)`(`[`GameObject`](#class_game_object)` * owner)` {#class_central_light_script4_1af150362d6dc8deb0eb584cb02414ed9b}

#### `public inline virtual std::string `[`GetComponentName`](#class_central_light_script4_1a825f22e61419abbcd795ddda5b3e0331)`()` {#class_central_light_script4_1a825f22e61419abbcd795ddda5b3e0331}

#### `public virtual void `[`FixedComponentUpdate`](#class_central_light_script4_1a0a866d57bf39a9a129e578e94caf62b8)`()` {#class_central_light_script4_1a0a866d57bf39a9a129e578e94caf62b8}

#### `public virtual void `[`Start`](#class_central_light_script4_1ae58f90a3c2166b95662ee31f7932f823)`()` {#class_central_light_script4_1ae58f90a3c2166b95662ee31f7932f823}

#### `public inline void `[`Activate`](#class_central_light_script4_1af0a39265195a998f28063b91a716b212)`()` {#class_central_light_script4_1af0a39265195a998f28063b91a716b212}

#### `protected virtual void `[`ComponentUpdate`](#class_central_light_script4_1ac9c4d7912a72ce1e7486347826cb080f)`()` {#class_central_light_script4_1ac9c4d7912a72ce1e7486347826cb080f}

# class `CircleCollider` {#class_circle_collider}

```
class CircleCollider
  : public Collider
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CircleCollider`](#class_circle_collider_1a1c22ad811c6c2e858fd6878aedf9b12f)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` & offset,float radius,int layer)` | Sets the size of the circle rendered.
`public inline `[`Vector`](#class_vector)` `[`GetCenter`](#class_circle_collider_1aa980b3d06c1433a3b0a1fc202552fb1d)`()` | 
`public inline float `[`GetRadius`](#class_circle_collider_1a7c1bf33317299b9ed75bafa9e48b0384)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_circle_collider_1ac5152fb71dd6f0f0d7a5524926ed9c68)`()` | 
`public inline virtual string `[`GetComponentName`](#class_circle_collider_1adbb620b4bd94307abf01688be4c32367)`()` | 

## Members

#### `public  `[`CircleCollider`](#class_circle_collider_1a1c22ad811c6c2e858fd6878aedf9b12f)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` & offset,float radius,int layer)` {#class_circle_collider_1a1c22ad811c6c2e858fd6878aedf9b12f}

Sets the size of the circle rendered.

#### Parameters
* `owner.` 

* `offset.` 

* `radius` float value to set the radius of the circle. 

* `layer` is passed as a parameter but not used yet.

#### `public inline `[`Vector`](#class_vector)` `[`GetCenter`](#class_circle_collider_1aa980b3d06c1433a3b0a1fc202552fb1d)`()` {#class_circle_collider_1aa980b3d06c1433a3b0a1fc202552fb1d}

#### `public inline float `[`GetRadius`](#class_circle_collider_1a7c1bf33317299b9ed75bafa9e48b0384)`()` {#class_circle_collider_1a7c1bf33317299b9ed75bafa9e48b0384}

#### `public virtual void `[`FixedComponentUpdate`](#class_circle_collider_1ac5152fb71dd6f0f0d7a5524926ed9c68)`()` {#class_circle_collider_1ac5152fb71dd6f0f0d7a5524926ed9c68}

#### `public inline virtual string `[`GetComponentName`](#class_circle_collider_1adbb620b4bd94307abf01688be4c32367)`()` {#class_circle_collider_1adbb620b4bd94307abf01688be4c32367}

# class `CircleRenderer` {#class_circle_renderer}

```
class CircleRenderer
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CircleRenderer`](#class_circle_renderer_1a63f24feb98b973ec48d91cf9579d594d)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` offset,float radius)` | 
`public void `[`SetColor`](#class_circle_renderer_1a3b4a17fa12f042a5560eac98f724c675)`(int red,int green,int blue,int alpha)` | Set the color of the circle rendered.
`public inline virtual string `[`GetComponentName`](#class_circle_renderer_1a4f48cbf3843b36f478abfd82d458b6de)`()` | 
`public virtual void `[`ComponentUpdate`](#class_circle_renderer_1a0851da854b856fb082e0c029e70608d9)`()` | Update the position of the circle and draw it.

## Members

#### `public  `[`CircleRenderer`](#class_circle_renderer_1a63f24feb98b973ec48d91cf9579d594d)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` offset,float radius)` {#class_circle_renderer_1a63f24feb98b973ec48d91cf9579d594d}

#### `public void `[`SetColor`](#class_circle_renderer_1a3b4a17fa12f042a5560eac98f724c675)`(int red,int green,int blue,int alpha)` {#class_circle_renderer_1a3b4a17fa12f042a5560eac98f724c675}

Set the color of the circle rendered.

#### Parameters
* `red` Red color integer value. The range is from 0 to 255. 

* `green` Green color integer value. The range is from 0 to 255. 

* `blue` Blue color integer value. The range is from 0 to 255. 

* `alpha` Transparency integer value. The range is from 0 to 255, and the lower is the value, bigger is the transparency.

#### `public inline virtual string `[`GetComponentName`](#class_circle_renderer_1a4f48cbf3843b36f478abfd82d458b6de)`()` {#class_circle_renderer_1a4f48cbf3843b36f478abfd82d458b6de}

#### `public virtual void `[`ComponentUpdate`](#class_circle_renderer_1a0851da854b856fb082e0c029e70608d9)`()` {#class_circle_renderer_1a0851da854b856fb082e0c029e70608d9}

Update the position of the circle and draw it.

# class `Collider` {#class_collider}

```
class Collider
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Collider`](#class_collider_1a810f06dc5dd9a9eabf1f12efaceea0ac)`(`[`GameObject`](#class_game_object)` * owner,int layer)` | 
`public inline virtual int `[`GetLayer`](#class_collider_1a3a69c36c2029f559c038dbe8ad02f2e5)`()` | 

## Members

#### `public inline  `[`Collider`](#class_collider_1a810f06dc5dd9a9eabf1f12efaceea0ac)`(`[`GameObject`](#class_game_object)` * owner,int layer)` {#class_collider_1a810f06dc5dd9a9eabf1f12efaceea0ac}

#### `public inline virtual int `[`GetLayer`](#class_collider_1a3a69c36c2029f559c038dbe8ad02f2e5)`()` {#class_collider_1a3a69c36c2029f559c038dbe8ad02f2e5}

# class `CollisionSystem` {#class_collision_system}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`Update`](#class_collision_system_1a4866fd4bad5c9040261855f980f30f9f)`()` | 

## Members

#### `public void `[`Update`](#class_collision_system_1a4866fd4bad5c9040261855f980f30f9f)`()` {#class_collision_system_1a4866fd4bad5c9040261855f980f30f9f}

# class `Component` {#class_component}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`active`](#class_component_1a2ebc869395d66425690dfeae99d1b791) | 
`public ComponentType `[`m_type`](#class_component_1a0f36a9cd926230266bac186f97771bfe) | 
`public  `[`Component`](#class_component_1a965878663a0cc0bb70b71675b6d21ba1)`(`[`GameObject`](#class_game_object)` * owner,ComponentType type)` | 
`public  `[`~Component`](#class_component_1ab8378fa275af98e568a7e91d33d867af)`()` | 
`public inline virtual ComponentType `[`GetType`](#class_component_1a0ff825d3c71baa668dfa20fcb9061af4)`()` | 
`public inline virtual void `[`SetOwner`](#class_component_1adf4cc5d51c8510b2d33948945e3934e5)`(`[`GameObject`](#class_game_object)` * gameObject)` | 
`public inline virtual `[`GameObject`](#class_game_object)` * `[`GetOwner`](#class_component_1a40b232d1243593cd10c8e3b493518df6)`()` | 
`public virtual void `[`Update`](#class_component_1a64d64e76362f6e0c4b649b366a67a204)`()` | 
`public std::string `[`GetComponentName`](#class_component_1ad88baa124e4f8bc3ef9ed4bea3675045)`()` | 
`public inline virtual void `[`Start`](#class_component_1a3f57807787e0015833ccffd83fb63d14)`()` | 
`public inline virtual void `[`FixedComponentUpdate`](#class_component_1a65faffe479bcd67f7c65665efc5d22e7)`()` | 
`public inline virtual void `[`ComponentUpdate`](#class_component_1ab79b9f63d254f3f640c432a04bf58903)`()` | 

## Members

#### `public bool `[`active`](#class_component_1a2ebc869395d66425690dfeae99d1b791) {#class_component_1a2ebc869395d66425690dfeae99d1b791}

#### `public ComponentType `[`m_type`](#class_component_1a0f36a9cd926230266bac186f97771bfe) {#class_component_1a0f36a9cd926230266bac186f97771bfe}

#### `public  `[`Component`](#class_component_1a965878663a0cc0bb70b71675b6d21ba1)`(`[`GameObject`](#class_game_object)` * owner,ComponentType type)` {#class_component_1a965878663a0cc0bb70b71675b6d21ba1}

#### `public  `[`~Component`](#class_component_1ab8378fa275af98e568a7e91d33d867af)`()` {#class_component_1ab8378fa275af98e568a7e91d33d867af}

#### `public inline virtual ComponentType `[`GetType`](#class_component_1a0ff825d3c71baa668dfa20fcb9061af4)`()` {#class_component_1a0ff825d3c71baa668dfa20fcb9061af4}

#### `public inline virtual void `[`SetOwner`](#class_component_1adf4cc5d51c8510b2d33948945e3934e5)`(`[`GameObject`](#class_game_object)` * gameObject)` {#class_component_1adf4cc5d51c8510b2d33948945e3934e5}

#### `public inline virtual `[`GameObject`](#class_game_object)` * `[`GetOwner`](#class_component_1a40b232d1243593cd10c8e3b493518df6)`()` {#class_component_1a40b232d1243593cd10c8e3b493518df6}

#### `public virtual void `[`Update`](#class_component_1a64d64e76362f6e0c4b649b366a67a204)`()` {#class_component_1a64d64e76362f6e0c4b649b366a67a204}

#### `public std::string `[`GetComponentName`](#class_component_1ad88baa124e4f8bc3ef9ed4bea3675045)`()` {#class_component_1ad88baa124e4f8bc3ef9ed4bea3675045}

#### `public inline virtual void `[`Start`](#class_component_1a3f57807787e0015833ccffd83fb63d14)`()` {#class_component_1a3f57807787e0015833ccffd83fb63d14}

#### `public inline virtual void `[`FixedComponentUpdate`](#class_component_1a65faffe479bcd67f7c65665efc5d22e7)`()` {#class_component_1a65faffe479bcd67f7c65665efc5d22e7}

#### `public inline virtual void `[`ComponentUpdate`](#class_component_1ab79b9f63d254f3f640c432a04bf58903)`()` {#class_component_1ab79b9f63d254f3f640c432a04bf58903}

# class `ControleLogoScript` {#class_controle_logo_script}

```
class ControleLogoScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ControleLogoScript`](#class_controle_logo_script_1a2aebe07e52edd8abf707e4fb7884cf72)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the [ControleLogoScript](#class_controle_logo_script) class.
`public inline virtual std::string `[`GetComponentName`](#class_controle_logo_script_1af701fed7ff19af5e7ab16bd1a74ec88b)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_controle_logo_script_1a30ce5ad4ea9bd739691c3c042475d2fb)`()` | Control the duration of the controle logo's animation.
`public virtual void `[`Start`](#class_controle_logo_script_1a576d5ba2d156bc51f359db4275325a2e)`()` | Start the animation of the controle logo.
`protected virtual void `[`ComponentUpdate`](#class_controle_logo_script_1af2471363b0e0f1d261f1db6ca1f3bd60)`()` | Do nothing.

## Members

#### `public  `[`ControleLogoScript`](#class_controle_logo_script_1a2aebe07e52edd8abf707e4fb7884cf72)`(`[`GameObject`](#class_game_object)` * owner)` {#class_controle_logo_script_1a2aebe07e52edd8abf707e4fb7884cf72}

Constructor for the [ControleLogoScript](#class_controle_logo_script) class.

#### `public inline virtual std::string `[`GetComponentName`](#class_controle_logo_script_1af701fed7ff19af5e7ab16bd1a74ec88b)`()` {#class_controle_logo_script_1af701fed7ff19af5e7ab16bd1a74ec88b}

#### `public virtual void `[`FixedComponentUpdate`](#class_controle_logo_script_1a30ce5ad4ea9bd739691c3c042475d2fb)`()` {#class_controle_logo_script_1a30ce5ad4ea9bd739691c3c042475d2fb}

Control the duration of the controle logo's animation.

#### `public virtual void `[`Start`](#class_controle_logo_script_1a576d5ba2d156bc51f359db4275325a2e)`()` {#class_controle_logo_script_1a576d5ba2d156bc51f359db4275325a2e}

Start the animation of the controle logo.

#### `protected virtual void `[`ComponentUpdate`](#class_controle_logo_script_1af2471363b0e0f1d261f1db6ca1f3bd60)`()` {#class_controle_logo_script_1af2471363b0e0f1d261f1db6ca1f3bd60}

Do nothing.

# class `CreditsScript` {#class_credits_script}

```
class CreditsScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CreditsScript`](#class_credits_script_1a5bf8cf5f75f80f91a400ab5f956a1fee)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_credits_script_1a51c60f787825718dfed04de6fcbf2a3a)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_credits_script_1a3ad9f1ba81a8459c06e9d7cfa91847d7)`()` | 
`public virtual void `[`Start`](#class_credits_script_1a6ea57d44a8e633ef1b4320f8f8089641)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_credits_script_1ad3c8778253c264755679289c1381f39b)`()` | 

## Members

#### `public  `[`CreditsScript`](#class_credits_script_1a5bf8cf5f75f80f91a400ab5f956a1fee)`(`[`GameObject`](#class_game_object)` * owner)` {#class_credits_script_1a5bf8cf5f75f80f91a400ab5f956a1fee}

#### `public inline virtual std::string `[`GetComponentName`](#class_credits_script_1a51c60f787825718dfed04de6fcbf2a3a)`()` {#class_credits_script_1a51c60f787825718dfed04de6fcbf2a3a}

#### `public virtual void `[`FixedComponentUpdate`](#class_credits_script_1a3ad9f1ba81a8459c06e9d7cfa91847d7)`()` {#class_credits_script_1a3ad9f1ba81a8459c06e9d7cfa91847d7}

#### `public virtual void `[`Start`](#class_credits_script_1a6ea57d44a8e633ef1b4320f8f8089641)`()` {#class_credits_script_1a6ea57d44a8e633ef1b4320f8f8089641}

#### `protected virtual void `[`ComponentUpdate`](#class_credits_script_1ad3c8778253c264755679289c1381f39b)`()` {#class_credits_script_1ad3c8778253c264755679289c1381f39b}

# class `CutScene1Script` {#class_cut_scene1_script}

```
class CutScene1Script
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`CutScene1Script`](#class_cut_scene1_script_1afcaf97fe13a929adab6cddb24e2ff794)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the [ThunderScript](#class_thunder_script) class.
`public inline virtual std::string `[`GetComponentName`](#class_cut_scene1_script_1aef53c589630a276a01cc663410c3caf6)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_cut_scene1_script_1a92ca211724f7d22f08da50f278f86095)`()` | Do nothing.
`public virtual void `[`Start`](#class_cut_scene1_script_1a18c84817b3535d9ac4601821407e6e45)`()` | Start the animation for the cut scene 1.
`public inline void `[`Activate`](#class_cut_scene1_script_1aa938b4678827dfabf4c038d30d87a02b)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_cut_scene1_script_1abeef9f798dc488bd2547fcef6568fc36)`()` | Update the animation of the cut scene 1.

## Members

#### `public  `[`CutScene1Script`](#class_cut_scene1_script_1afcaf97fe13a929adab6cddb24e2ff794)`(`[`GameObject`](#class_game_object)` * owner)` {#class_cut_scene1_script_1afcaf97fe13a929adab6cddb24e2ff794}

Constructor for the [ThunderScript](#class_thunder_script) class.

#### Parameters
* `owner`

#### `public inline virtual std::string `[`GetComponentName`](#class_cut_scene1_script_1aef53c589630a276a01cc663410c3caf6)`()` {#class_cut_scene1_script_1aef53c589630a276a01cc663410c3caf6}

#### `public virtual void `[`FixedComponentUpdate`](#class_cut_scene1_script_1a92ca211724f7d22f08da50f278f86095)`()` {#class_cut_scene1_script_1a92ca211724f7d22f08da50f278f86095}

Do nothing.

#### `public virtual void `[`Start`](#class_cut_scene1_script_1a18c84817b3535d9ac4601821407e6e45)`()` {#class_cut_scene1_script_1a18c84817b3535d9ac4601821407e6e45}

Start the animation for the cut scene 1.

#### `public inline void `[`Activate`](#class_cut_scene1_script_1aa938b4678827dfabf4c038d30d87a02b)`()` {#class_cut_scene1_script_1aa938b4678827dfabf4c038d30d87a02b}

#### `protected virtual void `[`ComponentUpdate`](#class_cut_scene1_script_1abeef9f798dc488bd2547fcef6568fc36)`()` {#class_cut_scene1_script_1abeef9f798dc488bd2547fcef6568fc36}

Update the animation of the cut scene 1.

# class `EndScene1` {#class_end_scene1}

```
class EndScene1
  : public Scene
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`EndScene1`](#class_end_scene1_1abdb6fdee4f7f784ea8fe132b09f58b87)`()` | 
`public virtual void `[`OnActivation`](#class_end_scene1_1a7d52c8f57b39af9c2bb9716bfc48dd38)`()` | On activation of the game over scene, creates 'quit' button.
`public virtual void `[`OnDeactivation`](#class_end_scene1_1a8599cfb5399b6096778f78663c5beac4)`()` | Method for handling deactivation state changing.
`public virtual void `[`OnShown`](#class_end_scene1_1ab9768276c3efce822d13c02c117953b0)`()` | Method for handling showing state changing.
`public virtual void `[`OnHidden`](#class_end_scene1_1a79b4e5269bb7e34bdfcb3b1a8063249d)`()` | Method for handling on hidden state changing.

## Members

#### `public  `[`EndScene1`](#class_end_scene1_1abdb6fdee4f7f784ea8fe132b09f58b87)`()` {#class_end_scene1_1abdb6fdee4f7f784ea8fe132b09f58b87}

#### `public virtual void `[`OnActivation`](#class_end_scene1_1a7d52c8f57b39af9c2bb9716bfc48dd38)`()` {#class_end_scene1_1a7d52c8f57b39af9c2bb9716bfc48dd38}

On activation of the game over scene, creates 'quit' button.

#### `public virtual void `[`OnDeactivation`](#class_end_scene1_1a8599cfb5399b6096778f78663c5beac4)`()` {#class_end_scene1_1a8599cfb5399b6096778f78663c5beac4}

Method for handling deactivation state changing.

#### `public virtual void `[`OnShown`](#class_end_scene1_1ab9768276c3efce822d13c02c117953b0)`()` {#class_end_scene1_1ab9768276c3efce822d13c02c117953b0}

Method for handling showing state changing.

#### `public virtual void `[`OnHidden`](#class_end_scene1_1a79b4e5269bb7e34bdfcb3b1a8063249d)`()` {#class_end_scene1_1a79b4e5269bb7e34bdfcb3b1a8063249d}

Method for handling on hidden state changing.

# class `EndScene2` {#class_end_scene2}

```
class EndScene2
  : public Scene
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`EndScene2`](#class_end_scene2_1aa4a125af855195beee9fbceb804303fa)`()` | 
`public virtual void `[`OnActivation`](#class_end_scene2_1a8de7591aacb4c8580cc649d6bd6a78f0)`()` | On activation of the second scene, creates 'quit' button and animation in the middle of the screen.
`public virtual void `[`OnDeactivation`](#class_end_scene2_1a5a3b3f97be806a6c00ae9caedd355ce2)`()` | Method for handling deactivation state changing.
`public virtual void `[`OnShown`](#class_end_scene2_1a28e2177ee81e773843c5fdc8b4f5d179)`()` | Method for handling showing state changing.
`public virtual void `[`OnHidden`](#class_end_scene2_1a725a73c8638b127912cf8ef008e71274)`()` | Method for handling on hidden state changing.

## Members

#### `public  `[`EndScene2`](#class_end_scene2_1aa4a125af855195beee9fbceb804303fa)`()` {#class_end_scene2_1aa4a125af855195beee9fbceb804303fa}

#### `public virtual void `[`OnActivation`](#class_end_scene2_1a8de7591aacb4c8580cc649d6bd6a78f0)`()` {#class_end_scene2_1a8de7591aacb4c8580cc649d6bd6a78f0}

On activation of the second scene, creates 'quit' button and animation in the middle of the screen.

#### `public virtual void `[`OnDeactivation`](#class_end_scene2_1a5a3b3f97be806a6c00ae9caedd355ce2)`()` {#class_end_scene2_1a5a3b3f97be806a6c00ae9caedd355ce2}

Method for handling deactivation state changing.

#### `public virtual void `[`OnShown`](#class_end_scene2_1a28e2177ee81e773843c5fdc8b4f5d179)`()` {#class_end_scene2_1a28e2177ee81e773843c5fdc8b4f5d179}

Method for handling showing state changing.

#### `public virtual void `[`OnHidden`](#class_end_scene2_1a725a73c8638b127912cf8ef008e71274)`()` {#class_end_scene2_1a725a73c8638b127912cf8ef008e71274}

Method for handling on hidden state changing.

# class `FirstBossAttackScript` {#class_first_boss_attack_script}

```
class FirstBossAttackScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`m_surgeAnimation`](#class_first_boss_attack_script_1a4819de71d5494393609230176af61c15) | 
`public bool `[`m_idleAnimation`](#class_first_boss_attack_script_1a3a8a558dae886d26b2f48b5f19d21e8c) | 
`public bool `[`m_goneAnimation`](#class_first_boss_attack_script_1a9ae86bfd0b43089c4f8b456f4be342e5) | 
`public bool `[`m_noAnimation`](#class_first_boss_attack_script_1a8dca10ecd1f90cd5d50abac60f474371) | 
`public bool `[`attack`](#class_first_boss_attack_script_1a9f6da300a2bd580c600818ac6e4248af) | 
`public bool `[`shake`](#class_first_boss_attack_script_1aae17a582ecc9995859290d1252f04840) | 
`public bool `[`desactivateObj`](#class_first_boss_attack_script_1ae052b8bd9fa049d2e6d5f901152c7a16) | 
`public  `[`FirstBossAttackScript`](#class_first_boss_attack_script_1a964aa4582f9833ed7ed3b1b51701ac08)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_first_boss_attack_script_1a47cf70c09693cb98d5978bc6b0f1fc8e)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_first_boss_attack_script_1a74d3149ec1dfcfb70319eff3e38f9df4)`()` | 
`public virtual void `[`Start`](#class_first_boss_attack_script_1a75639ba3f8a54df80cd809d24e9e8cad)`()` | 
`public void `[`Attack`](#class_first_boss_attack_script_1a84f5065620a760c58e4af0cd65c979de)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_first_boss_attack_script_1a117d36148afd62c86a9412db8f47549f)`()` | 

## Members

#### `public bool `[`m_surgeAnimation`](#class_first_boss_attack_script_1a4819de71d5494393609230176af61c15) {#class_first_boss_attack_script_1a4819de71d5494393609230176af61c15}

#### `public bool `[`m_idleAnimation`](#class_first_boss_attack_script_1a3a8a558dae886d26b2f48b5f19d21e8c) {#class_first_boss_attack_script_1a3a8a558dae886d26b2f48b5f19d21e8c}

#### `public bool `[`m_goneAnimation`](#class_first_boss_attack_script_1a9ae86bfd0b43089c4f8b456f4be342e5) {#class_first_boss_attack_script_1a9ae86bfd0b43089c4f8b456f4be342e5}

#### `public bool `[`m_noAnimation`](#class_first_boss_attack_script_1a8dca10ecd1f90cd5d50abac60f474371) {#class_first_boss_attack_script_1a8dca10ecd1f90cd5d50abac60f474371}

#### `public bool `[`attack`](#class_first_boss_attack_script_1a9f6da300a2bd580c600818ac6e4248af) {#class_first_boss_attack_script_1a9f6da300a2bd580c600818ac6e4248af}

#### `public bool `[`shake`](#class_first_boss_attack_script_1aae17a582ecc9995859290d1252f04840) {#class_first_boss_attack_script_1aae17a582ecc9995859290d1252f04840}

#### `public bool `[`desactivateObj`](#class_first_boss_attack_script_1ae052b8bd9fa049d2e6d5f901152c7a16) {#class_first_boss_attack_script_1ae052b8bd9fa049d2e6d5f901152c7a16}

#### `public  `[`FirstBossAttackScript`](#class_first_boss_attack_script_1a964aa4582f9833ed7ed3b1b51701ac08)`(`[`GameObject`](#class_game_object)` * owner)` {#class_first_boss_attack_script_1a964aa4582f9833ed7ed3b1b51701ac08}

#### `public inline virtual std::string `[`GetComponentName`](#class_first_boss_attack_script_1a47cf70c09693cb98d5978bc6b0f1fc8e)`()` {#class_first_boss_attack_script_1a47cf70c09693cb98d5978bc6b0f1fc8e}

#### `public virtual void `[`FixedComponentUpdate`](#class_first_boss_attack_script_1a74d3149ec1dfcfb70319eff3e38f9df4)`()` {#class_first_boss_attack_script_1a74d3149ec1dfcfb70319eff3e38f9df4}

#### `public virtual void `[`Start`](#class_first_boss_attack_script_1a75639ba3f8a54df80cd809d24e9e8cad)`()` {#class_first_boss_attack_script_1a75639ba3f8a54df80cd809d24e9e8cad}

#### `public void `[`Attack`](#class_first_boss_attack_script_1a84f5065620a760c58e4af0cd65c979de)`()` {#class_first_boss_attack_script_1a84f5065620a760c58e4af0cd65c979de}

#### `protected virtual void `[`ComponentUpdate`](#class_first_boss_attack_script_1a117d36148afd62c86a9412db8f47549f)`()` {#class_first_boss_attack_script_1a117d36148afd62c86a9412db8f47549f}

# class `FirstBossCentralEffectScript` {#class_first_boss_central_effect_script}

```
class FirstBossCentralEffectScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`FirstBossCentralEffectScript`](#class_first_boss_central_effect_script_1a7228bcd76bf3204c1facfaed9abac1b5)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the [FirstBossCentralEffectScript](#class_first_boss_central_effect_script) class.
`public inline virtual std::string `[`GetComponentName`](#class_first_boss_central_effect_script_1a9ec234ceb4858eaeac84e005a9902519)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_first_boss_central_effect_script_1aa3b282bc33f4fa8ed2e9e88adbec20f9)`()` | Determine the boss position horizontally and vertically.
`public virtual void `[`Start`](#class_first_boss_central_effect_script_1a50706a633f6d44f07cf18512d54050f1)`()` | Start the animation for the first boss central effect.
`protected virtual void `[`ComponentUpdate`](#class_first_boss_central_effect_script_1a0f781b353000a6b2b7d67b74db46a329)`()` | Start a boss animation if he is in the scene.

## Members

#### `public  `[`FirstBossCentralEffectScript`](#class_first_boss_central_effect_script_1a7228bcd76bf3204c1facfaed9abac1b5)`(`[`GameObject`](#class_game_object)` * owner)` {#class_first_boss_central_effect_script_1a7228bcd76bf3204c1facfaed9abac1b5}

Constructor for the [FirstBossCentralEffectScript](#class_first_boss_central_effect_script) class.

#### `public inline virtual std::string `[`GetComponentName`](#class_first_boss_central_effect_script_1a9ec234ceb4858eaeac84e005a9902519)`()` {#class_first_boss_central_effect_script_1a9ec234ceb4858eaeac84e005a9902519}

#### `public virtual void `[`FixedComponentUpdate`](#class_first_boss_central_effect_script_1aa3b282bc33f4fa8ed2e9e88adbec20f9)`()` {#class_first_boss_central_effect_script_1aa3b282bc33f4fa8ed2e9e88adbec20f9}

Determine the boss position horizontally and vertically.

#### `public virtual void `[`Start`](#class_first_boss_central_effect_script_1a50706a633f6d44f07cf18512d54050f1)`()` {#class_first_boss_central_effect_script_1a50706a633f6d44f07cf18512d54050f1}

Start the animation for the first boss central effect.

#### `protected virtual void `[`ComponentUpdate`](#class_first_boss_central_effect_script_1a0f781b353000a6b2b7d67b74db46a329)`()` {#class_first_boss_central_effect_script_1a0f781b353000a6b2b7d67b74db46a329}

Start a boss animation if he is in the scene.

# class `FirstBossController` {#class_first_boss_controller}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`StartBossFight`](#class_first_boss_controller_1ae03f85bfb4cb665dcc45f5c4fb2e21aa)`()` | 
`public void `[`EndBossFight`](#class_first_boss_controller_1a49bd238e83b13740cb5e793166b4c7e7)`()` | 
`public void `[`AddPlayer`](#class_first_boss_controller_1a7bb702ba21b907e3b72be9e04b9dc622)`(`[`GameObject`](#class_game_object)` * player)` | 
`public void `[`AddBoss`](#class_first_boss_controller_1acb9fbc6a660bc7fb1f38295009fba391)`(`[`GameObject`](#class_game_object)` * boss)` | 
`public void `[`AddInsideBossFx`](#class_first_boss_controller_1a9ec70e757e3b1ffae8be54ce4bfd035d)`(`[`GameObject`](#class_game_object)` * bossInsideFx)` | 
`public void `[`AddTentacle`](#class_first_boss_controller_1a58e90577abe50a68e081c62298c1b822)`(`[`GameObject`](#class_game_object)` * tentacle)` | 
`public void `[`AddLifeBar`](#class_first_boss_controller_1ab9bebc269b94992ddd227236a66d4579)`(`[`GameObject`](#class_game_object)` * lifeBar)` | 
`public void `[`AddCreditsAnimation`](#class_first_boss_controller_1ad173488d72b85c889edcb6f4147d8365)`(`[`GameObject`](#class_game_object)` * creditsAnimation)` | 
`public void `[`AddMap`](#class_first_boss_controller_1ad9ef85ddabdd34bb420ebeeee2cfd2b6)`(`[`GameObject`](#class_game_object)` * map)` | 
`public void `[`PositPlayer`](#class_first_boss_controller_1a3b2510fd01054a8b8ae67b7147eb4bf1)`(`[`Vector`](#class_vector)` newPosition)` | 
`public void `[`PositBoss`](#class_first_boss_controller_1a645d146d4988c77510cabb3c3427bbfa)`()` | 
`public void `[`PositTentacle`](#class_first_boss_controller_1acd1a5f91c445c4537acdc5e59d36b2e0)`(int index)` | 
`public void `[`PositAllTentacles`](#class_first_boss_controller_1a7c1f4a6b6fe243ee7e1e329fcc39c633)`()` | 
`public void `[`PositMap`](#class_first_boss_controller_1a423acc8f2a5185a2c6d49625518bb187)`(`[`Vector`](#class_vector)` newPosition)` | 
`public void `[`ActivatePlayer`](#class_first_boss_controller_1a842e19b6d7f329828ff1356f85be4482)`()` | 
`public void `[`ActivateBoss`](#class_first_boss_controller_1a12a0df32c3c8d645a4d3d050d4f40af4)`()` | 
`public void `[`ActivateInsideBossFx`](#class_first_boss_controller_1a401574fc01f1aad07777ee678a1637d1)`()` | 
`public void `[`ActivateTentacles`](#class_first_boss_controller_1a8810d643e43462da06361786eaa5e442)`()` | 
`public void `[`ActivateTentacle`](#class_first_boss_controller_1a983b0d3889f3667f8b774dd52da44da3)`(int indexTentacle)` | 
`public void `[`ActivateLifeBars`](#class_first_boss_controller_1ab8d5eac5582485b406a3dada19f1f9ad)`()` | 
`public void `[`ActivateCreditsAnimation`](#class_first_boss_controller_1a7c070e69e9ca8dabbdefd56edd467464)`()` | 
`public void `[`DeactivatePlayer`](#class_first_boss_controller_1aa9ce3ac6213f83541def44e6a58f9774)`()` | 
`public void `[`DeactivateBoss`](#class_first_boss_controller_1a89d50c02fea6adc2b69a62c8e1c5b5d6)`()` | 
`public void `[`DeactivateInsideBossFx`](#class_first_boss_controller_1a6890df35107d09b5744f2b49bb007e56)`()` | 
`public void `[`DeactivateTentacles`](#class_first_boss_controller_1a69c266df8dc0bfe5d9b11c463523b282)`()` | 
`public void `[`DeactivateTentacle`](#class_first_boss_controller_1ab27db462822e4bd300dfef71bca08780)`(int tentacleIndex)` | 
`public void `[`DeactivateLifeBars`](#class_first_boss_controller_1ad4d2645115a4c7a5d0e2079aecd58615)`()` | 
`public void `[`DeactivateCreditsAnimation`](#class_first_boss_controller_1a3d3bdf52333bbf828cc66274e80fdf50)`()` | 
`public void `[`FirstAttackSurge`](#class_first_boss_controller_1a018b593973a03ff5e449de99aaace02a)`()` | 
`public void `[`FirstAttackGone`](#class_first_boss_controller_1ae4bb17a3681a49636f7c764ab7f01978)`()` | 
`public void `[`SecondAttack`](#class_first_boss_controller_1a19e177376a9b5692455759466a21decd)`()` | 
`public std::pair< int, int > `[`GetRandomPosition`](#class_first_boss_controller_1a9145f666c95dfc8a1553023d6a099ca0)`()` | 

## Members

#### `public void `[`StartBossFight`](#class_first_boss_controller_1ae03f85bfb4cb665dcc45f5c4fb2e21aa)`()` {#class_first_boss_controller_1ae03f85bfb4cb665dcc45f5c4fb2e21aa}

#### `public void `[`EndBossFight`](#class_first_boss_controller_1a49bd238e83b13740cb5e793166b4c7e7)`()` {#class_first_boss_controller_1a49bd238e83b13740cb5e793166b4c7e7}

#### `public void `[`AddPlayer`](#class_first_boss_controller_1a7bb702ba21b907e3b72be9e04b9dc622)`(`[`GameObject`](#class_game_object)` * player)` {#class_first_boss_controller_1a7bb702ba21b907e3b72be9e04b9dc622}

#### `public void `[`AddBoss`](#class_first_boss_controller_1acb9fbc6a660bc7fb1f38295009fba391)`(`[`GameObject`](#class_game_object)` * boss)` {#class_first_boss_controller_1acb9fbc6a660bc7fb1f38295009fba391}

#### `public void `[`AddInsideBossFx`](#class_first_boss_controller_1a9ec70e757e3b1ffae8be54ce4bfd035d)`(`[`GameObject`](#class_game_object)` * bossInsideFx)` {#class_first_boss_controller_1a9ec70e757e3b1ffae8be54ce4bfd035d}

#### `public void `[`AddTentacle`](#class_first_boss_controller_1a58e90577abe50a68e081c62298c1b822)`(`[`GameObject`](#class_game_object)` * tentacle)` {#class_first_boss_controller_1a58e90577abe50a68e081c62298c1b822}

#### `public void `[`AddLifeBar`](#class_first_boss_controller_1ab9bebc269b94992ddd227236a66d4579)`(`[`GameObject`](#class_game_object)` * lifeBar)` {#class_first_boss_controller_1ab9bebc269b94992ddd227236a66d4579}

#### `public void `[`AddCreditsAnimation`](#class_first_boss_controller_1ad173488d72b85c889edcb6f4147d8365)`(`[`GameObject`](#class_game_object)` * creditsAnimation)` {#class_first_boss_controller_1ad173488d72b85c889edcb6f4147d8365}

#### `public void `[`AddMap`](#class_first_boss_controller_1ad9ef85ddabdd34bb420ebeeee2cfd2b6)`(`[`GameObject`](#class_game_object)` * map)` {#class_first_boss_controller_1ad9ef85ddabdd34bb420ebeeee2cfd2b6}

#### `public void `[`PositPlayer`](#class_first_boss_controller_1a3b2510fd01054a8b8ae67b7147eb4bf1)`(`[`Vector`](#class_vector)` newPosition)` {#class_first_boss_controller_1a3b2510fd01054a8b8ae67b7147eb4bf1}

#### `public void `[`PositBoss`](#class_first_boss_controller_1a645d146d4988c77510cabb3c3427bbfa)`()` {#class_first_boss_controller_1a645d146d4988c77510cabb3c3427bbfa}

#### `public void `[`PositTentacle`](#class_first_boss_controller_1acd1a5f91c445c4537acdc5e59d36b2e0)`(int index)` {#class_first_boss_controller_1acd1a5f91c445c4537acdc5e59d36b2e0}

#### `public void `[`PositAllTentacles`](#class_first_boss_controller_1a7c1f4a6b6fe243ee7e1e329fcc39c633)`()` {#class_first_boss_controller_1a7c1f4a6b6fe243ee7e1e329fcc39c633}

#### `public void `[`PositMap`](#class_first_boss_controller_1a423acc8f2a5185a2c6d49625518bb187)`(`[`Vector`](#class_vector)` newPosition)` {#class_first_boss_controller_1a423acc8f2a5185a2c6d49625518bb187}

#### `public void `[`ActivatePlayer`](#class_first_boss_controller_1a842e19b6d7f329828ff1356f85be4482)`()` {#class_first_boss_controller_1a842e19b6d7f329828ff1356f85be4482}

#### `public void `[`ActivateBoss`](#class_first_boss_controller_1a12a0df32c3c8d645a4d3d050d4f40af4)`()` {#class_first_boss_controller_1a12a0df32c3c8d645a4d3d050d4f40af4}

#### `public void `[`ActivateInsideBossFx`](#class_first_boss_controller_1a401574fc01f1aad07777ee678a1637d1)`()` {#class_first_boss_controller_1a401574fc01f1aad07777ee678a1637d1}

#### `public void `[`ActivateTentacles`](#class_first_boss_controller_1a8810d643e43462da06361786eaa5e442)`()` {#class_first_boss_controller_1a8810d643e43462da06361786eaa5e442}

#### `public void `[`ActivateTentacle`](#class_first_boss_controller_1a983b0d3889f3667f8b774dd52da44da3)`(int indexTentacle)` {#class_first_boss_controller_1a983b0d3889f3667f8b774dd52da44da3}

#### `public void `[`ActivateLifeBars`](#class_first_boss_controller_1ab8d5eac5582485b406a3dada19f1f9ad)`()` {#class_first_boss_controller_1ab8d5eac5582485b406a3dada19f1f9ad}

#### `public void `[`ActivateCreditsAnimation`](#class_first_boss_controller_1a7c070e69e9ca8dabbdefd56edd467464)`()` {#class_first_boss_controller_1a7c070e69e9ca8dabbdefd56edd467464}

#### `public void `[`DeactivatePlayer`](#class_first_boss_controller_1aa9ce3ac6213f83541def44e6a58f9774)`()` {#class_first_boss_controller_1aa9ce3ac6213f83541def44e6a58f9774}

#### `public void `[`DeactivateBoss`](#class_first_boss_controller_1a89d50c02fea6adc2b69a62c8e1c5b5d6)`()` {#class_first_boss_controller_1a89d50c02fea6adc2b69a62c8e1c5b5d6}

#### `public void `[`DeactivateInsideBossFx`](#class_first_boss_controller_1a6890df35107d09b5744f2b49bb007e56)`()` {#class_first_boss_controller_1a6890df35107d09b5744f2b49bb007e56}

#### `public void `[`DeactivateTentacles`](#class_first_boss_controller_1a69c266df8dc0bfe5d9b11c463523b282)`()` {#class_first_boss_controller_1a69c266df8dc0bfe5d9b11c463523b282}

#### `public void `[`DeactivateTentacle`](#class_first_boss_controller_1ab27db462822e4bd300dfef71bca08780)`(int tentacleIndex)` {#class_first_boss_controller_1ab27db462822e4bd300dfef71bca08780}

#### `public void `[`DeactivateLifeBars`](#class_first_boss_controller_1ad4d2645115a4c7a5d0e2079aecd58615)`()` {#class_first_boss_controller_1ad4d2645115a4c7a5d0e2079aecd58615}

#### `public void `[`DeactivateCreditsAnimation`](#class_first_boss_controller_1a3d3bdf52333bbf828cc66274e80fdf50)`()` {#class_first_boss_controller_1a3d3bdf52333bbf828cc66274e80fdf50}

#### `public void `[`FirstAttackSurge`](#class_first_boss_controller_1a018b593973a03ff5e449de99aaace02a)`()` {#class_first_boss_controller_1a018b593973a03ff5e449de99aaace02a}

#### `public void `[`FirstAttackGone`](#class_first_boss_controller_1ae4bb17a3681a49636f7c764ab7f01978)`()` {#class_first_boss_controller_1ae4bb17a3681a49636f7c764ab7f01978}

#### `public void `[`SecondAttack`](#class_first_boss_controller_1a19e177376a9b5692455759466a21decd)`()` {#class_first_boss_controller_1a19e177376a9b5692455759466a21decd}

#### `public std::pair< int, int > `[`GetRandomPosition`](#class_first_boss_controller_1a9145f666c95dfc8a1553023d6a099ca0)`()` {#class_first_boss_controller_1a9145f666c95dfc8a1553023d6a099ca0}

# class `FirstBossLifeBorderScript` {#class_first_boss_life_border_script}

```
class FirstBossLifeBorderScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`FirstBossLifeBorderScript`](#class_first_boss_life_border_script_1a4c07bcbd9685aee750070fcf13f736be)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_first_boss_life_border_script_1a0d30ff5d6825da716e826f24e77a22b5)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_first_boss_life_border_script_1aa71c1896e6e6d25dcdf67a7e63cdf8d9)`()` | 
`public virtual void `[`Start`](#class_first_boss_life_border_script_1a52e3da3939bab7cbd9a8af3e6a8fc6eb)`()` | 
`public void `[`CreateAnimations`](#class_first_boss_life_border_script_1a616ef1ab1eab3f89ae046f00d62686a0)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_first_boss_life_border_script_1a32e0208a6101691182a287cb03e27bdd)`()` | 

## Members

#### `public  `[`FirstBossLifeBorderScript`](#class_first_boss_life_border_script_1a4c07bcbd9685aee750070fcf13f736be)`(`[`GameObject`](#class_game_object)` * owner)` {#class_first_boss_life_border_script_1a4c07bcbd9685aee750070fcf13f736be}

#### `public inline virtual std::string `[`GetComponentName`](#class_first_boss_life_border_script_1a0d30ff5d6825da716e826f24e77a22b5)`()` {#class_first_boss_life_border_script_1a0d30ff5d6825da716e826f24e77a22b5}

#### `public virtual void `[`FixedComponentUpdate`](#class_first_boss_life_border_script_1aa71c1896e6e6d25dcdf67a7e63cdf8d9)`()` {#class_first_boss_life_border_script_1aa71c1896e6e6d25dcdf67a7e63cdf8d9}

#### `public virtual void `[`Start`](#class_first_boss_life_border_script_1a52e3da3939bab7cbd9a8af3e6a8fc6eb)`()` {#class_first_boss_life_border_script_1a52e3da3939bab7cbd9a8af3e6a8fc6eb}

#### `public void `[`CreateAnimations`](#class_first_boss_life_border_script_1a616ef1ab1eab3f89ae046f00d62686a0)`()` {#class_first_boss_life_border_script_1a616ef1ab1eab3f89ae046f00d62686a0}

#### `protected virtual void `[`ComponentUpdate`](#class_first_boss_life_border_script_1a32e0208a6101691182a287cb03e27bdd)`()` {#class_first_boss_life_border_script_1a32e0208a6101691182a287cb03e27bdd}

# class `FirstBossLifeScript` {#class_first_boss_life_script}

```
class FirstBossLifeScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`hit`](#class_first_boss_life_script_1a624e1fb7c422cb9934dc98b212f9a68f) | 
`public  `[`FirstBossLifeScript`](#class_first_boss_life_script_1a46874944b0d19022d36a8a262859d6ee)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor of the [FirstBossLifeScript](#class_first_boss_life_script) class.
`public inline virtual std::string `[`GetComponentName`](#class_first_boss_life_script_1abea5b70dfed23960429b5820e5e89821)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_first_boss_life_script_1a9d0833163543ba20e82f6c892ab49ba1)`()` | Set the position of the first boss's lifebar.
`public virtual void `[`Start`](#class_first_boss_life_script_1a7e82a1422c8dbb9b3b4f0aa09026fac6)`()` | Start the script that control the life of the first boss.
`protected virtual void `[`ComponentUpdate`](#class_first_boss_life_script_1aee556a8acc87f456d51899dc13627441)`()` | Control the lifebar of the first boss.

## Members

#### `public bool `[`hit`](#class_first_boss_life_script_1a624e1fb7c422cb9934dc98b212f9a68f) {#class_first_boss_life_script_1a624e1fb7c422cb9934dc98b212f9a68f}

#### `public  `[`FirstBossLifeScript`](#class_first_boss_life_script_1a46874944b0d19022d36a8a262859d6ee)`(`[`GameObject`](#class_game_object)` * owner)` {#class_first_boss_life_script_1a46874944b0d19022d36a8a262859d6ee}

Constructor of the [FirstBossLifeScript](#class_first_boss_life_script) class.

#### `public inline virtual std::string `[`GetComponentName`](#class_first_boss_life_script_1abea5b70dfed23960429b5820e5e89821)`()` {#class_first_boss_life_script_1abea5b70dfed23960429b5820e5e89821}

#### `public virtual void `[`FixedComponentUpdate`](#class_first_boss_life_script_1a9d0833163543ba20e82f6c892ab49ba1)`()` {#class_first_boss_life_script_1a9d0833163543ba20e82f6c892ab49ba1}

Set the position of the first boss's lifebar.

#### `public virtual void `[`Start`](#class_first_boss_life_script_1a7e82a1422c8dbb9b3b4f0aa09026fac6)`()` {#class_first_boss_life_script_1a7e82a1422c8dbb9b3b4f0aa09026fac6}

Start the script that control the life of the first boss.

#### `protected virtual void `[`ComponentUpdate`](#class_first_boss_life_script_1aee556a8acc87f456d51899dc13627441)`()` {#class_first_boss_life_script_1aee556a8acc87f456d51899dc13627441}

Control the lifebar of the first boss.

# class `FirstBossScene` {#class_first_boss_scene}

```
class FirstBossScene
  : public Scene
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`FirstBossScene`](#class_first_boss_scene_1a8dc14bbccb1bf66ec5ae5eb9535cd942)`()` | 
`public virtual void `[`OnActivation`](#class_first_boss_scene_1a9574f5ac8d1f1182aedadfa050970d54)`()` | that function is for when tha state is activated. Then is created the map, player, boss, light, rain, show, thunder, player attack and hit.
`public virtual void `[`OnDeactivation`](#class_first_boss_scene_1aedbe95049c519fcf0510f4dc4c5fc3e0)`()` | that function is for when the state is deactivated, so nothing are created.
`public virtual void `[`OnShown`](#class_first_boss_scene_1a28f23c178aca14882eb24bbc5668ea1c)`()` | that function is for when the state is shown. Nothing are create here.
`public virtual void `[`OnHidden`](#class_first_boss_scene_1ad5ea4fb760076cca890320664286687a)`()` | that function is for the state is hidden.

## Members

#### `public  `[`FirstBossScene`](#class_first_boss_scene_1a8dc14bbccb1bf66ec5ae5eb9535cd942)`()` {#class_first_boss_scene_1a8dc14bbccb1bf66ec5ae5eb9535cd942}

#### `public virtual void `[`OnActivation`](#class_first_boss_scene_1a9574f5ac8d1f1182aedadfa050970d54)`()` {#class_first_boss_scene_1a9574f5ac8d1f1182aedadfa050970d54}

that function is for when tha state is activated. Then is created the map, player, boss, light, rain, show, thunder, player attack and hit.

#### `public virtual void `[`OnDeactivation`](#class_first_boss_scene_1aedbe95049c519fcf0510f4dc4c5fc3e0)`()` {#class_first_boss_scene_1aedbe95049c519fcf0510f4dc4c5fc3e0}

that function is for when the state is deactivated, so nothing are created.

#### `public virtual void `[`OnShown`](#class_first_boss_scene_1a28f23c178aca14882eb24bbc5668ea1c)`()` {#class_first_boss_scene_1a28f23c178aca14882eb24bbc5668ea1c}

that function is for when the state is shown. Nothing are create here.

#### `public virtual void `[`OnHidden`](#class_first_boss_scene_1ad5ea4fb760076cca890320664286687a)`()` {#class_first_boss_scene_1ad5ea4fb760076cca890320664286687a}

that function is for the state is hidden.

# class `FirstBossScript` {#class_first_boss_script}

```
class FirstBossScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`FirstBossScript`](#class_first_boss_script_1a319a9ebc5af1b115f082f8c4447866fa)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the class [FirstBossScript](#class_first_boss_script).
`public inline virtual std::string `[`GetComponentName`](#class_first_boss_script_1a45233e97b5a76a1b58266e033e9d75e2)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_first_boss_script_1aa67f9a9cda1969623145aae84f784682)`()` | Handles with the boss behavior depending on which attack is being shot.
`public virtual void `[`Start`](#class_first_boss_script_1a973c21dcc403627805d2427f2bfe05a8)`()` | 
`public void `[`Attack`](#class_first_boss_script_1a2ce9120983ef18a89beb7f832b5fdb35)`()` | Manages the shot's position and its behavior, the time it takes to happen, etc.
`protected virtual void `[`ComponentUpdate`](#class_first_boss_script_1acce23e8243b538241457edc52c77ff47)`()` | Decides what happens to the boss depending on the game's circumstances.

## Members

#### `public  `[`FirstBossScript`](#class_first_boss_script_1a319a9ebc5af1b115f082f8c4447866fa)`(`[`GameObject`](#class_game_object)` * owner)` {#class_first_boss_script_1a319a9ebc5af1b115f082f8c4447866fa}

Constructor for the class [FirstBossScript](#class_first_boss_script).

#### `public inline virtual std::string `[`GetComponentName`](#class_first_boss_script_1a45233e97b5a76a1b58266e033e9d75e2)`()` {#class_first_boss_script_1a45233e97b5a76a1b58266e033e9d75e2}

#### `public virtual void `[`FixedComponentUpdate`](#class_first_boss_script_1aa67f9a9cda1969623145aae84f784682)`()` {#class_first_boss_script_1aa67f9a9cda1969623145aae84f784682}

Handles with the boss behavior depending on which attack is being shot.

#### `public virtual void `[`Start`](#class_first_boss_script_1a973c21dcc403627805d2427f2bfe05a8)`()` {#class_first_boss_script_1a973c21dcc403627805d2427f2bfe05a8}

#### `public void `[`Attack`](#class_first_boss_script_1a2ce9120983ef18a89beb7f832b5fdb35)`()` {#class_first_boss_script_1a2ce9120983ef18a89beb7f832b5fdb35}

Manages the shot's position and its behavior, the time it takes to happen, etc.

#### `protected virtual void `[`ComponentUpdate`](#class_first_boss_script_1acce23e8243b538241457edc52c77ff47)`()` {#class_first_boss_script_1acce23e8243b538241457edc52c77ff47}

Decides what happens to the boss depending on the game's circumstances.

# class `ForestActivatorScript` {#class_forest_activator_script}

```
class ForestActivatorScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ForestActivatorScript`](#class_forest_activator_script_1a8c893629f08160f1ccb2b7f1318f6c69)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_forest_activator_script_1a9551e64428e04980910293cbe1c1a14e)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_forest_activator_script_1a502eb87cf6d19f94596d1d03dde5d364)`()` | Updates the animations components.
`public virtual void `[`Start`](#class_forest_activator_script_1a2ae81b1296ee4c4641a0cc9560666f06)`()` | Initializes the forest script.
`public inline void `[`Activate`](#class_forest_activator_script_1a09c306f27ef75884ad1a6139b4e08f9b)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_forest_activator_script_1a4060bb8b3a3a0e58c34190b47d0f3da3)`()` | Updates the animations components.

## Members

#### `public  `[`ForestActivatorScript`](#class_forest_activator_script_1a8c893629f08160f1ccb2b7f1318f6c69)`(`[`GameObject`](#class_game_object)` * owner)` {#class_forest_activator_script_1a8c893629f08160f1ccb2b7f1318f6c69}

#### `public inline virtual std::string `[`GetComponentName`](#class_forest_activator_script_1a9551e64428e04980910293cbe1c1a14e)`()` {#class_forest_activator_script_1a9551e64428e04980910293cbe1c1a14e}

#### `public virtual void `[`FixedComponentUpdate`](#class_forest_activator_script_1a502eb87cf6d19f94596d1d03dde5d364)`()` {#class_forest_activator_script_1a502eb87cf6d19f94596d1d03dde5d364}

Updates the animations components.

#### `public virtual void `[`Start`](#class_forest_activator_script_1a2ae81b1296ee4c4641a0cc9560666f06)`()` {#class_forest_activator_script_1a2ae81b1296ee4c4641a0cc9560666f06}

Initializes the forest script.

#### `public inline void `[`Activate`](#class_forest_activator_script_1a09c306f27ef75884ad1a6139b4e08f9b)`()` {#class_forest_activator_script_1a09c306f27ef75884ad1a6139b4e08f9b}

#### `protected virtual void `[`ComponentUpdate`](#class_forest_activator_script_1a4060bb8b3a3a0e58c34190b47d0f3da3)`()` {#class_forest_activator_script_1a4060bb8b3a3a0e58c34190b47d0f3da3}

Updates the animations components.

# class `ForestActivatorScript2` {#class_forest_activator_script2}

```
class ForestActivatorScript2
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ForestActivatorScript2`](#class_forest_activator_script2_1a88160ba1c45d1abb2359c07aa329db5e)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_forest_activator_script2_1a82a0d0c55ed9b1d54a20a132f1c56a8f)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_forest_activator_script2_1aace487c006a47cdeb6dcdefd225a4918)`()` | that function fixs the components updates of the forest two.
`public virtual void `[`Start`](#class_forest_activator_script2_1affc4b665353d65521dcd5403b80a5a75)`()` | that function starts the activion of the forest 2. Create the animation, position, animator, controller, input and the map.
`public inline void `[`Activate`](#class_forest_activator_script2_1a233ece777fe5a8f77b29c4eabeb9474d)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_forest_activator_script2_1ae93c176b800d98af8ffc133c14e5bea5)`()` | that function updates the components of the forest two.

## Members

#### `public  `[`ForestActivatorScript2`](#class_forest_activator_script2_1a88160ba1c45d1abb2359c07aa329db5e)`(`[`GameObject`](#class_game_object)` * owner)` {#class_forest_activator_script2_1a88160ba1c45d1abb2359c07aa329db5e}

#### `public inline virtual std::string `[`GetComponentName`](#class_forest_activator_script2_1a82a0d0c55ed9b1d54a20a132f1c56a8f)`()` {#class_forest_activator_script2_1a82a0d0c55ed9b1d54a20a132f1c56a8f}

#### `public virtual void `[`FixedComponentUpdate`](#class_forest_activator_script2_1aace487c006a47cdeb6dcdefd225a4918)`()` {#class_forest_activator_script2_1aace487c006a47cdeb6dcdefd225a4918}

that function fixs the components updates of the forest two.

#### `public virtual void `[`Start`](#class_forest_activator_script2_1affc4b665353d65521dcd5403b80a5a75)`()` {#class_forest_activator_script2_1affc4b665353d65521dcd5403b80a5a75}

that function starts the activion of the forest 2. Create the animation, position, animator, controller, input and the map.

#### `public inline void `[`Activate`](#class_forest_activator_script2_1a233ece777fe5a8f77b29c4eabeb9474d)`()` {#class_forest_activator_script2_1a233ece777fe5a8f77b29c4eabeb9474d}

#### `protected virtual void `[`ComponentUpdate`](#class_forest_activator_script2_1ae93c176b800d98af8ffc133c14e5bea5)`()` {#class_forest_activator_script2_1ae93c176b800d98af8ffc133c14e5bea5}

that function updates the components of the forest two.

# class `ForestActivatorScript3` {#class_forest_activator_script3}

```
class ForestActivatorScript3
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ForestActivatorScript3`](#class_forest_activator_script3_1a24eb759da4081a530b5c50a8b46e0aa6)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_forest_activator_script3_1a7e4e447928866c48911682e1c1d06d06)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_forest_activator_script3_1a3b5bbbb470e50545e23fadc44ce57c4d)`()` | 
`public virtual void `[`Start`](#class_forest_activator_script3_1abad0f738400f0f6e8d165feb336c8ee0)`()` | 
`public inline void `[`Activate`](#class_forest_activator_script3_1a782bed531d3c4983f8fa557cfd7520d0)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_forest_activator_script3_1ab7b4ceef86419a8752eb4ec26006773b)`()` | 

## Members

#### `public  `[`ForestActivatorScript3`](#class_forest_activator_script3_1a24eb759da4081a530b5c50a8b46e0aa6)`(`[`GameObject`](#class_game_object)` * owner)` {#class_forest_activator_script3_1a24eb759da4081a530b5c50a8b46e0aa6}

#### `public inline virtual std::string `[`GetComponentName`](#class_forest_activator_script3_1a7e4e447928866c48911682e1c1d06d06)`()` {#class_forest_activator_script3_1a7e4e447928866c48911682e1c1d06d06}

#### `public virtual void `[`FixedComponentUpdate`](#class_forest_activator_script3_1a3b5bbbb470e50545e23fadc44ce57c4d)`()` {#class_forest_activator_script3_1a3b5bbbb470e50545e23fadc44ce57c4d}

#### `public virtual void `[`Start`](#class_forest_activator_script3_1abad0f738400f0f6e8d165feb336c8ee0)`()` {#class_forest_activator_script3_1abad0f738400f0f6e8d165feb336c8ee0}

#### `public inline void `[`Activate`](#class_forest_activator_script3_1a782bed531d3c4983f8fa557cfd7520d0)`()` {#class_forest_activator_script3_1a782bed531d3c4983f8fa557cfd7520d0}

#### `protected virtual void `[`ComponentUpdate`](#class_forest_activator_script3_1ab7b4ceef86419a8752eb4ec26006773b)`()` {#class_forest_activator_script3_1ab7b4ceef86419a8752eb4ec26006773b}

# class `Frame` {#class_frame}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Frame`](#class_frame_1a1ad8b1f55876eaa1b94a0d473c2dc4e4)`(int x,int y,int width,int height)` | 
`public SDL_Rect * `[`GetRect`](#class_frame_1a58e3702c7a96ba326efc6cba70a30ebe)`()` | 

## Members

#### `public  `[`Frame`](#class_frame_1a1ad8b1f55876eaa1b94a0d473c2dc4e4)`(int x,int y,int width,int height)` {#class_frame_1a1ad8b1f55876eaa1b94a0d473c2dc4e4}

#### `public SDL_Rect * `[`GetRect`](#class_frame_1a58e3702c7a96ba326efc6cba70a30ebe)`()` {#class_frame_1a58e3702c7a96ba326efc6cba70a30ebe}

# class `GameController` {#class_game_controller}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`GameController`](#class_game_controller_1a7a8ae9648f9962d6749cf98c066c9724)`(SDL_GameController * gc)` | Initializes [GameController](#class_game_controller) instance, to use game controllers.
`public  `[`~GameController`](#class_game_controller_1aab436961a422d078975bc7a49bdfcab7)`()` | Game controller constructor.
`public void `[`Update`](#class_game_controller_1a3827f39f458566fdda862d1d8880e1f2)`()` | Updates the state of a button in a game controller.
`public bool `[`GetButtonDown`](#class_game_controller_1af5c6c955e5ac15ecc9b2e1b27f8a3418)`(GameControllerButton button)` | Get the current state of a button down on a game controller.
`public bool `[`GetButtonUp`](#class_game_controller_1adb06142b358aaa77660821a55ccc4f32)`(GameControllerButton button)` | Get the current state of a button up on a game controller.
`public bool `[`GetButtonPressed`](#class_game_controller_1afa998da8fb4ad8fb52bcb0fe0a2ea2bf)`(GameControllerButton button)` | Get the current button pressed of a button on a game controller.
`public int `[`GetAxis`](#class_game_controller_1a6150aa71ae96ce033280ffcda4235234)`(GameControllerAxis axis)` | Get the current state of an axis control on a game controller.
`public inline int `[`GetButtonsQuantity`](#class_game_controller_1a694a9ae80498fbe6a8cd16497302c0b7)`()` | 

## Members

#### `public  `[`GameController`](#class_game_controller_1a7a8ae9648f9962d6749cf98c066c9724)`(SDL_GameController * gc)` {#class_game_controller_1a7a8ae9648f9962d6749cf98c066c9724}

Initializes [GameController](#class_game_controller) instance, to use game controllers.

#### Parameters
* `gc` - game controller inputs.

#### `public  `[`~GameController`](#class_game_controller_1aab436961a422d078975bc7a49bdfcab7)`()` {#class_game_controller_1aab436961a422d078975bc7a49bdfcab7}

Game controller constructor.

#### Parameters
* `m_gameController` - the game controller.

#### `public void `[`Update`](#class_game_controller_1a3827f39f458566fdda862d1d8880e1f2)`()` {#class_game_controller_1a3827f39f458566fdda862d1d8880e1f2}

Updates the state of a button in a game controller.

#### `public bool `[`GetButtonDown`](#class_game_controller_1af5c6c955e5ac15ecc9b2e1b27f8a3418)`(GameControllerButton button)` {#class_game_controller_1af5c6c955e5ac15ecc9b2e1b27f8a3418}

Get the current state of a button down on a game controller.

#### Parameters
* `button` - status of the button down. 

#### Returns
bool.

#### `public bool `[`GetButtonUp`](#class_game_controller_1adb06142b358aaa77660821a55ccc4f32)`(GameControllerButton button)` {#class_game_controller_1adb06142b358aaa77660821a55ccc4f32}

Get the current state of a button up on a game controller.

#### Parameters
* `button` - status of the button up. 

#### Returns
bool.

#### `public bool `[`GetButtonPressed`](#class_game_controller_1afa998da8fb4ad8fb52bcb0fe0a2ea2bf)`(GameControllerButton button)` {#class_game_controller_1afa998da8fb4ad8fb52bcb0fe0a2ea2bf}

Get the current button pressed of a button on a game controller.

#### Parameters
* `button` - status of a button of the game controller. 

#### Returns
bool.

#### `public int `[`GetAxis`](#class_game_controller_1a6150aa71ae96ce033280ffcda4235234)`(GameControllerAxis axis)` {#class_game_controller_1a6150aa71ae96ce033280ffcda4235234}

Get the current state of an axis control on a game controller.

#### Parameters
* `axis` - current axis of a controller. 

#### Returns
int.

#### `public inline int `[`GetButtonsQuantity`](#class_game_controller_1a694a9ae80498fbe6a8cd16497302c0b7)`()` {#class_game_controller_1a694a9ae80498fbe6a8cd16497302c0b7}

# class `GameObject` {#class_game_object}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`active`](#class_game_object_1afa3bf48882a927f94a6d922045a435e0) | 
`public float `[`originalWidth`](#class_game_object_1ab1352db2320239c979542e79a31f42d6) | 
`public float `[`originalHeight`](#class_game_object_1a90214917b8ee367c5eb86bbdfd559c6d) | 
`public `[`Vector`](#class_vector)` * `[`m_position`](#class_game_object_1a4b50f229ae9bb89e27000f6821daa245) | 
`public  `[`GameObject`](#class_game_object_1a689ad14011bb100f1f6a886ffa46b666)`(std::string name,`[`Vector`](#class_vector)` * position,int width,int height,Uint8 layer)` | 
`public  `[`~GameObject`](#class_game_object_1ab82dfdb656f9051c0587e6593b2dda97)`()` | 
`public void `[`Start`](#class_game_object_1aa27714b4172ebff2f7cddcf63b325ac7)`()` | that function starts the game. Checks if the key is on begins and if the key is diferent of the end.
`public void `[`Update`](#class_game_object_1a1bd14aa169f501f94f1721943d716535)`()` | that function updates all the components of the game objects.
`public void `[`FixedUpdate`](#class_game_object_1ae66e86d66595933ca27507fcd73dae26)`()` | that function is for fix the updates that were done before.
`public void `[`DrawUpdate`](#class_game_object_1a3358a1a63f7406276c2c5f590987d4fd)`()` | that function updates all the draw components. Find the draws, check if is active and update the component.
`public void `[`AddComponent`](#class_game_object_1a6de86477e37962bcd4738b09c1c706aa)`(`[`Component`](#class_component)` * component)` | that function is for add the components to the game
`public void `[`AddComponent`](#class_game_object_1afdfdeab152b364e586fe581209168bc0)`(std::vector< `[`Component`](#class_component)` *> components)` | 
`public `[`Component`](#class_component)` * `[`GetComponent`](#class_game_object_1a8c7231a26ab5ae31b08aa622bdbc165f)`(std::string name)` | 
`public inline std::unordered_map< Uint32, std::vector< `[`Component`](#class_component)` * > > `[`GetAllComponents`](#class_game_object_1aa0ace278ce35812d0f3e3d0efadc0205)`()` | 
`public inline std::string `[`GetName`](#class_game_object_1a74ce03d596c95cf6ebb8105c02260e7f)`()` | 
`public inline `[`Vector`](#class_vector)` * `[`GetPosition`](#class_game_object_1a054445fdf8ab3014fba30f2bcf3a1dc1)`()` | 
`public inline void `[`SetPosition`](#class_game_object_1a7a1c0e8c18f6e0737701e27596c99719)`(`[`Vector`](#class_vector)` value)` | 
`public inline void `[`SetZoomProportion`](#class_game_object_1a80759948ba3e9c04ca8dab24d3068fc5)`(`[`Vector`](#class_vector)` value)` | 
`public inline int `[`GetWidth`](#class_game_object_1a92eac126a91cf9301201d1426eceda0f)`()` | 
`public inline void `[`SetWidth`](#class_game_object_1a59a525c2feb51abf8f5abe7eaa5291b4)`(int width)` | 
`public inline int `[`GetHeight`](#class_game_object_1a2a030d1b4a0f446382584b84d9198c69)`()` | 
`public inline `[`Vector`](#class_vector)` * `[`GetZoomProportion`](#class_game_object_1a94c20ac56689adfe7c06eef278862495)`()` | 
`public void `[`SetSize`](#class_game_object_1afacadeed62775888f535dba82793c1d0)`(int width,int height)` | that function is for set the size based on width and height.
`public inline void `[`SetTag`](#class_game_object_1a2121c39612440691843dd8bf7d64d452)`(std::string tag)` | 
`public inline std::string `[`GetTag`](#class_game_object_1aa05abe92cadd82ce5db2fa3459a148a7)`()` | 
`public inline Uint8 `[`GetLayer`](#class_game_object_1a202cc5bb68d7b40c56f07eb010220075)`()` | 
`public `[`Vector`](#class_vector)` `[`GetVelocity`](#class_game_object_1ad0bec6f53f05486310f3491c4e3bc2d8)`()` | 
`public bool `[`operator<`](#class_game_object_1acd38da2e0e69b2fcdb4f538411d69eea)`(const `[`GameObject`](#class_game_object)` & go) const` | 
`public void `[`AddVelocity`](#class_game_object_1a0e19ffccc8822803e5e3c9983418b95e)`(`[`Vector`](#class_vector)` velocity)` | that function is for add velocity to the game.
`public void `[`AddCollision`](#class_game_object_1a6cfc09098acbaca42a8728a3e04ad7d9)`(`[`GameObject`](#class_game_object)` * gameobject)` | that function is for add collisions to the game.
`public void `[`ClearCollisions`](#class_game_object_1a10cc5b24716e820184ad4322b7099a20)`()` | that function is for clear the collisions tha were made before.
`public std::vector< `[`GameObject`](#class_game_object)` * > `[`GetCollisions`](#class_game_object_1aced38a1322c1dfb3a16a3a002c69c0a3)`()` | 

## Members

#### `public bool `[`active`](#class_game_object_1afa3bf48882a927f94a6d922045a435e0) {#class_game_object_1afa3bf48882a927f94a6d922045a435e0}

#### `public float `[`originalWidth`](#class_game_object_1ab1352db2320239c979542e79a31f42d6) {#class_game_object_1ab1352db2320239c979542e79a31f42d6}

#### `public float `[`originalHeight`](#class_game_object_1a90214917b8ee367c5eb86bbdfd559c6d) {#class_game_object_1a90214917b8ee367c5eb86bbdfd559c6d}

#### `public `[`Vector`](#class_vector)` * `[`m_position`](#class_game_object_1a4b50f229ae9bb89e27000f6821daa245) {#class_game_object_1a4b50f229ae9bb89e27000f6821daa245}

#### `public  `[`GameObject`](#class_game_object_1a689ad14011bb100f1f6a886ffa46b666)`(std::string name,`[`Vector`](#class_vector)` * position,int width,int height,Uint8 layer)` {#class_game_object_1a689ad14011bb100f1f6a886ffa46b666}

#### `public  `[`~GameObject`](#class_game_object_1ab82dfdb656f9051c0587e6593b2dda97)`()` {#class_game_object_1ab82dfdb656f9051c0587e6593b2dda97}

#### `public void `[`Start`](#class_game_object_1aa27714b4172ebff2f7cddcf63b325ac7)`()` {#class_game_object_1aa27714b4172ebff2f7cddcf63b325ac7}

that function starts the game. Checks if the key is on begins and if the key is diferent of the end.

#### `public void `[`Update`](#class_game_object_1a1bd14aa169f501f94f1721943d716535)`()` {#class_game_object_1a1bd14aa169f501f94f1721943d716535}

that function updates all the components of the game objects.

#### `public void `[`FixedUpdate`](#class_game_object_1ae66e86d66595933ca27507fcd73dae26)`()` {#class_game_object_1ae66e86d66595933ca27507fcd73dae26}

that function is for fix the updates that were done before.

#### `public void `[`DrawUpdate`](#class_game_object_1a3358a1a63f7406276c2c5f590987d4fd)`()` {#class_game_object_1a3358a1a63f7406276c2c5f590987d4fd}

that function updates all the draw components. Find the draws, check if is active and update the component.

#### `public void `[`AddComponent`](#class_game_object_1a6de86477e37962bcd4738b09c1c706aa)`(`[`Component`](#class_component)` * component)` {#class_game_object_1a6de86477e37962bcd4738b09c1c706aa}

that function is for add the components to the game

#### Parameters
* `[Component](#class_component)` pointer that points to the current component.

#### `public void `[`AddComponent`](#class_game_object_1afdfdeab152b364e586fe581209168bc0)`(std::vector< `[`Component`](#class_component)` *> components)` {#class_game_object_1afdfdeab152b364e586fe581209168bc0}

#### `public `[`Component`](#class_component)` * `[`GetComponent`](#class_game_object_1a8c7231a26ab5ae31b08aa622bdbc165f)`(std::string name)` {#class_game_object_1a8c7231a26ab5ae31b08aa622bdbc165f}

#### `public inline std::unordered_map< Uint32, std::vector< `[`Component`](#class_component)` * > > `[`GetAllComponents`](#class_game_object_1aa0ace278ce35812d0f3e3d0efadc0205)`()` {#class_game_object_1aa0ace278ce35812d0f3e3d0efadc0205}

#### `public inline std::string `[`GetName`](#class_game_object_1a74ce03d596c95cf6ebb8105c02260e7f)`()` {#class_game_object_1a74ce03d596c95cf6ebb8105c02260e7f}

#### `public inline `[`Vector`](#class_vector)` * `[`GetPosition`](#class_game_object_1a054445fdf8ab3014fba30f2bcf3a1dc1)`()` {#class_game_object_1a054445fdf8ab3014fba30f2bcf3a1dc1}

#### `public inline void `[`SetPosition`](#class_game_object_1a7a1c0e8c18f6e0737701e27596c99719)`(`[`Vector`](#class_vector)` value)` {#class_game_object_1a7a1c0e8c18f6e0737701e27596c99719}

#### `public inline void `[`SetZoomProportion`](#class_game_object_1a80759948ba3e9c04ca8dab24d3068fc5)`(`[`Vector`](#class_vector)` value)` {#class_game_object_1a80759948ba3e9c04ca8dab24d3068fc5}

#### `public inline int `[`GetWidth`](#class_game_object_1a92eac126a91cf9301201d1426eceda0f)`()` {#class_game_object_1a92eac126a91cf9301201d1426eceda0f}

#### `public inline void `[`SetWidth`](#class_game_object_1a59a525c2feb51abf8f5abe7eaa5291b4)`(int width)` {#class_game_object_1a59a525c2feb51abf8f5abe7eaa5291b4}

#### `public inline int `[`GetHeight`](#class_game_object_1a2a030d1b4a0f446382584b84d9198c69)`()` {#class_game_object_1a2a030d1b4a0f446382584b84d9198c69}

#### `public inline `[`Vector`](#class_vector)` * `[`GetZoomProportion`](#class_game_object_1a94c20ac56689adfe7c06eef278862495)`()` {#class_game_object_1a94c20ac56689adfe7c06eef278862495}

#### `public void `[`SetSize`](#class_game_object_1afacadeed62775888f535dba82793c1d0)`(int width,int height)` {#class_game_object_1afacadeed62775888f535dba82793c1d0}

that function is for set the size based on width and height.

#### Parameters
* `width` and height in centimeters.

#### `public inline void `[`SetTag`](#class_game_object_1a2121c39612440691843dd8bf7d64d452)`(std::string tag)` {#class_game_object_1a2121c39612440691843dd8bf7d64d452}

#### `public inline std::string `[`GetTag`](#class_game_object_1aa05abe92cadd82ce5db2fa3459a148a7)`()` {#class_game_object_1aa05abe92cadd82ce5db2fa3459a148a7}

#### `public inline Uint8 `[`GetLayer`](#class_game_object_1a202cc5bb68d7b40c56f07eb010220075)`()` {#class_game_object_1a202cc5bb68d7b40c56f07eb010220075}

#### `public `[`Vector`](#class_vector)` `[`GetVelocity`](#class_game_object_1ad0bec6f53f05486310f3491c4e3bc2d8)`()` {#class_game_object_1ad0bec6f53f05486310f3491c4e3bc2d8}

#### `public bool `[`operator<`](#class_game_object_1acd38da2e0e69b2fcdb4f538411d69eea)`(const `[`GameObject`](#class_game_object)` & go) const` {#class_game_object_1acd38da2e0e69b2fcdb4f538411d69eea}

#### `public void `[`AddVelocity`](#class_game_object_1a0e19ffccc8822803e5e3c9983418b95e)`(`[`Vector`](#class_vector)` velocity)` {#class_game_object_1a0e19ffccc8822803e5e3c9983418b95e}

that function is for add velocity to the game.

#### Parameters
* `[Vector](#class_vector)` velocity points for the variables x and y (horizontal and vertical)

#### `public void `[`AddCollision`](#class_game_object_1a6cfc09098acbaca42a8728a3e04ad7d9)`(`[`GameObject`](#class_game_object)` * gameobject)` {#class_game_object_1a6cfc09098acbaca42a8728a3e04ad7d9}

that function is for add collisions to the game.

#### Parameters
* `[GameObject](#class_game_object)` pointer that points to the current gameobject.

#### `public void `[`ClearCollisions`](#class_game_object_1a10cc5b24716e820184ad4322b7099a20)`()` {#class_game_object_1a10cc5b24716e820184ad4322b7099a20}

that function is for clear the collisions tha were made before.

#### `public std::vector< `[`GameObject`](#class_game_object)` * > `[`GetCollisions`](#class_game_object_1aced38a1322c1dfb3a16a3a002c69c0a3)`()` {#class_game_object_1aced38a1322c1dfb3a16a3a002c69c0a3}

# class `GameOverScript` {#class_game_over_script}

```
class GameOverScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`GameOverScript`](#class_game_over_script_1a4b5c788ed868b1de2baeea167fee712d)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_game_over_script_1a9a25296d39df0dfe91f5acf4341ee914)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_game_over_script_1ad1fb6c2a5ce4953b895d362226f188f8)`()` | that function fixs the component upddate of the game over [Script](#class_script). They set the position x and y to zero.
`public virtual void `[`Start`](#class_game_over_script_1a294ae1a5b93de4b247ed7aaba9a1c57a)`()` | that function starts the game over script. Create the animation, position, the animator and the input.
`protected virtual void `[`ComponentUpdate`](#class_game_over_script_1a7c8a300ecf0df8351761de64b88687c6)`()` | that function updates the components of the game over.

## Members

#### `public  `[`GameOverScript`](#class_game_over_script_1a4b5c788ed868b1de2baeea167fee712d)`(`[`GameObject`](#class_game_object)` * owner)` {#class_game_over_script_1a4b5c788ed868b1de2baeea167fee712d}

#### `public inline virtual std::string `[`GetComponentName`](#class_game_over_script_1a9a25296d39df0dfe91f5acf4341ee914)`()` {#class_game_over_script_1a9a25296d39df0dfe91f5acf4341ee914}

#### `public virtual void `[`FixedComponentUpdate`](#class_game_over_script_1ad1fb6c2a5ce4953b895d362226f188f8)`()` {#class_game_over_script_1ad1fb6c2a5ce4953b895d362226f188f8}

that function fixs the component upddate of the game over [Script](#class_script). They set the position x and y to zero.

#### `public virtual void `[`Start`](#class_game_over_script_1a294ae1a5b93de4b247ed7aaba9a1c57a)`()` {#class_game_over_script_1a294ae1a5b93de4b247ed7aaba9a1c57a}

that function starts the game over script. Create the animation, position, the animator and the input.

#### `protected virtual void `[`ComponentUpdate`](#class_game_over_script_1a7c8a300ecf0df8351761de64b88687c6)`()` {#class_game_over_script_1a7c8a300ecf0df8351761de64b88687c6}

that function updates the components of the game over.

# class `GamePlayScene` {#class_game_play_scene}

```
class GamePlayScene
  : public Scene
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`OnActivation`](#class_game_play_scene_1a1a3b0d16e23ad26c2c4a5a4d348208b5)`()` | 
`public virtual void `[`OnDeactivation`](#class_game_play_scene_1a1440a165d516a58ce973ea1bd76d227f)`()` | 
`public virtual void `[`OnShown`](#class_game_play_scene_1ab4cb178f46943cd456b2907e197a000e)`()` | 
`public virtual void `[`OnHidden`](#class_game_play_scene_1ade3712dd7b967a0cc9e21827e5fe2716)`()` | 

## Members

#### `public virtual void `[`OnActivation`](#class_game_play_scene_1a1a3b0d16e23ad26c2c4a5a4d348208b5)`()` {#class_game_play_scene_1a1a3b0d16e23ad26c2c4a5a4d348208b5}

#### `public virtual void `[`OnDeactivation`](#class_game_play_scene_1a1440a165d516a58ce973ea1bd76d227f)`()` {#class_game_play_scene_1a1440a165d516a58ce973ea1bd76d227f}

#### `public virtual void `[`OnShown`](#class_game_play_scene_1ab4cb178f46943cd456b2907e197a000e)`()` {#class_game_play_scene_1ab4cb178f46943cd456b2907e197a000e}

#### `public virtual void `[`OnHidden`](#class_game_play_scene_1ade3712dd7b967a0cc9e21827e5fe2716)`()` {#class_game_play_scene_1ade3712dd7b967a0cc9e21827e5fe2716}

# class `GraphicsSystem` {#class_graphics_system}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`Draw`](#class_graphics_system_1a73b14b17f98c7523e93d9b84b1d4ed2e)`(`[`Image`](#class_image)` * img,`[`Vector`](#class_vector)` * position,std::pair< int, int > sizes)` | 
`public void `[`DrawFrame`](#class_graphics_system_1ab7ea153bf0efefd6fc99fbc1dc7a23d1)`(`[`Image`](#class_image)` * img,`[`Frame`](#class_frame)` * frame,`[`Vector`](#class_vector)` * position,int destw,int desth)` | 
`public void `[`DrawText`](#class_graphics_system_1a294dd6915e6407923778e1c2c7120cfa)`(SDL_Texture * texture,SDL_Rect * destRect)` | 
`public void `[`DrawPoint`](#class_graphics_system_1a1a306e9ce49c6d8df8e834c69dd8c252)`(`[`Vector`](#class_vector)` point)` | 
`public void `[`DrawCircle`](#class_graphics_system_1a2e460ca3f67c0a158ad6ebf5c83f1564)`(`[`Vector`](#class_vector)` & center,float radius,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` | 
`public void `[`DrawFillCircle`](#class_graphics_system_1a2aa183f8205d6bd28529fbc67bbcc07a)`(`[`Vector`](#class_vector)` & center,float radius,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` | 
`public void `[`DrawFillRectangle`](#class_graphics_system_1a79fe041e1734d84c7d02087c95be86ed)`(`[`Vector`](#class_vector)` & position,int width,int height,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` | 
`public void `[`DrawFillRectangle`](#class_graphics_system_1ae283eb504aeba4d32687c4e421afd896)`(SDL_Rect * source,int width,int height,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` | 

## Members

#### `public void `[`Draw`](#class_graphics_system_1a73b14b17f98c7523e93d9b84b1d4ed2e)`(`[`Image`](#class_image)` * img,`[`Vector`](#class_vector)` * position,std::pair< int, int > sizes)` {#class_graphics_system_1a73b14b17f98c7523e93d9b84b1d4ed2e}

#### `public void `[`DrawFrame`](#class_graphics_system_1ab7ea153bf0efefd6fc99fbc1dc7a23d1)`(`[`Image`](#class_image)` * img,`[`Frame`](#class_frame)` * frame,`[`Vector`](#class_vector)` * position,int destw,int desth)` {#class_graphics_system_1ab7ea153bf0efefd6fc99fbc1dc7a23d1}

#### `public void `[`DrawText`](#class_graphics_system_1a294dd6915e6407923778e1c2c7120cfa)`(SDL_Texture * texture,SDL_Rect * destRect)` {#class_graphics_system_1a294dd6915e6407923778e1c2c7120cfa}

#### `public void `[`DrawPoint`](#class_graphics_system_1a1a306e9ce49c6d8df8e834c69dd8c252)`(`[`Vector`](#class_vector)` point)` {#class_graphics_system_1a1a306e9ce49c6d8df8e834c69dd8c252}

#### `public void `[`DrawCircle`](#class_graphics_system_1a2e460ca3f67c0a158ad6ebf5c83f1564)`(`[`Vector`](#class_vector)` & center,float radius,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` {#class_graphics_system_1a2e460ca3f67c0a158ad6ebf5c83f1564}

#### `public void `[`DrawFillCircle`](#class_graphics_system_1a2aa183f8205d6bd28529fbc67bbcc07a)`(`[`Vector`](#class_vector)` & center,float radius,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` {#class_graphics_system_1a2aa183f8205d6bd28529fbc67bbcc07a}

#### `public void `[`DrawFillRectangle`](#class_graphics_system_1a79fe041e1734d84c7d02087c95be86ed)`(`[`Vector`](#class_vector)` & position,int width,int height,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` {#class_graphics_system_1a79fe041e1734d84c7d02087c95be86ed}

#### `public void `[`DrawFillRectangle`](#class_graphics_system_1ae283eb504aeba4d32687c4e421afd896)`(SDL_Rect * source,int width,int height,Uint8 r,Uint8 g,Uint8 b,Uint8 a)` {#class_graphics_system_1ae283eb504aeba4d32687c4e421afd896}

# class `HitScript` {#class_hit_script}

```
class HitScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`hit`](#class_hit_script_1afa9a926d2cf974b73a5210176bbe2a6c) | 
`public int `[`hitLevel`](#class_hit_script_1a1651737bc6a013243f32ab52e7ca9bfc) | 
`public  `[`HitScript`](#class_hit_script_1a066436e2d26b1939f93a68f8793d42b2)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_hit_script_1a7e05a6e99da9d225e8024bb0e4670ed0)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_hit_script_1a5dc70ba792e58bc294a99d5e2af9d80d)`()` | 
`public virtual void `[`Start`](#class_hit_script_1a077fc50db9942d1b18bb7f60e0045d8e)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_hit_script_1a20fa60449032aa6091b77e3b71b7d762)`()` | 

## Members

#### `public bool `[`hit`](#class_hit_script_1afa9a926d2cf974b73a5210176bbe2a6c) {#class_hit_script_1afa9a926d2cf974b73a5210176bbe2a6c}

#### `public int `[`hitLevel`](#class_hit_script_1a1651737bc6a013243f32ab52e7ca9bfc) {#class_hit_script_1a1651737bc6a013243f32ab52e7ca9bfc}

#### `public  `[`HitScript`](#class_hit_script_1a066436e2d26b1939f93a68f8793d42b2)`(`[`GameObject`](#class_game_object)` * owner)` {#class_hit_script_1a066436e2d26b1939f93a68f8793d42b2}

#### `public inline virtual std::string `[`GetComponentName`](#class_hit_script_1a7e05a6e99da9d225e8024bb0e4670ed0)`()` {#class_hit_script_1a7e05a6e99da9d225e8024bb0e4670ed0}

#### `public virtual void `[`FixedComponentUpdate`](#class_hit_script_1a5dc70ba792e58bc294a99d5e2af9d80d)`()` {#class_hit_script_1a5dc70ba792e58bc294a99d5e2af9d80d}

#### `public virtual void `[`Start`](#class_hit_script_1a077fc50db9942d1b18bb7f60e0045d8e)`()` {#class_hit_script_1a077fc50db9942d1b18bb7f60e0045d8e}

#### `protected virtual void `[`ComponentUpdate`](#class_hit_script_1a20fa60449032aa6091b77e3b71b7d762)`()` {#class_hit_script_1a20fa60449032aa6091b77e3b71b7d762}

# class `Image` {#class_image}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`width`](#class_image_1ab8d12f635013c04159cd4d3d972bac88) | 
`public int `[`height`](#class_image_1a51df43db420c9c0b57536cb2dd36de5c) | 
`public int `[`x`](#class_image_1a7f8f4530212c93856e611030e46c82af) | 
`public int `[`y`](#class_image_1a9b03b7d8dd6f69cb5a444bdd0edd786e) | 
`public  `[`Image`](#class_image_1a58edd1c45b4faeb5f789b0d036d02313)`()` | Simple constructor of the [Image](#class_image) class.
`public  `[`Image`](#class_image_1a3f54f08c96cbc96c5020dc21060c2871)`(std::string path,int _x,int _y,int _width,int _height)` | Constructor of the [Image](#class_image) class that loads the image.
`public void `[`LoadImage`](#class_image_1adef758e17b544e114baf7c6b7aa11cad)`(std::string path,int _x,int _y,int width,int height)` | Load a image in the game.
`public SDL_Texture * `[`GetTexture`](#class_image_1a9b56f96b3fe873f2b4d552c3330528b0)`()` | #brief Getter for m_texture.
`public SDL_Rect * `[`GetRect`](#class_image_1a6cce3cf6726d0437657ffd211dcd9ef6)`()` | Getter for m_rectangle.
`public inline double `[`GetRotationAngle`](#class_image_1aff96b65fe38f7bbc0cba6eeb8c6872a6)`()` | 
`public inline SDL_Point * `[`GetSDLPivot`](#class_image_1ab0505e3291cec1f0cdcbe173881261e7)`()` | 
`public inline `[`Vector`](#class_vector)` * `[`GetPivot`](#class_image_1a2846fdeb35c83d6a37cfcd066c74262e)`()` | 
`public inline SDL_RendererFlip `[`GetSDLFlip`](#class_image_1a9d03110c3f281b40269dffb5e98fddd7)`()` | 
`public inline void `[`Rotate`](#class_image_1a8c9b1c5e8df22945ecf91c7f256398e3)`(double angles)` | 
`public void `[`SetPivot`](#class_image_1a241da0df46ea91d9ce1cb9fd3f32691d)`(int _x,int _y)` | 
`public void `[`Flip`](#class_image_1a4d381b7f04e1e1264b02d82fc2267bb1)`(bool horizontal,bool vertical)` | Flip a image horizontally and/or vertically.

## Members

#### `public int `[`width`](#class_image_1ab8d12f635013c04159cd4d3d972bac88) {#class_image_1ab8d12f635013c04159cd4d3d972bac88}

#### `public int `[`height`](#class_image_1a51df43db420c9c0b57536cb2dd36de5c) {#class_image_1a51df43db420c9c0b57536cb2dd36de5c}

#### `public int `[`x`](#class_image_1a7f8f4530212c93856e611030e46c82af) {#class_image_1a7f8f4530212c93856e611030e46c82af}

#### `public int `[`y`](#class_image_1a9b03b7d8dd6f69cb5a444bdd0edd786e) {#class_image_1a9b03b7d8dd6f69cb5a444bdd0edd786e}

#### `public  `[`Image`](#class_image_1a58edd1c45b4faeb5f789b0d036d02313)`()` {#class_image_1a58edd1c45b4faeb5f789b0d036d02313}

Simple constructor of the [Image](#class_image) class.

#### `public  `[`Image`](#class_image_1a3f54f08c96cbc96c5020dc21060c2871)`(std::string path,int _x,int _y,int _width,int _height)` {#class_image_1a3f54f08c96cbc96c5020dc21060c2871}

Constructor of the [Image](#class_image) class that loads the image.

#### Parameters
* `path` 

* `_x` Horizontal coordinate of the image. 

* `_y` Vertical coordinate of the image. 

* `_width` Vertical size of the image. 

* `_height` Horizontal size of the image.

#### `public void `[`LoadImage`](#class_image_1adef758e17b544e114baf7c6b7aa11cad)`(std::string path,int _x,int _y,int width,int height)` {#class_image_1adef758e17b544e114baf7c6b7aa11cad}

Load a image in the game.

#### Parameters
* `path` 

* `_x` Horizontal coordinate of the image. 

* `_y` Vertical coordinate of the image. 

* `_width` Vertical size of the image. 

* `_height` Horizontal size of the image.

#### `public SDL_Texture * `[`GetTexture`](#class_image_1a9b56f96b3fe873f2b4d552c3330528b0)`()` {#class_image_1a9b56f96b3fe873f2b4d552c3330528b0}

#brief Getter for m_texture.

#### `public SDL_Rect * `[`GetRect`](#class_image_1a6cce3cf6726d0437657ffd211dcd9ef6)`()` {#class_image_1a6cce3cf6726d0437657ffd211dcd9ef6}

Getter for m_rectangle.

#### `public inline double `[`GetRotationAngle`](#class_image_1aff96b65fe38f7bbc0cba6eeb8c6872a6)`()` {#class_image_1aff96b65fe38f7bbc0cba6eeb8c6872a6}

#### `public inline SDL_Point * `[`GetSDLPivot`](#class_image_1ab0505e3291cec1f0cdcbe173881261e7)`()` {#class_image_1ab0505e3291cec1f0cdcbe173881261e7}

#### `public inline `[`Vector`](#class_vector)` * `[`GetPivot`](#class_image_1a2846fdeb35c83d6a37cfcd066c74262e)`()` {#class_image_1a2846fdeb35c83d6a37cfcd066c74262e}

#### `public inline SDL_RendererFlip `[`GetSDLFlip`](#class_image_1a9d03110c3f281b40269dffb5e98fddd7)`()` {#class_image_1a9d03110c3f281b40269dffb5e98fddd7}

#### `public inline void `[`Rotate`](#class_image_1a8c9b1c5e8df22945ecf91c7f256398e3)`(double angles)` {#class_image_1a8c9b1c5e8df22945ecf91c7f256398e3}

#### `public void `[`SetPivot`](#class_image_1a241da0df46ea91d9ce1cb9fd3f32691d)`(int _x,int _y)` {#class_image_1a241da0df46ea91d9ce1cb9fd3f32691d}

#### `public void `[`Flip`](#class_image_1a4d381b7f04e1e1264b02d82fc2267bb1)`(bool horizontal,bool vertical)` {#class_image_1a4d381b7f04e1e1264b02d82fc2267bb1}

Flip a image horizontally and/or vertically.

#### Parameters
* `horizontal` Inform if the image must be flipped horizontally. 

* `vertical` Inform if the image must be flipped vertically.

# class `InputSystem` {#class_input_system}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`UpdateStates`](#class_input_system_1a7b496f1a52d4bcc5bd36b19a35b11183)`()` | Update the state of the input.
`public bool `[`GetKeyDown`](#class_input_system_1a9f54c048c6c17b5476616e76d13fb0ae)`(KeyboardInputGlobal key)` | Get the current state of a button down on a keyboard.
`public bool `[`GetKeyUp`](#class_input_system_1ad66f2ca99223174b0d92bb0b79371ad8)`(KeyboardInputGlobal key)` | Get the current state of a button up on a keyboard.
`public bool `[`GetKeyPressed`](#class_input_system_1a033865bd0335402f227dd48035becd3e)`(KeyboardInputGlobal key)` | Get the current state of a pressed button up on a keyboard.
`public bool `[`GetMouseButtonDown`](#class_input_system_1a28a4cea60d129132992d2a3e83398a89)`(MouseInputGlobal button)` | Get the current state of a mouse pressed button, and returns the current button status pressed down.
`public bool `[`GetMouseButtonUp`](#class_input_system_1a3248e2163182e6d221bd138c892e3fb8)`(MouseInputGlobal button)` | Get the current state of a mouse pressed button, and returns the current button status pressed up.
`public bool `[`GetMouseButtonPressed`](#class_input_system_1a8a72647a718cd86c8adfa6c6f5a75bd9)`(MouseInputGlobal button)` | Check if a mouse button was pressed.
`public std::pair< int, int > `[`GetMousePosition`](#class_input_system_1a3c8df93adcf5eb0264ddb195d2adae4e)`()` | Defines the mouse position.
`public `[`GameController`](#class_game_controller)` * `[`GetGameController`](#class_input_system_1ac97ac6101d4ad1890f2eac076b3808dd)`(int index)` | Defines the N'th game controller on the system.

## Members

#### `public void `[`UpdateStates`](#class_input_system_1a7b496f1a52d4bcc5bd36b19a35b11183)`()` {#class_input_system_1a7b496f1a52d4bcc5bd36b19a35b11183}

Update the state of the input.

#### `public bool `[`GetKeyDown`](#class_input_system_1a9f54c048c6c17b5476616e76d13fb0ae)`(KeyboardInputGlobal key)` {#class_input_system_1a9f54c048c6c17b5476616e76d13fb0ae}

Get the current state of a button down on a keyboard.

#### Parameters
* `key` - state of a button from the keyboard. 

#### Returns
bool.

#### `public bool `[`GetKeyUp`](#class_input_system_1ad66f2ca99223174b0d92bb0b79371ad8)`(KeyboardInputGlobal key)` {#class_input_system_1ad66f2ca99223174b0d92bb0b79371ad8}

Get the current state of a button up on a keyboard.

#### Parameters
* `key` - state of a button from the keyboard. 

#### Returns
bool.

#### `public bool `[`GetKeyPressed`](#class_input_system_1a033865bd0335402f227dd48035becd3e)`(KeyboardInputGlobal key)` {#class_input_system_1a033865bd0335402f227dd48035becd3e}

Get the current state of a pressed button up on a keyboard.

#### Parameters
* `key` - state of a button from the keyboard. 

#### Returns
bool.

#### `public bool `[`GetMouseButtonDown`](#class_input_system_1a28a4cea60d129132992d2a3e83398a89)`(MouseInputGlobal button)` {#class_input_system_1a28a4cea60d129132992d2a3e83398a89}

Get the current state of a mouse pressed button, and returns the current button status pressed down.

#### Parameters
* `button` - state of a button from the mouse. 

#### Returns
bool.

#### `public bool `[`GetMouseButtonUp`](#class_input_system_1a3248e2163182e6d221bd138c892e3fb8)`(MouseInputGlobal button)` {#class_input_system_1a3248e2163182e6d221bd138c892e3fb8}

Get the current state of a mouse pressed button, and returns the current button status pressed up.

#### Parameters
* `button` - state of a button from the mouse. 

#### Returns
bool.

#### `public bool `[`GetMouseButtonPressed`](#class_input_system_1a8a72647a718cd86c8adfa6c6f5a75bd9)`(MouseInputGlobal button)` {#class_input_system_1a8a72647a718cd86c8adfa6c6f5a75bd9}

Check if a mouse button was pressed.

#### Parameters
* `button` - state of a button from the mouse. 

#### Returns
bool.

#### `public std::pair< int, int > `[`GetMousePosition`](#class_input_system_1a3c8df93adcf5eb0264ddb195d2adae4e)`()` {#class_input_system_1a3c8df93adcf5eb0264ddb195d2adae4e}

Defines the mouse position.

#### Returns
position.

#### `public `[`GameController`](#class_game_controller)` * `[`GetGameController`](#class_input_system_1ac97ac6101d4ad1890f2eac076b3808dd)`(int index)` {#class_input_system_1ac97ac6101d4ad1890f2eac076b3808dd}

Defines the N'th game controller on the system.

#### Parameters
* `index` - the controller identifier. 

#### Returns
[GameController](#class_game_controller).

# class `LightScript` {#class_light_script}

```
class LightScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`LightScript`](#class_light_script_1a208c04005192b9512aa8b754b0098e95)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_light_script_1a9b15adc2c0422f9677fa64838ebcb177)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_light_script_1a57745450b6bf5b490bfaedd1d7cb6dba)`()` | that function fixs the components update of the light script. Check if there is a player and get his position x and y.
`public virtual void `[`Start`](#class_light_script_1a799b9a37f4059a5f8493332ecc05fa9d)`()` | that function starts the light script. Create the animation, position, the animator and the input.
`protected virtual void `[`ComponentUpdate`](#class_light_script_1a4d4c3f05368591c27b53c5b1ad27f5b6)`()` | that function updates the components of the light script. Create the player and get his instance, currante scene and object ("NakedMan")

## Members

#### `public  `[`LightScript`](#class_light_script_1a208c04005192b9512aa8b754b0098e95)`(`[`GameObject`](#class_game_object)` * owner)` {#class_light_script_1a208c04005192b9512aa8b754b0098e95}

#### `public inline virtual std::string `[`GetComponentName`](#class_light_script_1a9b15adc2c0422f9677fa64838ebcb177)`()` {#class_light_script_1a9b15adc2c0422f9677fa64838ebcb177}

#### `public virtual void `[`FixedComponentUpdate`](#class_light_script_1a57745450b6bf5b490bfaedd1d7cb6dba)`()` {#class_light_script_1a57745450b6bf5b490bfaedd1d7cb6dba}

that function fixs the components update of the light script. Check if there is a player and get his position x and y.

#### `public virtual void `[`Start`](#class_light_script_1a799b9a37f4059a5f8493332ecc05fa9d)`()` {#class_light_script_1a799b9a37f4059a5f8493332ecc05fa9d}

that function starts the light script. Create the animation, position, the animator and the input.

#### `protected virtual void `[`ComponentUpdate`](#class_light_script_1a4d4c3f05368591c27b53c5b1ad27f5b6)`()` {#class_light_script_1a4d4c3f05368591c27b53c5b1ad27f5b6}

that function updates the components of the light script. Create the player and get his instance, currante scene and object ("NakedMan")

# class `MainScene` {#class_main_scene}

```
class MainScene
  : public Scene
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`MainScene`](#class_main_scene_1ad0d02863b2e1eaf96d4d2f9277398afc)`()` | 
`public virtual void `[`OnActivation`](#class_main_scene_1ac39d8334e412be2da1a13d3fdd62a8bf)`()` | that function is for when the state is actived, and create the logo, playButton, QuitButton, the music and animation.
`public virtual void `[`OnDeactivation`](#class_main_scene_1aacf527d68e56578415474d54aca9a119)`()` | that function is for when the state is deactived and because of that, nothing is created.
`public virtual void `[`OnShown`](#class_main_scene_1aa5808013fab42f6c498c14d0b66fb701)`()` | that function is for when the state is on show and because of that, nothing is created.
`public virtual void `[`OnHidden`](#class_main_scene_1a21b2171f0782c0252aed3148daf7be6d)`()` | that function is for when the state is on hidden and because of that, nothing is created.

## Members

#### `public  `[`MainScene`](#class_main_scene_1ad0d02863b2e1eaf96d4d2f9277398afc)`()` {#class_main_scene_1ad0d02863b2e1eaf96d4d2f9277398afc}

#### `public virtual void `[`OnActivation`](#class_main_scene_1ac39d8334e412be2da1a13d3fdd62a8bf)`()` {#class_main_scene_1ac39d8334e412be2da1a13d3fdd62a8bf}

that function is for when the state is actived, and create the logo, playButton, QuitButton, the music and animation.

#### `public virtual void `[`OnDeactivation`](#class_main_scene_1aacf527d68e56578415474d54aca9a119)`()` {#class_main_scene_1aacf527d68e56578415474d54aca9a119}

that function is for when the state is deactived and because of that, nothing is created.

#### `public virtual void `[`OnShown`](#class_main_scene_1aa5808013fab42f6c498c14d0b66fb701)`()` {#class_main_scene_1aa5808013fab42f6c498c14d0b66fb701}

that function is for when the state is on show and because of that, nothing is created.

#### `public virtual void `[`OnHidden`](#class_main_scene_1a21b2171f0782c0252aed3148daf7be6d)`()` {#class_main_scene_1a21b2171f0782c0252aed3148daf7be6d}

that function is for when the state is on hidden and because of that, nothing is created.

# class `MapScript` {#class_map_script}

```
class MapScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Vector`](#class_vector)` `[`leftWalls`](#class_map_script_1a6219fd6c88fd7ff82772ed621062184a) | 
`public `[`Vector`](#class_vector)` `[`leftWallsOriginal`](#class_map_script_1a840d47ba1e284beabd43d484385c21d3) | 
`public int `[`leftWallsAmmount`](#class_map_script_1ab31d58bd04ea8382f802f7b19796560b) | 
`public `[`Vector`](#class_vector)` `[`rightWalls`](#class_map_script_1a00891bf1cd4dd7e517b8b7139c4091a6) | 
`public int `[`rightWallsAmmount`](#class_map_script_1af883ccf648baa0bdab3b3d38735f150b) | 
`public `[`Vector`](#class_vector)` `[`rightWallsOriginal`](#class_map_script_1a287000576849ef7ef8f975470f1ca8d3) | 
`public `[`Vector`](#class_vector)` `[`upWalls`](#class_map_script_1a980f836eeff6efaa9e98c1981a812f5e) | 
`public int `[`upWallsAmmount`](#class_map_script_1a16125d8b9a0bd3aac908b6873adee941) | 
`public `[`Vector`](#class_vector)` `[`upWallsOriginal`](#class_map_script_1af04e9fc9873ad6df5fc9be5658f13bae) | 
`public `[`Vector`](#class_vector)` `[`downWalls`](#class_map_script_1a31b9e5a6b331a0854f51c00b9e294176) | 
`public `[`Vector`](#class_vector)` `[`downWallsOriginal`](#class_map_script_1ac633f8e6abc2e379e7ffae90b79fee53) | 
`public int `[`downWallsAmmount`](#class_map_script_1a0e16cdf22ea54dd1da06e19a61d40262) | 
`public bool `[`activated`](#class_map_script_1a3ebd9e75f3bb4d52ccfe34b09a6ece49) | 
`public  `[`MapScript`](#class_map_script_1a6c2a3d563899db0cd56d77f83b7ad29e)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_map_script_1a370ffabf4e9bbc1b729bb3ea6b63282f)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_map_script_1a403a1b8de72e6d33de2333280d10cda3)`()` | 
`public virtual void `[`Start`](#class_map_script_1a78d41ba21a6d4ff66b8373e7a3531b66)`()` | 
`public int `[`DetectWallCollision`](#class_map_script_1a9b4d8c9b61edbd54128a3df4f0b1d4fb)`(`[`GameObject`](#class_game_object)` * object)` | 
`protected virtual void `[`ComponentUpdate`](#class_map_script_1aa7755ef968b0a42c13ca02fa81aff833)`()` | 

## Members

#### `public `[`Vector`](#class_vector)` `[`leftWalls`](#class_map_script_1a6219fd6c88fd7ff82772ed621062184a) {#class_map_script_1a6219fd6c88fd7ff82772ed621062184a}

#### `public `[`Vector`](#class_vector)` `[`leftWallsOriginal`](#class_map_script_1a840d47ba1e284beabd43d484385c21d3) {#class_map_script_1a840d47ba1e284beabd43d484385c21d3}

#### `public int `[`leftWallsAmmount`](#class_map_script_1ab31d58bd04ea8382f802f7b19796560b) {#class_map_script_1ab31d58bd04ea8382f802f7b19796560b}

#### `public `[`Vector`](#class_vector)` `[`rightWalls`](#class_map_script_1a00891bf1cd4dd7e517b8b7139c4091a6) {#class_map_script_1a00891bf1cd4dd7e517b8b7139c4091a6}

#### `public int `[`rightWallsAmmount`](#class_map_script_1af883ccf648baa0bdab3b3d38735f150b) {#class_map_script_1af883ccf648baa0bdab3b3d38735f150b}

#### `public `[`Vector`](#class_vector)` `[`rightWallsOriginal`](#class_map_script_1a287000576849ef7ef8f975470f1ca8d3) {#class_map_script_1a287000576849ef7ef8f975470f1ca8d3}

#### `public `[`Vector`](#class_vector)` `[`upWalls`](#class_map_script_1a980f836eeff6efaa9e98c1981a812f5e) {#class_map_script_1a980f836eeff6efaa9e98c1981a812f5e}

#### `public int `[`upWallsAmmount`](#class_map_script_1a16125d8b9a0bd3aac908b6873adee941) {#class_map_script_1a16125d8b9a0bd3aac908b6873adee941}

#### `public `[`Vector`](#class_vector)` `[`upWallsOriginal`](#class_map_script_1af04e9fc9873ad6df5fc9be5658f13bae) {#class_map_script_1af04e9fc9873ad6df5fc9be5658f13bae}

#### `public `[`Vector`](#class_vector)` `[`downWalls`](#class_map_script_1a31b9e5a6b331a0854f51c00b9e294176) {#class_map_script_1a31b9e5a6b331a0854f51c00b9e294176}

#### `public `[`Vector`](#class_vector)` `[`downWallsOriginal`](#class_map_script_1ac633f8e6abc2e379e7ffae90b79fee53) {#class_map_script_1ac633f8e6abc2e379e7ffae90b79fee53}

#### `public int `[`downWallsAmmount`](#class_map_script_1a0e16cdf22ea54dd1da06e19a61d40262) {#class_map_script_1a0e16cdf22ea54dd1da06e19a61d40262}

#### `public bool `[`activated`](#class_map_script_1a3ebd9e75f3bb4d52ccfe34b09a6ece49) {#class_map_script_1a3ebd9e75f3bb4d52ccfe34b09a6ece49}

#### `public  `[`MapScript`](#class_map_script_1a6c2a3d563899db0cd56d77f83b7ad29e)`(`[`GameObject`](#class_game_object)` * owner)` {#class_map_script_1a6c2a3d563899db0cd56d77f83b7ad29e}

#### `public inline virtual std::string `[`GetComponentName`](#class_map_script_1a370ffabf4e9bbc1b729bb3ea6b63282f)`()` {#class_map_script_1a370ffabf4e9bbc1b729bb3ea6b63282f}

#### `public virtual void `[`FixedComponentUpdate`](#class_map_script_1a403a1b8de72e6d33de2333280d10cda3)`()` {#class_map_script_1a403a1b8de72e6d33de2333280d10cda3}

#### `public virtual void `[`Start`](#class_map_script_1a78d41ba21a6d4ff66b8373e7a3531b66)`()` {#class_map_script_1a78d41ba21a6d4ff66b8373e7a3531b66}

#### `public int `[`DetectWallCollision`](#class_map_script_1a9b4d8c9b61edbd54128a3df4f0b1d4fb)`(`[`GameObject`](#class_game_object)` * object)` {#class_map_script_1a9b4d8c9b61edbd54128a3df4f0b1d4fb}

#### `protected virtual void `[`ComponentUpdate`](#class_map_script_1aa7755ef968b0a42c13ca02fa81aff833)`()` {#class_map_script_1aa7755ef968b0a42c13ca02fa81aff833}

# class `Math` {#class_math}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `MenuAnimationScript` {#class_menu_animation_script}

```
class MenuAnimationScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`MenuAnimationScript`](#class_menu_animation_script_1a34e14eaa6c3c5debeac65f869377468d)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_menu_animation_script_1a70128afc633c7345f1067b2d4cdb3e2d)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_menu_animation_script_1a1386e0cbe7a7d9f66d9baa16f367d27f)`()` | that function fixs the components update of the menu animation.
`public virtual void `[`Start`](#class_menu_animation_script_1aebe24399dbacca8521b076ada84623e4)`()` | that function starts the menu animation. Create the animation, position and the animator.
`protected virtual void `[`ComponentUpdate`](#class_menu_animation_script_1a0d5e6400a0e819e6345ffd0329060af8)`()` | that function updates the components of the menu animation.

## Members

#### `public  `[`MenuAnimationScript`](#class_menu_animation_script_1a34e14eaa6c3c5debeac65f869377468d)`(`[`GameObject`](#class_game_object)` * owner)` {#class_menu_animation_script_1a34e14eaa6c3c5debeac65f869377468d}

#### `public inline virtual std::string `[`GetComponentName`](#class_menu_animation_script_1a70128afc633c7345f1067b2d4cdb3e2d)`()` {#class_menu_animation_script_1a70128afc633c7345f1067b2d4cdb3e2d}

#### `public virtual void `[`FixedComponentUpdate`](#class_menu_animation_script_1a1386e0cbe7a7d9f66d9baa16f367d27f)`()` {#class_menu_animation_script_1a1386e0cbe7a7d9f66d9baa16f367d27f}

that function fixs the components update of the menu animation.

#### `public virtual void `[`Start`](#class_menu_animation_script_1aebe24399dbacca8521b076ada84623e4)`()` {#class_menu_animation_script_1aebe24399dbacca8521b076ada84623e4}

that function starts the menu animation. Create the animation, position and the animator.

#### `protected virtual void `[`ComponentUpdate`](#class_menu_animation_script_1a0d5e6400a0e819e6345ffd0329060af8)`()` {#class_menu_animation_script_1a0d5e6400a0e819e6345ffd0329060af8}

that function updates the components of the menu animation.

# class `MenuController` {#class_menu_controller}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`SelectGamemode`](#class_menu_controller_1a139a145e21578b51b69d1b5356a7330e)`(char gamemode)` | Defines the char entered as the selected game mode.
`public char `[`GetGamemode`](#class_menu_controller_1a318db2d72e29e1006c67ae9a4dc390c6)`()` | Gets the selected game mode.

## Members

#### `public void `[`SelectGamemode`](#class_menu_controller_1a139a145e21578b51b69d1b5356a7330e)`(char gamemode)` {#class_menu_controller_1a139a145e21578b51b69d1b5356a7330e}

Defines the char entered as the selected game mode.

#### Parameters
* `gamemode` - a char that define the selected game mode.

#### `public char `[`GetGamemode`](#class_menu_controller_1a318db2d72e29e1006c67ae9a4dc390c6)`()` {#class_menu_controller_1a318db2d72e29e1006c67ae9a4dc390c6}

Gets the selected game mode.

#### Returns
char

# class `MissileButtonScript` {#class_missile_button_script}

```
class MissileButtonScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`MissileButtonScript`](#class_missile_button_script_1ab55b375ba20d4d2d3c60749f4f66b3d6)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public virtual void `[`Start`](#class_missile_button_script_1afe7a0ee91b5d5fbcb702bed4a3066df4)`()` | 
`public virtual void `[`ComponentUpdate`](#class_missile_button_script_1a0f00f7af65bcfbf28433534da7e8d3f8)`()` | 
`public inline virtual string `[`GetComponentName`](#class_missile_button_script_1ac3a4e690e86c8e444f9427ffda805446)`()` | 

## Members

#### `public  `[`MissileButtonScript`](#class_missile_button_script_1ab55b375ba20d4d2d3c60749f4f66b3d6)`(`[`GameObject`](#class_game_object)` * owner)` {#class_missile_button_script_1ab55b375ba20d4d2d3c60749f4f66b3d6}

#### `public virtual void `[`Start`](#class_missile_button_script_1afe7a0ee91b5d5fbcb702bed4a3066df4)`()` {#class_missile_button_script_1afe7a0ee91b5d5fbcb702bed4a3066df4}

#### `public virtual void `[`ComponentUpdate`](#class_missile_button_script_1a0f00f7af65bcfbf28433534da7e8d3f8)`()` {#class_missile_button_script_1a0f00f7af65bcfbf28433534da7e8d3f8}

#### `public inline virtual string `[`GetComponentName`](#class_missile_button_script_1ac3a4e690e86c8e444f9427ffda805446)`()` {#class_missile_button_script_1ac3a4e690e86c8e444f9427ffda805446}

# class `NakedManScript` {#class_naked_man_script}

```
class NakedManScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`lockplayerMovements`](#class_naked_man_script_1a833a591dba5896b60bbd79b7bae0a040) | 
`public bool `[`gameControllerActivated`](#class_naked_man_script_1aa72c8eace4ab412374e48531b2750016) | 
`public bool `[`activated`](#class_naked_man_script_1a9e0b70659e7fe3bbb9bb0b40dee75298) | 
`public int `[`bulletNumber`](#class_naked_man_script_1a6b7cfefe59e3290ffd6a6a69f6edb386) | 
`public int `[`life`](#class_naked_man_script_1a2b59bda3000236e8979091d4f9d92cd9) | 
`public float `[`gameControllerAngle`](#class_naked_man_script_1af2b9667a7f350fb4fc83554398171612) | 
`public  `[`NakedManScript`](#class_naked_man_script_1a8301fd4b90a33679b4ab738deb4bc3b0)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_naked_man_script_1aeb03119c9d9847ed1afdb5181ff26412)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_naked_man_script_1ab48b4313add6d3f4212799fda83d8395)`()` | 
`public virtual void `[`Start`](#class_naked_man_script_1a35edb2ef1d7438cec5ff65b0bdb5cb86)`()` | 
`public inline char `[`GetMovement`](#class_naked_man_script_1ad5ac907ec8b54e592bdefca1a116878b)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_naked_man_script_1acb3c0fd47632eb8b4c31b4d7bdbc07b4)`()` | 

## Members

#### `public bool `[`lockplayerMovements`](#class_naked_man_script_1a833a591dba5896b60bbd79b7bae0a040) {#class_naked_man_script_1a833a591dba5896b60bbd79b7bae0a040}

#### `public bool `[`gameControllerActivated`](#class_naked_man_script_1aa72c8eace4ab412374e48531b2750016) {#class_naked_man_script_1aa72c8eace4ab412374e48531b2750016}

#### `public bool `[`activated`](#class_naked_man_script_1a9e0b70659e7fe3bbb9bb0b40dee75298) {#class_naked_man_script_1a9e0b70659e7fe3bbb9bb0b40dee75298}

#### `public int `[`bulletNumber`](#class_naked_man_script_1a6b7cfefe59e3290ffd6a6a69f6edb386) {#class_naked_man_script_1a6b7cfefe59e3290ffd6a6a69f6edb386}

#### `public int `[`life`](#class_naked_man_script_1a2b59bda3000236e8979091d4f9d92cd9) {#class_naked_man_script_1a2b59bda3000236e8979091d4f9d92cd9}

#### `public float `[`gameControllerAngle`](#class_naked_man_script_1af2b9667a7f350fb4fc83554398171612) {#class_naked_man_script_1af2b9667a7f350fb4fc83554398171612}

#### `public  `[`NakedManScript`](#class_naked_man_script_1a8301fd4b90a33679b4ab738deb4bc3b0)`(`[`GameObject`](#class_game_object)` * owner)` {#class_naked_man_script_1a8301fd4b90a33679b4ab738deb4bc3b0}

#### `public inline virtual std::string `[`GetComponentName`](#class_naked_man_script_1aeb03119c9d9847ed1afdb5181ff26412)`()` {#class_naked_man_script_1aeb03119c9d9847ed1afdb5181ff26412}

#### `public virtual void `[`FixedComponentUpdate`](#class_naked_man_script_1ab48b4313add6d3f4212799fda83d8395)`()` {#class_naked_man_script_1ab48b4313add6d3f4212799fda83d8395}

#### `public virtual void `[`Start`](#class_naked_man_script_1a35edb2ef1d7438cec5ff65b0bdb5cb86)`()` {#class_naked_man_script_1a35edb2ef1d7438cec5ff65b0bdb5cb86}

#### `public inline char `[`GetMovement`](#class_naked_man_script_1ad5ac907ec8b54e592bdefca1a116878b)`()` {#class_naked_man_script_1ad5ac907ec8b54e592bdefca1a116878b}

#### `protected virtual void `[`ComponentUpdate`](#class_naked_man_script_1acb3c0fd47632eb8b4c31b4d7bdbc07b4)`()` {#class_naked_man_script_1acb3c0fd47632eb8b4c31b4d7bdbc07b4}

# class `PlayButtonScript` {#class_play_button_script}

```
class PlayButtonScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`PlayButtonScript`](#class_play_button_script_1a05279b4d612e5756f651f1997ad2a66e)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual string `[`GetComponentName`](#class_play_button_script_1a20002e413d8056dedb34d81b83536da4)`()` | 
`public virtual void `[`ComponentUpdate`](#class_play_button_script_1ad0e415e49b06b1097d319dc878047264)`()` | 
`public virtual void `[`Start`](#class_play_button_script_1ac9a55c1fb3fbbb36a5b8bd3113b17988)`()` | 

## Members

#### `public  `[`PlayButtonScript`](#class_play_button_script_1a05279b4d612e5756f651f1997ad2a66e)`(`[`GameObject`](#class_game_object)` * owner)` {#class_play_button_script_1a05279b4d612e5756f651f1997ad2a66e}

#### `public inline virtual string `[`GetComponentName`](#class_play_button_script_1a20002e413d8056dedb34d81b83536da4)`()` {#class_play_button_script_1a20002e413d8056dedb34d81b83536da4}

#### `public virtual void `[`ComponentUpdate`](#class_play_button_script_1ad0e415e49b06b1097d319dc878047264)`()` {#class_play_button_script_1ad0e415e49b06b1097d319dc878047264}

#### `public virtual void `[`Start`](#class_play_button_script_1ac9a55c1fb3fbbb36a5b8bd3113b17988)`()` {#class_play_button_script_1ac9a55c1fb3fbbb36a5b8bd3113b17988}

# class `PlayerAttackScript` {#class_player_attack_script}

```
class PlayerAttackScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`PlayerAttackScript`](#class_player_attack_script_1a93d10b1d784bc023d976be7368052681)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_player_attack_script_1af0c306d8726b6005434d498f957f0f6e)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_player_attack_script_1aca6d72e1c4d11ddcc045b48fc6e97da3)`()` | that function fix the components update, using the game collision check, to check the bullet speed.
`public virtual void `[`Start`](#class_player_attack_script_1a0a31bfc55e2532d86b016cafac392f21)`()` | that function starts the player attack, create animations and get the component, scene and the [GameObject](#class_game_object) to starts.
`public void `[`SetShoot`](#class_player_attack_script_1a930a9890adbbd608147ea32b870ccc08)`(bool shoot)` | that function set the shoots for the player of the game.
`public void `[`GameCollisionCheck`](#class_player_attack_script_1a1d647436d437cde94167d5066fc84a9c)`()` | that function check the collision physics of the game. They get the collisions, like the bullet, and check the velocity for exemple.
`protected virtual void `[`ComponentUpdate`](#class_player_attack_script_1ac8b843e49cedecb85e91f92459d97b9f)`()` | that function update the components of the "NakedMan" (the player of the game).

## Members

#### `public  `[`PlayerAttackScript`](#class_player_attack_script_1a93d10b1d784bc023d976be7368052681)`(`[`GameObject`](#class_game_object)` * owner)` {#class_player_attack_script_1a93d10b1d784bc023d976be7368052681}

#### `public inline virtual std::string `[`GetComponentName`](#class_player_attack_script_1af0c306d8726b6005434d498f957f0f6e)`()` {#class_player_attack_script_1af0c306d8726b6005434d498f957f0f6e}

#### `public virtual void `[`FixedComponentUpdate`](#class_player_attack_script_1aca6d72e1c4d11ddcc045b48fc6e97da3)`()` {#class_player_attack_script_1aca6d72e1c4d11ddcc045b48fc6e97da3}

that function fix the components update, using the game collision check, to check the bullet speed.

#### `public virtual void `[`Start`](#class_player_attack_script_1a0a31bfc55e2532d86b016cafac392f21)`()` {#class_player_attack_script_1a0a31bfc55e2532d86b016cafac392f21}

that function starts the player attack, create animations and get the component, scene and the [GameObject](#class_game_object) to starts.

#### `public void `[`SetShoot`](#class_player_attack_script_1a930a9890adbbd608147ea32b870ccc08)`(bool shoot)` {#class_player_attack_script_1a930a9890adbbd608147ea32b870ccc08}

that function set the shoots for the player of the game.

#### Parameters
* `When` shoot is false, there are no shoots or bullets, and is the opposite when shoot is true.

#### `public void `[`GameCollisionCheck`](#class_player_attack_script_1a1d647436d437cde94167d5066fc84a9c)`()` {#class_player_attack_script_1a1d647436d437cde94167d5066fc84a9c}

that function check the collision physics of the game. They get the collisions, like the bullet, and check the velocity for exemple.

#### `protected virtual void `[`ComponentUpdate`](#class_player_attack_script_1ac8b843e49cedecb85e91f92459d97b9f)`()` {#class_player_attack_script_1ac8b843e49cedecb85e91f92459d97b9f}

that function update the components of the "NakedMan" (the player of the game).

# class `PlayerScript` {#class_player_script}

```
class PlayerScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`PlayerScript`](#class_player_script_1a5e736d327045f88513b61c3513279694)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual string `[`GetComponentName`](#class_player_script_1ab8667cc44262e08a85e181a38f25f44e)`()` | 
`public virtual void `[`ComponentUpdate`](#class_player_script_1a5d206fb9919b4d9ffe830f4a3808cc17)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_player_script_1a1ed6d542a1db82f871aad427a923c913)`()` | 

## Members

#### `public  `[`PlayerScript`](#class_player_script_1a5e736d327045f88513b61c3513279694)`(`[`GameObject`](#class_game_object)` * owner)` {#class_player_script_1a5e736d327045f88513b61c3513279694}

#### `public inline virtual string `[`GetComponentName`](#class_player_script_1ab8667cc44262e08a85e181a38f25f44e)`()` {#class_player_script_1ab8667cc44262e08a85e181a38f25f44e}

#### `public virtual void `[`ComponentUpdate`](#class_player_script_1a5d206fb9919b4d9ffe830f4a3808cc17)`()` {#class_player_script_1a5d206fb9919b4d9ffe830f4a3808cc17}

#### `public virtual void `[`FixedComponentUpdate`](#class_player_script_1a1ed6d542a1db82f871aad427a923c913)`()` {#class_player_script_1a1ed6d542a1db82f871aad427a923c913}

# class `PreMenuScene` {#class_pre_menu_scene}

```
class PreMenuScene
  : public Scene
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`OnActivation`](#class_pre_menu_scene_1a0083fb4c83de01951ba2629395187d4a)`()` | Tells what happens when the [PreMenuScene](#class_pre_menu_scene) is activated.
`public virtual void `[`OnDeactivation`](#class_pre_menu_scene_1a8c917364ea7320b617137cd03b143c2f)`()` | 
`public virtual void `[`OnShown`](#class_pre_menu_scene_1afbb690280f8c8a6534ea507aafd7a59e)`()` | 
`public virtual void `[`OnHidden`](#class_pre_menu_scene_1a175237289ec020253014898f386b2dee)`()` | 

## Members

#### `public virtual void `[`OnActivation`](#class_pre_menu_scene_1a0083fb4c83de01951ba2629395187d4a)`()` {#class_pre_menu_scene_1a0083fb4c83de01951ba2629395187d4a}

Tells what happens when the [PreMenuScene](#class_pre_menu_scene) is activated.

#### `public virtual void `[`OnDeactivation`](#class_pre_menu_scene_1a8c917364ea7320b617137cd03b143c2f)`()` {#class_pre_menu_scene_1a8c917364ea7320b617137cd03b143c2f}

#### `public virtual void `[`OnShown`](#class_pre_menu_scene_1afbb690280f8c8a6534ea507aafd7a59e)`()` {#class_pre_menu_scene_1afbb690280f8c8a6534ea507aafd7a59e}

#### `public virtual void `[`OnHidden`](#class_pre_menu_scene_1a175237289ec020253014898f386b2dee)`()` {#class_pre_menu_scene_1a175237289ec020253014898f386b2dee}

# class `QuitButtonScript` {#class_quit_button_script}

```
class QuitButtonScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`QuitButtonScript`](#class_quit_button_script_1a63396ebd7d41eef6957d75757530e517)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual string `[`GetComponentName`](#class_quit_button_script_1a1f28f1c54e82decf0e4be4372ddb4692)`()` | 
`public virtual void `[`ComponentUpdate`](#class_quit_button_script_1a8bc49d644b1926f62812bab079527d7a)`()` | 
`public virtual void `[`Start`](#class_quit_button_script_1ae74ae320fe9264056ef4b10c7ca93d42)`()` | 

## Members

#### `public  `[`QuitButtonScript`](#class_quit_button_script_1a63396ebd7d41eef6957d75757530e517)`(`[`GameObject`](#class_game_object)` * owner)` {#class_quit_button_script_1a63396ebd7d41eef6957d75757530e517}

#### `public inline virtual string `[`GetComponentName`](#class_quit_button_script_1a1f28f1c54e82decf0e4be4372ddb4692)`()` {#class_quit_button_script_1a1f28f1c54e82decf0e4be4372ddb4692}

#### `public virtual void `[`ComponentUpdate`](#class_quit_button_script_1a8bc49d644b1926f62812bab079527d7a)`()` {#class_quit_button_script_1a8bc49d644b1926f62812bab079527d7a}

#### `public virtual void `[`Start`](#class_quit_button_script_1ae74ae320fe9264056ef4b10c7ca93d42)`()` {#class_quit_button_script_1ae74ae320fe9264056ef4b10c7ca93d42}

# class `RainScript` {#class_rain_script}

```
class RainScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`play`](#class_rain_script_1a7f70ea8fb2f8ae6e5dfca3fbc8715cc5) | 
`public  `[`RainScript`](#class_rain_script_1afbdf2188cab73a1f94d8e4d92620c147)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the class [RainScript](#class_rain_script).
`public inline virtual std::string `[`GetComponentName`](#class_rain_script_1a3db4a1a0f4b64059d20563c0476388de)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_rain_script_1adcd1cce9afc2560b51de0c929a72de3d)`()` | Sets the position of the owner as 0 on x and 0 on y.
`public virtual void `[`Start`](#class_rain_script_1afb57b3850e740ebcacc285086c60314b)`()` | Sets the [RainScript](#class_rain_script) first definitions.
`protected virtual void `[`ComponentUpdate`](#class_rain_script_1ac0ca71be0f13364ef6db8b9bd4feb89b)`()` | Updates the component's status/ changes during the game.

## Members

#### `public int `[`play`](#class_rain_script_1a7f70ea8fb2f8ae6e5dfca3fbc8715cc5) {#class_rain_script_1a7f70ea8fb2f8ae6e5dfca3fbc8715cc5}

#### `public  `[`RainScript`](#class_rain_script_1afbdf2188cab73a1f94d8e4d92620c147)`(`[`GameObject`](#class_game_object)` * owner)` {#class_rain_script_1afbdf2188cab73a1f94d8e4d92620c147}

Constructor for the class [RainScript](#class_rain_script).

#### `public inline virtual std::string `[`GetComponentName`](#class_rain_script_1a3db4a1a0f4b64059d20563c0476388de)`()` {#class_rain_script_1a3db4a1a0f4b64059d20563c0476388de}

#### `public virtual void `[`FixedComponentUpdate`](#class_rain_script_1adcd1cce9afc2560b51de0c929a72de3d)`()` {#class_rain_script_1adcd1cce9afc2560b51de0c929a72de3d}

Sets the position of the owner as 0 on x and 0 on y.

#### `public virtual void `[`Start`](#class_rain_script_1afb57b3850e740ebcacc285086c60314b)`()` {#class_rain_script_1afb57b3850e740ebcacc285086c60314b}

Sets the [RainScript](#class_rain_script) first definitions.

#### `protected virtual void `[`ComponentUpdate`](#class_rain_script_1ac0ca71be0f13364ef6db8b9bd4feb89b)`()` {#class_rain_script_1ac0ca71be0f13364ef6db8b9bd4feb89b}

Updates the component's status/ changes during the game.

# class `RectangleCollider` {#class_rectangle_collider}

```
class RectangleCollider
  : public Collider
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`GameObject`](#class_game_object)` * `[`m_owner`](#class_rectangle_collider_1ac3c6c1d40997e85ee51edeb0ce20a609) | 
`public  `[`RectangleCollider`](#class_rectangle_collider_1a5541d0ca6b7b0e4b5480686c74b96690)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` offset,float width,float height,int layer)` | Initializes [RectangleCollider](#class_rectangle_collider) instance.
`public virtual void `[`FixedComponentUpdate`](#class_rectangle_collider_1aa70abe336576a70912ba27df5e74a26d)`()` | Updates the position x, y, height and width of a component.
`public inline `[`Vector`](#class_vector)` `[`GetRectanglePoint`](#class_rectangle_collider_1ad1ea53373ec0d89ffab5188c479f366b)`()` | 
`public inline float `[`GetWidth`](#class_rectangle_collider_1a1a55210975a0e74482b026259fe774d8)`()` | 
`public inline float `[`GetHeight`](#class_rectangle_collider_1ae27da7ace4d74f6c6c4375c747484b35)`()` | 
`public inline virtual string `[`GetComponentName`](#class_rectangle_collider_1aca4bc075e3c45e1a3faaa9fc6fe4e372)`()` | 

## Members

#### `public `[`GameObject`](#class_game_object)` * `[`m_owner`](#class_rectangle_collider_1ac3c6c1d40997e85ee51edeb0ce20a609) {#class_rectangle_collider_1ac3c6c1d40997e85ee51edeb0ce20a609}

#### `public  `[`RectangleCollider`](#class_rectangle_collider_1a5541d0ca6b7b0e4b5480686c74b96690)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` offset,float width,float height,int layer)` {#class_rectangle_collider_1a5541d0ca6b7b0e4b5480686c74b96690}

Initializes [RectangleCollider](#class_rectangle_collider) instance.

#### Parameters
* `[GameObject](#class_game_object)` *owner - owns the component. 

* `offset` - the position of x and y components. 

* `width` - the width of Gameobject. 

* `height` - the height of Gameobject. 

* `layer` - the Uint8 m_layer of Gameobject

#### `public virtual void `[`FixedComponentUpdate`](#class_rectangle_collider_1aa70abe336576a70912ba27df5e74a26d)`()` {#class_rectangle_collider_1aa70abe336576a70912ba27df5e74a26d}

Updates the position x, y, height and width of a component.

#### `public inline `[`Vector`](#class_vector)` `[`GetRectanglePoint`](#class_rectangle_collider_1ad1ea53373ec0d89ffab5188c479f366b)`()` {#class_rectangle_collider_1ad1ea53373ec0d89ffab5188c479f366b}

#### `public inline float `[`GetWidth`](#class_rectangle_collider_1a1a55210975a0e74482b026259fe774d8)`()` {#class_rectangle_collider_1a1a55210975a0e74482b026259fe774d8}

#### `public inline float `[`GetHeight`](#class_rectangle_collider_1ae27da7ace4d74f6c6c4375c747484b35)`()` {#class_rectangle_collider_1ae27da7ace4d74f6c6c4375c747484b35}

#### `public inline virtual string `[`GetComponentName`](#class_rectangle_collider_1aca4bc075e3c45e1a3faaa9fc6fe4e372)`()` {#class_rectangle_collider_1aca4bc075e3c45e1a3faaa9fc6fe4e372}

# class `RectangleRenderer` {#class_rectangle_renderer}

```
class RectangleRenderer
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`RectangleRenderer`](#class_rectangle_renderer_1acb6645d83d77a3c5b8888f1b7ed580f2)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` offset,int width,int height)` | 
`public void `[`SetColor`](#class_rectangle_renderer_1a06be37fc31ce7cbc47df1ed022157831)`(int red,int green,int blue,int alpha)` | 
`public inline virtual string `[`GetComponentName`](#class_rectangle_renderer_1ad0dda9df22df1dfc51960529ff8fc78b)`()` | 
`public virtual void `[`ComponentUpdate`](#class_rectangle_renderer_1aae051e72a9a679886988bc7bea91ce56)`()` | 
`public inline void `[`SetWidth`](#class_rectangle_renderer_1a4866f48024d92c2297ce195e45accaf2)`(int width)` | 
`public inline int `[`GetWidth`](#class_rectangle_renderer_1a687cba0ddde195c9dfdede23cb442f5c)`()` | 

## Members

#### `public  `[`RectangleRenderer`](#class_rectangle_renderer_1acb6645d83d77a3c5b8888f1b7ed580f2)`(`[`GameObject`](#class_game_object)` * owner,`[`Vector`](#class_vector)` offset,int width,int height)` {#class_rectangle_renderer_1acb6645d83d77a3c5b8888f1b7ed580f2}

#### `public void `[`SetColor`](#class_rectangle_renderer_1a06be37fc31ce7cbc47df1ed022157831)`(int red,int green,int blue,int alpha)` {#class_rectangle_renderer_1a06be37fc31ce7cbc47df1ed022157831}

#### `public inline virtual string `[`GetComponentName`](#class_rectangle_renderer_1ad0dda9df22df1dfc51960529ff8fc78b)`()` {#class_rectangle_renderer_1ad0dda9df22df1dfc51960529ff8fc78b}

#### `public virtual void `[`ComponentUpdate`](#class_rectangle_renderer_1aae051e72a9a679886988bc7bea91ce56)`()` {#class_rectangle_renderer_1aae051e72a9a679886988bc7bea91ce56}

#### `public inline void `[`SetWidth`](#class_rectangle_renderer_1a4866f48024d92c2297ce195e45accaf2)`(int width)` {#class_rectangle_renderer_1a4866f48024d92c2297ce195e45accaf2}

#### `public inline int `[`GetWidth`](#class_rectangle_renderer_1a687cba0ddde195c9dfdede23cb442f5c)`()` {#class_rectangle_renderer_1a687cba0ddde195c9dfdede23cb442f5c}

# class `Renderer` {#class_renderer}

```
class Renderer
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Renderer`](#class_renderer_1a1f049da7e5c9d570d98b02e3dd6244c8)`(`[`GameObject`](#class_game_object)` * owner,`[`Image`](#class_image)` * img)` | 
`public  `[`~Renderer`](#class_renderer_1afeee408862d5bd6255a6882d47e6d5cd)`()` | 
`public inline virtual std::string `[`GetComponentName`](#class_renderer_1a9eeff3c83a5bf49c6de8acf0a6422a76)`()` | 
`public inline `[`Image`](#class_image)` * `[`GetImage`](#class_renderer_1afd9dfa7fb68dd3377a96408d1531dbea)`()` | 
`public void `[`Rotate`](#class_renderer_1a69f540ec82fa8adec5dfec15a06b1306)`(double angles)` | 
`public void `[`RotateTowards`](#class_renderer_1a818d3daba7e9f3bab7f230299ad06c9b)`(`[`Vector`](#class_vector)` * point)` | 
`public virtual void `[`Start`](#class_renderer_1aaffa3ae0e74dfc8df36b85855fa6307c)`()` | 
`public inline void `[`SetActivationTrue`](#class_renderer_1a388a5be8aaa34667e74f65fa3eb5bf99)`()` | 
`public inline void `[`SetActivationFalse`](#class_renderer_1a68f7777e503bd2babf272bec2b581398)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_renderer_1aa8a1714bf7b222662c64b7ec239759f1)`()` | 

## Members

#### `public  `[`Renderer`](#class_renderer_1a1f049da7e5c9d570d98b02e3dd6244c8)`(`[`GameObject`](#class_game_object)` * owner,`[`Image`](#class_image)` * img)` {#class_renderer_1a1f049da7e5c9d570d98b02e3dd6244c8}

#### `public  `[`~Renderer`](#class_renderer_1afeee408862d5bd6255a6882d47e6d5cd)`()` {#class_renderer_1afeee408862d5bd6255a6882d47e6d5cd}

#### `public inline virtual std::string `[`GetComponentName`](#class_renderer_1a9eeff3c83a5bf49c6de8acf0a6422a76)`()` {#class_renderer_1a9eeff3c83a5bf49c6de8acf0a6422a76}

#### `public inline `[`Image`](#class_image)` * `[`GetImage`](#class_renderer_1afd9dfa7fb68dd3377a96408d1531dbea)`()` {#class_renderer_1afd9dfa7fb68dd3377a96408d1531dbea}

#### `public void `[`Rotate`](#class_renderer_1a69f540ec82fa8adec5dfec15a06b1306)`(double angles)` {#class_renderer_1a69f540ec82fa8adec5dfec15a06b1306}

#### `public void `[`RotateTowards`](#class_renderer_1a818d3daba7e9f3bab7f230299ad06c9b)`(`[`Vector`](#class_vector)` * point)` {#class_renderer_1a818d3daba7e9f3bab7f230299ad06c9b}

#### `public virtual void `[`Start`](#class_renderer_1aaffa3ae0e74dfc8df36b85855fa6307c)`()` {#class_renderer_1aaffa3ae0e74dfc8df36b85855fa6307c}

#### `public inline void `[`SetActivationTrue`](#class_renderer_1a388a5be8aaa34667e74f65fa3eb5bf99)`()` {#class_renderer_1a388a5be8aaa34667e74f65fa3eb5bf99}

#### `public inline void `[`SetActivationFalse`](#class_renderer_1a68f7777e503bd2babf272bec2b581398)`()` {#class_renderer_1a68f7777e503bd2babf272bec2b581398}

#### `protected virtual void `[`ComponentUpdate`](#class_renderer_1aa8a1714bf7b222662c64b7ec239759f1)`()` {#class_renderer_1aa8a1714bf7b222662c64b7ec239759f1}

# class `Rigidbody` {#class_rigidbody}

```
class Rigidbody
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Rigidbody`](#class_rigidbody_1ad4a0019b5d45a924eb941a8d2ec42a26)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_rigidbody_1a6008fe2f3a6ed4250bd534dc81bf5f26)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_rigidbody_1a88f55c8c3900b61782acae8f2334f038)`()` | 
`public inline void `[`SetGravityForce`](#class_rigidbody_1a38976f95f99c772139932852e820cc1c)`(int force)` | 

## Members

#### `public  `[`Rigidbody`](#class_rigidbody_1ad4a0019b5d45a924eb941a8d2ec42a26)`(`[`GameObject`](#class_game_object)` * owner)` {#class_rigidbody_1ad4a0019b5d45a924eb941a8d2ec42a26}

#### `public inline virtual std::string `[`GetComponentName`](#class_rigidbody_1a6008fe2f3a6ed4250bd534dc81bf5f26)`()` {#class_rigidbody_1a6008fe2f3a6ed4250bd534dc81bf5f26}

#### `public virtual void `[`FixedComponentUpdate`](#class_rigidbody_1a88f55c8c3900b61782acae8f2334f038)`()` {#class_rigidbody_1a88f55c8c3900b61782acae8f2334f038}

#### `public inline void `[`SetGravityForce`](#class_rigidbody_1a38976f95f99c772139932852e820cc1c)`(int force)` {#class_rigidbody_1a38976f95f99c772139932852e820cc1c}

# class `Scene` {#class_scene}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Scene`](#class_scene_1ad10176d75a9cc0da56626f682d083507)`()` | 
`public  `[`~Scene`](#class_scene_1a3b8cec2e32546713915f8c6303c951f1)`()` | 
`public virtual void `[`Start`](#class_scene_1a6984b11395fb686866832979b2b2dd99)`()` | That function is for starts the scene of the game.
`public virtual void `[`Update`](#class_scene_1aa4f004779cb384c42e98d02b76a8df89)`()` | That function is for update the scene of the game. Compare the game objects, the begin and end objects. Checks if is active and update it.
`public virtual void `[`FixedUpdate`](#class_scene_1a44a6029bfcd42b934f9b35a21908c175)`()` | That function is for fix the updates made before. Checks if gameObjects are active and fix the update.
`public virtual void `[`DrawUpdate`](#class_scene_1a28baf391280c402b5b55f5446c5d7b93)`()` | That function is for update the draws of the game. Compare the game objects, the begin and end objects. Checks if is active and update the draws.
`public virtual void `[`AddGameObject`](#class_scene_1a9b6bfc632a5d833cbdd8d6dbaabfd2c6)`(`[`GameObject`](#class_game_object)` * gameObject)` | that function is for add the gameobjects to the game
`public virtual void `[`AddGameObject`](#class_scene_1a1d6228058c8d37b9fd7f749d6173e4b6)`(std::vector< `[`GameObject`](#class_game_object)` *> gameObjects)` | 
`public virtual `[`GameObject`](#class_game_object)` * `[`GetGameObject`](#class_scene_1a9dfd01f85429164997cd0bd5ddc58bcd)`(std::string name)` | 
`public inline virtual std::vector< `[`GameObject`](#class_game_object)` * > `[`GetAllGameObjects`](#class_scene_1ad5f366e3136c4cb7e4432445de3728e3)`()` | 
`public virtual void `[`SetState`](#class_scene_1a3781ec9ffdcb2024906882a2322eb33b)`(SceneStates state)` | set the state of the scene. Check the states of the scene, if is activated, deactivated, hidden and shown and change the state according to the state.
`public inline virtual SceneStates `[`GetState`](#class_scene_1acfbde1ba339ce6714a3616e843eb6c2e)`()` | 
`public inline virtual void `[`SetName`](#class_scene_1a01e354ae6b3fe8bd5b6eb61e367e6c5f)`(std::string name)` | 
`public inline virtual std::string `[`GetName`](#class_scene_1ad44d334775350000ece405fe8dd54da3)`()` | 
`public virtual void `[`Activation`](#class_scene_1a79fcf088ae8f8cd0da98040f5ea0afa8)`()` | That function is for when the state is activated. So the [Scene](#class_scene) starts.
`public virtual void `[`Deactivation`](#class_scene_1a26cea180018fc1149bb11163e581ab02)`()` | That function is for when the state isn't activated.
`public virtual void `[`Shown`](#class_scene_1a7bf65864674312a1b496a14384f05ba4)`()` | That function is for when the state is shown.
`public virtual void `[`Hidden`](#class_scene_1a3e4ee67263b52bbfaf8db6a2c52b595c)`()` | That function is for when the state is shown.
`public inline virtual void `[`OnActivation`](#class_scene_1a71752a51d927bd1267d7877ca1c5fa6f)`()` | 
`public inline virtual void `[`OnDeactivation`](#class_scene_1ad74e3fd92a7fa9aff2621203653babb0)`()` | 
`public inline virtual void `[`OnShown`](#class_scene_1ab86b573a639a3e197f362f806409caa5)`()` | 
`public inline virtual void `[`OnHidden`](#class_scene_1a64cc599c6908f3369039d01d47dc9849)`()` | 

## Members

#### `public  `[`Scene`](#class_scene_1ad10176d75a9cc0da56626f682d083507)`()` {#class_scene_1ad10176d75a9cc0da56626f682d083507}

#### `public  `[`~Scene`](#class_scene_1a3b8cec2e32546713915f8c6303c951f1)`()` {#class_scene_1a3b8cec2e32546713915f8c6303c951f1}

#### `public virtual void `[`Start`](#class_scene_1a6984b11395fb686866832979b2b2dd99)`()` {#class_scene_1a6984b11395fb686866832979b2b2dd99}

That function is for starts the scene of the game.

#### `public virtual void `[`Update`](#class_scene_1aa4f004779cb384c42e98d02b76a8df89)`()` {#class_scene_1aa4f004779cb384c42e98d02b76a8df89}

That function is for update the scene of the game. Compare the game objects, the begin and end objects. Checks if is active and update it.

#### `public virtual void `[`FixedUpdate`](#class_scene_1a44a6029bfcd42b934f9b35a21908c175)`()` {#class_scene_1a44a6029bfcd42b934f9b35a21908c175}

That function is for fix the updates made before. Checks if gameObjects are active and fix the update.

#### `public virtual void `[`DrawUpdate`](#class_scene_1a28baf391280c402b5b55f5446c5d7b93)`()` {#class_scene_1a28baf391280c402b5b55f5446c5d7b93}

That function is for update the draws of the game. Compare the game objects, the begin and end objects. Checks if is active and update the draws.

#### `public virtual void `[`AddGameObject`](#class_scene_1a9b6bfc632a5d833cbdd8d6dbaabfd2c6)`(`[`GameObject`](#class_game_object)` * gameObject)` {#class_scene_1a9b6bfc632a5d833cbdd8d6dbaabfd2c6}

that function is for add the gameobjects to the game

#### Parameters
* `[GameObject](#class_game_object)` pointer that points to the current gameobject

#### `public virtual void `[`AddGameObject`](#class_scene_1a1d6228058c8d37b9fd7f749d6173e4b6)`(std::vector< `[`GameObject`](#class_game_object)` *> gameObjects)` {#class_scene_1a1d6228058c8d37b9fd7f749d6173e4b6}

#### `public virtual `[`GameObject`](#class_game_object)` * `[`GetGameObject`](#class_scene_1a9dfd01f85429164997cd0bd5ddc58bcd)`(std::string name)` {#class_scene_1a9dfd01f85429164997cd0bd5ddc58bcd}

#### `public inline virtual std::vector< `[`GameObject`](#class_game_object)` * > `[`GetAllGameObjects`](#class_scene_1ad5f366e3136c4cb7e4432445de3728e3)`()` {#class_scene_1ad5f366e3136c4cb7e4432445de3728e3}

#### `public virtual void `[`SetState`](#class_scene_1a3781ec9ffdcb2024906882a2322eb33b)`(SceneStates state)` {#class_scene_1a3781ec9ffdcb2024906882a2322eb33b}

set the state of the scene. Check the states of the scene, if is activated, deactivated, hidden and shown and change the state according to the state.

#### Parameters
* `state` = is the state of the scene.

#### `public inline virtual SceneStates `[`GetState`](#class_scene_1acfbde1ba339ce6714a3616e843eb6c2e)`()` {#class_scene_1acfbde1ba339ce6714a3616e843eb6c2e}

#### `public inline virtual void `[`SetName`](#class_scene_1a01e354ae6b3fe8bd5b6eb61e367e6c5f)`(std::string name)` {#class_scene_1a01e354ae6b3fe8bd5b6eb61e367e6c5f}

#### `public inline virtual std::string `[`GetName`](#class_scene_1ad44d334775350000ece405fe8dd54da3)`()` {#class_scene_1ad44d334775350000ece405fe8dd54da3}

#### `public virtual void `[`Activation`](#class_scene_1a79fcf088ae8f8cd0da98040f5ea0afa8)`()` {#class_scene_1a79fcf088ae8f8cd0da98040f5ea0afa8}

That function is for when the state is activated. So the [Scene](#class_scene) starts.

#### `public virtual void `[`Deactivation`](#class_scene_1a26cea180018fc1149bb11163e581ab02)`()` {#class_scene_1a26cea180018fc1149bb11163e581ab02}

That function is for when the state isn't activated.

#### `public virtual void `[`Shown`](#class_scene_1a7bf65864674312a1b496a14384f05ba4)`()` {#class_scene_1a7bf65864674312a1b496a14384f05ba4}

That function is for when the state is shown.

#### `public virtual void `[`Hidden`](#class_scene_1a3e4ee67263b52bbfaf8db6a2c52b595c)`()` {#class_scene_1a3e4ee67263b52bbfaf8db6a2c52b595c}

That function is for when the state is shown.

#### `public inline virtual void `[`OnActivation`](#class_scene_1a71752a51d927bd1267d7877ca1c5fa6f)`()` {#class_scene_1a71752a51d927bd1267d7877ca1c5fa6f}

#### `public inline virtual void `[`OnDeactivation`](#class_scene_1ad74e3fd92a7fa9aff2621203653babb0)`()` {#class_scene_1ad74e3fd92a7fa9aff2621203653babb0}

#### `public inline virtual void `[`OnShown`](#class_scene_1ab86b573a639a3e197f362f806409caa5)`()` {#class_scene_1ab86b573a639a3e197f362f806409caa5}

#### `public inline virtual void `[`OnHidden`](#class_scene_1a64cc599c6908f3369039d01d47dc9849)`()` {#class_scene_1a64cc599c6908f3369039d01d47dc9849}

# class `SceneManager` {#class_scene_manager}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`Scene`](#class_scene)` * `[`GetCurrentScene`](#class_scene_manager_1a21b25e3ded280c32d12f7c8b6defe517)`()` | 
`public `[`Scene`](#class_scene)` * `[`GetScene`](#class_scene_manager_1a59e69b12f0b431b31d39ef92e72c5cab)`(std::string name)` | 
`public void `[`SetCurrentScene`](#class_scene_manager_1ac481bf9ef32539b275f05072ff745f0a)`(std::string sceneName)` | 
`public void `[`AddScene`](#class_scene_manager_1a98c8c92dc43017a6d2b990f471a6577c)`(std::pair< std::string, `[`Scene`](#class_scene)` *> scenePair)` | 
`public void `[`Start`](#class_scene_manager_1a87821e1aa8e52a147a769f1411262bb7)`()` | 
`public void `[`Update`](#class_scene_manager_1a63dcf65832d6a2c190bf496d9a3b00a3)`()` | 
`public void `[`FixedUpdate`](#class_scene_manager_1a349a71d7b5065aee0f38d81bb278f1f3)`()` | 
`public void `[`DrawUpdate`](#class_scene_manager_1a544dc2b4a0b6c10308f0d2b2f2bf4425)`()` | 
`public std::string `[`GetCurrentSceneName`](#class_scene_manager_1a4b6303b209e2cd2aaba6dc0191e802c8)`()` | 

## Members

#### `public inline `[`Scene`](#class_scene)` * `[`GetCurrentScene`](#class_scene_manager_1a21b25e3ded280c32d12f7c8b6defe517)`()` {#class_scene_manager_1a21b25e3ded280c32d12f7c8b6defe517}

#### `public `[`Scene`](#class_scene)` * `[`GetScene`](#class_scene_manager_1a59e69b12f0b431b31d39ef92e72c5cab)`(std::string name)` {#class_scene_manager_1a59e69b12f0b431b31d39ef92e72c5cab}

#### `public void `[`SetCurrentScene`](#class_scene_manager_1ac481bf9ef32539b275f05072ff745f0a)`(std::string sceneName)` {#class_scene_manager_1ac481bf9ef32539b275f05072ff745f0a}

#### `public void `[`AddScene`](#class_scene_manager_1a98c8c92dc43017a6d2b990f471a6577c)`(std::pair< std::string, `[`Scene`](#class_scene)` *> scenePair)` {#class_scene_manager_1a98c8c92dc43017a6d2b990f471a6577c}

#### `public void `[`Start`](#class_scene_manager_1a87821e1aa8e52a147a769f1411262bb7)`()` {#class_scene_manager_1a87821e1aa8e52a147a769f1411262bb7}

#### `public void `[`Update`](#class_scene_manager_1a63dcf65832d6a2c190bf496d9a3b00a3)`()` {#class_scene_manager_1a63dcf65832d6a2c190bf496d9a3b00a3}

#### `public void `[`FixedUpdate`](#class_scene_manager_1a349a71d7b5065aee0f38d81bb278f1f3)`()` {#class_scene_manager_1a349a71d7b5065aee0f38d81bb278f1f3}

#### `public void `[`DrawUpdate`](#class_scene_manager_1a544dc2b4a0b6c10308f0d2b2f2bf4425)`()` {#class_scene_manager_1a544dc2b4a0b6c10308f0d2b2f2bf4425}

#### `public std::string `[`GetCurrentSceneName`](#class_scene_manager_1a4b6303b209e2cd2aaba6dc0191e802c8)`()` {#class_scene_manager_1a4b6303b209e2cd2aaba6dc0191e802c8}

# class `Script` {#class_script}

```
class Script
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Script`](#class_script_1a74fd00776a9ef151459c94f47eaf9761)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public std::string `[`GetComponentName`](#class_script_1aad8661200ad729d7937f6981cbdf9f4d)`()` | 

## Members

#### `public  `[`Script`](#class_script_1a74fd00776a9ef151459c94f47eaf9761)`(`[`GameObject`](#class_game_object)` * owner)` {#class_script_1a74fd00776a9ef151459c94f47eaf9761}

#### `public std::string `[`GetComponentName`](#class_script_1aad8661200ad729d7937f6981cbdf9f4d)`()` {#class_script_1aad8661200ad729d7937f6981cbdf9f4d}

# class `SdlLogoScript` {#class_sdl_logo_script}

```
class SdlLogoScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`SdlLogoScript`](#class_sdl_logo_script_1a1b6d749e6bdcdf5f7ab298f0a33979c2)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_sdl_logo_script_1adccb0dffc0b36651e43ffab4af05278a)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_sdl_logo_script_1a39e8639adda56b113a317a6b0adf4163)`()` | 
`public virtual void `[`Start`](#class_sdl_logo_script_1ab5b600454b728fca01df8d3a4556b427)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_sdl_logo_script_1aec3482ade578882ec077bb6eb81df9ad)`()` | 

## Members

#### `public  `[`SdlLogoScript`](#class_sdl_logo_script_1a1b6d749e6bdcdf5f7ab298f0a33979c2)`(`[`GameObject`](#class_game_object)` * owner)` {#class_sdl_logo_script_1a1b6d749e6bdcdf5f7ab298f0a33979c2}

#### `public inline virtual std::string `[`GetComponentName`](#class_sdl_logo_script_1adccb0dffc0b36651e43ffab4af05278a)`()` {#class_sdl_logo_script_1adccb0dffc0b36651e43ffab4af05278a}

#### `public virtual void `[`FixedComponentUpdate`](#class_sdl_logo_script_1a39e8639adda56b113a317a6b0adf4163)`()` {#class_sdl_logo_script_1a39e8639adda56b113a317a6b0adf4163}

#### `public virtual void `[`Start`](#class_sdl_logo_script_1ab5b600454b728fca01df8d3a4556b427)`()` {#class_sdl_logo_script_1ab5b600454b728fca01df8d3a4556b427}

#### `protected virtual void `[`ComponentUpdate`](#class_sdl_logo_script_1aec3482ade578882ec077bb6eb81df9ad)`()` {#class_sdl_logo_script_1aec3482ade578882ec077bb6eb81df9ad}

# class `SDLSystem` {#class_s_d_l_system}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`Init`](#class_s_d_l_system_1a396477c8c8ed1501db98848b26ec1176)`()` | 
`public void `[`Run`](#class_s_d_l_system_1a125ec1a701bbf9af8a76131a8ba0434b)`()` | 
`public void `[`Shutdown`](#class_s_d_l_system_1a0dbbb66ba72fe04287062f5fa86237f5)`()` | 
`public inline SDL_Window * `[`GetWindow`](#class_s_d_l_system_1ab3b425d44e32d3178a2580104125e723)`() const` | 
`public inline SDL_Renderer * `[`GetRenderer`](#class_s_d_l_system_1a116cfaabbedb3c383c0b71f3b187a151)`() const` | 
`public inline void `[`SetRunning`](#class_s_d_l_system_1ae88be89dd62dafcc849316a4f09ca14e)`(bool condition)` | 

## Members

#### `public void `[`Init`](#class_s_d_l_system_1a396477c8c8ed1501db98848b26ec1176)`()` {#class_s_d_l_system_1a396477c8c8ed1501db98848b26ec1176}

#### `public void `[`Run`](#class_s_d_l_system_1a125ec1a701bbf9af8a76131a8ba0434b)`()` {#class_s_d_l_system_1a125ec1a701bbf9af8a76131a8ba0434b}

#### `public void `[`Shutdown`](#class_s_d_l_system_1a0dbbb66ba72fe04287062f5fa86237f5)`()` {#class_s_d_l_system_1a0dbbb66ba72fe04287062f5fa86237f5}

#### `public inline SDL_Window * `[`GetWindow`](#class_s_d_l_system_1ab3b425d44e32d3178a2580104125e723)`() const` {#class_s_d_l_system_1ab3b425d44e32d3178a2580104125e723}

#### `public inline SDL_Renderer * `[`GetRenderer`](#class_s_d_l_system_1a116cfaabbedb3c383c0b71f3b187a151)`() const` {#class_s_d_l_system_1a116cfaabbedb3c383c0b71f3b187a151}

#### `public inline void `[`SetRunning`](#class_s_d_l_system_1ae88be89dd62dafcc849316a4f09ca14e)`(bool condition)` {#class_s_d_l_system_1ae88be89dd62dafcc849316a4f09ca14e}

# class `SnowActivatorScript` {#class_snow_activator_script}

```
class SnowActivatorScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`SnowActivatorScript`](#class_snow_activator_script_1abfd1630ca503bb7670078bd047774c08)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the class [SnowActivatorScript](#class_snow_activator_script).
`public inline virtual std::string `[`GetComponentName`](#class_snow_activator_script_1a7520105325b993f532914812db563863)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_snow_activator_script_1ac906052431d246da2699a94040da85b8)`()` | 
`public virtual void `[`Start`](#class_snow_activator_script_1ad7f57dbb7c94a980ee645f04ef771959)`()` | Sets the SnowActivator first definitions.
`public inline void `[`Activate`](#class_snow_activator_script_1a11dfaf06370dd46565a1b7a5e5449215)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_snow_activator_script_1a66790feda9a1ec841388eeabb8ecb7e7)`()` | Updates the component's status/ changes during the game.

## Members

#### `public  `[`SnowActivatorScript`](#class_snow_activator_script_1abfd1630ca503bb7670078bd047774c08)`(`[`GameObject`](#class_game_object)` * owner)` {#class_snow_activator_script_1abfd1630ca503bb7670078bd047774c08}

Constructor for the class [SnowActivatorScript](#class_snow_activator_script).

#### `public inline virtual std::string `[`GetComponentName`](#class_snow_activator_script_1a7520105325b993f532914812db563863)`()` {#class_snow_activator_script_1a7520105325b993f532914812db563863}

#### `public virtual void `[`FixedComponentUpdate`](#class_snow_activator_script_1ac906052431d246da2699a94040da85b8)`()` {#class_snow_activator_script_1ac906052431d246da2699a94040da85b8}

#### `public virtual void `[`Start`](#class_snow_activator_script_1ad7f57dbb7c94a980ee645f04ef771959)`()` {#class_snow_activator_script_1ad7f57dbb7c94a980ee645f04ef771959}

Sets the SnowActivator first definitions.

#### `public inline void `[`Activate`](#class_snow_activator_script_1a11dfaf06370dd46565a1b7a5e5449215)`()` {#class_snow_activator_script_1a11dfaf06370dd46565a1b7a5e5449215}

#### `protected virtual void `[`ComponentUpdate`](#class_snow_activator_script_1a66790feda9a1ec841388eeabb8ecb7e7)`()` {#class_snow_activator_script_1a66790feda9a1ec841388eeabb8ecb7e7}

Updates the component's status/ changes during the game.

# class `SnowScript` {#class_snow_script}

```
class SnowScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`play`](#class_snow_script_1a5cdaf59028e512829600489fcdefe5e9) | 
`public  `[`SnowScript`](#class_snow_script_1a33f7f0cd23d5cd4139646ef472338929)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_snow_script_1a740813c9d3e6f5eff797696a3033d2f3)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_snow_script_1a06c7e75d2655a78fa31c49658f8b7c9f)`()` | 
`public virtual void `[`Start`](#class_snow_script_1a76670c5d5b45083cdf3dd6817e5ba782)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_snow_script_1a96c2d7f0c569df4388953c4399a7cd0c)`()` | 

## Members

#### `public int `[`play`](#class_snow_script_1a5cdaf59028e512829600489fcdefe5e9) {#class_snow_script_1a5cdaf59028e512829600489fcdefe5e9}

#### `public  `[`SnowScript`](#class_snow_script_1a33f7f0cd23d5cd4139646ef472338929)`(`[`GameObject`](#class_game_object)` * owner)` {#class_snow_script_1a33f7f0cd23d5cd4139646ef472338929}

#### `public inline virtual std::string `[`GetComponentName`](#class_snow_script_1a740813c9d3e6f5eff797696a3033d2f3)`()` {#class_snow_script_1a740813c9d3e6f5eff797696a3033d2f3}

#### `public virtual void `[`FixedComponentUpdate`](#class_snow_script_1a06c7e75d2655a78fa31c49658f8b7c9f)`()` {#class_snow_script_1a06c7e75d2655a78fa31c49658f8b7c9f}

#### `public virtual void `[`Start`](#class_snow_script_1a76670c5d5b45083cdf3dd6817e5ba782)`()` {#class_snow_script_1a76670c5d5b45083cdf3dd6817e5ba782}

#### `protected virtual void `[`ComponentUpdate`](#class_snow_script_1a96c2d7f0c569df4388953c4399a7cd0c)`()` {#class_snow_script_1a96c2d7f0c569df4388953c4399a7cd0c}

# class `ThunderScript` {#class_thunder_script}

```
class ThunderScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ThunderScript`](#class_thunder_script_1a28ee35680d42773bdd386a09ebf6eefc)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the [ThunderScript](#class_thunder_script) class.
`public inline virtual std::string `[`GetComponentName`](#class_thunder_script_1ac6983cde993d20ad5860cec40c58b5a9)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_thunder_script_1a4f61eb6a16c946cbfdce88be3b8c6b44)`()` | Do nothing.
`public virtual void `[`Start`](#class_thunder_script_1aaf5ac6791953fdc527db0aec2b3e79c9)`()` | Start the animation for thunder in game.
`protected virtual void `[`ComponentUpdate`](#class_thunder_script_1adda922bfc2363ddb6d781fa2992bea85)`()` | Change the thunder animation based on the pressed button.

## Members

#### `public  `[`ThunderScript`](#class_thunder_script_1a28ee35680d42773bdd386a09ebf6eefc)`(`[`GameObject`](#class_game_object)` * owner)` {#class_thunder_script_1a28ee35680d42773bdd386a09ebf6eefc}

Constructor for the [ThunderScript](#class_thunder_script) class.

#### Parameters
* `owner`

#### `public inline virtual std::string `[`GetComponentName`](#class_thunder_script_1ac6983cde993d20ad5860cec40c58b5a9)`()` {#class_thunder_script_1ac6983cde993d20ad5860cec40c58b5a9}

#### `public virtual void `[`FixedComponentUpdate`](#class_thunder_script_1a4f61eb6a16c946cbfdce88be3b8c6b44)`()` {#class_thunder_script_1a4f61eb6a16c946cbfdce88be3b8c6b44}

Do nothing.

#### `public virtual void `[`Start`](#class_thunder_script_1aaf5ac6791953fdc527db0aec2b3e79c9)`()` {#class_thunder_script_1aaf5ac6791953fdc527db0aec2b3e79c9}

Start the animation for thunder in game.

#### `protected virtual void `[`ComponentUpdate`](#class_thunder_script_1adda922bfc2363ddb6d781fa2992bea85)`()` {#class_thunder_script_1adda922bfc2363ddb6d781fa2992bea85}

Change the thunder animation based on the pressed button.

# class `Timer` {#class_timer}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Timer`](#class_timer_1a5f16e8da27d2a5a5242dead46de05d97)`()` | 
`public void `[`Update`](#class_timer_1aaf9c3b63c5934eb6338f846788262987)`(float dt)` | 
`public void `[`Restart`](#class_timer_1a44a5a286f0086968f0b079c089befbd2)`()` | 
`public float `[`GetTime`](#class_timer_1a3bb0f087deb92ce89270ebe5f5adbf13)`()` | 

## Members

#### `public  `[`Timer`](#class_timer_1a5f16e8da27d2a5a5242dead46de05d97)`()` {#class_timer_1a5f16e8da27d2a5a5242dead46de05d97}

#### `public void `[`Update`](#class_timer_1aaf9c3b63c5934eb6338f846788262987)`(float dt)` {#class_timer_1aaf9c3b63c5934eb6338f846788262987}

#### `public void `[`Restart`](#class_timer_1a44a5a286f0086968f0b079c089befbd2)`()` {#class_timer_1a44a5a286f0086968f0b079c089befbd2}

#### `public float `[`GetTime`](#class_timer_1a3bb0f087deb92ce89270ebe5f5adbf13)`()` {#class_timer_1a3bb0f087deb92ce89270ebe5f5adbf13}

# class `UIButton` {#class_u_i_button}

```
class UIButton
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`UIButton`](#class_u_i_button_1ab9ba392de2afa868f1d5c886ac3bb10a)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public  `[`~UIButton`](#class_u_i_button_1a89c2530ffea21ed7a24fcc1c33e93ab8)`()` | 
`public inline virtual std::string `[`GetComponentName`](#class_u_i_button_1ab5bbe36b95d1ec149c022db8853b880e)`()` | 
`public virtual void `[`Start`](#class_u_i_button_1a6f09d37b067d8ce14c2e3c672fcdae58)`()` | Creates a button.
`public bool `[`IsClicked`](#class_u_i_button_1a5650fc3bf896467a29f1834c6f4edd13)`()` | Checking if mouse is over button and clicked.
`public bool `[`IsOver`](#class_u_i_button_1a907d8150349cd0afd98784f4b3194ab3)`()` | Gets button and mouse positions, and check if mouse is still there.

## Members

#### `public  `[`UIButton`](#class_u_i_button_1ab9ba392de2afa868f1d5c886ac3bb10a)`(`[`GameObject`](#class_game_object)` * owner)` {#class_u_i_button_1ab9ba392de2afa868f1d5c886ac3bb10a}

#### `public  `[`~UIButton`](#class_u_i_button_1a89c2530ffea21ed7a24fcc1c33e93ab8)`()` {#class_u_i_button_1a89c2530ffea21ed7a24fcc1c33e93ab8}

#### `public inline virtual std::string `[`GetComponentName`](#class_u_i_button_1ab5bbe36b95d1ec149c022db8853b880e)`()` {#class_u_i_button_1ab5bbe36b95d1ec149c022db8853b880e}

#### `public virtual void `[`Start`](#class_u_i_button_1a6f09d37b067d8ce14c2e3c672fcdae58)`()` {#class_u_i_button_1a6f09d37b067d8ce14c2e3c672fcdae58}

Creates a button.

#### `public bool `[`IsClicked`](#class_u_i_button_1a5650fc3bf896467a29f1834c6f4edd13)`()` {#class_u_i_button_1a5650fc3bf896467a29f1834c6f4edd13}

Checking if mouse is over button and clicked.

#### Returns
Boolean.

#### `public bool `[`IsOver`](#class_u_i_button_1a907d8150349cd0afd98784f4b3194ab3)`()` {#class_u_i_button_1a907d8150349cd0afd98784f4b3194ab3}

Gets button and mouse positions, and check if mouse is still there.

#### Returns
Boolean.

# class `UISound` {#class_u_i_sound}

```
class UISound
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`UISound`](#class_u_i_sound_1a6d5377ff9a6e9b330bf936fc97360a5a)`(`[`GameObject`](#class_game_object)` * owner,string message,string audio_path,bool is_music,bool play_on_start)` | 
`public inline virtual string `[`GetComponentName`](#class_u_i_sound_1a359dee4019b44485ed43064e4d5f94bd)`()` | 
`public virtual void `[`Start`](#class_u_i_sound_1a219eb9ebf877cc5f623705a5a6443b7b)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_u_i_sound_1a6c99a619ce285f5060fc526a0b2ba673)`()` | 
`public virtual void `[`ComponentUpdate`](#class_u_i_sound_1a79c95c5ffca4feb0d4fb6a99f36cc229)`()` | Avoids the sound to play on start while updating a component.
`public void `[`Play`](#class_u_i_sound_1ae392cb3fd3005300623ec1e6fe2a690d)`(int loops,int channel)` | If the sound consists in a music, it should play repeatedly.
`public void `[`Stop`](#class_u_i_sound_1a89f48c5c42c62f5821d1d66be5bb208c)`(int channel)` | Stops the sound either if it's a music or not.
`public void `[`Pause`](#class_u_i_sound_1a14fa63462e967150bc5490cb89df57de)`(int channel)` | Pauses the sound either if it's a music or not.
`public inline string `[`GetMessage`](#class_u_i_sound_1ad6e181fc1d4f04668dffc993716baa9e)`()` | 

## Members

#### `public  `[`UISound`](#class_u_i_sound_1a6d5377ff9a6e9b330bf936fc97360a5a)`(`[`GameObject`](#class_game_object)` * owner,string message,string audio_path,bool is_music,bool play_on_start)` {#class_u_i_sound_1a6d5377ff9a6e9b330bf936fc97360a5a}

#### `public inline virtual string `[`GetComponentName`](#class_u_i_sound_1a359dee4019b44485ed43064e4d5f94bd)`()` {#class_u_i_sound_1a359dee4019b44485ed43064e4d5f94bd}

#### `public virtual void `[`Start`](#class_u_i_sound_1a219eb9ebf877cc5f623705a5a6443b7b)`()` {#class_u_i_sound_1a219eb9ebf877cc5f623705a5a6443b7b}

#### `public virtual void `[`FixedComponentUpdate`](#class_u_i_sound_1a6c99a619ce285f5060fc526a0b2ba673)`()` {#class_u_i_sound_1a6c99a619ce285f5060fc526a0b2ba673}

#### `public virtual void `[`ComponentUpdate`](#class_u_i_sound_1a79c95c5ffca4feb0d4fb6a99f36cc229)`()` {#class_u_i_sound_1a79c95c5ffca4feb0d4fb6a99f36cc229}

Avoids the sound to play on start while updating a component.

#### `public void `[`Play`](#class_u_i_sound_1ae392cb3fd3005300623ec1e6fe2a690d)`(int loops,int channel)` {#class_u_i_sound_1ae392cb3fd3005300623ec1e6fe2a690d}

If the sound consists in a music, it should play repeatedly.

#### Parameters
* `loops.` 

* `channel.`

#### `public void `[`Stop`](#class_u_i_sound_1a89f48c5c42c62f5821d1d66be5bb208c)`(int channel)` {#class_u_i_sound_1a89f48c5c42c62f5821d1d66be5bb208c}

Stops the sound either if it's a music or not.

#### Parameters
* `channel.`

#### `public void `[`Pause`](#class_u_i_sound_1a14fa63462e967150bc5490cb89df57de)`(int channel)` {#class_u_i_sound_1a14fa63462e967150bc5490cb89df57de}

Pauses the sound either if it's a music or not.

#### Parameters
* `channel.`

#### `public inline string `[`GetMessage`](#class_u_i_sound_1ad6e181fc1d4f04668dffc993716baa9e)`()` {#class_u_i_sound_1ad6e181fc1d4f04668dffc993716baa9e}

# class `UIText` {#class_u_i_text}

```
class UIText
  : public Component
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`UIText`](#class_u_i_text_1ad89f4df62c056bb58c5efc43414421d1)`(`[`GameObject`](#class_game_object)` * owner,string message,string fontPath,int size,Uint8 r,Uint8 g,Uint8 b,Uint8 a,Uint8 mode)` | 
`public inline virtual string `[`GetComponentName`](#class_u_i_text_1acb6b0573752596c9ee623d9e5a7d5a65)`()` | 
`public virtual void `[`Start`](#class_u_i_text_1a3b8ea68a79d046a2bdf6fc28211a68f4)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_u_i_text_1a1be286b9d16f153a1c295606349dc8b6)`()` | 
`public virtual void `[`ComponentUpdate`](#class_u_i_text_1a229329992cd40ddd23fe54e0aeb3445f)`()` | 
`public void `[`SetText`](#class_u_i_text_1a2f3f83e152232ea8d957d52899c9831c)`(string text)` | 
`public void `[`SetColor`](#class_u_i_text_1a74de3ee00a7f22a9021fac746fd710a4)`(Uint8 r,Uint8 g,Uint8 b,Uint8 a)` | 
`public void `[`SetOffset`](#class_u_i_text_1aba9621f041cb388941b27534202f211d)`(`[`Vector`](#class_vector)` & offset)` | 

## Members

#### `public  `[`UIText`](#class_u_i_text_1ad89f4df62c056bb58c5efc43414421d1)`(`[`GameObject`](#class_game_object)` * owner,string message,string fontPath,int size,Uint8 r,Uint8 g,Uint8 b,Uint8 a,Uint8 mode)` {#class_u_i_text_1ad89f4df62c056bb58c5efc43414421d1}

#### `public inline virtual string `[`GetComponentName`](#class_u_i_text_1acb6b0573752596c9ee623d9e5a7d5a65)`()` {#class_u_i_text_1acb6b0573752596c9ee623d9e5a7d5a65}

#### `public virtual void `[`Start`](#class_u_i_text_1a3b8ea68a79d046a2bdf6fc28211a68f4)`()` {#class_u_i_text_1a3b8ea68a79d046a2bdf6fc28211a68f4}

#### `public virtual void `[`FixedComponentUpdate`](#class_u_i_text_1a1be286b9d16f153a1c295606349dc8b6)`()` {#class_u_i_text_1a1be286b9d16f153a1c295606349dc8b6}

#### `public virtual void `[`ComponentUpdate`](#class_u_i_text_1a229329992cd40ddd23fe54e0aeb3445f)`()` {#class_u_i_text_1a229329992cd40ddd23fe54e0aeb3445f}

#### `public void `[`SetText`](#class_u_i_text_1a2f3f83e152232ea8d957d52899c9831c)`(string text)` {#class_u_i_text_1a2f3f83e152232ea8d957d52899c9831c}

#### `public void `[`SetColor`](#class_u_i_text_1a74de3ee00a7f22a9021fac746fd710a4)`(Uint8 r,Uint8 g,Uint8 b,Uint8 a)` {#class_u_i_text_1a74de3ee00a7f22a9021fac746fd710a4}

#### `public void `[`SetOffset`](#class_u_i_text_1aba9621f041cb388941b27534202f211d)`(`[`Vector`](#class_vector)` & offset)` {#class_u_i_text_1aba9621f041cb388941b27534202f211d}

# class `UnbLogoScript` {#class_unb_logo_script}

```
class UnbLogoScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`UnbLogoScript`](#class_unb_logo_script_1a40243601decba83784c6ea1d2aeea2e5)`(`[`GameObject`](#class_game_object)` * owner)` | Constructor for the classe [UnbLogoScript](#class_unb_logo_script).
`public inline virtual std::string `[`GetComponentName`](#class_unb_logo_script_1a5ed1e18f09bb424cbdd9ce3da49b26ad)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_unb_logo_script_1a8d3f40a2ae2a2c6e0a95542442d3f894)`()` | Updates the component's status every second and stops the animations after 100 seconds.
`public virtual void `[`Start`](#class_unb_logo_script_1a07eef9fe044f16231c46a2f9260c06e2)`()` | Sets the initial definitions when starting the animation.
`protected virtual void `[`ComponentUpdate`](#class_unb_logo_script_1ae43f4f53d2227390ff796a14457e7d3f)`()` | Handles with changes on the component.

## Members

#### `public  `[`UnbLogoScript`](#class_unb_logo_script_1a40243601decba83784c6ea1d2aeea2e5)`(`[`GameObject`](#class_game_object)` * owner)` {#class_unb_logo_script_1a40243601decba83784c6ea1d2aeea2e5}

Constructor for the classe [UnbLogoScript](#class_unb_logo_script).

#### `public inline virtual std::string `[`GetComponentName`](#class_unb_logo_script_1a5ed1e18f09bb424cbdd9ce3da49b26ad)`()` {#class_unb_logo_script_1a5ed1e18f09bb424cbdd9ce3da49b26ad}

#### `public virtual void `[`FixedComponentUpdate`](#class_unb_logo_script_1a8d3f40a2ae2a2c6e0a95542442d3f894)`()` {#class_unb_logo_script_1a8d3f40a2ae2a2c6e0a95542442d3f894}

Updates the component's status every second and stops the animations after 100 seconds.

#### `public virtual void `[`Start`](#class_unb_logo_script_1a07eef9fe044f16231c46a2f9260c06e2)`()` {#class_unb_logo_script_1a07eef9fe044f16231c46a2f9260c06e2}

Sets the initial definitions when starting the animation.

#### `protected virtual void `[`ComponentUpdate`](#class_unb_logo_script_1ae43f4f53d2227390ff796a14457e7d3f)`()` {#class_unb_logo_script_1ae43f4f53d2227390ff796a14457e7d3f}

Handles with changes on the component.

# class `Vector` {#class_vector}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`m_x`](#class_vector_1a45aa80b9c3761432d6bb8ec35cab2dfc) | 
`public float `[`m_y`](#class_vector_1a9badb01a937eca28e8744b0f0336d7a3) | 
`public float `[`m_w`](#class_vector_1a5a7b0b1a6c2994a43ccdf9549530cdc6) | 
`public float `[`m_h`](#class_vector_1acab4833e129cae8a322eaa12c586ee6f) | 
`public inline  `[`Vector`](#class_vector_1a6f80c73b5f18dcf3f8e36065bdc8b9e5)`()` | 
`public inline  `[`Vector`](#class_vector_1a7b248851572c39229270f04c3dd192d8)`(float x,float y)` | 
`public inline  `[`Vector`](#class_vector_1aeab8a5b6af204b77e289b7f79ef3452c)`(float x,float y,float w,float h)` | 
`public `[`Vector`](#class_vector)` `[`operator+`](#class_vector_1a1a3d649947995265f04324870060c843)`(const `[`Vector`](#class_vector)` & vec)` | 
`public `[`Vector`](#class_vector)` `[`operator+=`](#class_vector_1ad42d6681c76362afb4b2c6b49fe24ae0)`(const `[`Vector`](#class_vector)` & vec)` | 
`public `[`Vector`](#class_vector)` `[`operator-`](#class_vector_1a5725dda575f2385dc4ddd11233866052)`(const `[`Vector`](#class_vector)` & vec)` | 
`public `[`Vector`](#class_vector)` `[`operator-=`](#class_vector_1a13f0d7e8f01425f4630a7cab7868d5a9)`(const `[`Vector`](#class_vector)` & vec)` | 
`public `[`Vector`](#class_vector)` `[`operator*`](#class_vector_1aa0b99960fc664d9a189dbc157e5e7e75)`(float scalar)` | 
`public `[`Vector`](#class_vector)` `[`operator/`](#class_vector_1a5c8946caf4db3f0ce7c82db908f4ab26)`(float scalar)` | 
`public float `[`GetDistance`](#class_vector_1a40fce7c91d611d412a6de2659aa75736)`(`[`Vector`](#class_vector)` vec)` | 
`public float `[`GetLength`](#class_vector_1a7a6558ef0c49ff58ee81154de45f18a3)`()` | 
`public float `[`GetLength`](#class_vector_1aa83d727e3430511567ba802ea80b406d)`(`[`Vector`](#class_vector)` & vec)` | 
`public float `[`GetAngleDegrees`](#class_vector_1adf308a0e6ce22298f763e23f8e9b001d)`(`[`Vector`](#class_vector)` & vec)` | 
`public float `[`GetAngleRadians`](#class_vector_1a86bdab788327a0ed65d7b9e5d4068a27)`(`[`Vector`](#class_vector)` & vec)` | 
`public `[`Vector`](#class_vector)` `[`GetNormalized`](#class_vector_1a6a37d23cdf74e3b0919717bc452e491f)`()` | 

## Members

#### `public float `[`m_x`](#class_vector_1a45aa80b9c3761432d6bb8ec35cab2dfc) {#class_vector_1a45aa80b9c3761432d6bb8ec35cab2dfc}

#### `public float `[`m_y`](#class_vector_1a9badb01a937eca28e8744b0f0336d7a3) {#class_vector_1a9badb01a937eca28e8744b0f0336d7a3}

#### `public float `[`m_w`](#class_vector_1a5a7b0b1a6c2994a43ccdf9549530cdc6) {#class_vector_1a5a7b0b1a6c2994a43ccdf9549530cdc6}

#### `public float `[`m_h`](#class_vector_1acab4833e129cae8a322eaa12c586ee6f) {#class_vector_1acab4833e129cae8a322eaa12c586ee6f}

#### `public inline  `[`Vector`](#class_vector_1a6f80c73b5f18dcf3f8e36065bdc8b9e5)`()` {#class_vector_1a6f80c73b5f18dcf3f8e36065bdc8b9e5}

#### `public inline  `[`Vector`](#class_vector_1a7b248851572c39229270f04c3dd192d8)`(float x,float y)` {#class_vector_1a7b248851572c39229270f04c3dd192d8}

#### `public inline  `[`Vector`](#class_vector_1aeab8a5b6af204b77e289b7f79ef3452c)`(float x,float y,float w,float h)` {#class_vector_1aeab8a5b6af204b77e289b7f79ef3452c}

#### `public `[`Vector`](#class_vector)` `[`operator+`](#class_vector_1a1a3d649947995265f04324870060c843)`(const `[`Vector`](#class_vector)` & vec)` {#class_vector_1a1a3d649947995265f04324870060c843}

#### `public `[`Vector`](#class_vector)` `[`operator+=`](#class_vector_1ad42d6681c76362afb4b2c6b49fe24ae0)`(const `[`Vector`](#class_vector)` & vec)` {#class_vector_1ad42d6681c76362afb4b2c6b49fe24ae0}

#### `public `[`Vector`](#class_vector)` `[`operator-`](#class_vector_1a5725dda575f2385dc4ddd11233866052)`(const `[`Vector`](#class_vector)` & vec)` {#class_vector_1a5725dda575f2385dc4ddd11233866052}

#### `public `[`Vector`](#class_vector)` `[`operator-=`](#class_vector_1a13f0d7e8f01425f4630a7cab7868d5a9)`(const `[`Vector`](#class_vector)` & vec)` {#class_vector_1a13f0d7e8f01425f4630a7cab7868d5a9}

#### `public `[`Vector`](#class_vector)` `[`operator*`](#class_vector_1aa0b99960fc664d9a189dbc157e5e7e75)`(float scalar)` {#class_vector_1aa0b99960fc664d9a189dbc157e5e7e75}

#### `public `[`Vector`](#class_vector)` `[`operator/`](#class_vector_1a5c8946caf4db3f0ce7c82db908f4ab26)`(float scalar)` {#class_vector_1a5c8946caf4db3f0ce7c82db908f4ab26}

#### `public float `[`GetDistance`](#class_vector_1a40fce7c91d611d412a6de2659aa75736)`(`[`Vector`](#class_vector)` vec)` {#class_vector_1a40fce7c91d611d412a6de2659aa75736}

#### `public float `[`GetLength`](#class_vector_1a7a6558ef0c49ff58ee81154de45f18a3)`()` {#class_vector_1a7a6558ef0c49ff58ee81154de45f18a3}

#### `public float `[`GetLength`](#class_vector_1aa83d727e3430511567ba802ea80b406d)`(`[`Vector`](#class_vector)` & vec)` {#class_vector_1aa83d727e3430511567ba802ea80b406d}

#### `public float `[`GetAngleDegrees`](#class_vector_1adf308a0e6ce22298f763e23f8e9b001d)`(`[`Vector`](#class_vector)` & vec)` {#class_vector_1adf308a0e6ce22298f763e23f8e9b001d}

#### `public float `[`GetAngleRadians`](#class_vector_1a86bdab788327a0ed65d7b9e5d4068a27)`(`[`Vector`](#class_vector)` & vec)` {#class_vector_1a86bdab788327a0ed65d7b9e5d4068a27}

#### `public `[`Vector`](#class_vector)` `[`GetNormalized`](#class_vector_1a6a37d23cdf74e3b0919717bc452e491f)`()` {#class_vector_1a6a37d23cdf74e3b0919717bc452e491f}

# class `ZebraLogoScript` {#class_zebra_logo_script}

```
class ZebraLogoScript
  : public Script
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ZebraLogoScript`](#class_zebra_logo_script_1afd546a2617d7a300fc19b68baa1624fb)`(`[`GameObject`](#class_game_object)` * owner)` | 
`public inline virtual std::string `[`GetComponentName`](#class_zebra_logo_script_1a2449b21c8adff6552dfcb63998410168)`()` | 
`public virtual void `[`FixedComponentUpdate`](#class_zebra_logo_script_1a17b0a7be5fd371f9c2fa2fa58d163e7f)`()` | 
`public virtual void `[`Start`](#class_zebra_logo_script_1a577b25dffcc6bc349c75c50c23dcbb10)`()` | 
`protected virtual void `[`ComponentUpdate`](#class_zebra_logo_script_1aabe95269b5c9b3cf4c843592afcd3e71)`()` | 

## Members

#### `public  `[`ZebraLogoScript`](#class_zebra_logo_script_1afd546a2617d7a300fc19b68baa1624fb)`(`[`GameObject`](#class_game_object)` * owner)` {#class_zebra_logo_script_1afd546a2617d7a300fc19b68baa1624fb}

#### `public inline virtual std::string `[`GetComponentName`](#class_zebra_logo_script_1a2449b21c8adff6552dfcb63998410168)`()` {#class_zebra_logo_script_1a2449b21c8adff6552dfcb63998410168}

#### `public virtual void `[`FixedComponentUpdate`](#class_zebra_logo_script_1a17b0a7be5fd371f9c2fa2fa58d163e7f)`()` {#class_zebra_logo_script_1a17b0a7be5fd371f9c2fa2fa58d163e7f}

#### `public virtual void `[`Start`](#class_zebra_logo_script_1a577b25dffcc6bc349c75c50c23dcbb10)`()` {#class_zebra_logo_script_1a577b25dffcc6bc349c75c50c23dcbb10}

#### `protected virtual void `[`ComponentUpdate`](#class_zebra_logo_script_1aabe95269b5c9b3cf4c843592afcd3e71)`()` {#class_zebra_logo_script_1aabe95269b5c9b3cf4c843592afcd3e71}

# struct `Circle` {#struct_circle}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`x`](#struct_circle_1a017e2f5ddc49b63f9b3a3793ec362eb7) | 
`public float `[`y`](#struct_circle_1af86ea96e8ba78e996368316476033cff) | 
`public float `[`radius`](#struct_circle_1a47644132ec8bec0f3a4e8d0e15bcd5d3) | 

## Members

#### `public float `[`x`](#struct_circle_1a017e2f5ddc49b63f9b3a3793ec362eb7) {#struct_circle_1a017e2f5ddc49b63f9b3a3793ec362eb7}

#### `public float `[`y`](#struct_circle_1af86ea96e8ba78e996368316476033cff) {#struct_circle_1af86ea96e8ba78e996368316476033cff}

#### `public float `[`radius`](#struct_circle_1a47644132ec8bec0f3a4e8d0e15bcd5d3) {#struct_circle_1a47644132ec8bec0f3a4e8d0e15bcd5d3}

# struct `Rectangle` {#struct_rectangle}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`x`](#struct_rectangle_1a40917b61b33bf046d189be401c13cc7f) | 
`public float `[`y`](#struct_rectangle_1a86f71f891bada4e5e920a4a9b7c505a3) | 
`public float `[`width`](#struct_rectangle_1adbe8ae69919acc459e7ab155a69bc8ff) | 
`public float `[`height`](#struct_rectangle_1a080c1530eb46073e9880b01d14c341fd) | 

## Members

#### `public float `[`x`](#struct_rectangle_1a40917b61b33bf046d189be401c13cc7f) {#struct_rectangle_1a40917b61b33bf046d189be401c13cc7f}

#### `public float `[`y`](#struct_rectangle_1a86f71f891bada4e5e920a4a9b7c505a3) {#struct_rectangle_1a86f71f891bada4e5e920a4a9b7c505a3}

#### `public float `[`width`](#struct_rectangle_1adbe8ae69919acc459e7ab155a69bc8ff) {#struct_rectangle_1adbe8ae69919acc459e7ab155a69bc8ff}

#### `public float `[`height`](#struct_rectangle_1a080c1530eb46073e9880b01d14c341fd) {#struct_rectangle_1a080c1530eb46073e9880b01d14c341fd}

Generated by [Moxygen](https://sourcey.com/moxygen)