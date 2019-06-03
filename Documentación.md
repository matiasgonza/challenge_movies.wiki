## Consideraciones iniciales

<p>Luego de clonar el repositorio ejecutar composer install</p><br>
<p>Las colecciones poseen paginación</p><br>

### Descripción endpoints

<p>Ejemplo de modelo</p><br>
<pre>{
    "data": {
        "id": 2,
        "movies_as_actor_actress": null,
        "movies_as_director": null,
        "movies_as_producer": null,
        "first_name": "Ryder Turcotte",
        "last_name": "Marquardt",
        "aliases": "Ryder_Turcotte_783",
        "created_at": "2019-06-03 00:54:08",
        "updated_at": "2019-06-03 00:54:08"
    }
}</pre> <br>

<p>Ejemplo de colección</p><br>
<pre>{
    "current_page": 1,
    "data": [
        {
            "id": 1,
            "movies_as_actor_actress": null,
            "movies_as_director": null,
            "movies_as_producer": null,
            "first_name": "Ms. Estelle Gerhold",
            "last_name": "Keebler",
            "aliases": "Ms._Estelle_Gerhold_455",
            "created_at": "2019-06-03 00:54:08",
            "updated_at": "2019-06-03 00:54:08"
        },
        {
            "id": 10,
            "movies_as_actor_actress": null,
            "movies_as_director": null,
            "movies_as_producer": null,
            "first_name": "Tess Kulas",
            "last_name": "Willms",
            "aliases": "Tess_Kulas_938",
            "created_at": "2019-06-03 00:54:08",
            "updated_at": "2019-06-03 00:54:08"
        }
    ],
    "first_page_url": "1?page=1",
    "from": 1,
    "last_page": 6,
    "last_page_url": "1?page=6",
    "next_page_url": "1?page=2",
    "path": "1",
    "per_page": 10,
    "prev_page_url": null,
    "to": 10,
    "total": 57
}</pre><br>

/front-persons
<p>Retorna un json con todas las personas almacenadas en la aplicación</p><br>

/front-person/{person}<br>
<p>Retorna un json con la persona correspondiente al id pasado por parámetro en la url</p><br>

/front-movies<br>
<p>Retorna en formato todas las películas almacenadas en la aplicación</p><br>

/front-movies/{movie}<br>
<p>Retorna un json con la pelicula correspondiente al id pasado por parámetro en la url</p><br>


