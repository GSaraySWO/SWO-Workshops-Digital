# Guia de Laboratorio: Migracion de IIS local a Azure App Service

### Objetivo del laboratorio
Al finalizar, cada participante habra migrado correctamente el sitio `eshop` desde IIS local a Azure App Service usando App Service Migration Assistant.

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
El laboratorio se considera exitoso cuando la URL publica del App Service abre correctamente el sitio `eshop`.

---

## Reglas del Taller

1. Cada participante se conecta a su VM particular.
2. No reutilizar nombres genericos para la app.
3. No guardar credenciales en navegador ni en archivos locales.

---

## Fase 1: Acceso a la VM y verificacion inicial

### Objetivo
Ingresar a la VM del laboratorio y confirmar que el entorno esta listo.

### Pasos
1. Inicia sesion en la VM con la credencial individual proporcionada.
2. Espera a que cargue completamente el escritorio.
3. Cierra las ventanas que aparezcan abiertas al iniciar la sesion.
4. Abre el navegador **Microsoft Edge**.
5. Si aparecen mensajes iniciales de configuracion en Edge, selecciona en este orden:
  - `Start without your data`
  - `Confirm and continue`
  - `Continue without Google data`
  - `Confirm and start browsing`
6. Autenticate en la suscripcion de Azure:
  - Ingresa a `https://portal.azure.com`.
  - Inicia sesion con el correo con el que te registraste.
  - Confirma que puedes ver la suscripcion de Azure del laboratorio.
7. En Edge, abre la URL `https://aka.ms/AppServiceMigrationAssistantInstaller`.
8. Esto descarga el instalador de **App Service Migration Assistant**.
9. Una vez descargado, ejecuta el instalador.


### Validacion explicita
Verifica que:
- Ves el escritorio de la VM.
- Edge abre y puedes navegar despues de omitir la configuracion inicial.
- Puedes iniciar sesion en Azure Portal con tu correo registrado.
- Ves la suscripcion de Azure del laboratorio.
- La herramienta `AppServiceMigrationAssistant` queda instalada desde el archivo descargado.

### Dependencia
- Ninguna.

---

## Fase 2: Validacion del sitio origen en IIS

### Objetivo
Confirmar que el sitio origen esta disponible y funcional en IIS antes de migrar.

### Pasos
1. Abre **IIS Manager**:
  - Da doble click en el icono `Internet Information Services (IIS) Manager` del escritorio.
2. En el panel izquierdo, expande el nodo del servidor, debe llamarse algo similar a **vm-workshop-##**.
3. Da click en **Sites**.
4. Ubica el sitio **eshop**.
5. Verifica que el estado del sitio sea **Started**.
6. Abre el navegador en la VM e ingresa:
  - `http://localhost/`
7. Confirma que puedes ver la pagina **Catalog manager (MVC)**.

### Validacion explicita
Verifica que:
- `eshop` aparece en IIS.
- Estado = `Started`.
- El sitio carga correctamente en `http://localhost/`.

### Dependencia
- Requiere Fase 1 completada.

---

## Fase 3: Apertura del Migration Assistant y descubrimiento del sitio

### Objetivo
Escanear IIS local y seleccionar el sitio correcto para migracion.

### Pasos
1. Abre App Service Migration Assistant:
  - Dale doble click sobre el acceso directo en el escritorio
2. Revisa que esté seleccionada la opción **IIS Server**.
3. Selecciona el sitio **eshop**.
4. Da click en **Next**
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
- `eshop` aparece y queda seleccionado.
- Tienes claro si las advertencias son bloqueantes o informativas.

### Dependencia
- Requiere Fase 2 completada.

---

## Fase 4: Conexion a Azure y configuracion del destino

### Objetivo
Autenticar en Azure y definir correctamente el destino en App Service.

### Pasos
1. En el asistente, en la pantalla de **Assessment Report for 'eshop'** donde se muestran los resultados da click en **Next**.
2. Da click en el botón **Copy Code & Open Browser**
3. En la página del browser que aparece pegar el código (que ya está copiado) con **CTRL+V** y dar clic en **Next**.
4. Continuar los pasos para autenticarse y permitir el sign in a la herramienta.
5. Volver al **App service Migration Assistant**
6. En el paso de **Azure Migrate Hub** da click en **Skip**
7. Verifica que esté seleccionada la suscripcion que te fue asignada **Azure subscription SWO pruebas Eventos Evolve** .
8. En configuracion de destino, usa exactamente:
   - **Resource Group:** Selecciona **Use existing** y busca el que se llama `rg-workshop-##` (Cada participante tiene un grupo diferente que fue informado previamente, el número de dos digitos ## será diferente para cada uno)
   - **Destination Site Name** `website-eshop-##-INICIALES`. Debes reemplazar ## por los digitos del grupo de recursos e INICIALES por tus iniciales
   - **App Service Plan:** seleccionar **Use existing** y en la lista busca `asp-workshop-##`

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
1. Haz clic en **Migrate**.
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
- **Nombre no disponible:** cambiar solo las iniciales y reintentar.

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
4. Confirma que no hay errores visibles de carga.

### Evidencia requerida
- URL publica funcional del App Service.
- Confirmacion visual del sitio `eshop` cargando correctamente.

### Criterio de exito final
La URL publica funciona y el sitio responde correctamente.

### Dependencia
- Requiere Fase 5 completada.

---


## Troubleshooting (orientado a sintomas)

> Formato: sintoma, causa probable, accion exacta.

### 1) Sintoma: Error de autenticacion en Azure desde el asistente
- **Causa probable:** sesion expirada o cuenta incorrecta.
- **Accion exacta:**
  1. Cerrar sesion en el asistente.
  2. Cerrar y abrir nuevamente el asistente.
  3. Iniciar sesion con la cuenta individual correcta.
  4. Reintentar.

### 2) Sintoma: Nombre de App Service no disponible
- **Causa probable:** nombre global ya existe en Azure.
- **Accion exacta:**
  1. Cambiar solo las iniciales.
  3. Validar disponibilidad.
  4. Continuar cuando quede disponible.