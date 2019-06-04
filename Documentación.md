## Consideraciones iniciales

<p>Luego de clonar el repositorio ejecutar: composer install</p>
**<strong>Es muy importante ejecutar los seeders definidos</strong>**
<h5>Los paquetes instalados son:</h5>
* CORS
* Laravel Passport
<br>
<p>Las colecciones retornadas poseen paginación</p>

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
<h4>EndPoit seguros, sin autenticación requerida:</h4>
<p><strong>api/front-persons : </strong><span>Para retornar un json con todas las personas almacenadas en la aplicación.</span></p>
<p><strong>api/front-person/{person} : </strong><span>Para retornar un json con la persona correspondiente al id pasado por parámetro en la url.</span></p>
<p><strong>api/front-movies : </strong><span>Retorna en formato todas las películas almacenadas en la aplicación</span></p>
<p><strong>api/front-movies/{movie} : </strong><span>Retorna un json con la pelicula correspondiente al id pasado por parámetro en la url.</s[an></p>
<h4>EndPoit con autenticación requerida:</h4>
<p><strong>api/login : </strong><span>Para realizar el login(email:mati@gmail.com; password:123123).</span></p>

