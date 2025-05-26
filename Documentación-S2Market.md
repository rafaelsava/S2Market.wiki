# Definición del proyecto 

## Criterios de éxito

| Objetivo                                            | Criterio de Éxito                                                                 |
| :-------------------------------------------------- | :-------------------------------------------------------------------------------- |
| Publicar productos fácilmente                       | El 90% de los usuarios logra publicar un producto sin errores en menos de 3 minutos. |
| Buscar productos de manera eficiente                | El 85% de los usuarios encuentra al menos un producto relevante en menos de 3 intentos de búsqueda. |
| Recibir recomendaciones útiles del asistente virtual | El 70% de las interacciones con el asistente virtual resultan en una acción útil (como ver un producto, realizar una búsqueda o editar una publicación). |
| Navegar fácilmente por la app                       | El 95% de los usuarios completa una tarea básica (buscar, publicar) sin ayuda adicional o tutoriales. |
| Mantenerse informado con notificaciones             | El 95% de las notificaciones push se reciben en el dispositivo del usuario en menos de 5 segundos. |
| Acceder a información sin conexión                  | El 90% de los usuarios puede visualizar productos marcados como favoritos sin conexión a internet. |
| Usar la cámara sin errores                          | El 95% de las imágenes tomadas se procesan correctamente en menos de 3 segundos.                                    |
| Mantener una experiencia visual consistente         | El 100% de las pantallas siguen los lineamientos de diseño establecidos en Figma.                               |
| Integrar datos externos de forma útil               | El 80% de las respuestas del asistente basadas en API externa (ej. análisis de precios, tendencias) son valoradas como útiles por los usuarios en una encuesta. |

## Historias de Usuario

### Vendedor

- Como vendedor, quiero publicar un producto con foto, descripción y precio, para poder ofrecerlo a otros estudiantes en la plataforma.  
- Como vendedor, quiero consultar al asistente virtual si hay demanda para mi producto, para poder decidir si vale la pena publicarlo y a qué precio.  
- Como vendedor, quiero ver un resumen de mis productos publicados, para poder hacer seguimiento a su visibilidad y editar si es necesario.  
- Como vendedor, quiero recibir notificaciones si mi producto recibe atención, para poder saber cuándo hay interés en lo que ofrezco.  
- Como vendedor, quiero ver ejemplos de productos similares publicados recientemente, para poder ajustar mejor mi precio o descripción.  

### Comprador

- Como comprador, quiero buscar productos por categoría o con palabras clave, para poder encontrar lo que necesito más fácilmente.  
- Como comprador, quiero recibir recomendaciones del asistente virtual, para poder explorar opciones relevantes sin tener que buscar manualmente.  
- Como comprador, quiero ver fotos claras y descripciones completas de los productos, para poder evaluar si me interesa o no comprarlos.  
- Como comprador, quiero marcar productos como favoritos, para poder revisarlos más tarde incluso sin conexión a internet.  
- Como comprador, quiero recibir notificaciones cuando haya nuevos productos en categorías que me interesan, para poder aprovechar las oportunidades antes que otros.  

## Requerimientos

### Requerimientos Funcionales

**RF01 – Registro y autenticación de usuarios**  
La aplicación debe permitir a los usuarios registrarse e iniciar sesión utilizando correo electrónico y contraseña mediante Firebase Authentication.

**RF02 – Publicación de productos**  
Los usuarios deben poder crear publicaciones de productos, incluyendo título, descripción, precio e imágenes capturadas desde la cámara o cargadas desde la galería.

**RF03 – Búsqueda de productos**  
La aplicación debe permitir la búsqueda de productos mediante filtros y palabras clave, así como recibir sugerencias del asistente virtual.

**RF04 – Interacción con el asistente virtual**  
El usuario debe poder consultar al asistente IA preguntas relacionadas con recomendaciones de compra o análisis de mercado antes de publicar.

**RF05 – Gestión de productos favoritos**  
Los compradores deben poder marcar productos como favoritos para visualizarlos posteriormente, incluso sin conexión a internet.

### Requerimientos No Funcionales

**RNF01 – Rendimiento**  
La app debe cargar las pantallas principales (inicio, búsqueda, publicación) en menos de 2 segundos el 95% del tiempo.

**RNF02 – Usabilidad**  
La interfaz debe ser intuitiva y respetar el diseño establecido en Figma para garantizar una experiencia de usuario coherente.

**RNF03 – Disponibilidad sin conexión**  
La aplicación debe permitir el acceso a ciertos datos (como productos favoritos) sin necesidad de conexión a internet.

**RNF04 – Escalabilidad**  
La arquitectura debe soportar un crecimiento en el número de usuarios sin comprometer el rendimiento de la app.

**RNF05 – Seguridad**  
Los datos del usuario, incluyendo información personal e imágenes, deben ser protegidos mediante reglas de seguridad de Firebase y buenas prácticas de desarrollo.

## Limitaciones del Proyecto

- **Dependencia de conexión a internet:** Algunas funcionalidades como la búsqueda en tiempo real o las consultas al asistente virtual requerirán conexión activa a internet.  
- **Procesamiento limitado del asistente virtual:** El asistente IA no podrá interpretar imágenes ni manejar casos complejos fuera del dominio del marketplace estudiantil.  
- **Capacidad de almacenamiento local restringida:** El almacenamiento de datos offline (como favoritos) será limitado por el espacio disponible en el dispositivo del usuario.  
- **Dependencia de servicios externos:** El funcionamiento del backend y las notificaciones depende de servicios como Firebase y Google GenAI, lo cual introduce riesgos ante caídas o cambios en políticas.  
- **Soporte multilingüe no incluido:** En esta primera versión, la aplicación solo estará disponible en español.  
- **Ausencia de sistema de pagos o transacciones:** No se implementará gestión de pagos dentro de la aplicación; los intercambios serán gestionados externamente entre usuarios.  
- **Compatibilidad limitada con versiones antiguas de Android/iOS:** La app requerirá versiones modernas del sistema operativo (Android 8.0+ / iOS 12+), limitando dispositivos antiguos.  
- **Sin sistema de reputación o calificaciones:** No se incluirá una funcionalidad para calificar compradores o vendedores en esta versión inicial.  
- **Moderación manual de contenido:** No se implementará moderación automática de publicaciones; se dependerá de reportes manuales o revisión administrativa.  
- **Sin integración con servicios logísticos o de envío:** La app no incluirá funciones para gestionar la entrega de productos; los usuarios deberán coordinar personalmente la entrega o recolección.

## Riesgos del Proyecto y Estrategias de Mitigación

1. **Riesgo:** Fallos en servicios externos (Firebase, Google GenAI, API externas)  
   **Mitigación:** Implementar manejo de errores robusto y mostrar mensajes claros al usuario. Incluir mecanismos de respaldo para funciones críticas como autenticación y almacenamiento local.

2. **Riesgo:** Bajo uso del asistente virtual por parte de los usuarios  
   **Mitigación:** Incluir tutoriales breves, mensajes contextuales y ejemplos de uso para fomentar la interacción. Promover su utilidad en tareas clave como publicar o buscar productos.

3. **Riesgo:** Publicaciones inapropiadas o contenido ofensivo  
   **Mitigación:** Establecer términos de uso claros y moderar manualmente publicaciones sospechosas en las primeras fases.

4. **Riesgo:** Usuarios no encuentran productos relevantes  
   **Mitigación:** Mejorar la lógica de búsqueda usando filtros dinámicos, categorías claras y asistencia del motor de IA. Analizar términos de búsqueda fallidos para iterar.

5. **Riesgo:** Errores en el procesamiento de imágenes al subir productos  
   **Mitigación:** Validar imágenes antes de subirlas, optimizar tamaño automáticamente y mostrar mensajes claros si la carga falla para permitir reintentos.

6. **Riesgo:** Pérdida de datos locales sin sincronización  
   **Mitigación:** Implementar sincronización automática cuando se recupere la conexión, y guardar temporalmente los datos con timestamps para evitar inconsistencias.

---

## Tecnologías empleadas

| Tecnología                     | Uso                                                                                                                                                    |
| :----------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **React Native (Expo)**        | Framework base para desarrollo móvil multiplataforma, con Expo Router para navegación basada en archivos.                                              |
| **TypeScript**                 | Tipado estático en componentes y lógica, mejorando la fiabilidad y mantenibilidad del código.                                                           |
| **Firebase Auth**              | Registro e inicio de sesión con email/contraseña, gestión de sesiones y perfiles de usuario.                                                            |
| **Cloud Firestore**            | Base de datos NoSQL para `products`, `orders`, `users` y subcolecciones `reviews`. Soporta consultas y sincronización en tiempo real.                  |
| **Firebase Storage**           | Almacenamiento de imágenes de productos y usuarios. URLs públicas obtenidas con `getDownloadURL`.                                                       |
| **Context API (React)**        | Gestión de estado global para Auth, Productos, Carrito, Moneda, etc., sin necesidad de librerías externas.                                              |
| **@google/genai (Gemini)**     | Cliente para generar contenido con Gemini 2.0: palabras clave de búsqueda y análisis de precios mediante prompts personalizados.                         |
| **Expo Notifications**         | Programación y manejo de notificaciones locales para alertas de nuevo pedido, confirmación de compra y eventos relevantes.                                |
| **Expo Camera & Image Picker** | Captura de fotos y selección de imágenes en `CameraModal`, permitiendo añadir fotos desde cámara o galería.                                             |
| **@react-native-picker/picker**| Componentes selectores desplegables (categorías, filtros de estado de pedidos, etc.).                                                                   |
| **react-native-vector-icons**   | Librería de íconos para UI (menú, búsqueda, edición, eliminación, estados de pedido).                                                                   |

## Organización de contextos y hooks

- **AuthContext**  
  Gestiona la autenticación (registro, login, logout) y mantiene `currentUser`. Escucha `onAuthStateChanged` para redirigir entre flujo de auth y la app principal.

- **ProductContext**  
  Carga la colección `products` y subcolección `reviews`. Expone `products`, `loading`, `error`, además de métodos `addProduct()`, `addReview()`, `deleteProduct()` y `updateProduct()`.

- **CartContext**  
  Mantiene el carrito en memoria. Ofrece `addToCart()`, `removeFromCart()`, `incrementQuantity()`, `decrementQuantity()`, `clearCart()` y `placeOrder()` para crear documentos en `orders`.

- **CurrencyContext**  
  (Opcional) Gestiona la moneda preferida y formatea precios aplicando tasas de cambio obtenidas de una API externa.

- **useGeminiSearch**  
  Hook que construye un prompt con contexto de productos y llama a `ai.models.generateContent` para obtener palabras clave de búsqueda.

- **useGeminiPriceCheck**  
  Hook que envía `{ name, description, price }` a Gemini con un prompt de análisis de mercado y devuelve la recomendación de precio.

- **useOrderNotifications**  
  Hook que pide permisos, suscribe `onSnapshot` a `orders`, filtra ítems por `sellerId` y programa notificaciones locales al detectar nuevos pedidos.

## Integración con Firebase

- **Autenticación (Firebase Auth):**  
  - Registro con `createUserWithEmailAndPassword` y almacenamiento de perfil en `users/{uid}`.  
  - Login con `signInWithEmailAndPassword` y persistencia de sesión.  
  - AuthContext envuelve `signOut` para logout.

- **Base de datos (Cloud Firestore):**  
  - **`products`**: documentos con `{ title, description, category, price, stock, image (path), sellerId, createdAt }` y subcolección `reviews`.  
  - **`orders`**: documentos con `{ userId, items: [{ productId, quantity }], meetingPoint, paymentMethod, status, createdAt, vendorId }`.  
  - Consultas filtradas (`where('sellerId',…)`, `where('vendorId',…)`).  
  - Lecturas con `getDocs`, escrituras con `addDoc`, actualizaciones con `updateDoc` y eliminaciones con `deleteDoc`.

- **Almacenamiento (Firebase Storage):**  
  - Imágenes subidas a rutas organizadas.  
  - Uso de `getDownloadURL` para mostrar imágenes en la UI.

- **Reglas de seguridad:**  
  - Permitir solo usuarios autenticados.  
  - Restringir escrituras a dueños (`request.auth.uid == resource.data.sellerId`).

## Uso de inteligencia artificial

- **Generación de búsqueda (`useGeminiSearch`):**  
  1. Carga hasta 20 productos como contexto.  
  2. Construye prompt solicitando keywords.  
  3. Llama a `ai.models.generateContent({ model:"gemini-2.0-flash", contents: prompt })`.  
  4. Procesa `response.text` en array de palabras clave.

- **Verificación de precios (`useGeminiPriceCheck`):**  
  1. Recibe `name`, `description`, `price`.  
  2. Prompt pidiendo analizar demanda y sugerir rango de precio.  
  3. Envía a Gemini y devuelve la recomendación.

- **Limitaciones:**  
  - No analiza imágenes.  
  - Respuestas orientativas según contexto proporcionado.

## Gestión de notificaciones

- **Permisos:** `Notifications.requestPermissionsAsync()` al iniciar.  
- **Notificaciones locales:**  
  - Confirmación de pedido tras `placeOrder()`.  
  - Nuevo pedido para vendedores: `onSnapshot` en `orders`; cuando `change.type==='added'` y hay ítems con `sellerId` igual al usuario, se programa notificación local inmediata.  
- **Push remotas (futuro):**  
  - Obtener Expo Push Token y almacenar en Firestore.  
  - Usar Cloud Functions + FCM/Expo Push Service para notificar cuando la app está cerrada.

## Arquitectura técnica de la aplicación

- **Frontend Expo (React Native):** Navegación basada en archivos (`app/`), UI con componentes funcionales.  
- **Context API:** Estados globales para Auth, Products, Cart, Currency.  
- **Custom Hooks:** IA (`useGeminiSearch`, `useGeminiPriceCheck`), notificaciones (`useOrderNotifications`).  
- **Servicios Firebase:** Auth, Firestore, Storage.  
- **Lógica de datos:** Lecturas iniciales con `getDocs`, escrituras con `addDoc/updateDoc/deleteDoc`, listeners `onSnapshot` para eventos en tiempo real.  
- **Integraciones externas:** Google GenAI para IA, Expo Camera para fotos, Expo Notifications para alertas.  
- **Despliegue:** Desarrollo con Expo Go; producción con EAS para builds nativos.  
