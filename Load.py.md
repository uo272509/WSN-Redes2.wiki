Este programa se conecta a la base de datos y recoge los datos para generar una gráfica. Está hecho "a prisa" y con la presentación de redes en mente. Es decir, está mal diseñado. Requiere modificaciones al código para cada use-case, sobre todo en cuanto al tipo de datos, título del gráfico, filtrado, etc.

Una vez el código se haya adaptado a las necesidades de los datos que se quieran representar, simplemente se ejecuta la función:
```
>>> from Load import LoadData
>>> LoadData("/path/to/the/database.db")
```

Suerte!