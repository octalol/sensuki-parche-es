# Sensuki en español

Parche no oficial para **Sensei! I Like You So Much!** en Steam para Windows. Traduce menús, diálogos e historias al español. La traducción se generó automáticamente, con revisión manual de la guía inicial y de varios textos del menú. Algunos textos integrados en imágenes o generados por el juego pueden seguir en su idioma original.

## Descargar

1. Abre **Releases** en este repositorio y entra en la versión que corresponda a tu juego.
2. En **Assets**, descarga el ZIP del parche de Sensuki.
3. Extrae todo el contenido del ZIP en una carpeta. Deberías ver `Instalar.cmd` y `Restaurar.cmd`.

## Requisitos

- **Sensuki para Windows en Steam**. El parche se probó con la versión **1.0.0.1117**. El instalador comprueba los archivos antes de modificarlos.
- **Python 3** para instalar y restaurar el parche. Abre el Símbolo del sistema y ejecuta `python --version` para comprobar que está disponible. Después de instalar el parche, puedes jugar desde Steam como siempre. [Descarga oficial de Python para Windows](https://www.python.org/downloads/windows/)

## Instalar

1. Cierra Sensuki.
2. Ejecuta `Instalar.cmd`. Si Windows bloquea el acceso a la carpeta de Steam, haz clic derecho en el archivo y elige **Ejecutar como administrador**.
3. Abre Sensuki desde Steam. Si hace falta, selecciona **Español** en **Ajustes → Idioma** y pulsa **Confirmar**. Si ya jugabas en inglés, el español usará esa misma selección.

### Si Steam está en otro disco o carpeta

Abre el Símbolo del sistema en la carpeta donde extrajiste el parche y ejecuta este comando con la ruta real de tu juego:

```bat
python parche.py instalar --juego "D:\SteamLibrary\steamapps\common\Sensuki"
```

Para encontrar esa ruta, ve a **Biblioteca → Sensuki → Propiedades → Archivos instalados → Explorar** en Steam.

## Volver al inglés

Cierra el juego y ejecuta `Restaurar.cmd` desde la misma carpeta del parche. Conserva la carpeta `Respaldo original` que se crea junto al instalador. Si usaste `--juego`, repite el comando con la misma ruta y cambia `instalar` por `restaurar`.

## Partidas guardadas

El parche modifica tres archivos de recursos. Las partidas se guardan aparte y el progreso debería conservarse. Se comprobó el arranque y el menú en español. La carga de partidas avanzadas queda por verificar, así que conviene respaldar tu partida antes de instalar.

## Si tienes un problema

- Si Windows dice que `python` no se reconoce, instala Python 3 y comprueba `python --version` en una consola nueva.
- Si el instalador indica que la versión es distinta, revisa **Releases** para buscar un parche compatible con tu versión del juego.
- Para reportar un problema, incluye la versión del juego, la versión del parche y el mensaje de error o la pantalla donde ocurrió.
