# cd
 
`cd` (de *change directory*) cambia la carpeta en la que se está trabajando, es el comando para moverte por el sistema de archivos y partirá de la carpeta a la que se haya entrado, es un comando interno del shell, así que su ayuda se consulta con [`help`](help.md).
 
## Usos
 
- **Entrar a una carpeta:** para trabajar con lo que hay dentro.
- **Subir de nivel:** volver a la carpeta que contiene la actual.
- **Saltar a otro lugar:** ir directo a otra ruta, a tu carpeta personal o a la anterior.
 
## Ejemplos
 
```bash
cd Documentos        # entra a una carpeta que está aquí dentro
cd ..                # sube un nivel
cd ../Descargas      # sube un nivel y entra a otra carpeta
cd /var/log          # va a una ruta absoluta
cd                   # vuelve a tu carpeta personal
cd -                 # regresa a la carpeta anterior
cd "Mis proyectos"   # los nombres con espacios van entre comillas
```
 
## Rutas relativas y absolutas
 
- **Relativa:** parte de la carpeta donde estás, como `Documentos` o `..`.
- **Absoluta:** parte de la raíz y empieza con `/`, como `/var/log`.
  