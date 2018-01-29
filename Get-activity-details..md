## Description
(GET) This method will return single activity details. Requires a request token.

## Resource URL
/{api-version}/activities/:id

## Parameters
<table>
<tr>
<td valign="top"><b>uploadid</b><br><i>required</i></td>
<td>The upload ID of the model to get status information for.<br><br><i>Example: d04f811d6631f8cc042bea9c97a8aa00</i></td>
</tr>
</table>
## Response Fields
<table>
<tr>
<td valign="top"><b>activities</b></td>
<td>Array of activites (without loging history). Each of them contains name, desc, type, color, icon. If one of the fields will be not defined by user - server will complete it with default values.</td>
</tr>
</table>