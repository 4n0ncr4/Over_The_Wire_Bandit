# help
 
`help` muestra la ayuda de los comandos internos de Bash, es decir, los que forman parte del propio shell y no son programas aparte, como `cd`, `echo` o `exit`. Esos comandos no suelen tener una página de manual propia, así que `help` es la forma rápida de ver su sintaxis y sus opciones sin salir de la terminal.
 
## Usos
 
- **Consultar comandos internos:** saber cómo funcionan `cd`, `echo`, `read` y otros.
- **Listarlos:** ver cuáles trae Bash.
- **Resolver dudas rápidas:** mostrar solo la sintaxis o una descripción corta.
 
## Ejemplos
 
```bash
help          # lista los comandos internos
help cd       # ayuda de cd
help -d cd    # solo una descripción corta
help -s cd    # solo la sintaxis
```
 
## ¿`help`, `man` o `--help`?
 
- `help`: para comandos internos del shell, como `cd`.
- `man`: para el manual de programas, como `ls` o `ssh`.
- `--help`: un resumen que ofrecen muchos programas, por ejemplo `ls --help`.
 
Con `type` puedes saber de qué tipo es un comando:
 
```bash
type cd
type ssh
```
 
> **Nota:** `help` es propio de Bash. Zsh, el shell por defecto en macOS, no lo incluye; ahí consulta `man zshbuiltins`.
 