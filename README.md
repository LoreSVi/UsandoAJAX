# AJAX (Asincrónico JavaScript and XML)

## Body
Crear los elementos en HTML: el botón y el contenedor donde se mostrarán los datos (resultado).

```html
<h1>Ejemplo AJAX de datos</h1>
<button id="cargarDatos">Cargar chiste</button>
<div id="resultado">Aquí mostramos los chistes</div>
Scritp
1- Seleccionar el botón y el contenedor de resultados a través de sus identificadores. (almacenandolo en constantes/variables)
        const boton = document.getElementById('cargarDatos');
        const resultado = document.getElementById('resultado');

2- Añadir un escuchador de eventos que nos va a permitir que el botón pueda ejecutar una función al hacer click sobre el.
boton.addEventListener('click', () => {

                 });

3-definir la URL de la API de ejemplo. Esta API va a devolver los datos de un post.
boton.addEventListener('click', () => {
const url ="https://v2.jokeapi.dev/joke/Any?lang=es";

(entonces al escuchar el evento click va a esa url)

4-Ahora vamos a ultilizar la función de la petición AJAX, que se llama fetch.
hago la petición a la url y se va a obtener una respuesta
fetch(url)
y cuando se recibe la respuesta se va a ejecutar el siguiente bloque
entonces voy a poner .then (que es lo que se va a ejecutar cuando reciba la respuesta)

           fetch(url)
                .then(response =>{
                    if(!response.ok){
                    throw new Errror('Error en la peticion');
                }
                return response.json();
             })

Si la respuesta No es OK, entonces voy a mostrar un mensaje de error, (con el código throw new Errror que lo vamos a capturar más adelante).
Encambio, si la respuesta es correcta, vamos a convertir el cuerpo de la respuesta en un formato JSON.
}
return response.json();
})
5- Una vez convertidos los datos en un formato JSON, vamos a ejecutar otro bloque de código..
Vamos a actualizar el contenido del div con los datos obtenidos de la URL.
.then((data) => {
            resultado.innerHTML = `<h2>${data.setup}</h2><p>${data.delivery}</p>`;
          })
          .catch((error) => {
            resultado.innerHTML = "Error al cargar los datos";
          });
      });

(Data.setup y data.delivery los traigo del json de la url )
Ej {
"error": false,
"category": "Programming",
"type": "twopart",
"setup": "¿Qué es el hardware?",
"delivery": "El que recibe los golpes cuando falla el software.",
"flags": {
"nsfw": false,
"religious": false,
"political": false,
"racist": false,
"sexist": false,
"explicit": false
},
"safe": true,
"id": 4,
"lang": "es"
}

6-Ahora vamos a manejar y capturar cualquier error que se haya ocurrido durante la petición o durante el procesamiento de datos, para eso existe el catch.
.catch(error => {
resultado.innerHTML = 'Error al cargar los datos';
});
