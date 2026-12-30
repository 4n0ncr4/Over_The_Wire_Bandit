# cat
 
`cat` (de *concatenate*) muestra el contenido de archivos en la terminal y puede unir varios. Su nombre viene de esa segunda función: *concatenar* es poner un contenido detrás de otro. En el día a día se usa mucho para leer archivos de texto cortos sin abrir un editor. Por sí solo no modifica los archivos que lee, y para archivos muy largos es más cómodo un paginador como `less`.
 
## Usos
 
- **Leer:** ver rápido un archivo de texto sin abrir un editor.
- **Unir:** juntar el contenido de varios archivos.
- **Numerar:** mostrar cada línea con su número.
 
## Ejemplos
 
```bash
cat notas.txt                          # muestra el archivo
cat -n notas.txt                       # lo muestra con números de línea
cat parte1.txt parte2.txt              # muestra ambos, uno tras otro
cat parte1.txt parte2.txt > todo.txt   # los une en un archivo nuevo
```
