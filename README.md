# 🚀 Guía de los 10 Hooks Principales en React

Este repositorio contiene un resumen detallado y estructurado de los 10 hooks principales de React, clasificados por su propósito dentro del ciclo de vida y la gestión del estado de una aplicación.

## 📌 Reglas de los Hooks
Antes de usarlos, recuerda siempre la **Regla de Oro**:
1. Deben llamarse únicamente en el **nivel superior** del componente (nunca dentro de condiciones `if`, bucles `for` o funciones anidadas).
2. Solo se deben llamar desde componentes funcionales de React o desde otros hooks personalizados.

---

## 🛠️ Listado de los 10 Hooks Principales

### 1. Gestión de Estado
* **`useState`**: Es el hook más utilizado. Permite añadir estado local a un componente funcional. Devuelve un array con el valor actual del estado y una función para actualizarlo.
* **`useReducer`**: Una alternativa avanzada a `useState`. Es ideal para gestionar estados complejos con múltiples subvalores o cuando el siguiente estado depende directamente del anterior, utilizando una función reductora pura.

### 2. Efectos Secundarios
* **`useEffect`**: Se utiliza para sincronizar un componente con sistemas externos (como realizar peticiones a APIs, configurar suscripciones o manipular el DOM manualmente). Se ejecuta después del renderizado.
* **`useLayoutEffect`**: Tiene la misma estructura que `useEffect`, pero se ejecuta de forma **síncrona** inmediatamente después de que React muta el DOM y *antes* de que el navegador pinte la pantalla. Es útil para medir elementos de la UI y evitar parpadeos visuales.

### 3. Rendimiento y Optimización (Memoización)
* **`useMemo`**: Almacena en caché (memoriza) el *resultado* de un cálculo costoso para evitar que se vuelva a ejecutar innecesariamente en cada renderizado. Solo se recalcula si cambian sus dependencias.
* **`useCallback`**: Memoriza la *definición* de una función. Es clave para pasar funciones a componentes hijos optimizados, evitando que se re-creen en cada render y disparen renderizados innecesarios.

### 4. Contexto y Referencias
* **`useContext`**: Permite suscribirse y acceder directamente al valor de un contexto de React previamente creado, solucionando el problema del *prop drilling* (pasar propiedades a través de múltiples niveles de componentes).
* **`useRef`**: Crea una referencia mutable cuyo valor persiste entre renderizados sin provocar que el componente se vuelva a renderizar. Se usa comúnmente para acceder directamente a elementos del DOM de forma imperativa o guardar variables persistentes de control.
* **`useImperativeHandle`**: Permite personalizar e indicar explícitamente qué propiedades o métodos de una referencia (`ref`) se exponen a un componente padre cuando se utiliza en combinación con `forwardRef`.

### 5. Accesibilidad
* **`useId`**: Genera un identificador único e inmutable entre renderizados. Está diseñado principalmente para enlazar elementos de accesibilidad (como atributos `aria-describedby`) o conectar etiquetas `<label>` con sus respectivos `<input>`, garantizando consistencia en renderizados del lado del servidor (SSR).

---

## ⚡ Hooks de Concurrencia Extra (React 18+)
* **`useTransition`**: Permite marcar actualizaciones de estado específicas como "no urgentes" o transiciones, asegurando que la interfaz se mantenga fluida y responda a interacciones críticas (como escribir en un buscador).
* **`useDeferredValue`**: Permite retrasar la actualización de una parte no urgente de la interfaz gráfica de usuario, evitando que bloquee los renderizados principales.

---
Documentación creada como parte de una tarea de estudio sobre la API de React.
