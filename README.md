# Servidor TCP en Java

Comunicación cliente-servidor con sockets TCP. El cliente se identifica con su nombre y envía mensajes; el servidor responde con un eco y muestra el nombre del cliente junto a cada mensaje. El servidor atiende a varios clientes a la vez, uno por hilo.

## Funcionalidades

- Servidor concurrente en el puerto **8050**.
- Identificación del cliente por nombre antes de enviar mensajes.
- Eco de los mensajes recibidos.
- Registro en consola de quién envía cada mensaje.

## Stack

- Java (JDK 8 o superior)
- `java.net.ServerSocket` / `Socket`
- Hilos (`Thread`)

## Estructura

```
src/ServidorTCP.java   # ServerSocket + ClientHandler por hilo
src/ClienteTCP.java    # conexión, nombre y envío de mensajes
bin/                   # clases compiladas
```

## Requisitos

- JDK instalado (`javac` y `java` en el PATH).
- Puerto 8050 libre en la máquina del servidor.

## Compilar y ejecutar

```bash
mkdir -p bin
javac -d bin src/ServidorTCP.java src/ClienteTCP.java
```

Servidor:

```bash
java -cp bin ServidorTCP
```

Cliente (en otra terminal):

```bash
java -cp bin ClienteTCP
```

## Notas

- El servidor escucha en todas las interfaces; para probar entre máquinas, abre el puerto 8050 en el firewall.
- No hay protocolo binario ni cifrado: es un ejercicio de sockets con texto plano.
