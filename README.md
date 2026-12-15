# Balanceo de Carga y Alta Disponibilidad con Nginx y Docker (ISE)

Trabajo voluntario de ampliación de prácticas de **Ingeniería de Servidores (ISE)** — Universidad de Granada (Grupo E1).  
**Autor:** Antonio González Alba  
**[Ver vídeo-tutorial completo en YouTube](https://youtu.be/Vk6j8VBrhw0)**

---

## Arquitectura del entorno

En este laboratorio se despliega un balanceador de carga **Nginx (`nginx:alpine`)** dentro de un contenedor Docker en la máquina Debian escuchando en el puerto `8080`. Su función es repartir el tráfico HTTP mediante el algoritmo **Round Robin** entre los dos servidores web Apache configurados en las prácticas anteriores:

```text
                       ┌──► Apache en Debian (192.168.56.105:80)
Cliente (Windows/ab) ──┼──► [ Nginx Balanceador (:8080) ]
                       └──► Apache en AlmaLinux (192.168.56.110:80)
```

| Máquina | Rol en el laboratorio | Dirección / Puerto |
| --- | --- | --- |
| **Debian** | Backend 1 (Apache) + Balanceador Nginx (Docker) | `192.168.56.105:80` / `:8080` |
| **AlmaLinux** | Backend 2 (Apache `httpd`) | `192.168.56.110:80` |
| **Windows (Host)** | Cliente de pruebas (`curl` y ApacheBench `ab`) | Red Host-Only |

---

## Estructura del repositorio

```text
ise-balanceo-nginx/
├── capturas/
│   ├── 01-backends-activos.png
│   ├── 02-round-robin.png
│   ├── 03-benchmark-ab.png
│   └── 04-failover-almalinux-caido.png
├── docker-compose.yml
├── nginx.conf
└── README.md
```

---

## 1. Preparación de los servidores backend

Para identificar qué servidor responde a cada petición, se crea un archivo estático (`/var/www/html/balanceo.html`) en ambos nodos con un mensaje distinto:

```bash
# En Debian (192.168.56.105)
systemctl start apache2
echo "<h1>Respuesta desde DEBIAN (192.168.56.105)</h1>" > /var/www/html/balanceo.html

# En AlmaLinux (192.168.56.110)
sudo systemctl start httpd
echo "<h1>Respuesta desde ALMALINUX (192.168.56.110)</h1>" | sudo tee /var/www/html/balanceo.html
```

Comprobación individual desde el cliente Windows mediante `curl`:

```cmd
curl http://192.168.56.105/balanceo.html
curl http://192.168.56.110/balanceo.html
```

![Backends activos](capturas/01-backends-activos.png)

---

## 2. Despliegue del balanceador Nginx en Docker

El balanceador se configura en el archivo [`nginx.conf`](nginx.conf) definiendo un bloque `upstream` con reparto **Round Robin** por defecto y detección rápida de caídas (`max_fails=2 fail_timeout=5s`). Se despliega mediante [`docker-compose.yml`](docker-compose.yml) en el puerto `8080` para no interferir con el Apache local de Debian:

```bash
docker-compose up -d
```

### Verificación del reparto de carga (*Round Robin*)

Lanzando 6 peticiones consecutivas desde Windows contra el balanceador (`http://192.168.56.105:8080/balanceo.html`), se comprueba cómo Nginx alterna equitativamente entre Debian y AlmaLinux:

```cmd
for /L %i in (1,1,6) do @curl -s http://192.168.56.105:8080/balanceo.html
```

![Reparto Round Robin](capturas/02-round-robin.png)

---

## 3. Pruebas de rendimiento con ApacheBench (`ab`)

Se lanzan 1.000 peticiones con un nivel de concurrencia de 10 (`ab -n 1000 -c 10`) contra cada servidor por separado y contra el balanceador Nginx:

```cmd
ab.exe -n 1000 -c 10 http://192.168.56.105/balanceo.html
ab.exe -n 1000 -c 10 http://192.168.56.110/balanceo.html
ab.exe -n 1000 -c 10 http://192.168.56.105:8080/balanceo.html
```

### Tabla comparativa de resultados

| Objetivo | Peticiones/seg (`req/s`) | Tiempo medio / petición | Errores de conexión |
| --- | ---: | ---: | ---: |
| Solo Debian (`:80`) | 295.24 req/s | 33.87 ms | 0 |
| Solo AlmaLinux (`:80`) | 200.19 req/s | 49.95 ms | 0 |
| **Balanceador Nginx (`:8080`)** | **278.06 req/s** | **35.96 ms** | **0** |

> **Nota técnica sobre `Failed requests: 500 (Length: 500)` en `ab`:**  
> No se trata de errores de red (`Connect: 0, Receive: 0, Exceptions: 0`). ApacheBench toma como referencia la longitud de la primera respuesta recibida (Debian: **49 bytes**) y contabiliza como diferencia de longitud (`Length`) cada respuesta servida por AlmaLinux (**52 bytes**). Este dato confirma matemáticamente un reparto exacto del 50 % (500 peticiones a Debian y 500 a AlmaLinux).

![Benchmark con ApacheBench](capturas/03-benchmark-ab.png)

---

## 4. Prueba de Alta Disponibilidad (*Failover*)

Para demostrar la tolerancia a fallos del sistema, se simula la caída de uno de los nodos deteniendo el servicio Apache en AlmaLinux:

```bash
# En AlmaLinux
sudo systemctl stop httpd
```

Acto seguido, se vuelve a lanzar el bucle de 6 peticiones contra el balanceador desde Windows:

```cmd
for /L %i in (1,1,6) do @curl -s http://192.168.56.105:8080/balanceo.html
```

- Nginx detecta inmediatamente que AlmaLinux no responde (`max_fails=2` y `proxy_next_upstream`) y redirige el 100 % del tráfico a Debian.
- El cliente recibe las 6 respuestas con **0 errores** y sin caída del servicio.
- Al volver a iniciar el servicio (`sudo systemctl start httpd`), tras transcurrir `fail_timeout=5s`, AlmaLinux se reincorpora automáticamente a la rotación.

![Failover con AlmaLinux caído](capturas/04-failover-almalinux-caido.png)

---

## Conclusiones

- **Transparencia:** El cliente solo conoce un único punto de entrada (`:8080`), mientras que los servidores backend no requieren modificaciones internas para trabajar detrás del balanceador.
- **Equilibrio de rendimiento:** El balanceador mantiene un rendimiento cercano al del nodo más rápido (`278.06 req/s`) repartiendo la carga entre ambas máquinas virtuales.
- **Alta disponibilidad real:** Ante la caída completa de un nodo, el servicio continúa operando con normalidad y se recupera automáticamente cuando el nodo vuelve a estar disponible.
