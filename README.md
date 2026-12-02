## 1. Datos
- Nombre:Juan Andres Muñoz Zapata
- Código:"No pondre mi cdigo ya que el repo sera publico se envia por chat privado"
- Usuario de GitHub:Visita [My github](https://github.com/JuanTrader500) 


## Variables de entorno para poner en l aterminal donde ejecutara el lab:

```bash
PID=$(docker inspect -f &#39;{{.State.Pid}}&#39; labso-order-api-1)
CG=/sys/fs/cgroup$(cut -d: -f3 /proc/$PID/cgroup)
BR=br-$(docker network inspect -f &#39;{{.Id}}&#39; labso_default | cut -c1-12)
echo &quot;PID=$PID&quot;; echo &quot;CG=$CG&quot;; echo &quot;BR=$BR&quot;
```

## Practica 1

### Mi entorno (Tabla 1)

| Dato | Hardware físico | Lo que ve Linux / WSL2 |
|---|---|---|
| Núcleos | 8 núcleos físicos, 12 hilos (Intel Core i5-12450H) | 12 (`nproc`) |
| RAM | 8 GiB (4 × 2 GiB LPDDR5) | 7,4 GiB ≈ 7619 MiB (`free -h` / `free -m`) |
| Versión de cgroups | — | cgroup v2 (`stat -fc %T /sys/fs/cgroup` → `cgroup2fs`) |

**Datos adicionales de la Práctica 1**

| Comando | Resultado en mi equipo |
|---|---|
| `nproc` | 12 |
| `free -h` | Mem total 7,4Gi · Swap 7,4Gi |
| `uname -r` | 7.2.10-200.fc44.x86_64 |
| `stat -fc %T /sys/fs/cgroup` | cgroup2fs |
| `ulimit -n` | 1024 |
| `df -Th /` | btrfs (475G, 20 % usado) |

**Qué observé:** Mi equipo usa Fedora Linux directamente, sin WSL2. Por eso Linux ve todo el hardware real:
los 12 hilos del procesador y casi toda la RAM (7,4 GiB de los 8 GiB instalados).
Mi kernel usa cgroups v2 (`cgroup2fs`), igual que pide la guía. Algunas cosas son distintas a lo que describe
la guía para WSL2: mi swap no es 0B (tengo 7,4 GiB), el kernel no termina en `microsoft-standard-WSL2` y mi disco es btrfs en vez de ext4.

![captura](/capturas/practica1.png)

#Evidencias ejecucion de las practicas.

## Practica 2

### Captura del paso 2 

![captura](/capturas/practica2_paso2.png)

### Captura del paso 3

![captura](/capturas/practica2_paso3.png)

### Captura del paso 4

![captura](/capturas/practica2_paso4.png)

## Practica 3


![captura](/capturas/practica3.png)

## Practica 4
![captura](/capturas/practica4.1.png)

![captura](/capturas/practica4.2.png)


## Practica 5
![captura](/capturas/practica5.1.png)

![captura](/capturas/practica5.2.png)

con PID == 100

![captura](/capturas/practica5.3.png)

con PID == 150

![captura](/capturas/practica5.4.png)

## Practica 6

### Parte A
![captura](/capturas/practica6.1.1.png)

![captura](/capturas/practica6.1.2.png)

### Parte B

![captura](/capturas/practica6.2.1.png)

![captura](/capturas/practica6.2.2.png)



# Sustentacion parte 2

[▶ Ver el video de la sustentación (Parte 2)](https://drive.google.com/file/d/1RZFDTXLht6GyEN5lXVQHOP6vKKpFY8zi/view?usp=sharing)


# Tabla 7 — Predicción vs. realidad (Prácticas 3 a 6)

"Diferencia" = medido − predicho.

| Prueba | Predicho (calculos.py o guía) | Medido | Diferencia | ¿Por qué? |
|---|---|---|---|---|
| `ratio_wall/cpu` con 1 petición | ≈ 4 | 3.89 | −0.11 | Con `cpu.max = 25000 100000` el kernel deja trabajar a la API 25 ms de cada 100 ms y la pausa los otros 75 ms, así que el mismo trabajo tarda unas 4 veces más. La diferencia es ruido normal de medición. |
| `ratio_wall/cpu` con 2 peticiones | ≈ 8 | 7.72 y 7.92 | −0.28 y −0.08 | Las dos peticiones se turnan la misma cuota de 25 ms por ciclo, así que cada una tarda el doble que sola. El contador `nr_throttled` subió de 165 a 229 (+64) durante la prueba. |
| Memoria base de la API | 20 MiB | 27.18 MiB | +7.18 MiB | `calculos.py` solo cuenta el intérprete y el buffer de la app. El proceso real carga además el cliente de Redis, el servidor HTTP y el montón de Python, así que arranca unos 7 MiB por encima. Con 76 MiB de límite el resultado no cambia. |
| Llamada a `/ram` que dispara el OOM | 4.ª | 4.ª | 0 | Coincide: tras la 3.ª llamada el RSS ya iba en 76 568 kB (74.8 MiB), a 1.2 MiB del límite, y los 15 MiB de la 4.ª lo pasan. |
| Exit code tras el OOM | 137 | 137 | 0 | 137 = 128 + 9: el kernel mata con SIGKILL al superar `memory.max` sin swap, así que Docker no puede reportar otro código. `docker inspect` confirma `OOMKilled=true` y `dmesg` muestra `Memory cgroup out of memory: Killed process ... (python)`. |
| Descriptores con N = 50 | ≈ 104 | 104 | 0 | Coincide exactamente: `calculos.py` asume 4 descriptores de base (0, 1, 2 y el socket de Redis) y `ls /proc/$PID/fd` lo confirma. 4 + 2 × 50 = 104, con 50 sockets a :8080 y 50 a :6379, sin errores. |
| Descriptores con N = 100 | ≈ 204 | 204 | 0 | Igual que con 50: 4 + 2 × 100 = 204, el 79 % del límite de 256. Se midieron 100 sockets a :8080, 100 a :6379 y `connected_clients:101` en Redis, todavía sin errores. |
| Máximo de peticiones simultáneas | 126 | 125 | −1 | Solo 125 `/slow` quedaron en curso a la vez, que es lo que muestran los sockets a :6379 y los `connected_clients:126` (125 + el propio `redis-cli`). Los 148 sockets a :8080 no son 148 peticiones atendidas: el kernel completó el handshake de 23 más, pero `accept()` falló con `[Errno 24] No file descriptors available` y quedaron en la cola para la segunda tanda. El tope teórico (256 − 4) ÷ 2 = 126 se queda corto por 1 porque algún reintento muere en `Error 24 connecting to redis:6379` y libera su descriptor. |
| Tiempo de `docker stop` con SIGTERM | ≈ 3 s | 3.464 s | +0.464 s | La API duerme 3 s a propósito (`SHUTDOWN_DELAY=3`) antes de cerrar Redis; el resto es el cierre de la conexión y el reporte del daemon. |
| Exit code con SIGTERM | 0 | 0 | 0 | El manejador atrapa la señal 15, cierra Redis y sale con `exit_group() = 0`, como se ve en `strace`. |
| Tiempo de `docker stop` con SIGKILL | ≈ 10 s | 10.360 s | +0.360 s | Con `SHUTDOWN_DELAY=15` la API sigue durmiendo cuando se cumplen los 10 s de gracia, así que el daemon manda SIGKILL. |
| Exit code con SIGKILL | 137 | 137 | 0 | 128 + 9; `strace` muestra `+++ killed by SIGKILL +++` y el log solo alcanza la primera línea (`[SO-SIGNAL] Señal 15 (SIGTERM) recibida...`), sin el "Saliendo limpiamente". |
