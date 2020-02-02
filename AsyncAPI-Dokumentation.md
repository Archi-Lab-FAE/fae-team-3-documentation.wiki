# Nachrichtensystem - Eventing / ASyncApi documentation


Dies ist die Event-Dokumenation für das Nachrichtensystem. Die Events sind nach der in der  Global Decision [Event Structure](https://fae.archi-lab.io/global/2020/01/10/team-3-Event-Structure.html) festgelegten Struktur aufgebaut.

Weitere Erläuterungen zum Projekt können dem [Domain Vision Statement](https://github.com/Archi-Lab-FAE/fae-team-3-documentation) des Nachrichtensystems entnommen werden.


## Table of Contents




* [Channels](#channels)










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







    
      
<tr>
  <td>position </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>





<tr>
  <td>position.laengengrad </td>
  <td>number</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>position.breitengrad </td>
  <td>number</td>
  <td></td>
  <td><em>Any</em></td>
</tr>











    
      
<tr>
  <td>nachrichten </td>
  <td>array(object)</td>
  <td></td>
  <td><em>Any</em></td>
</tr>








<tr>
  <td>nachrichten.nachrichtenId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>nachrichten.kontaktperson </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>





<tr>
  <td>nachrichten.kontaktperson.id </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>nachrichten.kontaktperson.name </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>nachrichten.kontaktperson.vorname </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>nachrichten.kontaktperson.telefonnummer </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>nachrichten.kontaktperson.aktiv </td>
  <td>boolean</td>
  <td></td>
  <td><em>Any</em></td>
</tr>













<tr>
  <td>nachrichten.antwort </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>





<tr>
  <td>nachrichten.antwort.antwortId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>nachrichten.antwort.antwortTyp </td>
  <td>string</td>
  <td></td>
  <td><code>KANN_HELFEN</code>, <code>KANN_NICHT_HELFEN</code></td>
</tr>














    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "ausnahmesituationId": "f33c6cd8-1697-11ea-8d71-362b9e155667",
  "positionssenderId": "f33c6cd8-1697-11ea-8d71-362b9e155667",
  "text": "Alarmknopf Herbert wurde gedrückt.",
  "position": {
    "laengengrad": 51.02363,
    "breitengrad": 7.563658
  },
  "nachrichten": [
    {
      "nachrichtenId": "f33c6cd8-1697-11ea-8d71-362b9e155667",
      "kontaktperson": {
        "id": "6cc4e03-4437-4efa-b78d-47defe26e1bd",
        "name": "Maria",
        "vorname": "Mustermaria",
        "telefonnummer": "987654321",
        "aktiv": true
      },
      "antwort": {
        "antwortId": "6cc4e03-4437-4efa-b78d-47defe26e1bd",
        "antwortTyp": "KANN_HELFEN"
      }
    }
  ]
}
```








<a name="channel-team-3/nachricht"></a>





#### Channel Parameters







###  `publish` team-3/nachricht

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
  <td>nachrichtenId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>kontaktperson </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>





<tr>
  <td>kontaktperson.id </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>kontaktperson.name </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>kontaktperson.vorname </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>kontaktperson.telefonnummer </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>kontaktperson.aktiv </td>
  <td>boolean</td>
  <td></td>
  <td><em>Any</em></td>
</tr>











    
      
<tr>
  <td>antwort </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>





<tr>
  <td>antwort.antwortId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>









<tr>
  <td>antwort.antwortTyp </td>
  <td>string</td>
  <td></td>
  <td><code>KANN_HELFEN</code>, <code>KANN_NICHT_HELFEN</code></td>
</tr>











    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "nachrichtenId": "f33c6cd8-1697-11ea-8d71-362b9e155667",
  "kontaktperson": {
    "id": "6cc4e03-4437-4efa-b78d-47defe26e1bd",
    "name": "Maria",
    "vorname": "Mustermaria",
    "telefonnummer": "987654321",
    "aktiv": true
  },
  "antwort": {
    "antwortId": "6cc4e03-4437-4efa-b78d-47defe26e1bd",
    "antwortTyp": "KANN_HELFEN"
  }
}
```








<a name="channel-team-3/antwort"></a>





#### Channel Parameters







###  `publish` team-3/antwort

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
  <td>antwortId </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>







    
      
<tr>
  <td>antwortTyp </td>
  <td>string</td>
  <td></td>
  <td><code>KANN_HELFEN</code>, <code>KANN_NICHT_HELFEN</code></td>
</tr>







    
  </tbody>
</table>



###### Example of payload _(generated)_

```json
{
  "antwortId": "6cc4e03-4437-4efa-b78d-47defe26e1bd",
  "antwortTyp": "KANN_HELFEN"
}
```










