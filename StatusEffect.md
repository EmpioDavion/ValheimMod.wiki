# StatusEffect


## Description:
Buffs or debuffs that are applied to characters, such as poison, rested, wet, burning, etc. 

## Variables
<table>
<tr>
<th>Variable</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>m_activationAnimation</td>
<td>string</td>
<td>The name of the animation to use when the buff is activated.</td>
</tr>
<tr>
<td>m_attributes</td>
<td>StatusAttribute</td>
<td>Special attributes for particular effects, attributes can be combined.</td>
</tr>
<tr>
<td>m_category</td>
<td>string</td>
<td>Used for tracking the type of buff, mainly used for food buffs.</td>
</tr>
<tr>
<td>m_character</td>
<td>Character</td>
<td>The character this buff is applied to.</td>
</tr>
<tr>
<td>m_cooldown</td>
<td>float</td>
<td>How long you must wait to apply the buff again.</td>
</tr>
<tr>
<td>m_cooldownIcon</td>
<td>bool</td>
<td>If the cooldown icon should be shown.</td>
</tr>
<tr>
<td>m_flashIcon</td>
<td>bool</td>
<td>If the icon should flash.</td>
</tr>
<tr>
<td>m_icon</td>
<td>Sprite</td>
<td>The icon to display for the buff.</td>
</tr>
<tr>
<td>m_isNew</td>
<td>bool</td>
<td>If the buff has been added this frame.</td>
</tr>
<tr>
<td>m_name</td>
<td>string</td>
<td>The display name of the buff.</td>
</tr>
<tr>
<td>m_repeatInterval</td>
<td>float</td>
<td>Displays the repeat message every X seconds if the value is greater than zero.</td>
</tr>
<tr>
<td>m_repeatMessage</td>
<td>string</td>
<td>The message to display every repeat interval.</td>
</tr>
<tr>
<td>m_repeatMessageType</td>
<td>MessageHud.MessageType</td>
<td>Where to display the repeat message on the screen.</td>
</tr>
<tr>
<td>m_startEffectInstances</td>
<td>EffectList</td>
<td>The visual effects that spawn when the buff is activated.</td>
</tr>
<tr>
<td>m_startEffects</td>
<td>EffectList</td>
<td>Which visual effects to spawn when the buff is activated.</td>
</tr>
<tr>
<td>m_startMessage</td>
<td>string</td>
<td>The message to display when the buff is activated.</td>
</tr>
<tr>
<td>m_startMessageType</td>
<td>MessageHud.MessageType</td>
<td>Where to display the start message on the screen.</td>
</tr>
<tr>
<td>m_stopEffects</td>
<td>EffectList</td>
<td>The visual effects that spawn when the buff expires.</td>
</tr>
<tr>
<td>m_stopMessage</td>
<td>string</td>
<td>The message to display when the buff expires.</td>
</tr>
<tr>
<td>m_stopMessageType</td>
<td>MessageHud.MessageType</td>
<td>Where to display the stop message on the screen.</td>
</tr>
<tr>
<td>m_time</td>
<td>float</td>
<td>How long the buff has been active.</td>
</tr>
<tr>
<td>m_tooltip</td>
<td>string</td>
<td>The description to display for the buff.</td>
</tr>
<tr>
<td>m_ttl</td>
<td>float</td>
<td>The duration of the buff, values less than or equal to zero last forever.</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>The internal name of the buff that is used to find the buff in the object database and in character buff lists.</td>
</tr>
</table>