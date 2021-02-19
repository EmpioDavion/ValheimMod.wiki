Defines a list of ingredients and a product to make with them.

## Variables
<table>
<tr>
<th>Variable</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>m_amount</td>
<td>int</td>
<td>The amount of the product item that is created each craft.</td>
</tr>
<tr>
<td>m_craftingStation</td>
<td><a href="CraftingStation">CraftingStation</a></td>
<td>The crafting station that is required to craft the recipe.</td>
</tr>
<tr>
<td>m_enabled</td>
<td>bool</td>
<td>If the recipe is visible to the player.</td>
</tr>
<tr>
<td>m_item</td>
<td><a href="ItemDrop">ItemDrop</a></td>
<td>The item the recipe will create from the ingredients.</td>
</tr>
<tr>
<td>m_minStationLevel</td>
<td>int</td>
<td>The minimum level of the <a href="CraftingStation">CraftingStation</a> needed to craft the recipe.</td>
</tr>
<tr>
<td>m_repairStation</td>
<td><a href="CraftingStation">CraftingStation</a></td>
<td>The crafting station that is required to repair or upgrade the recipe product.</td>
</tr>
<tr>
<td>m_resources</td>
<td><a href="Piece.Requirement">Piece.Requirement</a>[]</td>
<td>The list of requirements to craft the recipe.</td>
</tr>
</table>