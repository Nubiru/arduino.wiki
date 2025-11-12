# 🎓 Proyecto Arduino: Control de LEDs con Botón

Alumno: Gabriel Osemberg


Bienvenido a la documentación del proyecto de **Control de LEDs con Temporización Variable mediante Botón**.

---

## 📋 Descripción del Proyecto

Este proyecto universitario implementa un sistema de control para **2 LEDs sincronizados** en Arduino Uno, con la capacidad de cambiar dinámicamente el tiempo de parpadeo mediante un pulsador.

### ✅ Requisitos Cumplidos

1. **Requisito Básico**: Encender y apagar 2 LEDs de forma sincronizada
2. **Requisito Extendido**: Agregar un pulsador que alterna el delay entre 1000ms y 2000ms

---

## 🚀 Inicio Rápido

### Opción 1: Simulador Wokwi (Recomendado)

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo

# 2. Abrir en VSCode con extensión Wokwi
code .

# 3. Presionar F1 → "Wokwi: Start Simulator"
```

### Opción 2: Arduino Físico

```bash
# 1. Abrir Arduino IDE
# 2. Abrir el archivo blink_leds.ino
# 3. Conectar Arduino Uno vía USB
# 4. Seleccionar puerto y placa
# 5. Subir el sketch (Upload)
```

---

## 📂 Estructura del Proyecto

```
arduino/
├── blink_leds.ino      # Código principal en C/Arduino
├── blink_leds.asm      # Versión en Ensamblador AVR
├── diagram.json        # Circuito para Wokwi
├── wokwi.toml          # Configuración de Wokwi
├── README.md           # Documentación completa
├── tarea.txt           # Requisitos del profesor
└── asm.txt             # Referencia de Assembly
```

---

## 🔌 Diagrama de Conexión

```
┌─────────────────┐
│   Arduino Uno   │
│                 │
│  Pin 8 ─┬─[220Ω]─[LED1]─┬─ GND
│         │                │
│  Pin 9 ─┼─[220Ω]─[LED2]─┤
│         │                │
│  Pin 2 ─┴─[Botón]────────┘
│                 │
└─────────────────┘
```

### Componentes Necesarios
- ✅ 1x Arduino Uno (ATmega328P)
- ✅ 2x LEDs (cualquier color)
- ✅ 2x Resistencias 220Ω
- ✅ 1x Pulsador (Push Button)
- ✅ 1x Breadboard
- ✅ Cables de conexión

---

## 💻 Implementaciones

Este proyecto incluye **DOS versiones** del mismo programa:

### 1. Versión C/Arduino
- 📄 Archivo: `blink_leds.ino`
- ✨ Fácil de leer y mantener
- 🔄 Compatible con Wokwi Simulator
- 🛡️ Incluye debouncing del botón

### 2. Versión Ensamblador AVR
- 📄 Archivo: `blink_leds.asm`
- ⚡ Control directo del hardware
- 🎯 Optimizado para ATmega328P
- 📚 Propósito educativo

---

## 📚 Documentación del Proyecto

### 📖 Documentos Principales

- **[README Completo](../README.md)** - Documentación completa con todas las secciones
- **[Instrucciones de Entrega](../INSTRUCCIONES_PROFESOR.md)** - Guía paso a paso para Wokwi.com y GitHub

### 💻 Archivos de Código

- **[blink_leds.ino](../blink_leds.ino)** - Implementación en C/Arduino (código principal)
- **[blink_leds.asm](../blink_leds.asm)** - Implementación en Assembly AVR (educativo)

### 🔍 Secciones del README

El README contiene toda la información necesaria:

- **[Requisitos de Hardware](../README.md#requisitos-de-hardware)** - Lista de componentes y diagrama
- **[Cómo Ejecutar en Wokwi](../README.md#cómo-ejecutar-en-wokwi-extensión-vscode)** - Guía del simulador
- **[Funcionalidad Explicada](../README.md#funcionalidad-explicada)** - Cómo funciona el proyecto
- **[Comparación C vs Assembly](../README.md#comparación-de-código-c-vs-ensamblador)** - Diferencias entre implementaciones
- **[Objetivos de Aprendizaje](../README.md#objetivos-de-aprendizaje)** - Qué aprenderás
- **[Subir a Wokwi.com](../README.md#cómo-subir-a-wokwicom)** - Crear enlace compartible
- **[Subir a GitHub](../README.md#cómo-subir-a-github)** - Crear repositorio
- **[Troubleshooting](../README.md#troubleshooting)** - Solución de problemas

---

## 🎯 Objetivos de Aprendizaje

Al completar este proyecto, aprenderás:

1. ✅ **GPIO Digital**: Configuración de pines de entrada/salida
2. ✅ **Temporización**: Uso de delays y timers
3. ✅ **Entrada de Usuario**: Lectura de botones con pull-up
4. ✅ **Debouncing**: Filtrado de ruido en señales digitales
5. ✅ **Bajo Nivel**: Manipulación directa de registros
6. ✅ **Comparación**: Paradigmas de alto vs bajo nivel
7. ✅ **Simulación**: Pruebas virtuales antes de hardware

---

## 🔗 Enlaces Útiles

### Documentación Oficial
- [Arduino Reference](https://www.arduino.cc/reference/en/)
- [ATmega328P Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)
- [AVR Instruction Set](http://ww1.microchip.com/downloads/en/devicedoc/atmel-0856-avr-instruction-set-manual.pdf)
- [Wokwi Documentation](https://docs.wokwi.com/)

### Recursos Educativos
- [Arduino Assembly Tutorial](https://github.com/mhitza/8a4608f4dfdec20d3879)
- [Real Programmers Write Assembly](https://arduino-craft-corner.de/index.php/2021/10/11/real-programmers-write-assembly-code/)

---

## 🤝 Contribuciones

Este es un proyecto educativo. Sugerencias de mejora:
- 🔄 Más modos de parpadeo (alternado, PWM)
- 🎨 Soporte para LEDs RGB
- 🔢 Display LCD para mostrar tiempo actual
- 📊 Múltiples botones para control fino

---

## 👨‍🎓 Autor

**Gabriel Osemberg**
Curso: Programación de Microcontroladores
Herramienta: Wokwi Simulator + Arduino IDE
Fecha: 2025

---

## 📄 Licencia

Proyecto educativo de código abierto.
Libre de usar para aprendizaje y enseñanza.

---

**¿Necesitas ayuda?** Revisa la sección [Troubleshooting](../README.md#troubleshooting) del README o el documento [Instrucciones de Entrega](../INSTRUCCIONES_PROFESOR.md).
