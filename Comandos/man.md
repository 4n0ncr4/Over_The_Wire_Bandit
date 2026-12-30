# man
 
`man` (de *manual*) abre el manual de un comando directamente en la terminal. Ahí se explica para qué sirve, cómo se escribe y qué opciones acepta, es la primera parada cuando no recuerdas una opción o te encuentras con un comando nuevo, y no necesita internet porque las páginas están instaladas en el sistema.
 
## Usos
 
- **Consultar opciones:** saber qué hace cada opción de un comando.
- **Entender la sintaxis:** ver cómo y en qué orden se escribe.
- **Buscar comandos:** encontrar uno a partir de una palabra clave.
 
## Ejemplos
 
```bash
man ls        # abre el manual de ls
man ssh       # abre el manual de ssh
man man       # el manual del propio man
man -k copy   # busca páginas relacionadas con "copy"
```
 
## Moverse dentro del manual
 
- **Flechas** o **barra espaciadora:** avanzar.
- `/palabra` y Enter: buscar dentro de la página.
- `n`: ir al siguiente resultado.
- `q`: salir.
 
> **Nota:** algunos comandos internos del shell, como `cd`, pueden no tener página propia. En Bash usa `help cd`.
 