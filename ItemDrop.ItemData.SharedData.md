# ItemDrop.ItemData.SharedData

## Variables
This class contains the data shared between all instances of a type of [http://valheim-modding.wikidot.com/itemdrop-itemdata ItemDrop.ItemData]. It functions as a definition for the properties of a type of item.

## Variables
<table>
<tr>
<th>Variable</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>m_aiAttackInterval</td>
<td>float</td>
<td>The time between attacks using the item.</td>
</tr>
<tr>
<td>m_aiAttackMaxAngle</td>
<td>float</td>
<td>The angle range from the user's facing direction that attacks will hit.</td>
</tr>
<tr>
<td>m_aiAttackRange</td>
<td>float</td>
<td>The distance from the user that attacks will hit.</td>
</tr>
<tr>
<td>m_aiAttackRangeMin</td>
<td>float</td>
<td>The minimum distance from the user that attacks will hit.</td>
</tr>
<tr>
<td>m_aiPrioritized</td>
<td>bool</td>
<td>If the item is prioritised to be equipped by creatures.</td>
</tr>
<tr>
<td>m_aiTargetType</td>
<td><a href="ItemDrop.ItemData.AiTarget">ItemDrop.ItemData.AiTarget</a></td>
<td>The AI to be used by creatures for the item.</td>
</tr>
<tr>
<td>m_aiWhenFlying</td>
<td>bool</td>
<td>If the item can be used by creatures when flying.</td>
</tr>
<tr>
<td>m_aiWhenSwiming</td>
<td>bool</td>
<td>If the item can be used by creatures when swimming</td>
</tr>
<tr>
<td>m_aiWhenWalking</td>
<td>bool</td>
<td>If the item can be used by creatures when walking</td>
</tr>
<tr>
<td>m_ammoType</td>
<td>string</td>
<td>The base type name of the ammo the item uses/is</td>
</tr>
<tr>
<td>m_animationState</td>
<td><a href="ItemDrop.ItemData.AnimationState">ItemDrop.ItemData.AnimationState</a></td>
<td>The animation the creature will use for holding the item</td>
</tr>
<tr>
<td>m_armor</td>
<td>float</td>
<td>The amount of armour the item provides</td>
</tr>
<tr>
<td>m_armorMaterial</td>
<td><a href="https://docs.unity3d.com/ScriptReference/Material.html">UnityEngine.Material</a></td>
<td>The material the armour uses for rendering</td>
</tr>
<tr>
<td>m_armorPerLevel</td>
<td>float</td>
<td>The amount of armour that is gained per item rank/level</td>
</tr>
<tr>
<td>m_attachOverride</td>
<td><a href="ItemDrop.ItemData.ItemType">ItemDrop.ItemData.ItemType</a></td>
<td>An optional value for overriding the anchor point for holding the item</td>
</tr>
<tr>
<td>m_attack</td>
<td><a href="Attack">Attack</a></td>
<td>Contains information for attacking with the item</td>
</tr>
<tr>
<td>m_attackForce</td>
<td>float</td>
<td>The amount of force/knockback to creatures hit by the item</td>
</tr>
<tr>
<td>m_attackStatusEffect</td>
<td><a href="StatusEffect">StatusEffect</a></td>
<td>The buff or debuff to apply on hit</td>
</tr>
<tr>
<td>m_backstabBonus</td>
<td>float</td>
<td>The bonus damage multiplier for backstabs with the item</td>
</tr>
<tr>
<td>m_blockable</td>
<td>bool</td>
<td>If attacks with item can be blocked</td>
</tr>
<tr>
<td>m_blockEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td>The visual effects to create on blocking an attack with the item</td>
</tr>
<tr>
<td>m_blockPower</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_blockPowerPerLevel</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_buildPieces</td>
<td><a href="PieceTable">PieceTable</a></td>
<td></td>
</tr>
<tr>
<td>m_canBeReparied</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_centerCamera</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_consumeStatusEffect</td>
<td><a href="StatusEffect">StatusEffect</a></td>
<td></td>
</tr>
<tr>
<td>m_damageModifiers</td>
<td><a href="https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1">System.Collections.Generic.List</a><<a href="HitData.DamageModPair">HitData.DamageModPair</a>></td>
<td></td>
</tr>
<tr>
<td>m_damages</td>
<td><a href="HitData.DamageTypes">HitData.DamageTypes</a></td>
<td></td>
</tr>
<tr>
<td>m_damagesPerLevel</td>
<td><a href"=HitData.DamageTypes">HitData.DamageTypes</a></td>
<td></td>
</tr>
<tr>
<td>m_deflectionForce</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_deflectionForcePerLevel</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_description</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>m_destroyBroken</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_dlc</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>m_dodgeable</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_durabilityDrain</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_durabilityPerLevel</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_equipDuration</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_equipStatusEffect</td>
<td><a href="StatusEffect">StatusEffect</a></td>
<td></td>
</tr>
<tr>
<td>m_food</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_foodBurnTime</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_foodColor</td>
<td><a href="https://docs.unity3d.com/ScriptReference/Color.html">UnityEngine.Color</a></td>
<td></td>
</tr>
<tr>
<td>m_foodRegen</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_foodStamina</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_helmetHideHair</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_hitEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td></td>
</tr>
<tr>
<td>m_hitTerrainEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td></td>
</tr>
<tr>
<td>m_holdAnimationState</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>m_holdDurationMin</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_holdStaminaDrain</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_holdStartEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td></td>
</tr>
<tr>
<td>m_icons</td>
<td><a href="https://docs.unity3d.com/ScriptReference/Sprite.html">UnityEngine.Sprite</a>[]</td>
<td></td>
</tr>
<tr>
<td>m_itemType</td>
<td><a href="ItemDrop.ItemData.ItemType">ItemDrop.ItemData.ItemType</a></td>
<td></td>
</tr>
<tr>
<td>m_maxDurability</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_maxQuality</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>m_maxStackSize</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>m_movementModifier</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_name</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>m_questItem</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_secondaryAttack</td>
<td>Attack</td>
<td></td>
</tr>
<tr>
<td>m_setName</td>
<td>string</td>
<td></td>
</tr>
<tr>
<td>m_setSize</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>m_setStatusEffect</td>
<td><a href="StatusEffect">StatusEffect</a></td>
<td></td>
</tr>
<tr>
<td>m_skillType</td>
<td><a href="Skills.SkillType">Skills.SkillType</a></td>
<td></td>
</tr>
<tr>
<td>m_spawnOnHit</td>
<td><a href="https://docs.unity3d.com/ScriptReference/GameObject.html">UnityEngine.GameObject</a></td>
<td></td>
</tr>
<tr>
<td>m_spawnOnHitTerrain</td>
<td><a href="https://docs.unity3d.com/ScriptReference/GameObject.html">UnityEngine.GameObject</a></td>
<td></td>
</tr>
<tr>
<td>m_startEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td></td>
</tr>
<tr>
<td>m_teleportable</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_timedBlockBonus</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_toolTier</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>m_trailStartEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td></td>
</tr>
<tr>
<td>m_triggerEffect</td>
<td><a href="EffectList">EffectList</a></td>
<td></td>
</tr>
<tr>
<td>m_trophyPos</td>
<td><a href="https://docs.unity3d.com/ScriptReference/Vector2Int.html">UnityEngine.Vector2Int</a></td>
<td></td>
</tr>
<tr>
<td>m_useDurability</td>
<td>bool</td>
<td></td>
</tr>
<tr>
<td>m_useDurabilityDrain</td>
<td>float</td>
<td></td>
</tr>
<tr>
<td>m_value</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>m_variants</td>
<td>int</td>
<td></td>
</tr>
<tr>
<td>m_weight</td>
<td>float</td>
<td></td>