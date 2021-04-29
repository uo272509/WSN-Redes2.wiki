Este programa ejecuta un servidor REST usando Flask.

Las librerías necesarias son las [del archivo requirements.txt](https://github.com/margual56/WSN-Redes2/blob/3a3b5adff03dc3b1ea09e7c65b340eec03d3117a/server/requirements.txt). Pycharm debería de reconocer el archivo e instalarlo todo automáticamente. <br/>
Si lo estás haciendo a mano, debes ejecutar el comando `pip install -r requirements.txt`.<br/>
Yo recomiendo crear un entorno virtual, pero no es una ley... cada uno que haga lo que quiera (ejemIvánejem).

Mientras tanto, puedes modificar los parámetros del archivo, que son:
* **Log**: El nombre del archivo en el que se registrarán todos los eventos _(no tiene por qué existir)_
* **PDBC** (Python Database Connector): El nombre de la base de datos _(no tiene por qué existir)_
* **server_dir**: La dirección del servidor superior (central). Si está vacío, se asume que este es el servidor central. Sino, todos los datos recibidos se procesarán y se reenviarán al servidor marcado.
* **shard**: El ID del shard. Se usa para registrarlo en la base de datos.

Una vez todos los paquetes estén instalados, sólo tienes que ejecutar el archivo de python, sin ningún argumento... aunque estaría bien pasar algunas cosas por argumentos, tomo nota para el futuro.<br/>
[El wrapper para la base de datos](https://github.com/margual56/WSN-Redes2/blob/3a3b5adff03dc3b1ea09e7c65b340eec03d3117a/server/Wrapper.py) se encarga de crearla si no existe, a partir [del esquema](https://github.com/margual56/WSN-Redes2/blob/3a3b5adff03dc3b1ea09e7c65b340eec03d3117a/server/database.sql).

A partir de este momento, todo funciona de forma autónoma. Te puedes comunicar con el servidor a través de la REST API, usando las direcciones:
* `/getid` [GET]: Devuelve el ID asignado a la máquina que mandó la petición. También almacena en la base de datos el dispositivo para futuras consultas y referencias desde los datos, junto con su IP y su shard, si tiene.
* `/receive_data` [POST]: Recive datos de un sensor u otro servidor, los parsea, los almacena en la base de datos y si hay definido un servidor central, reenvía los datos.

Cuando se para el servidor, se cierran tanto la base de datos como el archivo de logging de forma automática.