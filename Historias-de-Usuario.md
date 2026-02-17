| ID | Nombre | Resumen |
|----|------|------|
| [HU01](#hu01--gestión-de-transacciones-crud) | Gestión de transacciones (CRUD) | Como usuario Free quiero registrar, editar y eliminar mis transacciones para llevar control organizado de mi dinero. |
| [HU02](#hu02--dashboard-financiero) | Dashboard financiero | Como usuario Free quiero visualizar mis ingresos, gastos y balance para entender mi situación financiera. |
| [HU03](#hu03--categorización-de-transacciones) | Categorización de transacciones | Como usuario Free quiero asignar categorías a mis transacciones para analizar mejor en qué gasto mi dinero. |
| [HU04](#hu04--sincronización-automática) | Sincronización automática de transacciones | Como usuario Premium quiero que mis transacciones se importen automáticamente para evitar registro manual. |
| [HU05](#hu05--presupuestos-por-categoría) | Presupuestos por categoría | Como usuario Premium quiero definir límites de gasto para controlar mi presupuesto mensual. |
| [HU06](#hu06--alertas-de-sobregasto) | Alertas inteligentes | Como usuario Premium quiero recibir alertas cuando supere mis límites de gasto. |
| [HU07](#hu07--exportación-de-reportes) | Exportación de reportes | Como usuario Premium quiero exportar reportes financieros para analizarlos fuera de la app. |
| [HU08](#hu08--categorías-personalizadas) | Categorías personalizadas | Como usuario Free quiero crear mis propias categorías de gastos e ingresos. |
| [HU09](#hu09--insights-financieros) | Insights automáticos | Como usuario Premium quiero recibir resúmenes automáticos sobre mis patrones de gasto. |
| [HU10](#hu10--comparación-entre-períodos) | Comparación entre períodos | Como usuario Premium quiero comparar gastos entre meses para identificar patrones. |
| [HU11](#hu11--recordatorios-de-registro) | Recordatorios de registro | Como usuario Free quiero recibir recordatorios para no olvidar registrar mis gastos. |
| [HU12](#hu12--objetivos-de-ahorro) | Objetivos de ahorro | Como usuario Premium quiero definir metas de ahorro y ver mi progreso. |

---

## HU01 – Gestión de transacciones (CRUD)

**Rol:** Usuario Free  
**Encargada:** Sara García

### Descripción
Como usuario Free, quiero registrar, editar y eliminar mis transacciones (gastos e ingresos), para llevar control de mi dinero de forma organizada.

### Flujo principal
1. El usuario accede al dashboard.
2. Presiona “Agregar transacción”.
3. Completa el formulario.
4. Guarda la transacción.
5. El sistema actualiza el balance y la lista.

### Criterios de aceptación
- [ ] Crear transacción con monto, fecha, categoría y descripción
- [ ] Editar transacciones existentes
- [ ] Eliminar transacciones
- [ ] Buscar transacciones
- [ ] Actualización automática del dashboard

### Reglas de negocio
- El monto debe ser mayor a 0
- La fecha no puede ser futura
- La categoría es obligatoria

### Datos requeridos
Monto, fecha, tipo, categoría, descripción

### Resultado esperado
El balance financiero refleja correctamente la información ingresada.

### Vistas
<img width="676" height="278" alt="Screenshot 2026-02-16 at 9 24 57 PM" src="https://github.com/user-attachments/assets/1b44e5dd-5a82-45a3-920d-56de5c74e63b" />
<img width="263" height="441" alt="Screenshot 2026-02-16 at 9 27 06 PM" src="https://github.com/user-attachments/assets/09ffedea-49f0-44fb-b1fc-04e8d537e9dd" />
<img width="369" height="504" alt="Screenshot 2026-02-16 at 9 54 02 PM" src="https://github.com/user-attachments/assets/4cdbb089-682b-445e-a13e-369ecd5ced35" />


---

## HU02 – Dashboard financiero

**Rol:** Usuario Free  
**Encargada:** Sara García

### Descripción
Como usuario Free, quiero visualizar mis ingresos, gastos y balance, para entender rápidamente mi situación financiera.

### Flujo principal
1. El usuario inicia sesión.
2. Accede al dashboard.
3. Visualiza resumen mensual y gráficos.

### Criterios de aceptación
- [ ] Mostrar balance total
- [ ] Mostrar ingresos y gastos del mes
- [ ] Gráfico por categorías
- [ ] Cambio de rango de fechas

### Reglas de negocio
- El dashboard se actualiza con cada transacción
- Solo muestra información del usuario autenticado

### Datos requeridos
Transacciones registradas del usuario

### Resultado esperado
El usuario comprende su estado financiero de forma inmediata.

### Vistas
<img width="257" height="545" alt="Screenshot 2026-02-16 at 9 37 50 PM" src="https://github.com/user-attachments/assets/015a03c2-a5f6-435c-b55e-db6f4ac5af76" />
<img width="759" height="540" alt="Screenshot 2026-02-16 at 9 38 14 PM" src="https://github.com/user-attachments/assets/2b769351-6e06-4bc5-b491-04d2f411af91" />


---

## HU03 – Categorización de transacciones

**Rol:** Usuario Free  
**Encargada:** Sara García

### Descripción
Como usuario Free, quiero asignar categorías a mis transacciones, para analizar mejor mis gastos.

### Criterios de aceptación
- [ ] Seleccionar categoría al crear o editar
- [ ] Categorías predeterminadas
- [ ] Filtrar por categoría
- [ ] Visualización agrupada en dashboard

### Reglas de negocio
Toda transacción debe tener categoría asignada.

### Vistas
La asignación de categorías esta integrada dentro de la creación de transacciones [HU01](#hu01--gestión-de-transacciones-crud)

---

## HU04 – Sincronización automática

**Rol:** Usuario Premium  
**Encargada:** Sofía Arias

### Descripción
Como usuario Premium, quiero que mis transacciones se sincronicen automáticamente, para evitar registro manual.

### Criterios de aceptación
- [ ] Conectar cuentas financieras
- [ ] Importar transacciones automáticamente
- [ ] Clasificación automática
- [ ] No duplicar registros

### Reglas de negocio
La sincronización solo aplica para usuarios premium activos.

### Vistas
No se incluye una vista para esta funcionalidad, ya que corresponde únicamente a lógica del sistema. La sincronización se realiza mediante un botón ubicado en Transacciones.

---

## HU05 – Presupuestos por categoría

**Rol:** Usuario Premium<br>
**Encargada:** Sofía Arias

### Descripción
Como usuario Premium, quiero definir límites de gasto, para controlar mi presupuesto mensual.

### Criterios de aceptación
- [ ] Crear presupuesto
- [ ] Editar presupuesto
- [ ] Visualizar progreso
- [ ] Reinicio mensual
### Vistas
<img width="182" height="263" alt="image" src="https://github.com/user-attachments/assets/9c37db40-dfff-48c1-bc21-0f5949f34008" />
<img width="186" height="247" alt="image" src="https://github.com/user-attachments/assets/bf306ae8-1731-4942-9607-8c3d14a648da" />
<img width="472" height="266" alt="image" src="https://github.com/user-attachments/assets/f3e58fa7-23fa-4386-b5e2-f06a30f3288d" />



---

## HU06 – Alertas de sobregasto

**Rol:** Usuario Premium<br>
**Encargada:** Sofía Arias

### Descripción
Como usuario Premium, quiero recibir alertas cuando supere mis límites.

### Criterios de aceptación
- [ ] Notificación al 80%
- [ ] Notificación al 100%
- [ ] Mostrar categoría afectada
- [ ] Historial de alertas


### Vistas
<img width="204" height="213" alt="image" src="https://github.com/user-attachments/assets/7bcb0851-a0e7-4f43-9852-6774e1d8cab7" />
<img width="594" height="185" alt="image" src="https://github.com/user-attachments/assets/2fef4db5-5b7d-4028-a83d-828a42f9ae5e" />


---

## HU07 – Exportación de reportes

**Rol:** Usuario Premium<br>
**Encargada:** Manuela Galarza

### Descripción
Como usuario Premium, quiero exportar reportes financieros.

### Criterios de aceptación
- [ ] Selección de rango de fechas
- [ ] Exportar PDF o Excel
- [ ] Incluir gráficos

### Vista
<img width="267" height="551" alt="image" src="https://github.com/user-attachments/assets/a31976f0-9659-4428-8dd3-f790646b5e54" />
<img width="630" height="334" alt="image" src="https://github.com/user-attachments/assets/19164b2a-0b54-4fa8-865f-6627d0f324cc" />


---

## HU08 – Categorías personalizadas

**Rol:** Usuario Free<br>
**Encargada:** Manuela Galarza

### Descripción
Como usuario Free, quiero crear mis propias categorías.

### Criterios de aceptación
- [ ] Crear categoría
- [ ] Editar categoría
- [ ] Eliminar categoría
- [ ] Evitar duplicados

### Vistas

<img width="805" height="505" alt="image" src="https://github.com/user-attachments/assets/3f263659-191a-4d3c-8296-9d1bfbe0a64a" />
<img width="262" height="557" alt="image" src="https://github.com/user-attachments/assets/b76c401d-66ef-4d41-bd9e-156083d03bff" />


---

## HU09 – Insights financieros

**Rol:** Usuario Premium<br>
**Encargada:** Manuela Galarza

### Descripción
Como usuario Premium, quiero recibir análisis automáticos de mis hábitos.

### Criterios de aceptación
- [ ] Análisis mensual
- [ ] Sugerencias de ahorro
- [ ] Visualización en dashboard

### Vistas

<img width="266" height="531" alt="image" src="https://github.com/user-attachments/assets/fe64db1e-9e85-4ce0-ae0d-94b58a8c63e4" />
<img width="696" height="443" alt="image" src="https://github.com/user-attachments/assets/b13f382e-680a-4277-b9db-d0f0d3a0d91c" />

---

## HU10 – Comparación entre períodos

**Rol:** Usuario Premium<br>
**Encargada:** Alejandra Sanabria

### Descripción
Como usuario Premium, quiero comparar gastos entre meses.

### Criterios de aceptación
- [ ] Seleccionar dos periodos
- [ ] Mostrar variación porcentual
- [ ] Gráficas comparativas

### Vistas
<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/d07b4463-7fed-4af6-a275-f5829692b3f0" />
<img width="257" height="545" alt="image" src="https://github.com/user-attachments/assets/3ad01a64-7d2d-4f4f-b437-256effc61cdf" />


---

## HU11 – Recordatorios de registro

**Rol:** Usuario Free<br>
**Encargada:** Alejandra Sanabria

### Descripción
Como usuario Free, quiero recibir recordatorios para registrar gastos.

### Criterios de aceptación
- [ ] Activar/desactivar recordatorios
- [ ] Notificación por inactividad
- [ ] No intrusivo

### Vistas
<img width="750" height="540" src="https://github.com/user-attachments/assets/b2f0bf6e-b3cf-4563-b932-e6bccee9b8d4" />
<img width="257" height="545" alt="image" src="https://github.com/user-attachments/assets/9339905f-ef5e-425b-84c8-633ca6688d9c" />

#(Realmente este no debería tener vistas, pero igual quisimos modelarlo)
---

## HU12 – Objetivos de ahorro

**Rol:** Usuario Premium<br>
**Encargada:** Alejandra Sanabria

### Descripción
Como usuario Premium, quiero definir metas de ahorro.

### Criterios de aceptación
- [ ] Crear objetivo
- [ ] Ver progreso
- [ ] Editar o eliminar objetivo
### Vistas
<img width="750" height="450" alt="image" src="https://github.com/user-attachments/assets/5895c1e2-5f90-4af8-b0ef-f19fc6244984" />
<img width="257" height="545" alt="image" src="https://github.com/user-attachments/assets/f643cfbd-1d3e-402c-9db7-f1ae45dbc3c3" />

