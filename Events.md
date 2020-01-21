# Nachrichtensystem - Eventing 0.0.1 documentation

Dies ist die Event-Dokumenation für das Nachrichtensystem. Weitere Erläuterungen zum Projekt können dem [Domain Vision Statement](https://github.com/Archi-Lab-FAE/fae-team-3-documentation) entnommen werden.

## Channels



<a name="channel-team-3/ausnahmesituation"></a>





#### Channel Parameters







###  `publish` team-3/ausnahmesituation

#### Message






##### Headers




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>id </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>key </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>version </td>
  <td>integer</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>timestamp </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
  </tbody>
</table>



###### Example of headers _(generated)_

```json
{
  "id": "65cf7091-e3ac-48e7-8553-c329490aae5c",
  "key": "65cf7091-e3ac-48e7-8553-c329490aae5c",
  "version": 42,
  "timestamp": "2019-09-13T23:30:52.123Z",
  "type": "ausnahmesituation-passiert"
}
```




##### Payload




<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
    
      
<tr>
  <td>ausnahmesituationId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>positionssenderId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>text </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "ausnahmesituationId": "f33c6cd8-1697-11ea-8d71-362b9e155667",
  "positionssenderId": "f33c6cd8-1697-11ea-8d71-362b9e155667",
  "text": "Alarmknopf Herbert wurde gedrückt."
}
```










