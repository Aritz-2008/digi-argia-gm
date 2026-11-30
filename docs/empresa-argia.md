# ARGIA Instalaciones Eléctricas S.L. · Instalación Conectada
### Dosier para el alumnado · Digitalización, 2ª evaluación (Grado Medio de Electricidad)

> Empresa ficticia creada para clase. *Argia* significa «luz» en euskera.

## 1. La empresa
ARGIA es una **empresa instaladora y mantenedora eléctrica** de Bizkaia, fundada en 2001, con 18 personas: 12 técnicos, 2 encargados, 1 técnica de oficina técnica y 3 personas en administración. Hace:
- Instalaciones eléctricas de baja tensión en viviendas, comercios, naves e industrias.
- Mantenimiento de cuadros eléctricos y reparación de averías.
- Boletines (certificados de instalación) y revisiones.
- Iluminación LED, puntos de recarga de vehículo eléctrico y autoconsumo fotovoltaico.

Sus clientes principales están en `datos/clientes.csv`.

## 2. Tú en ARGIA
Has entrado en ARGIA como **aprendiz de electricista** (formación dual). La gerente, **Nerea Agirre**, te hace un encargo:

> *«Queremos ofrecer a nuestros clientes un servicio nuevo: "mantenimiento conectado". Necesito una web que explique a la plantilla y a los clientes qué es la nube y las tecnologías digitales, que sustituya los partes de papel de los técnicos y que enseñe los datos de la instalación piloto que hemos monitorizado. Al final, quiero que me propongas en qué tecnologías invertir.»*

## 3. Los problemas de ARGIA
1. **Partes de intervención en papel**: los técnicos los rellenan en la furgoneta, se pierden o llegan días tarde a la oficina, y se factura con retraso.
2. **Nadie sabe en tiempo real** qué técnico está en cada cliente ni qué averías quedan pendientes.
3. **Averías por sorpresa en los clientes**: el **3 de noviembre de 2026, a las 15:15, se quemó un borne** en el subcuadro de las cámaras frigoríficas de la Panadería Industrial Gorbeia. Las cámaras estuvieron **casi 20 horas sin frío** y el cliente tiró el género. Está muy enfadado.
4. **Los clientes pagan de más en la factura de la luz** y no saben por qué.
5. **Poca formación digital**: mucha gente de la plantilla no sabe qué es «la nube» ni el «IoT».

## 4. La instalación piloto: Panadería Industrial Gorbeia
En octubre de 2026, ARGIA instaló **analizadores de redes conectados a Internet** en dos cuadros de la panadería:

| Cuadro | Qué alimenta |
|---|---|
| **CGBT** | Cuadro general de baja tensión: todo el edificio (hornos, amasadoras, tienda, alumbrado, frío…) |
| **CS-FRIO** | Subcuadro de las cámaras frigoríficas (compresor trifásico) |

Cada **15 minutos** envían a la nube:

| Dato | Qué mide |
|---|---|
| `tension_v` | Tensión media fase-neutro (V) |
| `corriente_l1_a`, `corriente_l2_a`, `corriente_l3_a` | Corriente de cada fase (A) |
| `potencia_kw` | Potencia activa (kW) |
| `factor_potencia` | Factor de potencia (cos φ) |
| `energia_kwh` | Energía consumida en esos 15 minutos (kWh) |
| `temperatura_borne_c` | Temperatura del borne más caliente del cuadro, medida con un sensor (°C) |

Tienes los datos del 5 de octubre al 15 de noviembre de 2026 en `datos/lecturas_cuadros.csv`.

**Datos del cliente:**
- Potencia contratada: **80 kW**.
- Horario de producción: lunes a sábado de 4:00 a 14:00.
- Tienda abierta: lunes a sábado de 7:00 a 20:00.
- Domingo cerrado. Las cámaras frigoríficas funcionan siempre.

**Semáforo de temperatura de bornes** (criterio de mantenimiento de ARGIA):
- 🟢 verde < 50 °C: correcto.
- 🟡 amarillo 50–70 °C: programar revisión y reapriete.
- 🔴 rojo > 70 °C: intervención urgente.

> **La gran pregunta de Nerea:** *¿Podríamos haber evitado la avería de la panadería si alguien hubiera mirado los datos?*

## 5. Lo que tiene que tener la web
| Sección | Contenido |
|---|---|
| **Portada** | Presentación de ARGIA y del servicio de mantenimiento conectado |
| **La nube en ARGIA** | Qué es la nube, tipos de servicio y qué servicios usamos |
| **Partes de intervención** | Formulario en la nube, código QR para el cuadro del cliente y tabla con los últimos partes |
| **Instalación conectada** | Gráficos del analizador de redes, semáforo y análisis de la avería y del consumo |
| **Tecnologías habilitadoras** | Fichas de las tecnologías de la Industria 4.0 aplicadas a las instalaciones eléctricas |
| **Propuesta** | Qué tecnologías recomiendas a ARGIA y a sus clientes, en qué orden y cuánto cuestan |
