1.Modificamos nuestro docker-compose.yaml para que quede tal que asi para   poder usar nginx

-image: nginx:stable-alpine define la imagen qeu utilizara docker 
-ports: - "80:80" mapea el puerto 80  interno del contenedor al puesto 80 de la maquina
-depends_on: - web asegura el orden de inicio le dice a docjer compose no intentes arrancar nginx  asta yqe el servicio web este completamente levantado
-volumes:  carga el archivo qeu se encarga de la configuracio nde nginx monra la carpeta local donde tenemos el default.conf en la ruta donde nginx busca configuracion
![alt text](cap1.png)

2.Creamos  un archivo llamado default.conf que ahi ira toda la configuracion de nginx

-listen 80; escucha el puerto 80
-server_name _; configura  nginx para responder a cualquier nombre de host
-client_max_body_size 10M; define el tamaño maximo que puede tener un archivo subido por el cliente en nuestro cxaso un maximo de 10 megabytes
-location /static/ { alias /usr/src/app/staticfiles/; } sireve para  para que si el ususario pide una url que empieze por static  nginx no se la pasa directamente a django sino que usa el comando alias para buscar y servir durectamente el archivo desde la ruta indicada 
-location /media/ { alias /usr/src/app/media/; }  similar a la anterior solo que si el usuario  pide un archivo en la ruta media nginx se lo da directamente 
-location / { proxy_pass http://web:8000; } esta es la regla por defecto si la url no es  ni static ni media nginx actua
-location estas lineas son cruciales ya que dicen a nginx que adjunte pong ala informacion del cliente original antes de enviar la peticion a django ya que es importante para la seguridad  y para saber lo que hay detras de dicha proxy.
![alt text](cap2.png)

3.Hacemos el build y  si sale asi esque esta bien y ya esta todo corriendo
![alt text](cap3.png)