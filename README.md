# Protocolo VRRP en GNU/Linux con keepalived en Kathara emulador

![Topología](img/topologia.png)

## Topología y direccionamiento

| Dispositivo | Interfaz | Dirección | Rol |
|---|---|---|---|
| r1 | eth0 | 192.168.50.1/24 | VRRP MASTER (prioridad 150) |
| r2 | eth0 | 192.168.50.2/24 | VRRP BACKUP (prioridad 100) |
| VIP | — | 192.168.50.254/24 | Gateway virtual (grupo VRRP 1) |
| pc1 | eth0 | 192.168.50.10/24 | Gateway: 192.168.50.254 |
| r1 | eth1 | 192.168.13.1/24 | Enlace hacia r3 |
| r3 | eth0 | 192.168.13.3/24 | Enlace hacia r1 |
| r2 | eth1 | 192.168.23.2/24 | Enlace hacia r3 |
| r3 | eth1 | 192.168.23.3/24 | Enlace hacia r2 |
| r3 | lo | 3.3.3.3/32 | Loopback de destino |
| sw1 | eth0/eth1/eth2 | — | Switch L2 (bridge Linux) |

## Requisitos

- Kathara y Docker instalados.
- Imagen `kathara/base`.
- Internet en el host: `r1` y `r2` usan `[bridged]` para instalar `keepalived` con `apt-get` al arrancar.

## Archivos

- `lab.conf`: topología, dominios y `[bridged]` de `r1`/`r2`.
- `r1.startup`, `r2.startup`, `r3.startup`: direccionamiento, rutas y VRRP.
- `sw1.startup`: bridge L2 con `iproute2`.
- `pc1.startup`: IP, gateway y `traceroute`.

## Arrancar el laboratorio

```bash
kathara lstart
```


## En pc1 verificar VRRP con traceroute

```bash
traceroute -I 3.3.3.3

```

Resultado esperado: `r1` es MASTER y `pc1` llega a la VIP y a `3.3.3.3`.

## Probar el failover

Detener keepalived en r1 el maestro:

```bash
kathara exec r1 -- pkill keepalived
```

Esperar unos segundos y comprobar que `r2` tomó la VIP:

![Topología](img/kathara-emulacion.png)

Resultado esperado: `r2` pasa a MASTER y `pc1` mantiene la conectividad.

## Restaurar el estado inicial (preempción)

```bash
kathara exec r1 -- keepalived -D -f /etc/keepalived/keepalived.conf
```

Al reiniciar, `r1` recupera la VIP por tener mayor prioridad (150 > 100).

## Apagar el laboratorio

```bash
kathara lclean
```

## Notas

- En Kathara 3.8.3 los nombres de dispositivo deben empezar por minúscula: `r1`, `r2`, `r3`, `sw1`, `pc1`.
