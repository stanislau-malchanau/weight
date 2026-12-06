---
title: Política de privacidad de Peso y IMC
lang: es
---

# Política de privacidad de BMI Calculator: Weight Journal

*Esta es una traducción. Si difiere de la [versión en inglés](../privacy), prevalece la versión en inglés.*

Fecha de entrada en vigor: 2026-12-06

Esta política explica cómo BMI Calculator: Weight Journal (que aparece como «Peso y IMC» en su pantalla de inicio, la «App»), desarrollada por Stanislau Malchanau («nosotros»), trata su información. En resumen: **no recopilamos, vendemos ni compartimos sus datos personales. Su peso y sus medidas corporales se quedan en su iPhone y en Apple Salud, si la conecta. Ningún número sobre su cuerpo se nos envía nunca, ni a nuestras estadísticas ni a nadie más. La App no es un dispositivo médico y no ofrece consejo médico.**

## 1. Datos que guarda la App

La App guarda en su dispositivo: sus pesajes (el peso, la unidad en que lo escribió, la fecha, la hora y la zona horaria, una nota opcional y su fuente, por ejemplo escrito en la App, desde Apple Salud o desde un archivo que importó), sus medidas de altura y cintura, su año y mes de nacimiento (o la fecha completa, si Apple Salud la tiene), su sexo si la App necesitó preguntarlo (solo para personas menores de 20 años, véase la sección 9), su meta (perder, ganar o mantener peso, o solo llevar el diario, con su peso objetivo, su ritmo y sus fechas), las pausas que fije (con su motivo, como una enfermedad, unas vacaciones o un embarazo), con qué frecuencia y cuándo quiere pesarse, sus respuestas a las preguntas del primer inicio y sus ajustes (unidades, los rangos de IMC, «Sin números», sonido y vibración). Los pesajes eliminados se conservan 30 días en «Eliminados recientemente» para que pueda recuperarlos.

Estos registros describen su cuerpo, y muchas leyes consideran esta información datos de salud. Nunca salen de su dispositivo ni de los lugares que usted elige (Apple Salud, sección 2; un archivo que exporte, sección 8). No tenemos servidores que reciban sus registros, no tenemos acceso a ellos y la App nunca los envía a un servicio de IA en línea ni a nadie más.

## 2. Apple Salud

Apple Salud es opcional; el diario funciona sin conectarla. Si usted lo permite, la App:

- escribe en Apple Salud cada pesaje que añade en la App, su altura, su contorno de cintura y su índice de masa corporal, para que otras apps y las apps de su médico puedan usarlos;
- lee de Apple Salud su peso (por ejemplo, de una báscula inteligente o de otra app), su altura, su contorno de cintura, su porcentaje de grasa corporal, su masa corporal magra, su fecha de nacimiento y su sexo biológico, para que los pesajes de su báscula se sumen a su tendencia y su IMC se calcule según su edad. La App puede activarse en segundo plano cuando llega un peso nuevo a Apple Salud.

Lo que la App lee de Apple Salud se queda en su iPhone. Los datos de salud nunca se usan para publicidad o marketing, nunca se venden, nunca se envían a nuestras estadísticas de uso (sección 6), la App nunca los guarda en iCloud (sección 3) y nunca se comparten con nadie. Apple Salud guarda y sincroniza sus propios datos conforme a la Política de privacidad de Apple (https://www.apple.com/legal/privacy/). Puede cambiar en cualquier momento lo que la App puede leer y escribir en Ajustes de iOS > Privacidad y seguridad > Salud > Peso y IMC, o en la app Salud.

## 3. iCloud

Si ha iniciado sesión en iCloud, la App sincroniza solo los ajustes que no contienen ningún número sobre su cuerpo (como las unidades, las horas de los recordatorios, la frecuencia de pesaje y «Sin números») mediante CloudKit de Apple, en la base de datos privada de su propia cuenta de iCloud, para que estén ahí en un teléfono nuevo. La App nunca guarda en iCloud sus pesajes, su altura ni sus otras medidas; en un iPhone nuevo vuelven desde Apple Salud, que se encarga de llevarlos entre sus dispositivos. No podemos ver ni leer sus datos de iCloud. Cuando cambia un ajuste, el servicio push de Apple puede activar la App para que descargue el cambio; esa notificación no lleva ninguno de sus datos. La copia de seguridad de iCloud de su propio iPhone también puede incluir los datos de la App, conforme a las condiciones de Apple.

## 4. Notificaciones, widgets y la actividad en vivo de la mañana

Los recordatorios para pesarse se programan en su iPhone, y solo si permite las notificaciones. No contienen números. Los widgets leen los datos de la App en su dispositivo; en la pantalla bloqueada ocultan los números hasta que se desbloquea el iPhone, y en el modo «Sin números» no muestran ninguno.

Si activa la actividad en vivo de la mañana, aparece en su pantalla bloqueada a la hora que eligió, aunque la App no esté abierta. Para ello, la App envía a nuestro pequeño servidor de retransmisión el token push de Apple para iniciar la actividad en vivo, los días y la hora que eligió y su zona horaria. No se envía ningún peso, ningún otro número sobre su cuerpo, ningún nombre, correo electrónico, cuenta ni identificador del dispositivo. A esa hora, el servidor pide al servicio push de Apple que inicie la actividad en vivo en su iPhone. El servidor guarda el token y la programación solo mientras la actividad en vivo de la mañana está activada y los elimina cuando usted la desactiva. El servidor funciona en Cloudflare Workers; como cualquier servicio de internet, Cloudflare ve la dirección IP de una solicitud mientras la entrega y puede conservar durante poco tiempo registros técnicos por motivos de seguridad y fiabilidad, conforme a su propia política de privacidad (https://www.cloudflare.com/privacypolicy/), y nosotros no guardamos esa dirección. Si desactiva las actividades en vivo de la App en los Ajustes de iOS, no se envía nada.

## 5. Compras

Apple vende y procesa las suscripciones a través del App Store. No recibimos sus datos de pago. Apple indica a la App si su suscripción está activa, qué plan eligió y con qué precio, si la renovación está activada y si hay una oferta disponible para su cuenta de Apple; la sección 6 explica qué parte de ello va a nuestras estadísticas de uso.

## 6. Estadísticas de uso e informes de fallos

Para saber qué funciones ayudan y dónde estorba la App, la App envía señales de uso anónimas a TelemetryDeck, un servicio de análisis de TelemetryDeck GmbH (Augsburgo, Alemania) con servidores en la UE. Su código es el único código de la App que no procede de Apple ni de nosotros. Una señal nombra una acción en la App: por ejemplo, que se completó un paso del primer inicio y cuál de sus respuestas de opción múltiple se eligió (qué le resultaba familiar, el tipo de meta de la lista, cuántas veces por semana quiere pesarse, si tocó para conectar Apple Salud y si permitió los recordatorios), cuánto tardó el primer pesaje, que se añadió un pesaje en la App y en qué unidad, que se fijó una meta (solo su tipo), que se abrió un panel, se creó un informe PDF (su periodo y su número de páginas) o se importó un archivo (con un recuento aproximado de sus líneas), que se mostró la pantalla de suscripción o una oferta, se eligió un plan, o que una suscripción comenzó, se renovó, se restauró o se reembolsó, que la App pidió una valoración o, como un código de error breve, que algo no funcionó, por ejemplo que el App Store no respondió. Va acompañada de una marca de tiempo redondeada a la hora y de datos técnicos generales: las versiones de la App y de iOS, el modelo del dispositivo, el idioma, la región y la zona horaria, y ajustes de pantalla y accesibilidad como el modo oscuro o el tamaño del texto. Cuando una suscripción comienza o se renueva, su señal incluye además el plan, su precio convertido a dólares estadounidenses, la moneda y el país de su App Store, para que podamos ver qué planes eligen las personas.

Una señal nunca contiene su peso, su altura, su cintura, su IMC, su grasa corporal, su peso objetivo ni ningún otro número sobre su cuerpo, su edad o su sexo, sus notas, nada de lo que la App lee de Apple Salud (ni siquiera que un pesaje llegó desde allí), su nombre, su correo electrónico, su cuenta de Apple ni su ubicación. Su instalación solo se identifica mediante un identificador aleatorio que la App sala y convierte en hash antes de enviarlo, de modo que las señales no pueden vincularse a usted ni seguirle entre apps. TelemetryDeck no guarda direcciones IP ni usa cookies. Solo miramos estas señales como estadísticas para mejorar la App; no las vendemos, no las compartimos con anunciantes ni las usamos para rastrearle. La App no contiene código de publicidad ni de rastreo y no le rastrea en otras apps ni sitios web.

Por otra parte, si decide compartir análisis con los desarrolladores de apps en Ajustes de iOS > Privacidad y seguridad > Análisis y mejoras, Apple puede facilitarnos estadísticas de uso e informes de fallos agregados y anónimos. No le identifican.

## 7. Game Center

Si ha iniciado sesión en Game Center, los logros por pesarse con regularidad se comunican a Game Center de Apple con su cuenta de Game Center y se tratan conforme a la Política de privacidad de Apple. Un logro solo dice que se alcanzó una racha o un hito; no se envía ningún peso ni ningún otro número sobre su cuerpo, y no hay clasificaciones. No recibimos su identidad de Game Center.

## 8. Importación y el informe PDF

La importación de un archivo CSV de otra app de peso y el informe PDF de un periodo para su médico se hacen en su dispositivo. La App lee solo el archivo que usted elige, y un informe va solo a donde usted lo envíe con el menú de compartir; contiene los pesajes, la altura, la edad, el sexo y la meta de ese periodo, así que compártalo solo con personas de confianza.

## 9. IMC e información de salud

La App muestra su índice de masa corporal y un rango de peso saludable solo como referencia. Usa los rangos para adultos de la Organización Mundial de la Salud, o los de las autoridades sanitarias de Japón, Corea o Taiwán cuando la región de su iPhone está configurada allí (puede cambiar los rangos en Ajustes); para personas menores de 20 años, los percentiles de IMC para la edad de los Centros para el Control y la Prevención de Enfermedades de EE. UU. (CDC); y la relación cintura-altura. La App no fija un peso objetivo para nadie menor de 18 años. La App no es un dispositivo médico, no diagnostica, trata ni previene ninguna afección y no ofrece consejo médico. Hable con un médico antes de cambiar su peso a propósito, sobre todo si está embarazada, si es menor de 18 años o si vive con un trastorno de la conducta alimentaria u otra afección de salud.

## 10. Lo que la App no hace

La App no lee su ubicación, sus contactos, su fototeca, su cámara ni su micrófono, y no tiene cuenta, inicio de sesión, publicidad, chat ni muro público.

## 11. Menores

La App no está dirigida a menores de 13 años y no recopila a sabiendas información personal de nadie, incluidos los menores de 13 años (o la edad equivalente en su país). Todo lo que una persona introduce se queda en su dispositivo y en su propia Apple Salud.

## 12. Conservación y eliminación de datos

Los datos se conservan mientras usted los guarde. Puede eliminar un pesaje en la App en cualquier momento; espera 30 días en «Eliminados recientemente» y después desaparece de la App. Un pesaje que la App escribió en Apple Salud se elimina allí en el mismo momento (y se vuelve a escribir si lo restaura); también puede eliminar cualquier dato de salud en la app Salud. Puede eliminar todo lo que guarda la App borrando la App y, para sus ajustes en iCloud, en Ajustes de iOS > [su nombre] > iCloud > Gestionar almacenamiento de la cuenta > Peso y IMC. Como no guardamos ninguna copia, no hay nada más que eliminar por nuestra parte. Las señales de uso son anónimas y no pueden asociarse a usted, y nuestro servidor de retransmisión no guarda nada sobre usted una vez desactivada la actividad en vivo de la mañana, así que en ninguno de los dos casos existe un registro personal que consultar o eliminar.

## 13. Sus derechos

Según dónde viva (por ejemplo, en virtud del RGPD en la UE, el UK GDPR, la CCPA/CPRA en California, la APPI en Japón, la PIPA en Corea o la LGPD en Brasil), puede tener derecho a acceder a sus datos personales, rectificarlos, eliminarlos o portarlos, y a oponerse a su tratamiento o limitarlo. Como no guardamos sus datos, puede ejercer estos derechos directamente en su dispositivo, en Apple Salud y en iCloud como se describe arriba; el informe PDF y la exportación propia de Apple Salud le dan sus pesajes. También puede contactarnos con cualquier solicitud o pregunta, y puede presentar una reclamación ante su autoridad local de protección de datos.

No vendemos ni compartimos información personal según la definición de la CCPA/CPRA.

## 14. Cambios

Si esta política cambia, actualizaremos la fecha de arriba y, en caso de cambios importantes, se lo indicaremos en la App.

## 15. Contacto

Stanislau Malchanau, Bielorrusia
Correo electrónico: 7tam.official@gmail.com
