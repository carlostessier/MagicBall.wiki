## Layout inicial

1. Movemos el TextView del fragmento al medio
1. Borramos el contenido del TextView
1. Cambiamos el tamaño a 32 sp.
1. Añadimos un botón debajo del TextView que ocupe todo el ancho de la pantalla
1. Ponemos un marginTop de 36dp
1. Añadimos un texto que ponga "Haz tu pregunta"

# Accediendo a vistas desde el código

Ahora necesitamos acceder a las views en el layout del fragmento desde el código para manipularlas. De esta forma al tocar el botón mostrará una respuesta en la etiqueta del textview.

1. Declara una miembro estático de tipo TextView y otro de tipo Button. Android importa automáticamente las clases que necesite.

1. Vamos a modificar el método onCreateView y justo antes de `return rootView;` vamos a instanciar las variables de clase que acabamos de crear, utilizaremos `rootView.findViewByID()` y la referencia. Debemos pasarle por parámetro el ID de la View que queremos, esto lo realizamos mediante la clase R que contiene todos los IDs de nuestras views, por ejemplo R.id.textView.
findViewByID devuelve un objeto de tipo View, por lo que tendremos que hacer un casting al tipo de View que estamos instanciando.

## Añadiendo un OnClickListener al botón

Ahora tenemos que añadir un escuchador al botón, para que cada vez que se haga clic o se pulse se ejecute un trozo de código, en nuestro caso este código mostrará una respuesta en el TextView

1. Añadimos un listener al botón en el método onCreateView del fragmento, si escribimos setOnC automáticamente AndroidStudio completará el código, si escribimos new OnC también nos completará el código.

```

        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
            
            }
        });
```


1. El método llamará a un método estático de una clase llamada Prediction, llamado getPredictión(Context), que devolverá una de las siguientes predicciones del fichero values/string

```
<string-array name="predictions">
        <item>En mi opinión</item>
        <item>sí</item>
        <item>Es cierto</item>
        <item>Es decididamente así</item>
        <item>Probablemente</item>
        <item>Buen pronóstico</item>
        <item>Todo apunta a que sí</item>
        <item>Sin duda</item>
        <item>Sí</item>
        <item>Sí - definitivamente</item>
        <item>Debes confiar en ello</item>
        <item>Respuesta vaga, vuelve a intentarlo</item>
        <item>Pregunta en otro momento</item>
        <item>Será mejor que no te lo diga ahora</item>
        <item>No puedo predecirlo ahora</item>
        <item>Concéntrate y vuelve a preguntar</item>
        <item>No cuentes con ello</item>
        <item>Mi respuesta es no</item>
        <item>Mis fuentes me dicen que no</item>
        <item>Las perspectiva</item>
    </string-array>
```
## Clase Prediction

Está clase se encargará de devolver una predicción aleatoria mediante su único método String getPrediction(Context)

1. El método utilizará la clase Random para mostrar una predicción aleatorio
1. Para obtener el array utilizaremos la instrucción `context.getResources().getStringArray(R.array.predictions);`