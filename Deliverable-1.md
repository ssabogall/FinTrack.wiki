# 📊 Dashboard del Proyecto (Entregable del Arquitecto)

---

## 1. Logo del equipo

<img width="770" height="300" alt="image" src="https://github.com/user-attachments/assets/5b0f0ee6-4f21-4dcd-ae82-b5be0e8dfbf0" />

**Nombre del equipo / proyecto:**
- Santiago Gomez Ospina
- Lucas Higuita Bedoya
- Santiago Sabogal Lozano

**Breve descripción del logo (3–5 líneas):**
- FinTrack representa análisis, control y crecimiento financiero. La gráfica ascendente simboliza el progreso y la mejora en los resultados, mientras que la combinación de azul y verde transmite confianza, estabilidad y desarrollo económico. El concepto de la marca se centra en visualizar datos, hacer seguimiento y optimizar el rendimiento financiero.

---

## 2. Modelo verbal definitivo

### Descripción del proyecto

**FinTrack** es un dashboard web de finanzas personales diseñado para organizar, visualizar y optimizar la gestión financiera de los usuarios. La plataforma permite registrar, clasificar y administrar ingresos y gastos de manera estructurada, facilitando el análisis del comportamiento financiero a través de tablas, indicadores clave (KPIs) y visualizaciones gráficas interactivas.

El sistema ofrece funcionalidades para la gestión de categorías personalizadas, el seguimiento de metas de ahorro y la visualización de tendencias financieras mensuales, permitiendo a los usuarios tomar decisiones informadas sobre sus finanzas personales. Asimismo, FinTrack incorpora un panel administrativo que proporciona una vista global del sistema, desde el cual se pueden gestionar usuarios, monitorear estadísticas generales y generar reportes financieros consolidados.


### Alcance del proyecto

FinTrack permite a los usuarios registrar y gestionar sus ingresos y gastos, clasificarlos mediante categorías personalizadas y visualizar su información financiera a través de indicadores clave y gráficos interactivos. El sistema incluye funcionalidades para el seguimiento de metas de ahorro y la visualización de tendencias financieras mensuales. Además, cuenta con un panel administrativo desde el cual se pueden gestionar usuarios y consultar estadísticas globales, así como generar reportes del sistema.

El proyecto se limita a una aplicación web y no contempla integraciones con entidades financieras externas, transacciones monetarias reales ni asesoramiento financiero automatizado.

### Actores involucrados

- **Administrador:** Usuario con permisos avanzados que gestiona los usuarios del sistema, supervisa estadísticas globales y genera reportes administrativos.
- **Usuario:** Usuario final que registra y administra su información financiera personal, incluyendo transacciones, categorías y metas de ahorro, y visualiza su estado financiero a través del dashboard.

---

## 3. Diagrama de clases (Dominio de la aplicación)

**Diagrama de clases:**

<img width="611" height="658" alt="image" src="https://github.com/user-attachments/assets/fc441f0a-c948-4c7f-bc47-01ba4c10868e" />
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
- [Repositorio](https://github.com/ssabogall/FinTrack.git)

---

### 5.2 Estructura del Wiki

#### Página principal (Wiki)
- Integrantes del equipo:
- Santiago Gomez Ospina
- Lucas Higuita Bedoya
- Santiago Sabogal Lozano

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
- Después de haber realizado un cambio o de haber terminado un Requisito Funcional, se deben de correr los comandos para el Linter y el Prettier para que todo el proyecto siga el mismo formato y quede uniforme.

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
- [Backlog](https://github.com/users/ssabogall/projects/4)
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
<!-- Podriamos implementarlo -->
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

## 11. Pantallazos (Wiki)

Capturas de las 3 secciones más importantes:

1. Home  
   ![Home](./screenshots/home.png)

2. Dashboard / Reportes  

<img width="1843" height="908" alt="image" src="https://github.com/user-attachments/assets/a330c3d1-0acd-4ea5-ad80-2f2e1ddef023" />

3. CRUD principal  

<img width="345" height="439" alt="image" src="https://github.com/user-attachments/assets/55eb0c46-555d-44aa-91ef-51cdb2b00f73" />

---

## 12. Información del autor en cada archivo (Acceso regla de programacion)

Cada archivo del proyecto debe incluir al inicio un comentario con:
- Nombre del autor
- Fecha de creación
- Breve descripción del archivo

---

## 14. Entrega final (Arquitecto)

**Repositorio GitHub:**
- (Enlace)[https://github.com/ssabogall/FinTrack]

**Ruta de instancia GCP:**
- (Enlace)[]

**Correo enviado al docente:**
- ✔ / ⬜
