# Control IA para micro:bit

Aplicación web educativa que utiliza un modelo de Teachable Machine para reconocer gestos mediante la cámara y controlar un robot Wukong con micro:bit a través de Bluetooth UART.

## Órdenes

- **Arriba:** motores M1 y M2 a velocidad positiva.
- **Abajo:** motores M1 y M2 a velocidad negativa.
- **Parar:** detiene ambos motores.

## Requisitos

- BBC micro:bit con el programa MakeCode del proyecto.
- Los dos bloques UART configurados con delimitador **coma**.
- Chrome o Edge con Bluetooth habilitado.
- Cámara web.
- Placa Wukong y motores, si se desea controlar el robot.

## Funcionamiento

La página carga el modelo `gLhuB1Hby` desde Teachable Machine. Cuando una clase supera el 85 % de confianza durante cuatro lecturas consecutivas, transmite por Bluetooth UART una de estas cadenas:

```text
Arriba,
Abajo,
Parar,
```

La comunicación utiliza el servicio Nordic UART y la característica RX de la micro:bit:

```text
Servicio: 6e400001-b5a3-f393-e0a9-e50e24dcca9e
RX:       6e400003-b5a3-f393-e0a9-e50e24dcca9e
```

## Publicación con GitHub Pages

En el repositorio, abre **Settings → Pages**. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama **main**, la carpeta **/(root)** y pulsa **Save**.
