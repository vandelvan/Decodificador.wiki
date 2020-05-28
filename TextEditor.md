Esta clase contiene todos los componentes visuales necesarios para el Editor de texto y su uso.
## Funciones
### guardarComo
Metodo para "Guardar como"
Abre la ventana emergente para elegir un nombre para nuestro archivo y si queremos guardarlo como un archivo `.txt`, `.mem` o `.asm`
### guardarNormalActionPerformed
Guarda el archivo ya abierto
### resetActionPerformed
Reinicia el editor de texto para dejarlo en blanco
### abrirArchivo
Abre el selector de archivos y te permite abrir un archivo seleccionado valido dentro de el editor de texto
### convertActionPerformed
Convierte el archivo/texto de el editor a binario
### convertBackActionPerformed
Convierte el archivo/texto de el editor a ensamblador
### comprobarSeleccionado
Bloquea el boton "Guardar" en caso de que sea un archivo nuevo