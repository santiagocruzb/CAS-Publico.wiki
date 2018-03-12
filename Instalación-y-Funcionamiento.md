# Instalación
### Python
Usé las mismas [instrucciones](https://github.com/IIC2233-2015-2/syllabus/wiki/Windows) que me dieron hace tiempo en la universidad universidad para instalar los package manager. Como se usará Python desde la terminal, la instalación es estricta y no es buscar en Google y bajar el primer link que aparezca.
En este orden:
1. [Instalación Chocolatey](https://github.com/IIC2233-2015-2/syllabus/wiki/Windows#chocolatey)
2. [Instalación de Python](https://github.com/IIC2233-2015-2/syllabus/wiki/Windows#python-3x)
Las probé y funcionan perfecto.

### API de Google y Credenciales.
Primero instalar la librería de Google Cloud
```cmd
pip install --upgrade google-cloud
```
Luego bajar e instalar el [SDK de Google Cloud](https://cloud.google.com/sdk/docs/quickstart-windows) que se usará para ingresar las credenciales. Este fue el método que yo usé y que funcionó bien. Existe la alternativa de bajar a mano un JSON que contiene las credenciales pero no me funcionó y el que se mencionará sí.
Al terminar la instalación, en la consola escribir ```gcloud init```. En el momento que pida **iniciar sesión**, aceptar e ingresar en el navegador que se abra usuario y clave. Una vez que esto ocurra en la consola, se dará paso a configurar la hora.
Una vez listo, seguir las 3 instrucciones que aparecen en [Creating a service account](https://cloud.google.com/docs/authentication/getting-started) que aparecen bajo la pestaña de **GCLOUD**. 
1. Para la instrucción 1, si es la primera vez que se instala, crear el **NAME** que se pide. Si no es la primera vez buscar usando el comando `gcloud iam service-account list`: lo que aparece antes del arroba en **EMAIL** es un NAME, por mucho que a la izquierda aparezca una columna. 
2. Para la instrucción 2, no es necesario escribir los `\` que salen. El `PROJECT ID` vendría siendo lo que aparece si se ejecuta `gcloud projects lists` en la consola. 
3. Para la instrucción 3_ de nuevo lo mismo de `\`. Luego de ejecutar esta instrucción con éxito se bajará en la carpeta donde está la consola actualmente un archivo que se llama *service-account.json*. Recomiendo dejarlo en una carpeta de difícil acceso (`C:\Windows\system32`) porque este debe quedarse fijo y no debe ser eliminado.
4. Por ultimo hay que setear la variable de entorno haciendo desde la consola pero como administrador:
```cmd
set GOOGLE_APPLICATION_CREDENTIALS=C:\Windows\system32\service-account.json
```
En el caso que se haya decidido mover el archivo JSON a la carpeta que recomendé. En caso de tener en otra carpeta el archivo, cambiar el PATH. Luego de esto, reiniciar el computador y en la consola (no administrador preferentemente ejecutar `set` y verificar que aparezca el PATH a este archivo)


### LaTeX
[Seguir las instrucciones oficiales de Latex para Windows](http://www.tug.org/texlive/)

### Librerías varias de Python
`pip install NOMBRE_LIBRERIA`
* pylatex
* openpyxl
* keras
* tensorflow
* matplotlib
* pandas
* sklearn
* h5py

# Preparación
## Excel
El programa está pensado para ser ejecutado cada mes para obtener los datos de este. Se usa como métrica el atributo `fecha_enviada`. 
1. En Excel se debe filtrar y obtener los datos correspondientes al mes de interés en cuestión. 
2. Una vez listo, se copia tanto el header como los datos del mes a un Excel nuevo.
3. Reemplazar todos los acentos mal escritos a mano con la función reemplazar (á, é, í, ó ,ú, ñ), y guardar el archivo como formato csv.

## CSV a JSON
La idea es transformar el CSV a JSON porque Python tiene problemas cargando acentos y ñ. Usaba al menos [este](http://www.convertcsv.com/csv-to-json.htm)
1. Abrir el CSV como texto (bloc de notas), copiar todo y pegarlo donde se puede en la página. 
2. Apretar convertir y bajar el archivo JSON a utilizar. Con esto debería estar todo listo para ejecutar el Python.
3. Cambiarle el nombre a `encuestas.json` y dejarlo en la carpeta indicada.

## Archivos y carpetas mínimas
* informes
* * excel
* * uso_ejecutivo
* * uso_interno
* json
* * encuestas.json
* modelo
* * `model.h5`
* * `modelo.json`
* * `objetos_serializados.donka`
* * `oraciones_usadas.donka`
* plantillaslatex
* * plantillas
* * * `ejecutivo.py`
* * * `uso_interno.py`
* `abrir.py`
* `informe.py`
* `latex.py`
* `main.py`
* `nlapi.py`
* `paso_api.py`
* `predicciones.py`


# Ejecución
![](https://raw.githubusercontent.com/santiagocruzb/CAS-Publico/master/carpeta.png)

Llegar en la carpeta donde se contenga el archivo `main.py`. Desde ahí abrir terminal de comandos (escribiendo `cmd` en la dirección. 

Dentro de la carpeta `json` se debe encontrar el archivo bajado de Preparación, con el nombre **encuestas.json**, si se encuentra con otro nombre este no se ejecutará bien.

Solo una vez que lo anterior esté como corresponde, ejecutar en la terminal de comandos: 
```cmd
python main.py
```

![](https://raw.githubusercontent.com/santiagocruzb/CAS-Publico/master/consola.png)

Si el archivo es bien leído, se debería ejecutar en un solo paso. En el caso de caerse entre medio (principalmente en la parte donde se consulta a la API de Google), volver a ejecutar el comando.

Como output se espera que se cree un archivo de excel que contenga el detalle del mes en cuestión (sobre encuestas e identidades), y gráficos que contengan datos de meses anteriores. También aparecerá un archivo `.pdf` que contiene información ejecutiva. El excel se encontrará dentro de las carpetas `informes/excel`, mientras que el **uso_ejecutivo.pdf** con el **uso_interno.pdf** estarán dentro de  `informes/informe_ejecutivo` e `informes/uso_interno` respectivamente.

De llegar a aparecer el siguiente error, significa que las credenciales para la API de Google no fueron configuradas correctamente.
```cmd
Traceback (most recent call last):
  File "categorias.py", line 6, in <module>
    client = language.LanguageServiceClient()
  File "C:\Python36\lib\site-packages\google\cloud\language_v1\gapic\language_se
rvice_client.py", line 92, in __init__
    scopes=self._DEFAULT_SCOPES)
  File "C:\Python36\lib\site-packages\google\api_core\grpc_helpers.py", line 132
, in create_channel
    credentials, _ = google.auth.default(scopes=scopes)
  File "C:\Python36\lib\site-packages\google\auth\_default.py", line 283, in def
ault
    raise exceptions.DefaultCredentialsError(_HELP_MESSAGE)
google.auth.exceptions.DefaultCredentialsError: Could not automatically determin
e credentials. Please set GOOGLE_APPLICATION_CREDENTIALS or
explicitly create credential and re-run the application. For more
information, please see
https://developers.google.com/accounts/docs/application-default-credentials.
```
Para solucionar esto, hay que volver a definir el usuario y clave de google justo antes de re-ejecutar el programa
```cmd
set GOOGLE_APPLICATION_CREDENTIALS=C:\Windows\system32\service-account.json
```
# Otros posibles errores
```cmd
(/usr/local/texlive/2015/texmf-dist/tex/latex/amsfonts/umsb.fd)
Underfull \hbox (badness 10000) in paragraph at lines 50--52


Underfull \hbox (badness 10000) in paragraph at lines 53--55

[1{/usr/local/texlive/2015/texmf-var/fonts/map/pdftex/updmap/pdftex.map}]
[2] [3] [4]
! Missing $ inserted.
<inserted text> 
                $
l.180 \par recepciã_
                     n - verde (1)
? 

```
Aquí ocurrió un problema con los raya abajo, simplemente apretar Enter cada vez que esto ocurra.


# Re-ejecución
Cuando se ejecuta el programa por primera vez, se va creando un archivo llamado `no_tocarAAAAMM.json`. El objetivo es que en caso que mientras se usa la API, si algo llega a fallar (un acento confunde a la API o parecido) no se pierda todo lo que se lleva. Si se vuelve a ejecutar, primero verá si existe el archivo `no_tocarAAAAMM.json` independiente si existe `encuestas.json`. 

Para la segunda ejecución hay que preocuparse que el archivo `no_tocarAAAAMM.json` no tenga ese nombre (es mejor no borrarlo ya que eventualmente puede tener información util). Recomiendo cambiarle el nombre a `usadoAAAAMM.json`. Solo una vez que esto haya sido realizado, borrar el antiguo archivo `encuestas.json`, y agregar el correspondiente al nuevo período. 

Re-ejecutar.
