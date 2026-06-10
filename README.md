# STM32H723 CAN-FD Bootloader con Raspberry Pi

Este repositorio documenta el flujo para usar un **bootloader propio por CAN-FD** en un **STM32H723VGT6TR**, permitiendo reprogramar la aplicación principal desde una **Raspberry Pi** mediante CAN-FD.

El objetivo es grabar el bootloader una sola vez con **ST-Link** y, desde ese momento, actualizar la aplicación principal múltiples veces usando CAN-FD.

---

## 1. Arquitectura general

El microcontrolador se divide en dos zonas principales de Flash:

```text
0x08000000  ┌────────────────────────────┐
            │ Bootloader CAN-FD          │
            │ Sector 0                   │
            │ 128 KB                     │
0x0801FFFF  └────────────────────────────┘

0x08020000  ┌────────────────────────────┐
            │ Aplicación principal       │
            │ PWM, GPIO, CAN, sensores   │
            │ Sectores 1 a 7             │
0x080FEFFF  └────────────────────────────┘

0x080FF000  ┌────────────────────────────┐
            │ Metadata de aplicación     │
            │ magic, tamaño, CRC         │
0x080FFFFF  └────────────────────────────┘
```

El bootloader vive en:

```text
0x08000000
```

La aplicación principal debe vivir en:

```text
0x08020000
```

La metadata de la aplicación se guarda en:

```text
0x080FF000
```

---

## 2. Funcionamiento del bootloader

Cada vez que el STM32 arranca, primero se ejecuta el bootloader.

El flujo es:

```text
Reset STM32
   │
   ▼
Bootloader en 0x08000000
   │
   ├── Inicializa clock y FDCAN1
   │
   ├── Espera 1.5 segundos por comando CAN-FD
   │       │
   │       ├── Si recibe comando válido → queda en modo programación
   │       │
   │       └── Si no recibe nada → revisa si existe aplicación válida
   │
   ├── Si hay aplicación válida → salta a 0x08020000
   │
   └── Si no hay aplicación válida → queda esperando firmware por CAN-FD
```

Si no hay aplicación grabada, el bootloader queda esperando indefinidamente.

Si ya hay una aplicación válida, el bootloader espera 1.5 segundos y luego salta a la aplicación.

---

## 3. Hardware usado

### Microcontrolador

```text
STM32H723VGT6TR
```

### CAN-FD

Se usa FDCAN1 en:

```text
PA11 = FDCAN1_RX
PA12 = FDCAN1_TX
```

### Raspberry Pi

La Raspberry Pi se comunica usando `can0`, por ejemplo mediante un controlador CAN-FD externo.

Configuración usada:

```text
Nominal bitrate: 500 kbit/s
Data bitrate:    2 Mbit/s
CAN-FD:          ON
BRS:             ON
```

### Control de energía del STM32

La alimentación del STM32 es controlada desde la Raspberry Pi usando:

```text
Pin físico 11 = BCM GPIO17
```

La idea es que GPIO17 controle un `enable`, MOSFET, load switch o regulador. No se recomienda alimentar directamente el STM32 desde el pin GPIO de la Raspberry.

---

## 4. Configuración del proyecto Bootloader_CAN

Crear un proyecto nuevo en STM32CubeIDE / CubeMX para:

```text
STM32H723VGT6TR
```

Activar solo lo mínimo:

```text
- Clock
- FDCAN1
- GPIO opcional para LED
```

No activar PWM, sensores, I2C, SPI, puentes H ni lógica de la aplicación principal.

---

## 5. Configuración de clock recomendada

Se recomienda usar el cristal externo HSE de 8 MHz como fuente del PLL.

Configuración recomendada:

```text
HSE = 8 MHz
PLL Source = HSE
PLL1Q = 48 MHz
FDCAN Clock Source = PLL1Q
```

Flujo de reloj:

```text
HSE 8 MHz
   ↓
PLL1
   ↓
PLL1Q = 48 MHz
   ↓
FDCAN1
```

Con FDCAN a 48 MHz, los parámetros usados son:

```c
hfdcan1.Init.NominalPrescaler = 6;
hfdcan1.Init.NominalTimeSeg1  = 13;
hfdcan1.Init.NominalTimeSeg2  = 2;
hfdcan1.Init.NominalSyncJumpWidth = 2;

hfdcan1.Init.DataPrescaler = 2;
hfdcan1.Init.DataTimeSeg1  = 8;
hfdcan1.Init.DataTimeSeg2  = 3;
hfdcan1.Init.DataSyncJumpWidth = 3;
```

Esto da:

```text
Nominal:
48 MHz / 6 / (1 + 13 + 2) = 500 kbit/s

Data:
48 MHz / 2 / (1 + 8 + 3) = 2 Mbit/s
```

---

## 6. Configuración FDCAN1

En CubeMX configurar:

```text
FDCAN1_RX = PA11
FDCAN1_TX = PA12
```

En código debe quedar algo similar a:

```c
hfdcan1.Instance = FDCAN1;
hfdcan1.Init.FrameFormat = FDCAN_FRAME_FD_BRS;
hfdcan1.Init.Mode = FDCAN_MODE_NORMAL;
hfdcan1.Init.AutoRetransmission = DISABLE;
hfdcan1.Init.TransmitPause = DISABLE;
hfdcan1.Init.ProtocolException = DISABLE;

hfdcan1.Init.NominalPrescaler = 6;
hfdcan1.Init.NominalSyncJumpWidth = 2;
hfdcan1.Init.NominalTimeSeg1 = 13;
hfdcan1.Init.NominalTimeSeg2 = 2;

hfdcan1.Init.DataPrescaler = 2;
hfdcan1.Init.DataSyncJumpWidth = 3;
hfdcan1.Init.DataTimeSeg1 = 8;
hfdcan1.Init.DataTimeSeg2 = 3;
```

En `stm32h7xx_hal_msp.c`, los pines PA11/PA12 deben configurarse con velocidad alta:

```c
GPIO_InitStruct.Pin = GPIO_PIN_11 | GPIO_PIN_12;
GPIO_InitStruct.Mode = GPIO_MODE_AF_PP;
GPIO_InitStruct.Pull = GPIO_NOPULL;
GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_VERY_HIGH;
GPIO_InitStruct.Alternate = GPIO_AF9_FDCAN1;
HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
```

---

## 7. Linker del bootloader

El bootloader debe ocupar solo el primer sector de Flash.

En el archivo linker del bootloader, por ejemplo:

```text
STM32H723VGTX_FLASH.ld
```

cambiar:

```ld
FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 1024K
```

por:

```ld
FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 128K
```

Esto evita que el bootloader ocupe la zona reservada para la aplicación.

---

## 8. Archivos del bootloader

Agregar al proyecto Bootloader_CAN:

### En `Core/Inc/`

```text
boot_config.h
boot_can.h
boot_flash.h
boot_jump.h
boot_crc.h
```

### En `Core/Src/`

```text
boot_can.c
boot_flash.c
boot_jump.c
boot_crc.c
```

El `main.c` del bootloader debe incluir:

```c
#include "boot_can.h"
#include "boot_jump.h"
```

Y en el `while(1)` principal debe procesar CAN continuamente:

```c
while (1)
{
    boot_can_process_once();
}
```

---

## 9. Protocolo CAN-FD usado

IDs usados:

```text
Raspberry → STM32 : 0x100
STM32 → Raspberry : 0x101
```

Comandos:

| Comando | Nombre | Función |
|---|---|---|
| `0x10` | `PING` | Verifica que el bootloader responde |
| `0x20` | `BEGIN_UPDATE` | Envía tamaño y CRC del firmware; borra la aplicación antigua |
| `0x21` | `DATA_32B` | Envía 32 bytes de firmware |
| `0x22` | `END_UPDATE` | Verifica CRC y escribe metadata |
| `0x23` | `RUN_APP` | Salta a la aplicación |
| `0x24` | `ERASE_APP` | Borra manualmente la aplicación |

Respuesta del STM32:

```text
Byte 0: 0x79 ACK o 0x1F NACK
Byte 1: comando respondido
Byte 2: código de error
Byte 3: seq LSB
Byte 4: seq MSB
```

---

## 10. Configuración de la aplicación principal

La aplicación principal no puede partir en `0x08000000`, porque esa dirección pertenece al bootloader.

En el linker de la aplicación principal cambiar:

```ld
FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 1024K
```

por:

```ld
FLASH (rx) : ORIGIN = 0x08020000, LENGTH = 892K
```

La memoria queda así:

```text
Bootloader:   0x08000000 a 0x0801FFFF
Aplicación:   0x08020000 a 0x080FEFFF
Metadata:     0x080FF000 a 0x080FFFFF
```

---

## 11. Tabla de vectores de la aplicación

En la aplicación principal, modificar `system_stm32h7xx.c`.

Buscar:

```c
#define VECT_TAB_OFFSET  0x00000000U
```

Cambiar por:

```c
#define VECT_TAB_OFFSET  0x00020000U
```

Opcionalmente, reforzar al inicio del `main()` de la aplicación:

```c
int main(void)
{
    SCB->VTOR = 0x08020000U;

    HAL_Init();
    SystemClock_Config();

    MX_GPIO_Init();
    MX_FDCAN1_Init();

    while (1)
    {
    }
}
```

---

## 12. Comando ENTER_BOOT en la aplicación

Para entrar al bootloader desde la aplicación corriendo, agregar un comando CAN llamado:

```text
ENTER_BOOT
```

Este comando va en la aplicación principal, no en el bootloader.

Debe agregarse en el archivo donde la aplicación procesa comandos CAN, por ejemplo:

```text
Core/Src/can_service.c
```

o, si todo está centralizado:

```text
Core/Src/main.c
```

Ejemplo:

```c
if (strcmp(cmd, "ENTER_BOOT") == 0)
{
    can_send_text("OK ENTER_BOOT");
    HAL_Delay(100);
    NVIC_SystemReset();
}
```

Usar la función de respuesta CAN que ya exista en la aplicación. Puede llamarse distinto, por ejemplo:

```text
can_send_text()
can_service_send_text()
send_can_response()
can_tx_text()
```

Lo importante es:

```c
HAL_Delay(100);
NVIC_SystemReset();
```

Desde Raspberry, el comando `ENTER_BOOT` en hexadecimal es:

```text
45 4E 54 45 52 5F 42 4F 4F 54
```

Se puede enviar con:

```bash
cansend can0 100##1454E5445525F424F4F54
```

---

## 13. Generar el archivo `.bin` de la aplicación

Desde STM32CubeIDE:

```text
Project Properties
 → C/C++ Build
 → Settings
 → MCU Post build outputs
 → Convert to binary file
```

O manualmente:

```bash
arm-none-eabi-objcopy -O binary App_Principal.elf App_Principal.bin
```

El archivo que se envía desde la Raspberry es:

```text
App_Principal.bin
```

No se envía el `.elf`, `.hex`, archivos `.c` ni la carpeta del proyecto.

---

## 14. Configuración CAN-FD en Raspberry Pi

Configurar `can0`:

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 dbitrate 2000000 fd on berr-reporting on restart-ms 100
sudo ip link set can0 up
```

Verificar:

```bash
ip -details link show can0
```

Debe aparecer algo similar a:

```text
can <FD>
bitrate 500000
dbitrate 2000000
```

---

## 15. Prueba básica de PING

Con el bootloader corriendo, abrir una terminal:

```bash
candump -tz -x can0
```

En otra terminal enviar:

```bash
cansend can0 100##110
```

Respuesta esperada:

```text
101  [8]  79 10 00 00 00 00 00 00
```

Significado:

```text
0x79 = ACK
0x10 = respuesta a PING
0x00 = sin error
```

---

## 16. Script de carga desde Raspberry con GPIO17

El script `flash_can_power.py` realiza automáticamente:

```text
1. Configurar can0
2. Apagar STM32 con GPIO17
3. Encender STM32 con GPIO17
4. Detectar bootloader
5. Enviar firmware .bin
6. Verificar CRC
7. Saltar a la aplicación
```

Instalar dependencias:

```bash
sudo apt update
sudo apt install -y can-utils python3-pip python3-gpiozero
pip3 install python-can
```

Dar permisos:

```bash
chmod +x flash_can_power.py
```

Uso normal:

```bash
./flash_can_power.py App_Principal.bin
```

Si el hardware es activo bajo:

```bash
./flash_can_power.py App_Principal.bin --active-low
```

Si CAN ya fue configurado manualmente:

```bash
./flash_can_power.py App_Principal.bin --no-config-can
```

Si no se quiere hacer power-cycle:

```bash
./flash_can_power.py App_Principal.bin --no-power-cycle
```

Si no se quiere saltar automáticamente a la app al terminar:

```bash
./flash_can_power.py App_Principal.bin --no-run
```

---

## 17. Script `flash_can_power.py`

```python
#!/usr/bin/env python3

import argparse
import os
import struct
import subprocess
import sys
import time
import zlib

import can
from gpiozero import DigitalOutputDevice

CAN_IFACE = "can0"

BOOT_TX_ID = 0x100  # Raspberry -> STM32
BOOT_RX_ID = 0x101  # STM32 -> Raspberry

POWER_GPIO = 17

CMD_PING         = 0x10
CMD_BEGIN_UPDATE = 0x20
CMD_DATA_32B     = 0x21
CMD_END_UPDATE   = 0x22
CMD_RUN_APP      = 0x23

RESP_ACK  = 0x79
RESP_NACK = 0x1F


def valid_canfd_len(length: int) -> int:
    valid_lengths = [0, 1, 2, 3, 4, 5, 6, 7, 8, 12, 16, 20, 24, 32, 48, 64]
    for n in valid_lengths:
        if length <= n:
            return n
    raise ValueError("Payload demasiado grande para CAN-FD")


def pad_canfd_payload(data: bytes, fill: int = 0x00) -> bytes:
    target_len = valid_canfd_len(len(data))
    if len(data) < target_len:
        data += bytes([fill]) * (target_len - len(data))
    return data


def send_fd(bus: can.BusABC, data: bytes):
    data = pad_canfd_payload(data)
    msg = can.Message(
        arbitration_id=BOOT_TX_ID,
        data=data,
        is_extended_id=False,
        is_fd=True,
        bitrate_switch=True
    )
    bus.send(msg)


def wait_resp(bus: can.BusABC, expected_cmd: int, expected_seq=None, timeout=1.0):
    t0 = time.time()
    while time.time() - t0 < timeout:
        msg = bus.recv(timeout=timeout)
        if msg is None:
            continue
        if msg.arbitration_id != BOOT_RX_ID:
            continue

        d = bytes(msg.data)
        if len(d) < 3:
            continue

        status = d[0]
        cmd    = d[1]
        err    = d[2]

        seq = None
        if len(d) >= 5:
            seq = d[3] | (d[4] << 8)

        if cmd != expected_cmd:
            continue
        if expected_seq is not None and seq != expected_seq:
            continue

        if status == RESP_ACK:
            return True

        if status == RESP_NACK:
            raise RuntimeError(f"NACK recibido: cmd=0x{cmd:02X}, err=0x{err:02X}, seq={seq}")

        raise RuntimeError(f"Respuesta desconocida: status=0x{status:02X}, cmd=0x{cmd:02X}, err=0x{err:02X}")

    raise TimeoutError(f"Timeout esperando ACK de cmd=0x{expected_cmd:02X}")


def ping(bus):
    send_fd(bus, bytes([CMD_PING]))
    wait_resp(bus, CMD_PING, timeout=0.25)


def begin_update(bus, fw_size: int, fw_crc: int):
    payload = bytearray()
    payload.append(CMD_BEGIN_UPDATE)
    payload += struct.pack("<I", fw_size)
    payload += struct.pack("<I", fw_crc)
    send_fd(bus, bytes(payload))
    wait_resp(bus, CMD_BEGIN_UPDATE, timeout=15.0)


def send_data_block(bus, seq: int, offset: int, chunk32: bytes):
    if len(chunk32) != 32:
        raise ValueError("El bloque debe ser exactamente de 32 bytes")

    payload = bytearray()
    payload.append(CMD_DATA_32B)
    payload += struct.pack("<H", seq)
    payload += struct.pack("<I", offset)
    payload += chunk32

    send_fd(bus, bytes(payload))
    wait_resp(bus, CMD_DATA_32B, expected_seq=seq, timeout=1.0)


def end_update(bus):
    send_fd(bus, bytes([CMD_END_UPDATE]))
    wait_resp(bus, CMD_END_UPDATE, timeout=10.0)


def run_app(bus):
    send_fd(bus, bytes([CMD_RUN_APP]))
    wait_resp(bus, CMD_RUN_APP, timeout=1.0)


def configure_can(interface: str):
    print(f"Configurando {interface} en CAN-FD 500k / 2M...")
    cmds = [
        ["sudo", "ip", "link", "set", interface, "down"],
        [
            "sudo", "ip", "link", "set", interface, "type", "can",
            "bitrate", "500000",
            "dbitrate", "2000000",
            "fd", "on",
            "berr-reporting", "on",
            "restart-ms", "100"
        ],
        ["sudo", "ip", "link", "set", interface, "up"],
    ]
    for cmd in cmds:
        subprocess.run(cmd, check=True)


def power_cycle_stm32(active_high=True, off_time=0.5, boot_delay=0.05):
    power = DigitalOutputDevice(
        POWER_GPIO,
        active_high=active_high,
        initial_value=False
    )

    print("Apagando STM32...")
    power.off()
    time.sleep(off_time)

    print("Encendiendo STM32...")
    power.on()
    time.sleep(boot_delay)

    return power


def find_bootloader(bus, tries=40, delay=0.05):
    for _ in range(tries):
        try:
            ping(bus)
            return True
        except Exception:
            time.sleep(delay)
    return False


def load_firmware(filename: str):
    with open(filename, "rb") as f:
        fw = f.read()

    if len(fw) == 0:
        raise RuntimeError("El archivo .bin está vacío")

    size = len(fw)
    crc = zlib.crc32(fw) & 0xFFFFFFFF

    padded = fw
    if len(padded) % 32 != 0:
        padded += b"\xFF" * (32 - (len(padded) % 32))

    return fw, padded, size, crc


def flash_firmware(bus, fw_padded: bytes, fw_size: int, fw_crc: int):
    print("Iniciando actualización...")
    print("Borrando área de aplicación...")
    begin_update(bus, fw_size, fw_crc)

    total_blocks = len(fw_padded) // 32

    print("Enviando firmware por CAN-FD...")

    for i in range(total_blocks):
        offset = i * 32
        chunk = fw_padded[offset:offset + 32]
        seq = i & 0xFFFF

        send_data_block(bus, seq, offset, chunk)

        if i % 50 == 0 or i == total_blocks - 1:
            percent = 100.0 * (i + 1) / total_blocks
            print(f"\rProgreso: {percent:6.2f}%", end="", flush=True)

    print()
    print("Verificando CRC en STM32...")
    end_update(bus)
    print("CRC OK. Aplicación grabada correctamente.")


def main():
    parser = argparse.ArgumentParser(
        description="Carga firmware .bin al STM32H723 por CAN-FD usando bootloader propio y GPIO17."
    )

    parser.add_argument("firmware", help="Archivo .bin de la aplicación principal")
    parser.add_argument("--iface", default=CAN_IFACE, help="Interfaz CAN. Por defecto: can0")
    parser.add_argument("--no-config-can", action="store_true", help="No configurar can0 automáticamente")
    parser.add_argument("--no-power-cycle", action="store_true", help="No apagar/encender el STM32 con GPIO17")
    parser.add_argument("--active-low", action="store_true", help="Usar GPIO17 activo bajo")
    parser.add_argument("--no-run", action="store_true", help="No saltar a la aplicación al terminar")

    args = parser.parse_args()

    if not os.path.exists(args.firmware):
        print(f"Error: no existe el archivo {args.firmware}")
        sys.exit(1)

    _, fw_padded, fw_size, fw_crc = load_firmware(args.firmware)

    print("========================================")
    print(" STM32H723 CAN-FD Bootloader Flasher")
    print("========================================")
    print(f"Firmware: {args.firmware}")
    print(f"Tamaño:   {fw_size} bytes")
    print(f"CRC32:    0x{fw_crc:08X}")
    print(f"Bloques:  {len(fw_padded) // 32} bloques de 32 bytes")
    print("========================================")

    if not args.no_config_can:
        configure_can(args.iface)

    print(f"Abriendo interfaz {args.iface}...")
    bus = can.interface.Bus(channel=args.iface, interface="socketcan", fd=True)

    power_handle = None

    if not args.no_power_cycle:
        power_handle = power_cycle_stm32(
            active_high=not args.active_low,
            off_time=0.5,
            boot_delay=0.05
        )
    else:
        print("Saltando power-cycle. El STM32 debe estar en bootloader.")

    print("Buscando bootloader...")

    if not find_bootloader(bus):
        print("Error: no se detectó el bootloader.")
        print("Revisa:")
        print("- Que GPIO17 esté encendiendo realmente el STM32")
        print("- Que CANH/CANL estén conectados")
        print("- Que GND sea común")
        print("- Que can0 esté en 500k / 2M FD")
        print("- Que el bootloader esté grabado en 0x08000000")
        sys.exit(1)

    print("Bootloader detectado.")

    flash_firmware(bus, fw_padded, fw_size, fw_crc)

    if not args.no_run:
        print("Saltando a la aplicación...")
        run_app(bus)
        print("Aplicación iniciada.")
    else:
        print("Actualización terminada. No se ejecutó RUN_APP.")

    _ = power_handle
    print("Listo.")


if __name__ == "__main__":
    main()
```

---

## 18. Primera programación

La primera vez se debe grabar el bootloader con ST-Link.

Pasos:

```text
1. Compilar Bootloader_CAN.
2. Grabar Bootloader_CAN con ST-Link.
3. Resetear STM32.
4. Como aún no hay app válida, el bootloader queda esperando.
5. Ejecutar desde Raspberry:

   ./flash_can_power.py App_Principal.bin
```

Después de eso, las futuras actualizaciones se hacen por CAN-FD.

---

## 19. Actualizaciones futuras

Si se usa control de energía con GPIO17:

```bash
./flash_can_power.py App_Principal.bin
```

El script apaga y enciende el STM32 automáticamente, toma la ventana de bootloader y carga la app.

Si no se usa control de energía, pero la app tiene `ENTER_BOOT`, se puede enviar:

```bash
cansend can0 100##1454E5445525F424F4F54
```

Luego ejecutar:

```bash
./flash_can_power.py App_Principal.bin --no-power-cycle
```

---

## 20. Errores típicos

### El bootloader no responde a PING

Revisar:

```text
- can0 configurado como CAN-FD
- bitrate 500000
- dbitrate 2000000
- CANH/CANL correctamente conectados
- GND común entre Raspberry y STM32
- transceiver CAN-FD alimentado
- bootloader grabado en 0x08000000
- FDCAN1 en PA11/PA12
```

### La aplicación no arranca después de grabar

Revisar:

```text
- Linker de app en 0x08020000
- VECT_TAB_OFFSET = 0x00020000
- El .bin fue generado desde la app ya relocalizada
- El CRC fue validado correctamente
```

### La actualización falla al programar Flash

Revisar:

```text
- Bloques de 32 bytes
- Dirección alineada a 32 bytes
- No escribir antes de 0x08020000
- No escribir sobre 0x080FF000
- Flash borrada antes de programar
```

### Se pierde el bootloader

Esto ocurre si se graba por ST-Link una aplicación en `0x08000000`.

Para evitarlo, la aplicación siempre debe estar configurada con:

```ld
FLASH (rx) : ORIGIN = 0x08020000, LENGTH = 892K
```

Si el bootloader se sobrescribe, se debe volver a grabar con ST-Link.

---

## 21. Checklist final

### Bootloader

```text
[ ] FDCAN1 activado en PA11/PA12
[ ] HSE 8 MHz activo
[ ] PLL1Q = 48 MHz
[ ] FDCAN Clock Source = PLL1Q
[ ] Nominal bitrate = 500 kbit/s
[ ] Data bitrate = 2 Mbit/s
[ ] PA11/PA12 en GPIO_SPEED_FREQ_VERY_HIGH
[ ] Linker bootloader: ORIGIN 0x08000000, LENGTH 128K
[ ] while(1) ejecuta boot_can_process_once()
```

### Aplicación

```text
[ ] Linker app: ORIGIN 0x08020000, LENGTH 892K
[ ] VECT_TAB_OFFSET = 0x00020000
[ ] Generar App_Principal.bin
[ ] Opcional: agregar ENTER_BOOT
```

### Raspberry

```text
[ ] can0 activo en CAN-FD
[ ] bitrate 500000
[ ] dbitrate 2000000
[ ] python-can instalado
[ ] python3-gpiozero instalado
[ ] GPIO17 controla correctamente la alimentación del STM32
```

---

## 22. Resumen de uso rápido

Primera vez:

```text
1. Grabar bootloader con ST-Link.
2. Compilar aplicación en 0x08020000.
3. Copiar App_Principal.bin a Raspberry.
4. Ejecutar:

   ./flash_can_power.py App_Principal.bin
```

Actualizaciones futuras:

```bash
./flash_can_power.py App_Principal.bin
```

#   B o o t l o a d e r _ C A N  
 