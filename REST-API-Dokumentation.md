# Links zur API-Dokumentation

Die REST API Dokumentation ist unter:  
[SwaggerUI](https://api.fae.archi-lab.io/team-3/swagger-ui/index.html?url=https://api.fae.archi-lab.io/team-3/v3/api-docs)

Und das json dazu unter:  
[Json](https://api.fae.archi-lab.io/team-3/v3/api-docs)

verfügbar.

--------------------

# ⚠⚠ Die untenstehende Dokumentation enthält den Stand vom 17.01.2020 und spiegelt nicht zwingend den aktuellen Stand wieder

<!-- Generator: Widdershins v3.6.6 -->

<h1 id="nachrichtensystem-api">Nachrichtensystem API v1</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

OpenAPI 3 Dokumentation des Nachrichtensystems 

Base URLs:

* <a href="https://api.fae.archi-lab.io/">https://api.fae.archi-lab.io/</a>

<h1 id="nachrichtensystem-api-nachricht">Nachricht</h1>

Nachricht API

## getAllNachrichten

<a id="opIdgetAllNachrichten"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/ausnahmesituation/nachrichten");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`GET /ausnahmesituation/nachrichten`

> Example responses

> 200 Response

<h3 id="getallnachrichten-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|Inline|

<h3 id="getallnachrichten-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## Alle Nachrichten einer Ausnahmesituationen abfragen

<a id="opIdgetAllNachrichtenByAusnahmesituation"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/ausnahmesituation/{ausnahmesituationId}/nachrichten");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`GET /ausnahmesituation/{ausnahmesituationId}/nachrichten`

<h3 id="alle-nachrichten-einer-ausnahmesituationen-abfragen-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ausnahmesituationId|path|string|true|none|

> Example responses

> 200 Response

```json
{}
```

<h3 id="alle-nachrichten-einer-ausnahmesituationen-abfragen-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|Inline|

<h3 id="alle-nachrichten-einer-ausnahmesituationen-abfragen-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## Nachricht für eine Ausnahmesituation erstellen

<a id="opIdaddNachrichtToAusnahmesituation"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/ausnahmesituation/{ausnahmesituationId}/nachrichten");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`POST /ausnahmesituation/{ausnahmesituationId}/nachrichten`

> Body parameter

```json
{
  "nachrichtId": "string",
  "text": "string",
  "ausnahmesituation": {
    "aunamesituationId": "string",
    "positionssenderId": "string",
    "text": "string",
    "nachrichten": [
      null
    ]
  },
  "antwort": {
    "antwortId": "string",
    "typ": "string"
  }
}
```

<h3 id="nachricht-für-eine-ausnahmesituation-erstellen-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ausnahmesituationId|path|string|true|none|
|body|body|[Nachricht](#schemanachricht)|false|none|

> Example responses

> 200 Response

```json
{
  "nachrichtId": "string",
  "text": "string",
  "ausnahmesituation": {
    "aunamesituationId": "string",
    "positionssenderId": "string",
    "text": "string",
    "nachrichten": [
      null
    ]
  },
  "antwort": {
    "antwortId": "string",
    "typ": "string"
  }
}
```

<h3 id="nachricht-für-eine-ausnahmesituation-erstellen-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|[Nachricht](#schemanachricht)|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="nachrichtensystem-api-ausnahmesituation">ausnahmesituation</h1>

Ausnahmesituation API

## getAllAusnahmesituationen

<a id="opIdgetAllAusnahmesituationen"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/ausnahmesituation");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`GET /ausnahmesituation`

> Example responses

> 200 Response

<h3 id="getallausnahmesituationen-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|Inline|

<h3 id="getallausnahmesituationen-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## Ausnahmesituation erstellen

<a id="opIdcreateAusnahmesituation"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/ausnahmesituation");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`POST /ausnahmesituation`

> Body parameter

```json
{
  "aunamesituationId": "string",
  "positionssenderId": "string",
  "text": "string",
  "nachrichten": [
    {
      "nachrichtId": "string",
      "text": "string",
      "ausnahmesituation": null,
      "antwort": {
        "antwortId": "string",
        "typ": "string"
      }
    }
  ]
}
```

<h3 id="ausnahmesituation-erstellen-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[Ausnahmesituation](#schemaausnahmesituation)|false|none|

> Example responses

> 200 Response

```json
{
  "aunamesituationId": "string",
  "positionssenderId": "string",
  "text": "string",
  "nachrichten": [
    {
      "nachrichtId": "string",
      "text": "string",
      "ausnahmesituation": null,
      "antwort": {
        "antwortId": "string",
        "typ": "string"
      }
    }
  ]
}
```

<h3 id="ausnahmesituation-erstellen-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|[Ausnahmesituation](#schemaausnahmesituation)|

<aside class="success">
This operation does not require authentication
</aside>

## Löschen einer Ausnahmesituationen

<a id="opIddeleteAusnahmesituation"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/ausnahmesituation/{ausnahmesituationId}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`DELETE /ausnahmesituation/{ausnahmesituationId}`

<h3 id="löschen-einer-ausnahmesituationen-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|ausnahmesituationId|path|string|true|none|

<h3 id="löschen-einer-ausnahmesituationen-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="nachrichtensystem-api-antwort">Antwort</h1>

Antwort API

## Antwort für eine Nachricht erstellen

<a id="opIdcreateAntwort"></a>

> Code samples

```java
URL obj = new URL("https://api.fae.archi-lab.io/nachricht/{nachrichtId}/antwort");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

`POST /nachricht/{nachrichtId}/antwort`

> Body parameter

```json
{
  "antwortId": "string",
  "typ": "string"
}
```

<h3 id="antwort-für-eine-nachricht-erstellen-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|nachrichtId|path|string|true|none|
|body|body|[Antwort](#schemaantwort)|false|none|

> Example responses

> 200 Response

<h3 id="antwort-für-eine-nachricht-erstellen-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|default response|[Antwort](#schemaantwort)|

<aside class="success">
This operation does not require authentication
</aside>

# Schemas

<h2 id="tocS_Antwort">Antwort</h2>
<!-- backwards compatibility -->
<a id="schemaantwort"></a>
<a id="schema_Antwort"></a>
<a id="tocSantwort"></a>
<a id="tocsantwort"></a>

```json
{
  "antwortId": "string",
  "typ": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|antwortId|string|false|none|none|
|typ|string|false|none|none|

<h2 id="tocS_AntwortTyp">AntwortTyp</h2>
<!-- backwards compatibility -->
<a id="schemaantworttyp"></a>
<a id="schema_AntwortTyp"></a>
<a id="tocSantworttyp"></a>
<a id="tocsantworttyp"></a>

```json
{
  "typ": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|typ|string|false|none|none|

<h2 id="tocS_Ausnahmesituation">Ausnahmesituation</h2>
<!-- backwards compatibility -->
<a id="schemaausnahmesituation"></a>
<a id="schema_Ausnahmesituation"></a>
<a id="tocSausnahmesituation"></a>
<a id="tocsausnahmesituation"></a>

```json
{
  "aunamesituationId": "string",
  "positionssenderId": "string",
  "text": "string",
  "nachrichten": [
    {
      "nachrichtId": "string",
      "text": "string",
      "ausnahmesituation": null,
      "antwort": {
        "antwortId": "string",
        "typ": "string"
      }
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|aunamesituationId|string|false|none|none|
|positionssenderId|string|false|none|none|
|text|string|false|none|none|
|nachrichten|[[Nachricht](#schemanachricht)]|false|none|none|

<h2 id="tocS_Nachricht">Nachricht</h2>
<!-- backwards compatibility -->
<a id="schemanachricht"></a>
<a id="schema_Nachricht"></a>
<a id="tocSnachricht"></a>
<a id="tocsnachricht"></a>

```json
{
  "nachrichtId": "string",
  "text": "string",
  "ausnahmesituation": {
    "aunamesituationId": "string",
    "positionssenderId": "string",
    "text": "string",
    "nachrichten": [
      null
    ]
  },
  "antwort": {
    "antwortId": "string",
    "typ": "string"
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|nachrichtId|string|false|none|none|
|text|string|false|none|none|
|ausnahmesituation|[Ausnahmesituation](#schemaausnahmesituation)|false|none|none|
|antwort|[Antwort](#schemaantwort)|false|none|none|

<h2 id="tocS_NachrichtText">NachrichtText</h2>
<!-- backwards compatibility -->
<a id="schemanachrichttext"></a>
<a id="schema_NachrichtText"></a>
<a id="tocSnachrichttext"></a>
<a id="tocsnachrichttext"></a>

```json
{
  "text": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|text|string|false|none|none|

<h2 id="tocS_Positionssender">Positionssender</h2>
<!-- backwards compatibility -->
<a id="schemapositionssender"></a>
<a id="schema_Positionssender"></a>
<a id="tocSpositionssender"></a>
<a id="tocspositionssender"></a>

```json
{
  "positionssenderId": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|positionssenderId|string|true|none|none|

