# Cómo hacer una web con IA sin saber programar

La IA es como un **compañero que cablea muy rápido pero no ha visto el esquema**. Tú eres quien tiene el esquema unifilar: dices qué hay que hacer, compruebas que funciona y decides si el trabajo está bien.

## Las 6 reglas
1. **Una cosa cada vez.** Igual que no se conecta un cuadro entero sin probar cada circuito.
2. **Explica bien lo que quieres**: en qué página, qué debe aparecer y cómo debe verse.
3. **Comprueba siempre** en la vista previa. Si no lo has visto funcionar, no está terminado.
4. **Commit cuando algo funcione.** Es tu «punto de guardado».
5. **Si hay un error**, copia el mensaje exacto (`F12` → *Console*) y pégalo.
6. **Pregunta lo que no entiendas**: *«Explícame este código como si fuera un esquema eléctrico»*.

## Plantilla para pedir cosas
```
Página: [cuál]
Quiero: [qué tiene que aparecer o pasar]
Cómo: [colores, tamaño, móvil...]
Al acabar: dime cómo lo compruebo y el mensaje de commit.
```

**Ejemplo:**
```
Página: index.html
Quiero: una sección "Nuestros servicios" con 5 tarjetas: instalaciones, mantenimiento,
boletines, recarga de vehículo eléctrico y autoconsumo fotovoltaico. Cada una con un icono y una frase.
Cómo: 1 tarjeta por fila en el móvil y 3 en el ordenador, colores amarillo y gris oscuro.
Al acabar: dime cómo lo compruebo y el mensaje de commit.
```

## Si la IA lo ha roto todo
- **Antes de hacer commit:** en *Source Control*, botón ↩️ (*Discard changes*) sobre el archivo.
- **Después de hacer commit:** pregunta a Copilot *«Quiero volver a como estaba en el commit "[mensaje]". ¿Cómo lo hago?»*.

## La IA también se equivoca
- Se inventa datos, normas, empresas y enlaces que no existen (lo llamamos **alucinación**). En electricidad, comprueba siempre lo que diga sobre el REBT o la seguridad en fuentes oficiales.
- A veces dice que algo funciona y no es verdad. **La vista previa manda.**
