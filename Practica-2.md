1. Movemos el TextView del fragmento al medio
1. Borramos el contenido del TextView
1. Cambiamos el tamaño a 32 sp.
1. Añadimos un botón debajo del TextView que ocupe todo el ancho de la pantalla
1. Añadimos un texto que ponga "Haz tu pregunta"


# Añadiendo un OnClickListener al botón

1. Añadimos al botón en el atributo onclick el método makePrediction
1. Creamos en el fragmento un nuevo método makePrediction(View v) que será llamado al pulsar el botón
1. El método llamará a un método estático de una clase llamada Prediction, llamado getPredictión, que devolverá una de las siguientes predicciones:

* En mi opinión, sí
* Es cierto
* Es decididamente así
* Probablemente
* Buen pronóstico
* Todo apunta a que sí
* Sin duda
* Sí
* Sí - definitivamente
* Debes confiar en ello
* Respuesta vaga, vuelve a intentarlo
* Pregunta en otro momento
* Será mejor que no te lo diga ahora
* No puedo predecirlo ahora
* Concéntrate y vuelve a preguntar
* No cuentes con ello
* Mi respuesta es no
* Mis fuentes me dicen que no
* Las perspectiva

 