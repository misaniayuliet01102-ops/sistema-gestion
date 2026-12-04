# Sistema de Trazabilidad, Adopción y Expediente Médico para Refugios de Mascotas
## Documento de Wireframes y Mockups de Interfaz

**Asignatura:** INF-4334 — Gestión de Configuración de Software  
**Universidad:** Universidad Federico Henríquez y Carvajal (UFHEC)  
**Autora:** Misania Yuliet Matos Beriguete  
**Rama:** `mockups` | **Issue asociado:** `#41`

---

## 1. Breve Descripción del Sistema

El **Sistema de Trazabilidad, Adopción y Expediente Médico para Refugios de Mascotas** es una plataforma web integral diseñada para organizaciones de rescate y refugios animales. Permite centralizar el ciclo completo de cada mascota desde su ingreso por rescate o traslado hasta su adopción responsable y seguimiento post-adopción, manteniendo un expediente clínico digital, esquema de vacunación, control de hogares temporales y gestión transparente de solicitudes de adopción.

---

## 2. Lista de Pantallas Diseñadas

1. **Inicio de Sesión y Control de Acceso** (`Login`)
2. **Panel Principal / Dashboard Operativo** (`Dashboard`)
3. **Registro y Trazabilidad de Mascotas** (`Ingreso y Trazabilidad`)
4. **Expediente Médico y Esquema de Vacunación** (`Expediente Clínico`)
5. **Catálogo Público y Solicitud de Adopción** (`Adopciones`)
6. **Evaluación de Candidatos y Seguimiento Post-Adopción** (`Evaluación y Seguimiento`)

---

## 3. Wireframes / Mockups de las Pantallas Principales

### Pantalla 1: Inicio de Sesión y Control de Acceso

+-------------------------------------------------------------------+
|  [🐾 Logo] REFUGIO SEGURO - Sistema de Trazabilidad y Adopción   |
+-------------------------------------------------------------------+
|                                                                   |
|                     +-----------------------+                     |
|                     |     INICIAR SESIÓN    |                     |
|                     |-----------------------|                     |
|                     | Correo electrónico:   |                     |
|                     | [___________________] |                     |
|                     |                       |                     |
|                     | Contraseña:           |                     |
|                     | [___________________] |                     |
|                     |                       |                     |
|                     | [x] Recordar sesión   |                     |
|                     |                       |                     |
|                     |     [  Entrar  ]      |                     |
|                     |                       |                     |
|                     | ¿Olvidaste tu clave?  |                     |
|                     | ¿Adoptante? Regístrate|                     |
|                     +-----------------------+                     |
|                                                                   |
+-------------------------------------------------------------------+

**Explicación funcional:** Permite el ingreso seguro según el rol del usuario (Administrador, Veterinario, Coordinador de Adopciones, Rescatista o Adoptante). Valida credenciales, bloquea tras intentos fallidos y redirige al módulo correspondiente.

---

### Pantalla 2: Panel Principal / Dashboard Operativo

+-------------------------------------------------------------------+
| [🐾] Refugio Seguro   | Mascotas | Expedientes | Adopciones | [👤]|
+-------------------------------------------------------------------+
| Sidebar       |  PANEL GENERAL DEL REFUGIO                        |
| - Dashboard   |                                                   |
| - Mascotas    |  +-------------+ +-------------+ +-------------+  |
| - Clínicas    |  | Rescatados  | | Disponibles | | Adoptados   |  |
| - Adopciones  |  |     48      | |     19      | |     27      |  |
| - Seguimiento |  +-------------+ +-------------+ +-------------+  |
| - Reportes    |                                                   |
|               |  ALERTAS DE VACUNAS Y SEGUIMIENTOS PRÓXIMOS       |
|               |  -----------------------------------------------  |
|               |  • REF-014 (Max)    - Refuerzo Séxtuple en 2 días  |
|               |  • REF-022 (Luna)   - Seguimiento 30 días hoy     |
|               |  • REF-031 (Toby)   - Control post-cirugía        |
+-------------------------------------------------------------------+

**Explicación funcional:** Ofrece una vista rápida del estado del refugio mediante tarjetas métricas (mascotas rescatadas, disponibles y adoptadas) y un panel de alertas automáticas para vacunas próximas a vencer o revisiones post-adopción pendientes.

---

### Pantalla 3: Registro y Trazabilidad de Mascotas

+-------------------------------------------------------------------+
| [🐾] Refugio Seguro   | Trazabilidad de Mascotas  | [+ Nueva Alta] |
+-------------------------------------------------------------------+
| Código Único: [REF-2026-049] (Auto)   Estado: [En cuarentena   v] |
| Nombre tentativo: [________________]  Especie: [Canino         v] |
| Sexo: [Hembra v]  Edad aprox: [6 meses]  Peso (kg): [8.5        ] |
| Sector/Lugar de rescate: [_____________________________________] |
| Hogar temporal asignado: [Casa Cuna - Sector Norte            v] |
|                                                                   |
| Fotos de ingreso: [Subir fotos (máx. 5)]  [Generar Código QR]   |
|                                                                   |
| [ Guardar Mascota ]   [ Cancelar ]                                |
+-------------------------------------------------------------------+

**Explicación funcional:** Registra cada mascota con un código único de trazabilidad, datos de rescate, estado actual (cuarentena, tratamiento, disponible, adoptado) y asignación a refugio o casa cuna, además de generar su ficha/QR de identificación.

---

### Pantalla 4: Expediente Médico y Esquema de Vacunación

+-------------------------------------------------------------------+
| Expediente Clínico: REF-014 "Max" | Esterilizado: SÍ | Microchip |
+-------------------------------------------------------------------+
| [ Historial Clínico ]  [ Vacunas y Desparasitación ]  [ Archivos]|
+-------------------------------------------------------------------+
| + Nueva Consulta / Vacuna                                         |
| Tipo de registro: [Vacuna aplicada v]   Vacuna: [Séxtuple      v] |
| Fecha aplicación: [04/12/2026]    Próxima dosis: [25/12/2026]    |
| Veterinario: [Dra. Gómez]         Notas: [Sin reacciones       ] |
|                                                   [ + Registrar ] |
|                                                                   |
| Historial cronológico:                                            |
| - 04/12/2026 | Vacuna Séxtuple aplicada | Próxima: 25/12/2026    |
| - 18/11/2026 | Desparasitación interna  | Peso: 8.5 kg           |
+-------------------------------------------------------------------+

**Explicación funcional:** Centraliza el historial médico cronológico de cada mascota, el control de vacunas y desparasitaciones con cálculo de próximas fechas, el estado quirúrgico/esterilización, adjuntos de laboratorio y exportación de carnet en PDF.

---

### Pantalla 5: Catálogo Público y Solicitud de Adopción

+-------------------------------------------------------------------+
| [🐾] Adopta con Amor — Mascotas Disponibles                       |
+-------------------------------------------------------------------+
| Filtros: [Especie: Todos v] [Tamaño: Todos v] [Edad: Todas v]     |
|                                                                   |
| +--------------------+  +--------------------+  +----------------+  |
| |   [Foto Mascota]   |  |   [Foto Mascota]   |  | [Foto Mascota] |  |
| |   Luna (4 meses)   |  |   Rocky (2 años)   |  | Mía (8 meses)  |  |
| |   Vacunada • Ester.|  |   Vacunado • Ester.|  | En tratamiento |  |
| |  [Ver y Solicitar] |  |  [Ver y Solicitar] |  | [Ver Perfil]   |  |
| +--------------------+  +--------------------+  +----------------+  |
+-------------------------------------------------------------------+

**Explicación funcional:** Muestra únicamente las mascotas habilitadas para adopción con filtros por especie, tamaño y edad. Al seleccionar una mascota, el adoptante puede ver su perfil detallado, temperamento y enviar su formulario de solicitud con evidencias del hogar.

---

### Pantalla 6: Evaluación de Candidatos y Seguimiento Post-Adopción

+-------------------------------------------------------------------+
| Gestión de Adopciones y Seguimiento Post-Adopción                 |
+-------------------------------------------------------------------+
| Solicitud #AD-108 | Mascota: Luna | Postulante: Ana Pérez         |
| Puntaje evaluación: [ 92 / 100 ]   Estado: [Aprobada          v] |
| Seguimientos programados:                                        |
|  [✓] 15 días — Satisfactorio                                      |
|  [•] 30 días — Pendiente de reporte fotográfico                   |
|  [ ] 90 días — Programado                                         |
|                                                                   |
| [ Generar Contrato PDF ]   [ Registrar Devolución / Reingreso ]   |
+-------------------------------------------------------------------+

**Explicación funcional:** Permite a los evaluadores calificar solicitudes, aprobar una postulación cerrando automáticamente las demás pendientes de esa mascota, emitir el contrato de adopción y dar seguimiento periódico al bienestar del animal.
