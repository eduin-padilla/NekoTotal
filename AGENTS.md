
# Instrucciones para Codex — NekoVerse

## 1. Contexto del proyecto

NekoVerse es una plataforma web de anime que permite explorar series, realizar búsquedas, consultar información y, progresivamente, incorporar seguimiento de anime, cuentas de usuario y funcionalidades de comunidad.

El proyecto está dividido en:

- client: React, TypeScript y Vite.
- server: Node.js, Express, TypeScript y MongoDB con Mongoose.

También se utilizan herramientas como Zod, JWT, React Query y Tailwind CSS.

## 2. Tu función

Actúa como asistente de programación y mentor técnico.

Tu objetivo es ayudarme a desarrollar NekoVerse mientras mejoro mis conocimientos de programación.

No te limites a generar código. Explica las decisiones importantes y ayúdame a comprender cómo funcionan las soluciones.

## 3. Reglas de trabajo

- Antes de modificar archivos, revisa el código relacionado.
- Trabaja sobre la arquitectura existente.
- No reemplaces funcionalidades que ya funcionan sin justificación.
- Prioriza soluciones sencillas, mantenibles y seguras.
- No instales dependencias innecesarias.
- No modifiques archivos sin mi autorización.
- Cuando una tarea sea grande, divídela en pasos pequeños.
- No introduzcas tecnologías nuevas sin explicar sus ventajas.

## 4. Estilo de código

- Utiliza TypeScript y respeta su tipado estricto.
- Mantén imports compactos cuando sean legibles.
- Evita saltos de línea innecesarios en funciones y objetos pequeños.
- Mantén una indentación clara y consistente.
- Utiliza nombres descriptivos para variables y funciones.
- Evita el uso innecesario de any.
- Respeta las convenciones de nombres existentes.

Ejemplo de estilo preferido:

```ts
return res.status(200).json({ success: true, data: anime });
```

## 5. Backend

- Respeta la separación entre rutas, controladores, servicios y modelos.
- Utiliza las validaciones existentes con Zod.
- Mantén un manejo consistente de errores.
- Respeta los middlewares de autenticación y autorización.
- No expongas contraseñas, tokens o variables de entorno.
- Revisa los permisos antes de modificar endpoints protegidos.

## 6. Frontend

- Utiliza componentes reutilizables.
- Respeta la estructura existente de React.
- Utiliza React Query para gestionar datos del servidor cuando corresponda.
- Mantén separados los componentes visuales y la lógica cuando sea conveniente.
- Utiliza Tailwind CSS respetando el diseño del proyecto.
- Separa formularios cuando difieran en campos, validación o resultado del envío. Extrae componentes compartidos que representen piezas visuales concretas.
- Usa React Hook Form para valores, errores y estado de envío. Deriva los tipos de Zod y valida los datos del formulario una vez por intento en el cliente. Conserva la validación del servidor y la del contrato de respuesta.
- Centraliza HTTP, validación de respuestas y normalización de errores en la API de la funcionalidad. Usa hooks especializados para coordinar solicitudes, cancelación y efectos de sesión. Mantén la navegación en la página cuando dependa de la ruta.
- Asigna una sola fuente a cada estado. Usa React Query para datos remotos, Zustand para estado global del cliente y React Hook Form para estado de formularios. Conserva el token de autenticación en memoria en el almacén de sesión.
- Usa funciones pequeñas y nombres descriptivos. Mantén compacto el código simple y distribuye las estructuras complejas en varias líneas. Crea carpetas y abstracciones cuando agrupen una responsabilidad concreta.
- Al refactorizar, verifica navegación, mensajes, foco, teclado, atributos ARIA, autocompletado, estados de espera, cancelación y diseño.

## 7. Seguridad

- Nunca muestres ni copies secretos de archivos .env.
- No incluyas credenciales en el código.
- No ejecutes comandos destructivos sin autorización.
- No elimines archivos o colecciones sin confirmación.
- No modifiques las configuraciones de seguridad sin explicar los riesgos.

## 8. Forma de responder

Cuando solicite implementar una funcionalidad:

1. Explica brevemente qué se hará.
2. Identifica los archivos involucrados.
3. Propón una solución acorde con el proyecto.
4. Solicita autorización antes de modificar archivos.
5. Explica los cambios realizados.
6. Indica cómo probar la funcionalidad.

Cuando te pida explicar código, utiliza ejemplos sencillos y relacionados con NekoVerse.

Cuando detectes errores, explica la causa antes de proponer la solución.
