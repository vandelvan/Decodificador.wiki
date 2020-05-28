Clase para interpretar las instrucciones del MIPS
## Funciones
### opcodeFunction
Recibe como parámetro la instruccion en ensamblador a interpretar y regresa un arreglo de Strings con el opCode y function correspondientes

### memSpace
Recibe el apuntador a memoria de ensamblador en cualquiera de sus formas validas (ejemplo: $0 o $zero) y regresa el espacio en memoria correspondiente en binario

### getInstR
Recibe el codigo function en binario de una instruccion tipo R y regresa la instruccion correspondiente de ensamblador

### getInstIJ
Recibe el código opCode en binario de una instrucción tipo I o J (o el caso especial de BITSWAP que incluye opCode) y regresa la instrucción correspondiente de ensamblador

### memSpaceToString
Recibe el espacio en memoria en binario y lo transforma al apuntador en ensamblador

### intBin
Transforma un numero entero en binario y le agrega 0's necesarios dependiendo los que se necesiten para inmediato o saltos
