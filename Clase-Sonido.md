La clase sonido hace uso de las librerías estándar de java, para esta he importado "InputStream, AudioSystem y Clip".

La primera es una clase del paquete de entrada y salida, y esta es utilizada para crear un objeto en el que poder almacenar la ruta donde se encuentra el archivo de sonido.
Como se puede observar en el constructor usamos el objeto path para conseguir un recuso a modo de stream ".getResourceAsStream(String direccion)" este método se le aplica a la clase principal de la aplicación, pero haciendo uso de .class, que hace referencia al objeto en ejecución de la clase a la que se le añade, y acceder a los métodos que se heredan de forma automática en java.

En el método reproducirSonido(int tiempo) vemos que se añade throws InterruptedException, esto lo hace automáticamente eclipse al hacer uso de Thread.sleep(int ms) y lo siguiente que podemos observar es un try{}catch(Exception e){} que eclipse también crea automáticamente. En el try ponemos lo que queremos intentar hacer en el catch lo que tiene que hacer el programa en caso de error.
aquí ya se hace uso de las otras dos clases

try:
1 se crea un objeto de la clase Clip, donde almacenaremos los datos del sonido antes de ser reproducido y con la clase AudioSystem se usa el método estático getClip() para obtener un clip de sonido vacío del sistema de audio.
2 se hace uso del método open(AudioInputStream path) del objeto de la clase Clip, como no tenemos objeto de Clase AudioInputStream se usa el método getAudioInputStream(String path) que devuelve un objeto de esa Clase
3 y por ultimo reproducimos el sonido
catch:
1 pintamos el error en la pantalla, lo normal es hacer uso del método printStackTrace() que muestra los detalles del error, los mensaje que muestra la terminal de java en rojo, pero como el try catch esta echo a mano solo pinto el tipo de error y así en caso de tener algun error solo vemos una linea avisando de que apuntamos a un objeto con contenido nulo.

Y por ultimo el Thread.sleep(int ms) se usa para pausar la ejecución del hilo en el que se ejecuta ente método, si la aplicación contiene menús que esperan a que el usuario introduzca datos, no es necesario usar este método, pero si vas a reproducir varios sonidos y no quieres que lo hagan al mismo tiempo tendrás que indicar el tiempo a esperar en milisegundos, normalmente la duración del sonido, o si por ejemplo es una forma de salir de la aplicación antes de que se cierre la aplicación tendremos que esperar a que el sonido se reproduzca.