# 📊 Dashboard del Proyecto (Entregable del Arquitecto)

---

## 1. Logo del equipo

> **COMMUNICATE TEAM PRESENCE**

> Great project teams have a distinct personality. People look forward to meetings with them, because they know that they’ll see a well-prepared performance that makes everyone feel good. The documentation they produce is crisp, accurate, and consistent. The team speaks with one voice.

> There is a simple marketing trick that helps teams communicate as one: generate a brand. When you start a project, come up with a name for it, ideally something off-the-wall. (In the past, we’ve named projects after things such as killer parrots that prey on sheep, optical illusions, gerbils, cartoon characters, and mythical cities.) Spend 30 minutes coming up with a zany logo and use it. Use your team’s name liberally when talking with people. It sounds silly, but it gives your team an identity to build on, and the world something memorable to associate with your work.

**Espacio para el logo del equipo:**

![Logo del equipo](./logo.png)

**Nombre del equipo / proyecto:**
- Santiago Gomez Ospina
- Lucas Higuita Bedoya
- Santiago Sabogal Lozano

**Breve descripción del logo (3–5 líneas):**
- Fiabilidad, sencilles y calidad con la experiencia del usuario, donde este tenga la certeza de que sus finanzas personales se van a tratar como si fueran las de nuestro propia billetera.

---

## 2. Modelo verbal definitivo

### Descripción del proyecto
- Aquí tienes una **descripción pequeña y concisa**, integrando todo lo que has planteado:

**FinTrack** es un dashboard web de finanzas personales diseñado para organizar, visualizar y optimizar la gestión financiera de los usuarios. La plataforma permite registrar y categorizar ingresos y gastos, aplicar filtros, analizar información mediante tablas y gráficos, e identificar claramente los gastos esenciales donde se concentra la mayor parte del presupuesto. Además, cuenta con un panel administrativo desde el cual se pueden gestionar usuarios, transacciones, categorías y metas de ahorro, ofreciendo una vista global y estructurada del comportamiento financiero dentro del sistema.


### Alcance del proyecto
**Incluye:**
- (Listar lo que sí hará el sistema)

**No incluye:**
- (Listar lo que NO hará el sistema)

### Actores involucrados
- **Administrador**
- **Usuario**
- (Otros si aplican)

### Beneficios de la propuesta
- (Explicar el valor que aporta el sistema)

---

## 3. Diagrama de clases (Dominio de la aplicación)

**Descripción del enfoque:**
- El diagrama se enfoca en los modelos del negocio.
- Incluye atributos tipados y relaciones entre clases.

**Clases principales propuestas:**
- (Aquí va la lista de clases reales de tu proyecto)

**Diagrama de clases:**

![Diagrama de clases](./diagrama_clases.png)

---

## 4. Diagrama de arquitectura (Front-end SPA - Vue 3)

### Descripción de la arquitectura

**Cliente (Front-end - Vue 3 SPA):**
- Componentes reutilizables
- Vue Router (manejo de rutas)
- Capa de servicios
- Consumo y persistencia en LocalStorage
- Visualización con Chart.js + librería adicional

**Servidor (conceptual):**
- API simulada mediante LocalStorage

**Diagrama de arquitectura:**

![Diagrama de arquitectura](./diagrama_arquitectura.png)

---

## 5. Implementación en Vue.js

### 5.1 Repositorio GitHub
- Repositorio público creado: ✔ / ⬜
- Proyecto Vue 3.x inicializado: ✔ / ⬜
- Repositorio compartido con el equipo: ✔ / ⬜

**Enlace al repositorio:**
- (Agregar URL)

---

### 5.2 Estructura del Wiki

#### Página principal (Wiki)
- Descripción breve de la aplicación
- Integrantes del equipo:
  - (Nombre 1)
  - (Nombre 2)
  - (Nombre 3)
  - (Nombre 4)

**Enlaces a páginas del Wiki:**
- [Entregable](./Entregable.md)
- [Guía de estilo de programación](./Guia_Estilo.md)
- [Reglas de programación](./Reglas_Programacion.md)
- [Pantallazos](./Pantallazos.md)

---

### 5.3 Guía de estilo de programación

**Opción seleccionada:**
- ⬜ Guía manual creada por el equipo  
- ⬜ Uso de Linter (ESLint + Prettier)

**Descripción:**
- (Explicar cómo se aplicará la guía o el linter)

---

### 5.4 Reglas de programación (por categorías)

#### Reglas para rutas
- Toda ruta debe estar asociada a una vista.
- Los nombres de rutas deben ser claros y consistentes.

#### Reglas para vistas
- Toda vista debe ser un SFC (`.vue`).
- No incluir lógica pesada en el template.

#### Reglas para servicios
- Todos los métodos deben tener tipos de entrada y salida.
- Cada servicio debe tener una sola responsabilidad.

#### Reglas para componentes
- Deben ser reutilizables.
- Las props deben estar tipadas.

#### Variables de entorno
- Todas las variables deben ir en `.env`.

---

### 5.5 GitHub Projects (Gestión de tareas)

**Columnas del tablero:**
- Backlog
- En progreso
- En revisión (Arquitecto)
- Hecho

---

## 6. Requisitos globales del sistema

### Tipo de sistema
- Aplicación web con Vue.js 3
- Base de datos inicial: **LocalStorage**

### Datos iniciales
- Al cargar la aplicación por primera vez, se generan datos ficticios en LocalStorage.

---

## 7. Páginas del sistema (7–9 en total)

**Obligatorias:**
- Home
- Login (con usuarios ficticios en LocalStorage)

**Otras páginas del sistema:**
1. (Página 1)
2. (Página 2)
3. (Página 3)
4. (Página 4)
5. (Página 5)

**Acceso restringido (Admin):**
- Página A: (Nombre)
- Página B: (Nombre)

---

## 8. Tablas, filtros y gráficos

Mínimo en 2 páginas:
- Selector (menú desplegable) para filtrar datos.
- Tabla con datos.
- Gráfico con Chart.js.

**Componentes reutilizables:**
- `BaseTable.vue`
- `BaseChart.vue`
- (Opcional) `BaseSelect.vue`

---

## 9. CRUDs implementados

| Entidad | Crear | Leer | Actualizar | Eliminar |
|--------|--------|------|------------|----------|
| Entidad 1 | ⬜ | ⬜ | ⬜ | ⬜ |
| Entidad 2 | ⬜ | ⬜ | ⬜ | ⬜ |

---

## 10. README.md (raíz del repositorio)

Debe incluir:
- Cómo instalar dependencias
- Cómo ejecutar el proyecto
- Ruta principal de la aplicación
- Usuarios ficticios por defecto

---

## 11. Pantallazos (Wiki)

Capturas de las 3 secciones más importantes:

1. Home  
   ![Home](./screenshots/home.png)

2. Dashboard / Reportes  
   ![Dashboard](./screenshots/dashboard.png)

3. CRUD principal  
   ![CRUD](./screenshots/crud.png)

---

## 12. Principios aplicados

- DRY (Don’t Repeat Yourself)
- ETC (Easier to Change)
- Buenas prácticas discutidas en clase
- Código limpio y documentado

---

## 13. Información del autor en cada archivo

Cada archivo del proyecto debe incluir al inicio un comentario con:
- Nombre del autor
- Fecha de creación
- Breve descripción del archivo

---

## 14. Entrega final (Arquitecto)

**Repositorio GitHub:**
- (Pegar enlace)

**Ruta de instancia GCP:**
- (Pegar enlace)

**Correo enviado al docente:**
- ✔ / ⬜
