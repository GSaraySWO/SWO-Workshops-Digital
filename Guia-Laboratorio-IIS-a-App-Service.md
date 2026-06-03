# Guia de Laboratorio: Migracion de IIS local a Azure App Service

### Objetivo del laboratorio
Al finalizar, cada participante habra migrado correctamente el sitio `StoreIntranet` desde IIS local a Azure App Service usando App Service Migration Assistant.

### Alcance
Incluye:
- Migracion de un sitio web en IIS.
- Configuracion de destino en App Service.
- Validacion final por URL publica.

Excluye:
- Base de datos.
- Dependencias externas.
- CI/CD.
- Hardening avanzado.
- Arquitectura empresarial.

### Criterio de exito
El laboratorio se considera exitoso cuando la URL publica del App Service abre correctamente el sitio `StoreIntranet`.

---

## Reglas del Taller

1. Cada participante usa su credencial individual.
2. No reutilizar nombres genericos para la app.
3. Convencion obligatoria de nombre:
   - `labstore-<iniciales>-<3digitos>`
   - Ejemplo: `labstore-gs-027`
4. No guardar credenciales en navegador ni en archivos locales.

---

## Fase 1: Acceso a la VM y verificacion inicial

### Objetivo
Ingresar a la VM del laboratorio y confirmar que el entorno esta listo.

### Pasos
1. Inicia sesion en la VM con la credencial individual proporcionada.
2. Espera a que cargue completamente el escritorio.
3. Abre IIS Manager con el metodo de teclado:
  - Presiona `Windows + R` para abrir Run.
  - Escribe `inetmgr` y presiona Enter (comando correcto).
4. Abre App Service Migration Assistant:
  - Dale doble click sobre el acceso directo en el escritorio
5. Abre el navegador web (Edge o Chrome) desde el icono del escritorio o buscandolo en el menu Inicio.

### Validacion explicita
Verifica que:
- Ves el escritorio de la VM.
- IIS Manager abre sin errores.
- App Service Migration Assistant abre.

### Dependencia
- Ninguna.

---

## Fase 2: Validacion del sitio origen en IIS

### Objetivo
Confirmar que el sitio origen esta disponible y funcional en IIS antes de migrar.

### Pasos
1. Abre **IIS Manager** (si no está abierto):
  - Presiona `Windows + R`.
  - Escribe `inetmgr` y presiona Enter (comando correcto).
2. En el panel izquierdo, expande el nodo del servidor.
3. Entra a **Sites**.
4. Ubica el sitio **StoreIntranet**.
5. Verifica que el estado del sitio sea **Started**.
6. Revisa el binding y confirma que la URL local esperada sea:
   - `http://localhost/store`
7. Abre el navegador en la VM e ingresa:
   - `http://localhost/store`
8. Confirma que la pagina carga correctamente (sin error 404/500).

### Validacion explicita
Verifica que:
- `StoreIntranet` aparece en IIS.
- Estado = `Started`.
- El sitio carga correctamente en `http://localhost/store`.

### Dependencia
- Requiere Fase 1 completada.

---

## Fase 3: Apertura del Migration Assistant y descubrimiento del sitio

### Objetivo
Escanear IIS local y seleccionar el sitio correcto para migracion.

### Pasos
1. Abre **App Service Migration Assistant**:
  - Presiona la tecla Windows.
  - Escribe `App Service Migration Assistant`.
  - Presiona Enter.
2. Selecciona la opcion para escanear el servidor IIS local.
3. Espera a que termine el descubrimiento de sitios.
4. Selecciona el sitio **StoreIntranet**.
5. Revisa advertencias mostradas por el asistente.

### Como interpretar advertencias (principiante)
- **Warning informativo (no bloqueante):**
  - El asistente recomienda mejoras, pero permite continuar.
  - Para este laboratorio (sitio sin dependencias externas), normalmente se puede continuar.
- **Error bloqueante:**
  - Impide avanzar/publicar.
  - Debe corregirse antes de continuar.

### Validacion explicita
Verifica que:
- El asistente detecta el servidor IIS.
- `StoreIntranet` aparece y queda seleccionado.
- Tienes claro si las advertencias son bloqueantes o informativas.

### Dependencia
- Requiere Fase 2 completada.

---

## Fase 4: Conexion a Azure y configuracion del destino

### Objetivo
Autenticar en Azure y definir correctamente el destino en App Service.

### Pasos
1. En el asistente, elige iniciar sesion en Azure.
2. Completa login con tu cuenta individual del laboratorio.
3. Selecciona la suscripcion asignada al participante.
4. En configuracion de destino, usa exactamente:
   - **Resource Group:** `rg-lab-migracion`
   - **Region:** `East US`
   - **App Service Plan:** `asp-lab`
5. En nombre del App Service, usa la convencion:
   - `labstore-<iniciales>-<3digitos>`
6. Verifica disponibilidad del nombre antes de continuar.
7. Confirma y deja el destino listo para publicar.

### Validacion explicita
Verifica que:
- Login en Azure exitoso.
- Suscripcion correcta seleccionada.
- Resource Group, Region y Plan coinciden con los datos del taller.
- El nombre de app es valido y sin colision.

### Dependencia
- Requiere Fase 3 completada.

---

## Fase 5: Ejecucion de la migracion y monitoreo

### Objetivo
Publicar el sitio en Azure y seguir el progreso hasta completion.

### Pasos
1. En el asistente, confirma configuracion de origen y destino.
2. Haz clic en **Migrate** o **Publish** (segun interfaz visible).
3. Monitorea el estado de la operacion.
4. Espera a que termine sin cerrar el asistente.

### Estados esperados
- Preparando artefactos.
- Empaquetando/publicando contenido.
- Aplicando despliegue.
- Completado.

### Tiempos de referencia
- Tiempo habitual: 3 a 10 minutos.
- Si supera 15 minutos, revisar red, autenticacion o nombre/configuracion.

### Acciones ante fallas comunes en esta fase
- **Falla de autenticacion:** cerrar sesion en asistente y volver a iniciar sesion.
- **Falla de permisos:** confirmar suscripcion correcta y permisos de contribucion.
- **Nombre no disponible:** cambiar solo el sufijo numerico de 3 digitos y reintentar.

### Validacion explicita
Verifica que el asistente muestra estado final de migracion completada.

### Dependencia
- Requiere Fase 4 completada.

---

## Fase 6: Validacion final en App Service

### Objetivo
Comprobar que la aplicacion funciona en la URL publica.

### Pasos
1. Obtiene la URL publica entregada por el asistente o portal de Azure.
2. Abre la URL en el navegador.
3. Verifica que carga la pagina principal.
4. Navega por al menos 2 secciones o recursos estaticos (css/js/imagenes).
5. Confirma que no hay errores visibles de carga.

### Evidencia requerida
- URL publica funcional del App Service.
- Confirmacion visual del sitio `StoreIntranet` cargando correctamente.

### Criterio de exito final
La URL publica funciona y el sitio responde correctamente.

### Dependencia
- Requiere Fase 5 completada.

---

## Fase 7: Cierre seguro de sesion

### Objetivo
Cerrar correctamente el entorno sin dejar credenciales expuestas.

### Pasos
1. Cierra sesion de Azure en el navegador.
2. Cierra sesion en cualquier herramienta que mantenga autenticacion activa.
3. Cierra sesion de la VM.
4. Verifica que no quedaron credenciales guardadas en el navegador.

### Validacion explicita
Verifica que:
- Sesion cerrada en Azure.
- Sesion cerrada en VM.
- Sin credenciales almacenadas.

### Dependencia
- Requiere Fase 6 completada.

---

## Troubleshooting (orientado a sintomas)

> Formato: sintoma, causa probable, accion exacta.

### 1) Sintoma: StoreIntranet no aparece en el escaneo de IIS
- **Causa probable:** sitio detenido o nombre distinto en IIS.
- **Accion exacta:**
  1. Abrir IIS Manager.
  2. Ir a Sites.
  3. Confirmar que existe `StoreIntranet`.
  4. Si esta detenido, clic derecho > Start.
  5. Repetir escaneo en Migration Assistant.

### 2) Sintoma: Error de autenticacion en Azure desde el asistente
- **Causa probable:** sesion expirada o cuenta incorrecta.
- **Accion exacta:**
  1. Cerrar sesion en el asistente.
  2. Cerrar y abrir nuevamente el asistente.
  3. Iniciar sesion con la cuenta individual correcta.
  4. Reintentar.

### 3) Sintoma: Nombre de App Service no disponible
- **Causa probable:** nombre global ya existe en Azure.
- **Accion exacta:**
  1. Mantener prefijo `labstore-<iniciales>-`.
  2. Cambiar solo los 3 digitos finales.
  3. Validar disponibilidad.
  4. Continuar cuando quede disponible.

### 4) Sintoma: Sitio publicado pero faltan recursos estaticos
- **Causa probable:** rutas relativas/absolutas no resueltas igual que en IIS.
- **Accion exacta:**
  1. Probar URL base primero.
  2. Verificar carga de css/js/imagenes en navegador.
  3. Confirmar que el sitio origen local carga completo.
  4. Repetir publicacion desde el asistente.

### 5) Sintoma: Warning durante migracion pero proceso finaliza
- **Causa probable:** advertencia informativa no bloqueante.
- **Accion exacta:**
  1. Confirmar estado final = completado.
  2. Abrir URL publica.
  3. Si el sitio funciona, registrar warning como informativo.
  4. Solo escalar si afecta la carga del sitio.

---

## Checklist rapido final (ejecucion autonoma)

Usa esta lista como verificacion observable:

1. Inicie sesion en la VM con mi cuenta individual.
2. Abri IIS Manager sin errores.
3. Abri App Service Migration Assistant.
4. En IIS, ubique `StoreIntranet`.
5. Verifique estado `Started` en `StoreIntranet`.
6. Confirme `http://localhost/store` funcional.
7. El asistente detecto IIS local.
8. Seleccione `StoreIntranet` en el asistente.
9. Inicie sesion en Azure con la cuenta correcta.
10. Seleccione suscripcion asignada al taller.
11. Configure `rg-lab-migracion`, `East US`, `asp-lab`.
12. Use nombre `labstore-<iniciales>-<3digitos>` disponible.
13. Ejecute migracion y espere estado completado.
14. Abri la URL publica y verifique pagina principal.
15. Verifique recursos estaticos cargando correctamente.
16. Cerre sesion de Azure y VM sin guardar credenciales.

---

## Verificacion de cobertura del flujo

Este documento cubre el flujo completo requerido:
- VM -> IIS -> Migration Assistant -> Azure -> App Service -> URL publica.

Ademas, cada fase incluye:
- Objetivo.
- Pasos concretos.
- Validacion explicita.
- Dependencia.

Y se usan los datos definidos del taller:
- `StoreIntranet`
- `http://localhost/store`
- `rg-lab-migracion`
- `East US`
- `asp-lab`
- `labstore-<iniciales>-<3digitos>`

La evidencia final minima queda explicitamente definida:
- URL publica funcional del App Service.
