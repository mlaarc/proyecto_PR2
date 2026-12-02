# PR2 — Célula Robotizada de Encajado y Paletizado
# 🤖 Sistema Integrado de Automatización Industrial (MQTT + RoboDK + ESP32-S3)

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![Hardware](https://img.shields.io/badge/Hardware-ESP32--S3-00979D?logo=espressif&logoColor=white)
![Simulación](https://img.shields.io/badge/Simulaci%C3%B3n-RoboDK%20%7C%20ABB-FF6F00)
![Protocolo](https://img.shields.io/badge/Protocolo-MQTT-brightgreen)
![UPV](https://img.shields.io/badge/UPV-ETSINF%20%7C%20GIIROB-red)

> **📅 Fecha de entrega:** 7 de mayo  
> **👥 Autores:** Marc Martí, Daniel Dunca, Alejandro Aznar e Ian Francisco García

Proyecto práctico interdisciplinar del Grado en Informática Industrial y Robótica (**ETSINF - Universitat Politècnica de València**), integrando contenidos de las asignaturas de **Gestión de Datos Industriales (GDI)** y **Programación y Algoritmia (PRA)**.

El sistema implementa una célula robotizada de fabricación flexible compuesta por **dos robots antropomórficos ABB** simulados en **RoboDK** y comunicados en tiempo real mediante **MQTT** con sensores físicos emulados en una placa **ESP32-S3**, registrando la trazabilidad operativa en base de datos relacional.

---

## 🏗️ Arquitectura y Flujo del Proceso

La célula industrial coordina el flujo completo desde la detección de productos individuales hasta el paletizado final en bucle cerrado:

1. **Detección de entrada (`ESP32-S3` ➔ `MQTT`):** La pulsación del sensor de presencia (`GPIO 5`) notifica vía MQTT la llegada de un paquete individual.
2. **Estación de Encajado (`P&P_Paq`):** El primer robot ABB recoge cada paquete y lo deposita en el interior de la caja hasta completar un lote de **6 paquetes**.
3. **Transporte y Cerrado Automático:** Al alcanzarse los 6 paquetes, se activa la cinta transportadora y la caja atraviesa la estación cerradora para su sellado.
4. **Detección en salida (`ESP32-S3` ➔ `MQTT`):** Al llegar la caja cerrada al extremo de la cinta, el segundo sensor (`GPIO 4`) dispara el evento de paletizado.
5. **Estación de Paletizado (`P&P_CajaCerrada.py`):** El segundo robot ABB recoge la caja cerrada y la posiciona sobre el palet calculando sus coordenadas mediante **Divide y Vencerás**.
6. **Trazabilidad Industrial (`codigos_gdi`):** Los eventos de ciclo y estado de producción se persisten en base de datos SQL en tiempo real.

---

## 🔌 Esquema Eléctrico y Pinout (`ESP32-S3`)

> **⚠️ Nota importante sobre el hardware:** Aunque en las imágenes del repositorio el esquema eléctrico se ilustra utilizando un **Arduino UNO**, el montaje físico debe realizarse estrictamente sobre una placa **ESP32-S3** respetando la siguiente asignación de pines (el pinout entre ambas placas no es equivalente):

| Componente | Pin ESP32-S3 | Referencia Común | Función en la Célula |
| :--- | :---: | :---: | :--- |
| **Pulsador 1 (Sensor Paquetes)** | `GPIO 5` | `GND` | Simula el sensor de presencia de paquetes en entrada (`P&P_Paq`) |
| **Pulsador 2 (Sensor Cajas)** | `GPIO 4` | `GND` | Simula el sensor de presencia de caja cerrada al final de cinta |

*(Los pulsadores trabajan con lógica activa a nivel bajo utilizando resistencias internas `INPUT_PULLUP` en la ESP32-S3).*

---

## 📁 Estructura del Repositorio

| Carpeta / Archivo | Descripción |
| :--- | :--- |
| `codigos_gdi/` | Scripts `.sql` de creación/inicialización de la base de datos y aplicación Python de registro de trazabilidad (**GDI**) |
| `MQTTListener.py` | Cliente suscriptor MQTT en RoboDK encargado de escuchar los eventos de la ESP32-S3 |
| `RobotController.py` | Controlador de coordinación y lógica de movimientos de los robots ABB en RoboDK |
| `P&P_Paq.py` | Rutina *Pick & Place* del primer robot ABB para el encajado de lotes de 6 paquetes |
| `P&P_CajaCerrada.py` | Rutina *Pick & Place* del segundo robot ABB con cálculo de posiciones de paletizado (**PRA**) |
| *Layout RoboDK (`.rdk`)* | Entorno 3D completo de la célula con los dos robots ABB, cintas transportadoras y cerradora |
| *Documentación gráfica* | Capturas en vista cenital del layout de RoboDK y diagrama eléctrico del circuito |

---

## 🧩 Integración por Asignaturas

### 🗄️ Gestión de Datos Industriales (`GDI`)
Ubicada en la carpeta **`codigos_gdi/`**, dota a la célula de persistencia de datos de producción:
* **Esquema relacional:** Definido mediante los archivos `.sql` incluidos en el directorio, siguiendo la estructura desarrollada en las sesiones prácticas.
* **Registro en tiempo real:** El script de Python se ejecuta de forma concurrente al sistema RoboDK + ESP32-S3 para almacenar eventos de encajado, cierre de cajas y paletizado.

### 🧠 Programación y Algoritmia (`PRA`)
* **Algoritmo de Paletizado (`P&P_CajaCerrada.py`):** El cálculo de las coordenadas de colocación de cada caja sobre la superficie del palet se resuelve aplicando la estrategia de **Divide y Vencerás**, subdividiendo recursivamente el espacio disponible del palet para determinar las posiciones válidas de descarga.

---

## 🛠️ Requisitos Previos

* **Hardware:** Placa de desarrollo **ESP32-S3**, protoboard, 2 pulsadores y cableado.
* **Software de Control y Simulación:**
  * **Arduino IDE** (con soporte para placas `esp32`)
  * **RoboDK** (con soporte Python habilitado)
  * **Bróker MQTT** (ej. Eclipse Mosquitto)
  * **Motor de Base de Datos SQL** (según scripts de `codigos_gdi/`)

---

## 🚀 Guía de Puesta en Marcha

Para ejecutar correctamente la célula completa, sigue este orden estricto de arranque:

1. **Preparar Base de Datos (`GDI`):**
   * Ejecuta los scripts `.sql` de la carpeta `codigos_gdi/` para crear las tablas e inicializar la base de datos.
2. **Cargar Firmware en `ESP32-S3`:**
   * Conecta la **ESP32-S3** al equipo con los pulsadores cableados a `GPIO 5`, `GPIO 4` y `GND`.
   * Abre el sketch de Arduino, verifica la conexión Wi-Fi/MQTT y súbelo a la placa.
3. **Abrir Entorno en `RoboDK`:**
   * Carga el archivo de estación (`.rdk`) de la célula.
   * Abre y mantén disponibles los scripts **`MQTTListener`** y **`RobotController`**.
4. **Lanzar Comunicaciones y Trazabilidad:**
   * Ejecuta el script **`MQTTListener`** en RoboDK para iniciar la escucha de mensajes.
   * Inicia el script de Python de **`codigos_gdi/`** para comenzar el registro en la base de datos.
5. **Secuencia de Operación en Planta:**
   * **Encajado:** Pulsa el botón en **`GPIO 5`** (sensor de paquetes) ➔ Se ejecuta `P&P_Paq` e introduce un paquete en la caja.
   * **Cerrado:** Tras introducir **6 paquetes**, la cinta transportadora avanza automáticamente y la caja pasa por la cerradora.
   * **Paletizado:** Cuando la caja llega al final de la cinta, pulsa el botón en **`GPIO 4`** (sensor de cajas) ➔ Se ejecuta `P&P_CajaCerrada.py` y el segundo robot ABB la paletiza.
