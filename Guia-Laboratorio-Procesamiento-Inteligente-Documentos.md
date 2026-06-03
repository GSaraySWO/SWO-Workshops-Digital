# Guia de Laboratorio: Procesamiento Inteligente de Documentos con Azure AI Document Intelligence

### Objetivo del laboratorio
Al finalizar, cada participante habra configurado una aplicacion en Azure App Service para consumir Azure AI Document Intelligence y analizar una factura de prueba, visualizando los datos extraidos en pantalla.

### Alcance
Incluye:
- Creacion de un recurso Azure AI Document Intelligence en capa Free.
- Configuracion de App Settings en un App Service existente.
- Prueba funcional de analisis de factura desde la aplicacion.
- Validacion final de datos extraidos.

Excluye:
- Desarrollo de codigo.
- Entrenamiento de modelos personalizados.
- Integracion CI/CD.
- Hardening avanzado de seguridad.
- Arquitectura empresarial.

### Criterio de exito
El laboratorio se considera exitoso cuando la aplicacion procesa una factura de prueba desde `D:\Labs\` y muestra informacion extraida del documento sin errores visibles.

---

## Reglas del Taller

1. Cada participante usa su credencial individual.
2. No compartir llaves ni secretos por chat, correo o capturas publicas.
3. El recurso de Document Intelligence debe crearse en capa `Free (F0)`.
4. El App Service a configurar es el asignado a cada participante en la misma suscripcion y resource group del taller.
5. No guardar secretos en archivos locales de la VM.

---

## Fase 1: Acceso a la VM y verificacion inicial

### Objetivo
Entrar al entorno de laboratorio y confirmar que los elementos base estan disponibles.

### Pasos
1. Inicia sesion en la VM con la credencial individual del taller.
2. Abre el navegador (Edge o Chrome).
3. Verifica que puedes entrar al portal de Azure:
   - `https://portal.azure.com`
4. Abre el explorador de archivos y navega a:
   - `D:\Labs\`
5. Confirma que existen archivos de factura de prueba (por ejemplo PDF o imagenes).

### Validacion explicita
Verifica que:
- Tienes acceso a la VM.
- El portal de Azure abre correctamente.
- La carpeta `D:\Labs\` contiene facturas de prueba.

### Dependencia
- Ninguna.

---

## Fase 2: Creacion del servicio Azure AI Document Intelligence (Free)

### Objetivo
Crear el recurso que realizara el procesamiento inteligente de documentos.

### Pasos
1. En Azure Portal, busca `Document Intelligence`.
2. Selecciona **Create**.
3. En la pantalla de creacion, configura:
   - **Subscription:** la suscripcion asignada al participante.
   - **Resource Group:** el mismo resource group del taller (ejemplo: `rg-lab-migracion`).
   - **Region:** `East US`.
   - **Name:** usa un nombre unico por participante.
   - **Pricing tier:** `Free F0`.
4. Haz clic en **Review + create**.
5. Confirma y selecciona **Create**.
6. Espera hasta ver estado de implementacion completado.

### Validacion explicita
Verifica que:
- El recurso aparece creado en Azure.
- Region = `East US`.
- Pricing tier = `F0 (Free)`.

### Dependencia
- Requiere Fase 1 completada.

---

## Fase 3: Obtencion de Endpoint y Key

### Objetivo
Obtener los valores necesarios para conectar la aplicacion con Document Intelligence.

### Pasos
1. Abre el recurso de Document Intelligence creado en la fase anterior.
2. Ve a la seccion de claves y endpoint (por ejemplo **Keys and Endpoint**).
3. Copia temporalmente:
   - **Endpoint**
   - **Key 1** (o Key 2)
4. Manten esos datos listos para la configuracion del App Service.

### Validacion explicita
Verifica que:
- Tienes un endpoint valido con formato URL.
- Tienes una key valida del recurso.

### Dependencia
- Requiere Fase 2 completada.

---

## Fase 4: Configuracion de App Settings en App Service

### Objetivo
Configurar la aplicacion para que use el servicio de Document Intelligence recien creado.

### Pasos
1. En Azure Portal, abre el **App Service** asignado a tu usuario.
2. En el menu lateral, entra a **Settings** > **Environment variables** (o **Configuration**, segun interfaz).
3. En **Application settings**, agrega o actualiza estas llaves exactamente:
   - `DocumentIntelligence__Endpoint` = endpoint del recurso.
   - `DocumentIntelligence__ApiKey` = key del recurso.
4. Guarda los cambios.
5. Si el portal lo solicita, confirma reinicio de la aplicacion.

### Nota de seguridad (obligatoria)
Para un entorno productivo, no se recomienda almacenar secretos directamente en App Settings. Se recomienda usar **Azure Key Vault** y referencias administradas para proteger la API key.

### Validacion explicita
Verifica que:
- Ambas llaves existen con los nombres exactos.
- Los valores fueron guardados sin errores.
- La aplicacion quedo reiniciada o actualizada tras el cambio.

### Dependencia
- Requiere Fase 3 completada.

---

## Fase 5: Apertura de la aplicacion y prueba de conectividad

### Objetivo
Abrir la aplicacion y confirmar que esta operativa antes de analizar documentos.

### Pasos
1. En el App Service, selecciona **Browse** para abrir la URL publica.
2. Espera a que cargue la pagina principal.
3. Verifica que la seccion para carga de documentos este disponible.

### Validacion explicita
Verifica que:
- La URL publica responde.
- No hay error 500 al abrir la aplicacion.
- La interfaz muestra opcion para cargar archivo y analizar.

### Dependencia
- Requiere Fase 4 completada.

---

## Fase 6: Carga de factura y ejecucion del analisis

### Objetivo
Ejecutar el procesamiento inteligente de una factura de prueba.

### Pasos
1. En la aplicacion, selecciona la opcion para cargar archivo.
2. Navega a la ruta local:
   - `D:\Labs\`
3. Elige una factura de prueba (PDF o imagen compatible).
4. Haz clic en la opcion **Analizar** (o equivalente en la interfaz).
5. Espera a que termine el procesamiento.

### Validacion explicita
Verifica que:
- El archivo se carga correctamente.
- El proceso de analisis inicia al presionar **Analizar**.
- El proceso finaliza sin mensaje de error bloqueante.

### Dependencia
- Requiere Fase 5 completada.

---

## Fase 7: Validacion de datos extraidos y cierre seguro

### Objetivo
Confirmar que la informacion fue extraida y cerrar la sesion de forma segura.

### Pasos
1. Revisa en pantalla los datos extraidos de la factura.
2. Confirma que aparecen campos relevantes (por ejemplo: emisor, fecha, total, moneda o lineas de detalle, segun factura).
3. Si el resultado no es claro, repite con otra factura de `D:\Labs\`.
4. Cierra sesion del portal de Azure.
5. Cierra sesion de la VM.

### Evidencia requerida
- URL publica de la app funcionando.
- Una factura de prueba procesada.
- Visualizacion de datos extraidos desde el documento.

### Criterio de exito final
La aplicacion analiza una factura de prueba y muestra informacion extraida de forma visible para el participante.

### Dependencia
- Requiere Fase 6 completada.

---

## Troubleshooting (orientado a sintomas)

> Formato: sintoma, causa probable, accion exacta.

### 1) Sintoma: No permite crear el recurso en capa Free
- **Causa probable:** cuota Free agotada o no disponible temporalmente en la region.
- **Accion exacta:**
  1. Confirma que seleccionaste `East US`.
  2. Verifica que elegiste `F0`.
  3. Si persiste, elimina recursos Free antiguos no usados o consulta al instructor para habilitar alternativa controlada.

### 2) Sintoma: La app muestra error de autenticacion con Document Intelligence
- **Causa probable:** endpoint o key incorrectos en App Settings.
- **Accion exacta:**
  1. Reabre el recurso de Document Intelligence.
  2. Copia nuevamente endpoint y key.
  3. Reemplaza valores en `DocumentIntelligence__Endpoint` y `DocumentIntelligence__ApiKey`.
  4. Guarda y reinicia la app.

### 3) Sintoma: Se guardaron settings pero la app no refleja cambios
- **Causa probable:** la aplicacion sigue en instancia previa o no se reinicio.
- **Accion exacta:**
  1. En App Service, ejecuta **Restart**.
  2. Espera 1 a 2 minutos.
  3. Recarga la URL publica.
  4. Reintenta el analisis.

### 4) Sintoma: El archivo no se puede analizar
- **Causa probable:** formato no soportado, archivo corrupto o peso excesivo.
- **Accion exacta:**
  1. Prueba con otra factura de `D:\Labs\`.
  2. Usa un PDF o imagen legible.
  3. Reintenta desde la pantalla principal de la aplicacion.

### 5) Sintoma: El analisis termina pero faltan datos esperados
- **Causa probable:** baja calidad del documento (borroso, recortado o incompleto).
- **Accion exacta:**
  1. Selecciona otra factura con mejor calidad visual.
  2. Evita archivos inclinados o con sombras fuertes.
  3. Repite el analisis y compara resultados.

---

## Checklist rapido final (ejecucion autonoma)

Usa esta lista como verificacion observable:

1. Inicie sesion en la VM con mi cuenta individual.
2. Verifique acceso al portal de Azure.
3. Confirme que existen facturas de prueba en `D:\Labs\`.
4. Cree un recurso de Document Intelligence.
5. Configure region `East US`.
6. Seleccione capa `Free F0`.
7. Obtuve endpoint y key del recurso creado.
8. Abri mi App Service asignado.
9. Configure `DocumentIntelligence__Endpoint`.
10. Configure `DocumentIntelligence__ApiKey`.
11. Guarde cambios y reinicie la app si fue necesario.
12. Abri la URL publica de la aplicacion.
13. Cargue una factura desde `D:\Labs\`.
14. Ejecute la opcion de analizar.
15. Verifique informacion extraida en pantalla.
16. Cerre sesion de Azure y de la VM.

---

## Verificacion de cobertura del flujo

Este documento cubre el flujo completo requerido:
- VM -> Azure Portal -> Document Intelligence -> App Service Settings -> Aplicacion -> Analisis de factura -> Resultado extraido.

Ademas, cada fase incluye:
- Objetivo.
- Pasos concretos.
- Validacion explicita.
- Dependencia.

Y se usan los datos definidos del taller:
- Misma VM del laboratorio anterior.
- Misma suscripcion y resource group asignados.
- Region `East US`.
- App Settings: `DocumentIntelligence__Endpoint` y `DocumentIntelligence__ApiKey`.
- Facturas de prueba en `D:\Labs\`.

La evidencia final minima queda explicitamente definida:
- Aplicacion publica funcionando.
- Documento de factura analizado.
- Datos extraidos visibles en la interfaz.
