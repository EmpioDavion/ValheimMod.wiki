# ItemDrop.ItemData

The instance of an item in the inventory of a creature/player. The item will be contained in an <a href="ItemDrop">ItemDrop</a> when the item is dropped out of the inventory.

## Variables
<table>
<tr>
<th>Variable</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>m_crafterID</td>
<td>long</td>
<td>The ID of the player who crafted the item.</td>
</tr>
<td>m_crafterName</td>
<td>string</td>
<td>The name of the player who crafted the item.</td>
</tr>
<tr>
<td>m_dropPrefab</td>
<td>GameObject</td>
<td>The object that spawns when the item is dropped.</td>
</tr>
<tr>
<td>m_durability</td>
<td>float</td>
<td>How much the item can be used before it needs to be repaired.</td>
</tr>
<tr>
<td>m_equiped</td>
<td>bool</td>
<td>If the item is equipped.</td>
</tr>
<tr>
<td>m_gridPos</td>
<td>Vector2i</td>
<td>The location of the item in the inventory.</td>
</tr>
<tr>
<td>m_lastAttackTime</td>
<td>float</td>
<td>The last time the item was used to attack.</td>
</tr>
<tr>
<td>m_lastProjectile</td>
<td>GameObject</td>
<td>The last projectile that was created by the item.</td>
</tr>
<tr>
<td>m_quality</td>
<td>int</td>
<td>The rank/level of the item.</td>
</tr>
<tr>
<td>m_shared</td>
<td><a href="ItemDrop.ItemData.SharedData">ItemDrop.ItemData.SharedData</a></td>
<td>Contains information shared between all instances of the item.</td>
</tr>
<tr>
<td>m_stack</td>
<td>int</td>
<td>The number of items in the stack.</td>
</tr>
<tr>
<td>m_variant</td>
<td>int</td>
<td>Used for different types of the same item.</td>
</tr>
</table>