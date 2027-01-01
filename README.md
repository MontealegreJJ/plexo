# Plexo

Word, Excel, PowerPoint, PDF y LaTeX en un solo programa. Para Windows 10 y 11, y para teléfonos y tabletas con Android 10 o más nuevo.

## [Descargar para Windows](https://github.com/MontealegreJJ/plexo/raw/main/Plexo-Instalador.exe)

1. Descarga `Plexo-Instalador.exe` y ábrelo.
2. Si Windows muestra «Windows protegió su PC», pulsa **Más información** y luego **Ejecutar de todas formas**. Sale porque el instalador no lleva una firma de pago. Hazlo solo si lo descargaste de esta página.
3. Pulsa **Instalar**. No hace falta ser administrador.

## [Descargar para Android](https://github.com/MontealegreJJ/plexo/raw/main/Plexo-Android.apk)

1. Abre este enlace en el teléfono y descarga `Plexo-Android.apk`.
2. Ábrelo. Android te pedirá permiso para instalar apps desde el navegador: actívalo y vuelve. Sale porque Plexo no está en Google Play. Hazlo solo si lo descargaste de esta página.
3. Pulsa **Instalar**. Después puedes quitarle ese permiso al navegador.

Los documentos se abren desde Plexo o desde otra app, con **Abrir con** o **Compartir**. Se guardan en su sitio.

## El primer PDF de LaTeX

Tarda uno o dos minutos y necesita internet, porque descarga las piezas que usa: unos 40 MB. Con datos móviles, la app pregunta antes.

## Qué hace

- **LaTeX:** edita archivos `.tex` en una página parecida a Word o en el código, uno al lado del otro.
- **Word, Excel y PowerPoint:** abre, edita y guarda `.docx`, `.xlsx` y `.pptx`, y los pasa a PDF. También abre los antiguos `.doc`, `.xls` y `.ppt`, y tablas `.csv`: se guardan en el formato actual y el original no se toca. Las presentaciones se animan y se muestran a pantalla completa; con dos pantallas, en la tuya ves las notas y lo que sigue.
- **PDF:** escribir, corregir, resaltar, firmar, rellenar formularios y mover, unir o separar páginas. También comprimir, numerar, recortar, poner marca de agua o contraseña, censurar datos, comparar dos versiones y reparar archivos dañados.
- **Escanear:** con la cámara del teléfono o con fotos que ya tengas. Endereza la hoja, quita las sombras y hace un PDF. También reconoce el texto, sin internet, para buscarlo, copiarlo o pasarlo a Word.
- **Convertir:** Word, Excel, PowerPoint, imágenes y páginas de internet a PDF, y PDF a Word, Excel, PowerPoint o JPG. Todo se hace en tu equipo, sin subir tus archivos a ningún sitio.
- **Ayudante con IA:** corrige, ordena y resume, y propone tablas, fórmulas, diagramas o diapositivas. En los PDF, resume y responde diciendo la página. Tú decides si lo pones. Cada persona conecta su propia cuenta de Gemini (tiene opción gratuita), Claude, ChatGPT u otra. Es opcional.
- **Trabajo en grupo:** varias personas a la vez en el mismo documento de LaTeX, Word, Excel o PowerPoint. Quien lo comparte decide quién entra y si puede editar o solo ver. Todos necesitan la misma versión de Plexo.
- Fórmulas con buscador de símbolos, gráficas, diagramas de flujo con código y citas en IEEE, APA e ICONTEC.
- Plantillas IEEE, APA e ICONTEC, y las que tú añadas.
- Guarda solo y recupera lo que faltaba si el equipo se apaga.
- Tema oscuro y claro.
- Complementos para añadir bloques, plantillas y librerías.
- Avisa cuando hay una versión nueva.

## Tus documentos y tu clave

- Tus documentos se quedan en tu equipo, salvo los que compartas. Para mirar si hay versión nueva, Plexo solo descarga un archivo de esta página (`version.json` o, en Android, `version-android.json`).
- Si conectas una IA y le pides algo, Plexo envía a ese servicio tu petición y la parte del documento que elijas; antes puedes verla. Lo que haga con ella depende de sus condiciones: la opción gratuita de Gemini puede usarla para mejorar sus productos. No envíes datos personales ni documentos de otros sin permiso.
- Tu clave se guarda cifrada con tu cuenta de Windows o, en Android, con el almacén de claves del teléfono, y solo se envía al servicio que elegiste.
- Un documento compartido se guarda cifrado en la Supabase de quien lo comparte (tiene plan gratuito); los invitados no necesitan cuenta. La invitación lleva la llave: mándala por un chat privado.

## Lo que no hace

- Ejecutar macros ni guardar en los formatos antiguos `.doc`, `.xls` y `.ppt`.
- Reconocer letra a mano, fórmulas o planos en un PDF escaneado. La letra impresa la lee bien, pero conviene revisarla. En Android lee español; en Windows, los idiomas que tengas puestos.
- Rescatar de un PDF dañado las páginas que ya no están en el archivo.
- Pasar un PDF a Word, Excel o PowerPoint idéntico al original: se parece mucho, pero conviene revisarlo.
- Quitar la contraseña de un PDF sin saberla.
- Igualar a Office en documentos muy complejos. Lo que no sabe editar lo conserva como estaba.

## Quitarlo

En Windows: Configuración → Aplicaciones → Plexo → Desinstalar.

En Android: mantén pulsado el icono → Desinstalar. Guarda antes lo que tengas sin guardar: se borra con la app.

Plexo usa componentes de código abierto: mira [LICENCIAS.md](LICENCIAS.md).
