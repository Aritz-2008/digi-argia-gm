# Sprint 1 · ARGIA en la nube
**Semanas 2–3** · Bloque de evaluación: **Web publicada (15 %)**

## 🎯 Objetivo
Crear la web de ARGIA (portada, menú y servicios) y una página que explique **qué servicios en la nube usa este proyecto**.

## 📚 Conceptos
- **Modelos de servicio cloud**, comparados con la luz de casa:
  - **IaaS** (infraestructura): te alquilan la acometida y el cuadro, y tú haces toda la instalación.
  - **PaaS** (plataforma): te dan la instalación hecha con enchufes; tú solo enchufas tus aparatos (tu código).
  - **SaaS** (software): solo usas el servicio, como encender la luz con el interruptor.
- **Nube pública, privada e híbrida**.
- **Ventajas** (acceso desde cualquier sitio, sin comprar servidores, copias automáticas) e **inconvenientes** (dependes de Internet y del proveedor, y tus datos están fuera).
- Un parecido útil: la nube funciona como la **red eléctrica**. No hace falta tener una central en casa: se paga por lo que se usa.

## ✅ Tareas
1. **Portada** de ARGIA: quiénes somos, qué hacemos, servicios y el nuevo servicio de «mantenimiento conectado». Puedes usar una imagen generada con IA, indicándolo.
2. **Menú** en todas las páginas: Inicio · La nube · Partes · Instalación conectada · Tecnologías · Propuesta. Crea las páginas que falten vacías, con su título.
3. Sección **«Nuestros clientes»** con una tarjeta por cliente (`datos/clientes.csv`).
4. Página **`nube.html`** («La nube en ARGIA»):
   - Qué es la nube, explicado con tus palabras y un esquema. Puedes usar el parecido con la red eléctrica.
   - IaaS, PaaS y SaaS con un ejemplo cada uno.
   - **Tabla de los servicios que usamos en este proyecto**: GitHub, GitHub Pages, Codespaces, Copilot, Google Forms, Google Sheets y la plataforma del analizador de redes. Para cada uno: para qué lo usamos, modelo (IaaS, PaaS o SaaS), si es gratis o de pago y qué pasaría si dejara de funcionar.
   - 3 ventajas y 3 inconvenientes de la nube **para ARGIA**.
5. Comprobar que la web se ve bien en el móvil.

### Prompts sugeridos
```
Crea un menú igual en todas las páginas con estos enlaces: [lista].
Crea las páginas que falten con la misma cabecera y pie, y solo un título.
En el móvil, el menú debe abrirse con un botón de hamburguesa.
```
```
Crea nube.html con una tabla de servicios cloud. Columnas: servicio, para qué lo usamos,
modelo (IaaS/PaaS/SaaS), precio y qué pasa si falla. Filas: [lista]. Que se vea bien en el móvil.
```

## 📦 Entregables
- [ ] Portada, menú y clientes publicados
- [ ] Página «La nube en ARGIA» completa
- [ ] Al menos 5 commits con buenos mensajes
- [ ] Diario actualizado

## 📊 Rúbrica (15 puntos)
| Criterio | Insuficiente (0–1) | Suficiente (2) | Notable (2,5) | Excelente (3) |
|---|---|---|---|---|
| **Publicación** | No está publicada | Publicada con fallos | Publicada y funcionando | Además, con commits frecuentes y bien explicados |
| **Portada y clientes** | Plantilla sin cambiar | Poco contenido | Completa | Atractiva y bien adaptada a ARGIA |
| **Menú y estructura** | Sin menú | Menú incompleto | Menú igual en todas las páginas | Además, funciona bien en el móvil |
| **Conceptos cloud** | Mal explicados o copiados | Explicados de forma básica | IaaS, PaaS y SaaS con ejemplos correctos | Ejemplos propios del sector eléctrico, muy claros |
| **Tabla de servicios** | No hay | Incompleta | Completa y correcta | Además, ventajas e inconvenientes razonados para ARGIA |
