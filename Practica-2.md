1. Movemos el TextView del fragmento al medio
1. Borramos el contenido del TextView
1. Cambiamos el tamaño a 32 sp.
1. Añadimos un botón debajo del TextView que ocupe todo el ancho de la pantalla
1. Ponemos un marginTop de 36dp
1. Añadimos un texto que ponga "Haz tu pregunta"


# Añadiendo un OnClickListener al botón

1. Añadimos un listener al botón en el método onCreateView del fragmento

```
Button button = (Button) rootView.findViewById(R.id.button);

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

 1. El método utilizará la clase Random para mostrar una predicción aleatorio y obtendrá el array con la instrucción `        context.getResources().getStringArray(R.array.predictions);
`
