# Sprint 3 · Instalación conectada (IoT)
**Semanas 6–7** · Bloque de evaluación: **IoT y datos de la instalación (20 %)**

## 🎯 Objetivo
Mostrar los datos del analizador de redes de la panadería y responder a la gran pregunta de Nerea: **¿se podía haber evitado la avería del 3 de noviembre?** De paso, descubrir **por qué el cliente paga de más** en la factura.

## 📚 Conceptos
- **IoT (Internet de las Cosas)**: aparatos con sensores que envían datos por Internet. El analizador de redes conectado es un ejemplo.
- Las 4 piezas de un sistema IoT: **sensor → conectividad → plataforma en la nube → aplicación**. Busca cuál es cada una en la panadería.
- **Sensores en un cuadro eléctrico**: transformadores de intensidad, medida de tensión, sondas de temperatura en bornes, contadores inteligentes.
- **Edge computing**: el analizador calcula potencia y energía antes de enviarlas a la nube.
- **Tipos de mantenimiento**:
  - **Correctivo**: se arregla cuando se rompe.
  - **Preventivo**: termografía o reapriete cada cierto tiempo.
  - **Predictivo**: se actúa cuando los datos avisan.
- **Por qué se calienta un borne flojo**: más resistencia de contacto, más pérdidas (P = I²·R) y más calor.

## ✅ Tareas
**Semana 6: la página**
1. Página **`instalacion.html`**, que lee `datos/lecturas_cuadros.csv`:
   - **Selector de cuadro** (CGBT / CS-FRIO) y de **fechas**.
   - **Gráfico de la temperatura de bornes**, con las líneas del semáforo (50 y 70 °C) marcadas.
   - **Gráfico de la potencia (kW)**, con la potencia contratada (80 kW) marcada.
   - **Semáforo** del último dato de temperatura: 🟢 🟡 🔴.
   - **Tarjetas**: energía consumida en el periodo (kWh), potencia máxima (kW), factor de potencia medio y temperatura máxima.
2. Un **esquema del sistema IoT de la panadería** (dibujo o imagen) con analizador, conectividad, nube y aplicación.

**Semana 7: el análisis**

3. Sección **«Análisis de la avería del CS-FRIO»**. Responde con datos y capturas de tus gráficos:
   - ¿Qué día pasó la temperatura del borne a **amarillo** por primera vez? ¿Y a **rojo**?
   - ¿Cuántos días antes de la avería se podía haber avisado?
   - Mira las corrientes de las tres fases justo en el momento de la avería. ¿Qué fase falla? ¿Coincide con lo que pone el parte de intervención?
   - ¿Cuántas horas estuvieron las cámaras sin frío? (busca cuándo la potencia del CS-FRIO es 0)
   - ¿Qué tipo de mantenimiento se hacía y cuál propones?
4. Sección **«¿Por qué paga de más el cliente?»**. Responde al menos 2 de estas 3 preguntas:
   - **Picos de potencia**: ¿qué días y a qué hora se superan los 80 kW contratados? ¿Qué se está encendiendo a esa hora?
   - **Factor de potencia**: ¿cuál es el valor medio? ¿Es bueno (≥ 0,95)? ¿Qué se instala para corregirlo?
   - **Consumo en vacío**: ¿cuánto consume el edificio los domingos y por la noche, cuando no hay producción? ¿Qué puede quedarse encendido?
5. **Propuesta de alerta**: cómo debería avisar el sistema (a quién, cómo y con qué umbral).

### Prompts sugeridos
```
En instalacion.html lee datos/lecturas_cuadros.csv con PapaParse. Añade un selector de cuadro
y un gráfico de líneas de Chart.js con la temperatura_borne_c máxima de cada hora,
y dos líneas horizontales en 50 (amarillo) y 70 (rojo).
```
```
Añade un gráfico de la potencia_kw del cuadro elegido con una línea roja en 80 kW
(potencia contratada) y una tabla con los días y horas en que se supera.
```
```
Ayúdame a encontrar el primer día en que la temperatura máxima del CS-FRIO pasó de 50 °C
y de 70 °C. Muéstralo en una tabla con la temperatura máxima de cada día.
```

## 📦 Entregables
- [ ] Página con selector, 2 gráficos, semáforo y tarjetas
- [ ] Esquema del sistema IoT
- [ ] Análisis de la avería respondido con datos y capturas
- [ ] Análisis de la factura (2 o más preguntas)
- [ ] Propuesta de alerta
- [ ] Diario actualizado

## 🏁 Terminado cuando…
Nerea abre la página, elige el CS-FRIO entre el 19/10 y el 03/11 y **ve claramente cómo se acercaba la avería**.

## 📊 Rúbrica (20 puntos)
| Criterio | Insuficiente (0–1) | Suficiente (2) | Notable (3) | Excelente (4) |
|---|---|---|---|---|
| **Gráficos** | No hay | Un gráfico sin selector | Temperatura y potencia con selector | Además, umbrales marcados, fechas y unidades claros |
| **Semáforo y tarjetas** | No hay | Solo uno de los dos | Ambos funcionando | Además, cambian bien con el cuadro y las fechas |
| **Conceptos IoT** | No se explican | Definición copiada | Esquema correcto de la panadería | Además, sensores, edge y calentamiento del borne explicados |
| **Análisis de la avería** | Sin respuesta | Respuestas sin datos | Fechas, fase y horas sin frío correctas | Además, conclusiones razonadas sobre el mantenimiento |
| **Análisis de la factura y alerta** | No se trabaja | Una pregunta respondida | Dos preguntas con datos y una alerta | Tres preguntas, con soluciones técnicas (condensadores, escalonar el arranque, programación horaria) |
