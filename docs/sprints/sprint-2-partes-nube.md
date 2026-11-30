# Sprint 2 · Partes de intervención en la nube
**Semanas 4–5** · Bloque de evaluación: **Servicios cloud (20 %)**

## 🎯 Objetivo
Sustituir el parte de papel por un **formulario en la nube**. El técnico escanea el QR pegado en el cuadro del cliente, rellena el parte desde el móvil y la oficina lo ve al momento en la web.

## 📚 Conceptos
- **Almacenamiento en la nube** y **trabajo colaborativo**: técnicos y oficina sobre los mismos datos.
- **Sincronización**: lo que escribe el técnico en la obra aparece al momento en la hoja de cálculo y en la web.
- **Permisos**: lector, comentador y editor. Compartir con personas concretas no es lo mismo que «cualquiera con el enlace».
- **Seguridad en la nube**: contraseñas robustas, verificación en dos pasos, copias de seguridad e historial de versiones.
- **Datos públicos y datos personales**: lo que se publica en Internet lo puede ver cualquiera.

## ✅ Tareas
1. **Formulario de Google** «Parte de intervención ARGIA» con estos campos:
   - Código de técnico (lista TEC-01 … TEC-05)
   - Cliente (lista)
   - Tipo de intervención: instalación nueva, mantenimiento preventivo, avería, revisión o inspección, boletín o certificado
   - Horas (número)
   - Material utilizado
   - ¿Trabajo terminado? (Sí/No)
   - Observaciones
2. Vincular el formulario a una **hoja de cálculo**. Importa en ella los datos de `datos/partes_ejemplo.csv` para tener historial: *Archivo → Importar → Insertar filas nuevas*.
3. Rellenar el formulario **5 veces desde el móvil** como si fueras un técnico.
4. **Publicar la hoja como CSV**: *Archivo → Compartir → Publicar en la web* → la hoja de respuestas → *Valores separados por comas (.csv)* → copia el enlace.
5. Página **`partes.html`**:
   - **Código QR** que abre el formulario, preparado para imprimirlo y pegarlo en la puerta del cuadro del cliente.
   - **Tarjetas**: partes de hoy, horas totales, averías abiertas (trabajo no terminado) e intervenciones por tipo.
   - **Tabla con los últimos 20 partes**, leída del enlace CSV publicado. Los trabajos no terminados se resaltan.
   - Botón **«Actualizar»**.
6. **Seguridad en la nube** (sección en `nube.html`): explica qué permisos has dado al formulario y a la hoja y por qué; qué datos son públicos y por qué usamos códigos y no nombres; cómo recuperar una versión anterior de la hoja (pruébalo); y por qué activaste la verificación en dos pasos.

### Prompts sugeridos
```
En partes.html lee este CSV publicado de Google Sheets con PapaParse.
Muestra 4 tarjetas (partes de hoy, horas totales, trabajos sin terminar e intervenciones por tipo)
y una tabla con los 20 partes más recientes. Los trabajos sin terminar, en naranja.
Si no se puede cargar el CSV, muestra un mensaje de error en español.
```
```
Añade en partes.html un código QR con qrcodejs que abra este formulario.
Ponlo dentro de una etiqueta para imprimir y pegar en un cuadro eléctrico, con el logo de ARGIA
y el texto "Técnico: escanea para registrar tu intervención".
```

## 📦 Entregables
- [ ] Formulario y hoja funcionando, con al menos 5 partes tuyos
- [ ] `partes.html` con QR, tarjetas y tabla con datos reales de tu hoja
- [ ] Sección «Seguridad en la nube»
- [ ] Captura del historial de versiones en `img/`
- [ ] Diario actualizado

## 🏁 Terminado cuando…
Un compañero escanea tu QR, registra una intervención y, al pulsar «Actualizar», aparece en tu web.

## 📊 Rúbrica (20 puntos)
| Criterio | Insuficiente (0–1) | Suficiente (2) | Notable (3) | Excelente (4) |
|---|---|---|---|---|
| **Formulario** | No existe | Faltan campos | Completo | Además, con validaciones (números, obligatorios, listas) |
| **Hoja y publicación** | No conectada | Conectada sin publicar | Publicada como CSV | Además, con historial importado y bien organizada |
| **Página de partes** | No muestra datos | Solo tabla | Tabla y tarjetas | Además, etiqueta QR, botón «Actualizar» y mensaje de error |
| **Sincronización real** | No funciona | Funciona a veces | Funciona | Probado con compañeros desde el móvil |
| **Seguridad en la nube** | No se trabaja | Explicación genérica | Permisos y datos públicos bien explicados | Además, historial de versiones probado y verificación en dos pasos justificada |
