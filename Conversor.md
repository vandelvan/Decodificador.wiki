Clase para convertir asm-bin
## Funciones
### toAssembly
Toma el texto de el area de texto (binario), lo pone dentro de un arreglo de strings separados por salto de linea, llama al metodo `deleteComentarios` para eliminar comentarios marcados por `//` y a `completarInstruccion` para juntar las lineas dentro de una sola y comenzar a separar los registros y traducirlos a ensamblador

### toBinary
Toma el texto de el area de texto (ensamblador), lo pone dentro de un arreglo de strings separados por salto de linea, llama al metodo `deleteComentarios` para eliminar comentarios marcados por `#` y a `completarInstruccion` para juntar las lineas dentro de una sola y comenzar a separar los registros y traducirlos a binario

### getDataAsm
Regresa el texto en ensamblador

### getDataBin
Regresa el texto en binario

### deleteComentarios
Recorre el texto buscando `#` en caso de que sea ensamblador o `//` en caso de que sea binario y lo elimina

### completarInstruccion
Recorre cada 4 indices de arreglo para concatenar las instrucciones binarias