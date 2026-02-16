# 🔌 Simulador de Circuitos Lógicos

Simulador interactivo educativo de compuertas lógicas digitales con visualización en tiempo real y control mediante sensor climático.

## 📋 Descripción

Este proyecto implementa un simulador visual de compuertas lógicas que demuestra la lógica digital mediante:
- 6 compuertas lógicas fundamentales con tablas de verdad
- Un circuito combinacional que implementa: **(A AND B) AND (NOT C)**
- Interface interactiva con sensor deslizable
- Visualización dinámica del circuito con SVG
- Indicadores LED que se iluminan cuando hay salida

## ✨ Características principales

✅ **6 Compuertas Lógicas** con tablas de verdad completas
- AND (Compuerta Y)
- OR (Compuerta O)
- NOT (Compuerta NO)
- NAND (Compuerta NO-Y)
- NOR (Compuerta NO-O)
- XOR (Compuerta O-Exclusiva)

✅ **Circuito Combinacional** que implementa fórmula compleja
- Entrada A: Intensidad del clima
- Entrada B: Nubosidad
- Entrada C: Lluvia/Precipitación
- Salida: (A AND B) AND (NOT C)

✅ **5 Estados Climáticos** para prueba interactiva
- 🌞 Soleado (A=0, B=0, C=0)
- 🌤️ Despejado (A=0, B=1, C=0)
- ☁️ Nublado (A=1, B=0, C=0)
- 🌧️ Lloviendo (A=1, B=1, C=1)
- ⛈️ Tormenta (A=1, B=1, C=0) → **Salida activa**

✅ **Indicadores Visuales**
- Lámpara que cambia color según clima
- LEDs que se iluminan en verde cuando hay salida
- Efecto de brillo en LEDs activos
- Valores numéricos dinámicos en SVG

## 🚀 Cómo usar

### En el navegador
1. Descarga o abre `simulador_circuitos.html`
2. Abre el archivo en cualquier navegador web
3. Desliza el sensor para cambiar el estado climático
4. Observa cómo cambian los valores y se iluminan los LEDs

### Interacción
- **Slider (Deslizador):** Cambia entre los 5 estados climáticos (0-4)
- **Automático:** Actualización cada hora basada en la hora del sistema (opcional)

## 📊 Lógica del Circuito

```
Entradas:
  A (Intensidad)  ─┐
  B (Nubosidad)   ─┼─→ AND ─┐
                   │        └─→ AND ─→ SALIDA LED
  C (Lluvia)      ─┴─→ NOT ┘

Verdad: SALIDA = 1 solo cuando A=1, B=1, C=0
         Esto ocurre en estado "Tormenta"
```

## 🛠️ Implementación en Arduino/TinkerCAD

### Componentes necesarios
- Arduino UNO
- 3 Pulsadores (Push Buttons) - para entradas A, B, C
- 3 Resistencias 10kΩ - pull-down para pulsadores
- 1 LED verde (5mm)
- 1 Resistencia 220Ω - limitador de corriente del LED
- Cables jumper
- Protoboard (opcional)

### Conexiones en Arduino
```
Pin Digital 2  ← Pulsador A (Intensidad)
Pin Digital 3  ← Pulsador B (Nubosidad)
Pin Digital 4  ← Pulsador C (Lluvia)
Pin Digital 5  ← LED ánodo (con resistencia 220Ω)
GND           ← Cátodo LED y pull-down resistencias
5V            ← VCC para pulsadores
```

### Código Arduino

```cpp
int pinA = 2;
int pinB = 3;
int pinC = 4;
int pinLED = 5;

void setup() {
  pinMode(pinA, INPUT);
  pinMode(pinB, INPUT);
  pinMode(pinC, INPUT);
  pinMode(pinLED, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int A = digitalRead(pinA);
  int B = digitalRead(pinB);
  int C = digitalRead(pinC);
  
  // Lógica: (A AND B) AND (NOT C)
  int AND1 = A & B;
  int NOT_C = !C;
  int SALIDA = AND1 & NOT_C;
  
  // Encender LED si ambas condiciones se cumplen
  digitalWrite(pinLED, SALIDA);
  
  // Mostrar resultados en Serial Monitor
  Serial.print("A=");
  Serial.print(A);
  Serial.print(" B=");
  Serial.print(B);
  Serial.print(" C=");
  Serial.print(C);
  Serial.print(" → SALIDA=");
  Serial.println(SALIDA);
  
  delay(500);
}
```

### Pasos en TinkerCAD
1. Crea nuevo proyecto en **Circuits**
2. Arrastra desde componentes:
   - 1× Arduino UNO
   - 3× Button (pulsadores)
   - 3× 10kΩ Resistor
   - 1× 220Ω Resistor
   - 1× LED (verde)
3. Conecta según esquema arriba
4. Copia el código Arduino en el editor
5. Presiona "Start simulation"

## 📁 Estructura del proyecto

```
Circuito/
├── README.md                  ← Este archivo
├── simulador_circuitos.html  ← Simulador web interactivo
└── comentarios del proyecto
```

## 🎓 Conceptos educativos

Este proyecto enseña:
- **Álgebra de Boole:** Operaciones lógicas fundamentales
- **Circuitos combinacionales:** Combinación de múltiples compuertas
- **Tablas de verdad:** Documentación de comportamiento lógico
- **Entrada-Salida digital:** Cómo evaluar condiciones para tomar decisiones
- **Visualización de datos:** Representación gráfica de procesos lógicos

## 🔧 Requisitos

**Para el simulador web:**
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Ninguna instalación requerida

**Para Arduino físico:**
- Arduino UNO
- Cable USB
- Componentes electrónicos (ver lista arriba)

## 📝 Notas importantes

1. **En la simulación web:**
   - Solo Tormenta (posición 4) ilumina el LED principal
   - Los estados climáticos se pueden cambiar automáticamente cada hora
   - Los LEDs intermedios muestran valores de AND y NOT

2. **En Arduino:**
   - Presiona los pulsadores para simular entradas
   - El LED se enciende solo cuando A=1, B=1, C=0
   - Usa Serial Monitor para ver los valores en tiempo real

3. **En TinkerCAD:**
   - Puedes simular sin hardware físico
   - Útil para aprender antes de armar el circuito real
   - Incluye multímatro para medir voltaje y corriente

## 📸 Visualización

El simulador muestra:
- **Arriba:** Lámpara que cambia de color según clima
- **Centro:** Sensor deslizable (0-4)
- **Abajo:** 6 compuertas con tablas de verdad
- **Derecha:** Circuito con LEDs activos y valores dinámicos

## 🎯 Objetivo educativo

Comprender cómo las compuertas lógicas pueden combinarse para crear circuitos que toman decisiones basadas en múltiples entradas, fundamental para la electrónica digital y programación.

## 📚 Recursos adicionales

- [Álgebra de Boole](https://es.wikipedia.org/wiki/%C3%81lgebra_de_Boole)
- [Compuertas Lógicas](https://es.wikipedia.org/wiki/Puerta_l%C3%B3gica)
- [Arduino Official](https://www.arduino.cc/)
- [TinkerCAD Circuits](https://www.tinkercad.com/circuits)

## 👤 Autor

Proyecto educativo de simulación de lógica digital

---

**Versión:** 1.0  
**Última actualización:** Febrero 2026  
**Estado:** ✅ Completado
