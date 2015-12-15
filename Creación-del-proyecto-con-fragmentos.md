## Crear el proyecto

1. Abre Android Studio, si existe alguna actualización disponible, instalala.
1. Selecciona File-> New Proyect
1. Introduce el nombre de tu aplicación, Magic Ball
1. En nombre del dominio de la compañía, introduce uno válido, por ejemplo tu nombre y apellidos del dominio .es, de esta forma creará de forma automática el nombre del paquete con la nomenclatura de java, es posible cambiarlo más adelante pero mejor dejarlo correcto en este momento.
1. Automáticamente te definirá la ruta del proyecto, vamos a dejarlo con ese valor por defecto.
1. Pulsamos Next
1. Ahora debemos elegir a qué dispositivo está dirigido, lo dejaremos en teléfono y tablet.
1. Elegimos la 4.6 como API mínimo.
1. Pulsamos Next.
1. Dejaremos seleccionada Balcn Activity y marcar el checkbox "Use a fragment"
1. Pulsamos Finish
1. Android tardará un minuto en construir el proyecto.
1. Android por defecto muestra un consejo del día, que puedes cerrar, deja activado el check para mostrarlo la próxima vez pues son muy útiles.


Abrimos la actividad y dejamos solo el método onCreate que quedará así


```
   @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        if (savedInstanceState == null) {
            getSupportFragmentManager().beginTransaction()
                    .add(R.id.container, new MainActivityFragment())
                    .commit();
        }

    }
```


Después modifica el layout de la actividad activity_main para que muestre el fragmento :

```

<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:id="@+id/container">

</FrameLayout>

```

Ahora modificamos el fragmento y en el método onCreateView lo dejamos de la siguiente manera:

```
@Override
        public View onCreateView(LayoutInflater inflater, ViewGroup container,
                                 Bundle savedInstanceState) {

            View rootView = inflater.inflate(R.layout.fragment_main, container, false); 

            return rootView;
        }
```
Por último eliminamos la siguiente línea del layout del framento: ``tools:showIn="@layout/activity_main"`` y borramos el layout content_main.