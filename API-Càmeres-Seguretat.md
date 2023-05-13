Crides de la nostra Api de Laravel
### GET
* /api/cameres_seguretat
* /api/cameres_seguretat/{id_cam_seguretat}
* /api/location/{lat}/{lon}
* /api/ubicacio_exacta/{id_cam_seguretat}
* /api/help

### POST
* /api/cameres_seguretat
* /api/filter

### PUT/PATCH OR DELETE
* /api/cameras_seguretat/{id_cam_seguretat}  

<br>

# GET
#### cameres_seguretat
```
Obtenim tota la informació de cadascuna de les càmeres.
```
<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L18">Veure codi del CameresController@cameres_seguretat</a>
</p>

<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
		<tr>
			<th colspan="3">GET /api/cameres_seguretat</th>
		</tr>
	</tbody>
</table>

<table role="table">
    <tbody>
        <tr>
            <th colspan="3">Response: JSON</th>
        </tr>
        <tr>
            <th colspan="3">GET /api/cameres_seguretat</th>
        </tr>
        <tr>
            <th>Param</th>
            <th>Values</th>
            <th>Exemple Values</th>
        </tr>
        <tr>
            <td>id_cam_seguretat</td>
            <td>bigInteger</td>
            <td>333333</td>
        </tr>
        <tr>
            <td>codi_cam_seguretat</td>
            <td>string</td>
            <td>wola</td>
        </tr>
        <tr>
            <td>tipus_cam_seguretat</td>
            <td>string</td>
            <td>Càmera mòbil</td>
        </tr>
        <tr>
            <td>num_cam_seguretat</td>
            <td>string</td>
            <td>null</td>
        </tr>
        <tr>
            <td>codi_suport</td>
            <td>string</td>
            <td>Mastil</td>
        </tr>
        <tr>
            <td>codi_districte</td>
            <td>integer</td>
            <td>3</td>
        </tr>
        <tr>
            <td>nom_districte</td>
            <td>string</td>
            <td>Sants-Montjuïc</td>
        </tr>
        <tr>
            <td>codi_barri</td>
            <td>integer</td>
            <td>12</td>
        </tr>
        <tr>
            <td>nom_barri</td>
            <td>string</td>
            <td>la Marina del Prat Vermell</td>
        </tr>
        <tr>
            <td>X_ETRS89</td>
            <td>bigInteger</td>
            <td>426462403</td>
        </tr>
        <tr>
            <td>Y_ETRS89</td>
            <td>bigInteger</td>
            <td>4576869858</td>
        </tr>
        <tr>
            <td>longitud</td>
            <td>double</td>
            <td>2.1210822</td>
        </tr>
        <tr>
            <td>latitud</td>
            <td>double</td>
            <td>41.3399628</td>
        </tr>
        <tr>
            <td>data_alta</td>
            <td>date</td>
            <td>2000-01-01</td>
        </tr>
    </tbody>
</table>


```
"ETRS89 (Sistema de Referència Terrestre Europeu 1989) és un sistema de coordenades geodèsiques utilitzat
per representar posicions a la superfície de la Terra.

El valor "X_ETRS89" indica la coordenada horitzontal (est-oest) de la ubicació de la càmera, i el valor 
de "Y_ETRS89" representa la coordenada vertical (nord-sud).

```
### OR
```
Obtenim tota la informació de la càmera amb l'ID que estem filtrant.
```
<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L133">Veure codi del CameresController@cameres_seguretat</a>
</p>
<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
		<tr>
			<th colspan="3">GET /api/cameres_seguretat/{id_cam_seguretat}</th>
		</tr>
		<tr>
			<th>Param</th>
			<th>Values</th>
			<th>Description</th>
		</tr>
		<tr>
			<td>id_cam_seguretat</td>
			<td>integer</td>
			<td>ID de la càmara de la que volem informació</td>
		</tr>
	</tbody>
</table>


<table role="table">
    <tbody>
        <tr>
            <th colspan="3">Response: JSON</th>
        </tr>
        <tr>
            <th colspan="3">GET /api/cameres_seguretat/{id_cam_seguretat}</th>
        </tr>
        <tr>
            <th>Param</th>
            <th>Values</th>
            <th>Description</th>
        </tr>
        <tr>
            <th colspan="3">La resposta és la mateixa que la petició de cameres_seguretat general però d'una sola càmera en concret</th>
        </tr>
    </tbody>
</table>
<p><br></p>

***

#### location
```
Recupera la ubicació geogràfica a partir de les coordenades de latitud i longitud proporcionades.
Retorna les dades d'adreça trobades en format JSON.
```
<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L26">Veure codi del CameresController@location</a>
</p>
<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
		<tr>
			<th colspan="3">GET /api/location/{lat}/{lon}</th>
		</tr>
		<tr>
			<th>Param</th>
			<th>Values</th>
			<th>Description</th>
		</tr>
		<tr>
			<td>lat</td>
			<td>double</td>
			<td>latitud</td>
		</tr>
                <tr>
			<td>lon</td>
			<td>double</td>
			<td>longitud</td>
		</tr>
	</tbody>
</table>

<table role="table">
    <tbody>
        <tr>
            <th colspan="3">Response: JSON</th>
        </tr>
        <tr>
            <th colspan="3">GET /api/location/{lat}/{lon}</th>
        </tr>
        <tr>
            <th>Param</th>
            <th>Values</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>status</td>
            <td>"OK" / "ERROR"</td>
            <td>Estat intern de la consulta/acció</td>
        </tr>
        <tr>
            <td>road</td>
            <td>string</td>
            <td>Vía de acceso</td>
        </tr>
        <tr>
            <td>neighbourhood</td>
            <td>string</td>
            <td>Barri</td>
        </tr>
        <tr>
            <td>city</td>
            <td>string</td>
            <td>Ciutat</td>
        </tr>
        <tr>
            <td>county</td>
            <td>string</td>
            <td>Regió</td>
        </tr>
        <tr>
            <td>state_district</td>
            <td>string</td>
            <td>Districte</td>
        </tr>
        <tr>
            <td>ISO3166-2-lvl6</td>
            <td>string</td>
            <td>Codi de nivell 6 ISO 3166-2</td>
        </tr>
        <tr>
            <td>state</td>
            <td>string</td>
            <td>Comunitat autònoma</td>
        </tr>
        <tr>
            <td>ISO3166-2-lvl4</td>
            <td>string</td>
            <td>Codi de nivell 4 ISO 3166-2</td>
        </tr>
        <tr>
            <td>postcode</td>
            <td>integer</td>
            <td>Codi Postal</td>
        </tr>
        <tr>
            <td>country</td>
            <td>string</td>
            <td>País</td>
        </tr>
        <tr>
            <td>country_code</td>
            <td>string</td>
            <td>Codi Pais</td>
        </tr>
    </tbody>
</table>
<p><br></p>

***

#### ubicacio_exacta

```
A partir de l'ID de càmera de seguretat, aquesta funció recupera la ubicació geogràfica precisa de la càmera.
```
<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L51">Veure codi del CameresController@ubicacio_exacta</a>
</p>
<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
		<tr>
			<th colspan="3">GET /api/ubicacio_exacta/{id_cam_seguretat}</th>
		</tr>
		<tr>
			<th>Param</th>
			<th>Values</th>
			<th>Description</th>
		</tr>
		<tr>
			<td>id_cam_seguretat</td>
			<td>integer</td>
			<td>ID de la càmara de la que volem informació</td>
		</tr>
	</tbody>
</table>


<table role="table">
    <tbody>
        <tr>
            <th colspan="3">Response: JSON</th>
        </tr>
        <tr>
            <th colspan="3">GET /api/ubicacio_exacta/{id_cam_seguretat}</th>
        </tr>
        <tr>
            <th>Param</th>
            <th>Values</th>
            <th>Description</th>
        </tr>
        <tr>
            <th colspan="3">La resposta és la mateixa que la petició de location</th>
        </tr>
    </tbody>
</table>
<p><br></p>

***

#### help

```
Obté tota la informació de cadascuna de les rutes que tenim habilitades per fer consultes, 
en concret la ruta, els mètodes, els paràmetres i la descripció.
```

<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L202">Veure codi del CameresController@help</a>
</p>

<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
		<tr>
			<th colspan="3">GET /api/help</th>
		</tr>
	</tbody>
</table>


<table role="table">
    <tbody>
        <tr>
            <th colspan="3">Response: JSON</th>
        </tr>
        <tr>
            <th colspan="3">GET /api/help</th>
        </tr>
        <tr>
            <th>Param</th>
            <th>Values</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>uri</td>
            <td>string</td>
	    <td>Ruta de la request</td>
	</tr>
        <tr>
            <td>methods</td>
            <td>metode</td>
	    <td>Mètodes HTTP que utilitza la request</td>
	</tr>
        <tr>
            <td>parameters</td>
            <td>integer</td>
	    <td>Paràmetres que utilitza la request</td>
	</tr>
        <tr>
            <td>description</td>
            <td>string</td>
	    <td>Descripció de la request</td>
	</tr>
    </tbody>
</table>
<p><br></p>

***

# POST
#### cameres_seguretat

```
Insereix dades a la base de dades. Les dades JSON han de contenir totes les columnes de la taula 
i els paràmetres han de coincidir amb els noms de les columnes.
```

<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L72">Veure codi del CameresController@cameres_seguretat[POST]</a>
</p>

<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
                <tr>
			<th colspan="3">POST /api/filter</th>
		</tr>
                <tr>
                        <th colspan="3">JSON Request example</th>
                </tr>
	</tbody>
</table>

```
{
    "id_cam_seguretat": 333334,
    "codi_cam_seguretat": "marcos",
    "tipus_cam_seguretat": "Càmera mòbil",
    "num_cam_seguretat": null,
    "codi_suport": "Mastil",
    "codi_districte": 3,
    "nom_districte": " Sants-Montjuïc",
    "codi_barri": 12,
    "nom_barri": "la Marina del Prat Vermell",
    "X_ETRS89": 426462403,
    "Y_ETRS89": 4576869858,
    "longitud": 2.1210822,
    "latitud": 41.3399628,
    "data_alta": "2000-01-01"
}
```

<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Response: JSON</th>
		</tr>
                <tr>
			<th colspan="3">POST /api/filter</th>
		</tr>
                <tr>
                        <th colspan="3">JSON Response example</th>
                </tr>
	</tbody>
</table>

```
{
    "status": "OK"
}

```

```
{
    "status": "ERROR"
}

```
<p><br></p>

***

#### filter

```
Filtra els registres de la taula càmeres segons els paràmetres proporcionats a la sol·licitud.
Els paràmetres s'han d'enviar en format JSON i han de coincidir amb els noms de les columnes de la taula.
Torna una llista de resultats que coincideixen amb els criteris de filtratge.
```
<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L106">Veure codi del CameresController@filter</a>
</p>

<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
                <tr>
			<th colspan="3">POST /api/filter</th>
		</tr>
                <tr>
                        <th colspan="3">JSON Request example</th>
                </tr>
	</tbody>
</table>

```
{
    "codi_cam_seguretat": "wola"
}
```

<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Response: JSON</th>
		</tr>
                <tr>
			<th colspan="3">POST /api/filter</th>
		</tr>
                <tr>
                        <th colspan="3">JSON Response example</th>
                </tr>
	</tbody>
</table>

```
{
    "id_cam_seguretat": 333333,
    "codi_cam_seguretat": "wola",
    "tipus_cam_seguretat": "Càmera mòbil",
    "num_cam_seguretat": null,
    "codi_suport": "Mastil",
    "codi_districte": 3,
    "nom_districte": "Sants-Montjuïc",
    "codi_barri": 12,
    "nom_barri": "la Marina del Prat Vermell",
    "X_ETRS89": 426462403,
    "Y_ETRS89": 4576869858,
    "longitud": 2.1210822,
    "latitud": 41.3399628,
    "data_alta": "2000-01-01"
}

```

# PUT/PATCH OR DELETE

#### cameras_seguretat

```
PUT/PATCH: Actualitzem la informació de la càmera específica identificada amb l'ID que estem filtrant.
```

```
DELETE: Esborrem la informació de la càmera específica identificada amb l'ID que estem filtrant.
```

<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L156">Veure codi del CameresController@cameres_seguretat[PUT/PATCH]</a>
</p>

<p>
    <a href="https://github.com/UF4Abraham/UF4_Abraham/blob/main/app/Http/Controllers/CameresController.php#L187">Veure codi del CameresController@cameres_seguretat[DELETE]</a>
</p>


<table role="table">
	<tbody>
		<tr>
			<th colspan="3">Request</th>
		</tr>
		<tr>
			<th colspan="3">PUT/PATCH OR DELETE /api/cameres_seguretat/{id_cam_seguretat}</th>
		</tr>
                <tr>
                        <th>Param</th>
                        <th>Values</th>
                        <th>Description</th>
                </tr>
                <tr>
	                <td>id_cam_seguretat</td>
	                <td>integer</td>
	                <td>ID de la càmara que volem la informació</td>
                </tr>
	</tbody>
</table>

<table role="table">
    <tbody>
        <tr>
            <th colspan="3">Response: JSON</th>
        </tr>
        <tr>
            <th colspan="3">PUT/PATCH OR DELETE /api/cameres_seguretat</th>
        </tr>
        <tr>
            <th>Param</th>
            <th>Values</th>
            <th>Exemple Values</th>
        </tr>
        <tr>
	    <td>status</td>
	    <td>"OK" / "ERROR"</td>
	    <td>Estat intern de la consulta/acció</td>
        </tr>
    </tbody>
</table>



