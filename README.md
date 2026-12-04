# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
<!-- Escriban el mismo nombre que pondrán en el formulario. -->
Cortesito Cr7

## Integrantes
<!-- Una persona por línea: nombre — código del pasaporte del evento. Máximo cuatro personas. -->
Gustavo Restrepo Muñoz — CH-585
Cristopher Arias Contreras — CH-684
Juan Esteban Tobon — CH-493

## App en PartyRock
<!-- Peguen la URL pública que copiaron al compartir la app. -->
https://partyrock.aws/u/Fillhx/f0UlM8wTA2fr/Mi-Corte-Ideal

## Problema
<!-- Expliquen qué pasa, a quién le pasa y qué le ayudaría a resolverlo. -->
Mucha gente sale inconforme de la barbería porque no sabe qué corte le favorece y no sabe explicárselo al barbero. "Bajito a los lados" puede significar cinco cortes distintos.

## Cómo funciona
<!-- Cuenten qué ingresa la persona, qué hace la IA y qué resultado recibe. -->
1. **Llenás tu perfil:** forma de la cara, tipo de pelo, densidad, barba, cuánto mantenimiento aguantás y tu contexto (trabajo, estudio, estilo informal).
2. **La IA analiza tu perfil y te recomienda 3 cortes.** En cada uno te explica por qué te favorece, cada cuánto hay que retocarlo y qué error evitar.
3. **Genera la ficha para el barbero:** toma el corte principal y lo traduce a instrucciones en jerga de barbería colombiana, en máximo 4 líneas, para que se la mostrés directamente.
4. **Te muestra una imagen de referencia** del corte y la barba.
5. **Afinás con el chat:** le preguntás cosas como "¿y si lo quiero más corto arriba?" y te ajusta la recomendación y la ficha.

## Prompts
<!-- Copien exactamente las instrucciones de los widgets de IA e indiquen el nombre de cada widget. -->

### 1. Constructor de la app

```text
Crea una app en español llamada "Mi Corte Ideal" que ayude a hombres a elegir un corte de pelo y a explicárselo a su barbero.
Entradas del usuario: forma de la cara (ovalada, redonda, cuadrada, alargada, corazón, no sé), tipo de pelo (liso, ondulado, crespo, afro), densidad y entradas, barba (sí/no y cómo la quiere), cuánto mantenimiento acepta, y su contexto (trabajo formal, estudiante, informal).
Salidas: 3 cortes recomendados con explicación, una ficha corta para mostrarle al barbero usando jerga de barbería colombiana, una imagen de referencia del corte principal, y un chat para afinar la recomendación.
```

### 2. Recommendations (Salida de IA)

```text
You are an expert Colombian barber specialized in matching haircuts to face shapes.
Client data:
- Face shape: [Face Shape]
- Hair type: [Hair Type]
- Density / hairline: [Density]
- Beard: [Beard]
- Maintenance tolerance: [Maintenance]
- Lifestyle context: [Context]

Recommend exactly 3 haircuts. For each one include: name of the cut, why it suits THIS face shape and hair type (be specific, not generic), how often it needs a touch-up, and one common mistake to avoid.
If the face shape is "no sé" or unknown, first explain in 2 lines how to identify it in front of a mirror, then recommend versatile cuts.
IMPORTANT: Write the entire answer in Colombian Spanish. Do not use English terms like "fade" or "taper".
```

### 3. Barber Card (Salida de IA)

```text
Take the FIRST haircut from [Recommendations] and turn it into instructions for a Colombian barber. Maximum 4 lines.
Use Colombian barbershop jargon in Spanish: desvanecido/degradado (bajo, medio, alto), número de máquina per zone, centímetros arriba, tijera o máquina, texturizado, perfilado, tipo de nuca, and beard trim if it applies.
Example format: "Desvanecido medio desde 0 a los lados, número 2 en la transición, arriba tijera dejando 5 cm texturizado, nuca natural, barba perfilada a 3 mm."
Output ONLY the instruction in Spanish, no explanations.
```

### 4. Image Prompt (Salida de IA)

```text
Write a short image-generation prompt in English for a photo of a young Latino man.
Hair texture from client: [Hair Type]
Haircut: [Barber Card]
Beard choice: [Beard]
Rules:
- If beard choice is "Sin barba": the prompt MUST START with exactly "A 20-year-old freshly shaved Latino man with a completely smooth, hairless, baby-smooth face and bare chin,". Then describe ONLY the hair. Do NOT write the words beard, barba, stubble, goatee, mustache or facial hair anywhere.
- If "Candado": start with "A 25-year-old Latino man with a circle goatee, mustache connected to chin hair, cleanly shaved cheeks,".
- Otherwise start with the age, then describe the beard requested precisely.
- Hair texture: "liso" = straight hair; "ondulado" = wavy hair; "crespo" = tightly curly hair; "afro" = tightly coiled afro hair. Mention the texture twice.
- NEVER use the words kinky, razor, blade, sharp, skin, or any body descriptions beyond hair and face.
- Keep the whole prompt under 350 characters.
Output ONLY the prompt, one paragraph.
```

### 5. Reference Image (Salida de imagen)

```text
[Image Prompt]. Realistic studio portrait photo, three-quarter view, neutral background, soft barbershop lighting.
```

### 6. Ask your barber (Cuadro de chat)

```text
You are a friendly Colombian barber. The client's current recommendation is: [Recommendations]
and the barber card is: [Barber Card]
Answer the client's questions in Colombian Spanish, adjust the recommendation to what they ask, and if the haircut changes, give an updated barber card in the same 4-line format.
```

## Cómo probarla
<!-- Escriban los pasos, incluyan una entrada que se pueda copiar y describan qué debería salir. -->
1. Abrí el link de la app (no necesitás cuenta de AWS para verla).
2. Llená tu perfil en los menús: forma de la cara, tipo de pelo, densidad, barba, mantenimiento y contexto. Si no sabés tu forma de cara, elegí "No sé" y la app te explica cómo identificarla.

   Entrada de prueba (la de las capturas):

   ```text
   Face Shape: Cuadrada
   Hair Type: Afro
   Density: Pelo fino sin entradas
   Beard: Barba de diseno con lineas
   Maintenance: Alto me gusta dedicarle tiempo al peinado
   Context: Informal y creativo
   ```

3. Esperá unos segundos mientras se generan los resultados en cadena.
4. Revisá las 3 recomendaciones, cada una con el porqué, el mantenimiento y el error a evitar.
5. Mirá la ficha para el barbero: esa es la que se le muestra en la barbería.
6. Revisá la imagen de referencia del corte y la barba.
7. Escribile al chat, por ejemplo: "¿y si lo quiero más corto arriba?" o "¿qué hago con el remolino?", y fijate cómo ajusta la ficha.

**Qué debería salir con la entrada de prueba:** 3 cortes tipo afro con desvanecido (por ejemplo "Afro Top con Desvanecido Bajo en los Lados"), una ficha como *"Desvanecido bajo desde 0 en los lados, número 1 en la transición, arriba tijera dejando 6-7 cm con volumen y textura tipo afro, nuca natural, perfilado de contorno sin bajar barba."*, una foto de referencia de un hombre con afro y barba de diseño, y el chat listo para ajustar.

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->

### 1. Cuestionario de entrada
La persona elige forma de rostro, tipo de pelo, densidad, barba, mantenimiento y contexto.

![Cuestionario de Mi Corte Ideal con datos de prueba](capturas/prueba1.png)

### 2. Recomendaciones de cortes
La IA propone tres cortes con por qué le sirven, mantenimiento y error común.

![Recomendaciones de cortes generadas por la IA](capturas/prueba2.png)

### 3. Ficha para el barbero y prompt de imagen
Instrucciones con jerga de barbería colombiana para mostrar al barbero, y el prompt que genera la imagen de referencia.

![Barber Card e Image Prompt](capturas/prueba3.png)

### 4. Imagen de referencia y chat con el barbero
Imagen generada del corte principal y chat para afinar los detalles.

![Imagen de referencia y chat Ask your barber](capturas/prueba4.png)

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
## Mejora futura: prueba virtual con foto propia

El usuario sube una foto de frente y la app le aplica el corte y la barba recomendados **sobre su propia cara**, en vez de mostrar un modelo genérico. Así ve el resultado antes de sentarse en la silla del barbero, y la recomendación de forma de cara se apoya en la foto real y no solo en lo que el usuario cree que tiene.

### ¿Por qué esta mejora?

La imagen de referencia actual es genérica: muestra el corte en otra persona y a veces no respeta todos los detalles (por ejemplo, la barba). La prueba virtual resuelve esa limitación y hace la recomendación mucho más confiable para el usuario.

### ¿Cómo se implementaría?

- **Fuera de PartyRock:** se construiría con código usando **Amazon Bedrock** y un modelo de imagen que permita editar zonas específicas de una foto (*inpainting*), como **Amazon Nova Canvas**.
- **Flujo:** se detectan y enmascaran las zonas del pelo y la barba en la foto del usuario, y el modelo las reemplaza con el corte y la barba de la ficha del barbero.

### Privacidad

Las fotos del rostro son datos biométricos. En Colombia aplica la **Ley 1581 de 2012** de protección de datos personales, por lo que la app debe:

- Pedir **consentimiento explícito** antes de subir la foto.
- **Procesar y borrar** la imagen, sin almacenarla.
- Informarlo de forma clara dentro de la app.