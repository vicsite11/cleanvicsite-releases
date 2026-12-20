# Limpiador Vicsite

Herramienta portable para **Windows x64**. Revisa archivos y procesos, gestiona temporales y consulta el estado de Microsoft Defender.

## [Descargar LimpiadorVicsite.exe](https://github.com/vicsite11/cleanvicsite-releases/releases/latest/download/LimpiadorVicsite.exe)

[Ver la última versión](https://github.com/vicsite11/cleanvicsite-releases/releases/latest) · [Consultar SHA-256](https://github.com/vicsite11/cleanvicsite-releases/releases/latest/download/SHA256SUMS.txt) · [Versiones anteriores](https://github.com/vicsite11/cleanvicsite-releases/releases)

Solo necesitas **LimpiadorVicsite.exe**. Los archivos que GitHub llama **Source code** contienen esta guía. No necesitas extraerlos ni instalar Rust.

### Antes de abrirlo

1. Guarda el EXE en una carpeta local. Para comprobar la descarga, abre PowerShell en esa carpeta y ejecuta `Get-FileHash -Algorithm SHA256 -LiteralPath .\LimpiadorVicsite.exe`.
2. Compara el resultado con la huella de **la misma versión**. Si difiere, descarta el archivo. La huella verifica que los archivos coinciden. Consulta el estado de la firma digital en las notas de la versión.
3. Abre el programa con tu cuenta habitual y mantén activas las protecciones de Windows. Al iniciar se consulta el equipo. La limpieza requiere confirmación.

### Actualizaciones desde la versión 0.3.3

Vicsite consulta la última versión estable de este repositorio al abrirse y cada seis horas mientras esté en uso. Si la consulta falla, vuelve a intentarlo en diez minutos. También puedes usar **Guía → Buscar ahora**. GitHub recibe los datos habituales de conexión, incluida la IP. Esta consulta no envía archivos, rutas ni resultados del análisis.

Cuando aparezca una versión nueva, elige **Actualizar Vicsite** o **Más tarde**. Al confirmar **Actualizar y reiniciar**, el programa descarga el EXE, comprueba su tamaño, versión y SHA-256, reemplaza el portable y vuelve a abrirlo. Los resultados de la sesión se pierden. Usa una carpeta local con permiso de escritura y abre el programa sin privilegios de administrador.

La huella procede de GitHub y no sustituye a una firma del editor. Si tienes una versión anterior a la 0.3.3, descarga el EXE manualmente una vez para incorporar esta función.

### Primera revisión

- **Análisis local** permite elegir un archivo o una carpeta. El motor busca coincidencias de reglas y huellas conocidas. Revisa también los archivos omitidos. No inspecciona memoria, no descomprime archivos y omite los de más de 128 MiB.
- **Procesos** muestra indicios que conviene revisar. Una alerta puede ser un falso positivo y una revisión sin alertas no garantiza que el equipo esté libre de amenazas.
- **VirusTotal** es opcional. Al confirmar se consulta la huella SHA-256 en el navegador. La huella puede identificar el archivo. La aplicación no envía el archivo a VirusTotal.
- **Defender** puede tomar medidas automáticas durante un examen, incluida la eliminación. La reserva de Vicsite no permite recuperar lo que elimine el antivirus.

### Limpieza y herramientas

En **Limpieza**, revisa las rutas antes de mover elementos a **Reserva**. La reserva queda en el perfil del equipo de origen y conserva el espacio ocupado. Puedes restaurar los elementos desde allí. La eliminación definitiva omite la Papelera y no se puede deshacer.

Los cambios de DNS y del servicio DiagTrack requieren permisos de administrador. Anota los DNS manuales antes de cambiarlos. Deshabilitar DiagTrack afecta a ese servicio y Windows o una directiva pueden cambiar su configuración. **Controladores** permite consultar dispositivos y abrir las actualizaciones opcionales de Windows.

Los avisos de terceros se incluyen en el ejecutable.
