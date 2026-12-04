# Analizador de entropía y generador de contraseñas

Una herramienta para estudiantes y cualquier persona que quiera crear contraseñas
realmente seguras. Calcula qué tan resistente es una contraseña contra ataques de
fuerza bruta y genera contraseñas y frases seguras. Todo se calcula en tu navegador:
nada se envía a ningún servidor.

## Qué hace

**1. Analizador de contraseñas**
Escribe o pega una contraseña y te muestra en tiempo real:
- Entropía teórica y efectiva en bits (E = L × log₂(R))
- Clasificación: Muy débil, Débil, Media, Fuerte o Muy fuerte
- Tiempo estimado de descifrado contra un clúster de GPU (10¹¹ intentos por segundo)
- Patrones débiles detectados: secuencias de teclado (qwerty, 1234), repeticiones (aaa),
  años comunes (1990–2026) y palabras comunes en español

**2. Generador de contraseñas**
Contraseñas aleatorias con `window.crypto.getRandomValues()` (nunca `Math.random()`).
Eliges longitud (8–64), tipos de caracteres y si excluyes caracteres ambiguos (0, O, 1, l, I, |).

**3. Generador de frases de contraseña**
Frases de 3 a 8 palabras comunes en español, unidas con el separador que elijas.
Una frase de 5 palabras de una lista de más de 6000 supera los 60 bits de entropía:
fácil de recordar y difícil de adivinar.

**4. Modo lote**
Genera hasta 20 credenciales temporales de un solo uso, para prácticas de
laboratorio o altas de usuarios.

## Cómo usarla

Abre el archivo `index.html` en tu navegador. No necesitas internet ni instalar nada.
Es un solo archivo, sin dependencias externas.

## Uso libre

Puedes usarla, compartirla y modificarla libremente.
