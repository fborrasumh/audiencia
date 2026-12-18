# AudiencIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25394680.svg)](https://doi.org/10.5281/zenodo.25394680)

Prácticas de estadística de audiencias con datos propios y corrección por código. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/audiencia/

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

App de prácticas para la asignatura **3571 Introducción a la Estadística** (Grado en Comunicación Audiovisual, UMH, guía 2026-2027).

**Para el alumnado**
- **Datos propios.** Cada estudiante recibe datos de audiencia ficticios generados a partir de su identificador (usuario UMH). Con el mismo identificador salen siempre los mismos datos.
- **Las 6 prácticas de la guía**, con 27 apartados en total: P1 conceptos generales, P2 estadística descriptiva, P3 asociación (χ², V de Cramér, Pearson, regresión), P4 probabilidad (también binomial), P5 muestreo y P6 audiencias (rating, share, cobertura, GRP, OTS y margen de error).
- **Corrección inmediata hecha por el código.** Además de decir si el resultado es correcto, reconoce unos 30 errores típicos volviendo a calcular con la fórmula equivocada. Ejemplos: dividir entre n en vez de n − 1, confundir share con rating, dar la proporción en vez del porcentaje, condicionar al revés.
- **Datos en CSV** de cada práctica, para repetir el análisis en SPSS o Excel (RA 10).
- **Interpretación abierta** en cada práctica. La valora el profesor; la IA puede dar un comentario orientativo, sin nota.
- **Banco de teoría** de 24 preguntas para preparar la Parte A, con repaso espaciado tipo Leitner. No puntúa.
- **Entrega en JSON.** Cada respuesta va con su hora, en un registro encadenado con SHA-256. Desde ese mismo fichero se puede continuar en otro ordenador.

**Para el profesorado (panel con contraseña)**
- Carga las entregas JSON (se pueden arrastrar). El panel **no se fía del fichero**: regenera los datos de cada estudiante a partir de su identificador y vuelve a corregir cada respuesta.
- Muestra alertas de: registro alterado (cadena rota), marcas de «correcto» que no coinciden con la recorrección, respuestas que coinciden con la solución de **los datos de otro estudiante** (señal de copia) y prácticas resueltas demasiado deprisa.
- Criterios configurables: penalización por intento, mínimo por acierto, peso de la interpretación y peso de la asistencia. Por defecto, la asistencia pesa 10/35 dentro de la Parte B, como en la p. 9 de la guía.
- Calcula la nota propuesta de la Parte B; el profesor la **confirma**. Si la propuesta cambia después de confirmarla, el panel lo avisa.
- Exporta un CSV de notas, un ZIP con un informe Word por estudiante y un análisis de ítems (acierto al primer intento, acierto final, error típico más frecuente).

## Contraseña del panel

En el HTML solo queda un hash PBKDF2-SHA-256 (310.000 iteraciones), nunca la contraseña. Para cambiarla:

```bash
python3 set_password.py   # la pide sin mostrarla (mínimo 10 caracteres)
python3 build.py          # vuelve a montar index.html
```

Las entregas y las notas que el panel guarda en el navegador se **cifran con AES-GCM** con una clave derivada de la contraseña. Si cambias la contraseña, los datos guardados con la anterior no se pueden abrir y hay que volver a cargar los JSON.

## Cómo se usa la IA

Es opcional y usa la clave de OpenAI, Google Gemini o Anthropic Claude de cada persona. La clave se guarda solo en el navegador. Sin clave funciona todo excepto las pistas y los comentarios.
- **Pista** de un apartado: la IA no recibe la solución, y además el código **borra las frases que contengan un número que coincida con un resultado** de la práctica, a cualquier escala.
- **Comentario** de la interpretación: se le pide sin nota, y el código elimina las frases con notas («7/10», «aprobado»…).
- La IA **no corrige ni pone notas**. Las soluciones se calculan por código. Se han comparado con numpy/scipy en 300 estudiantes × 25 apartados numéricos, sin ninguna discrepancia (`tests/oraculo.py`).

## Privacidad

Todo se guarda en el navegador de cada persona y no hay servidor. Solo si el estudiante pide una pista o un comentario sale hacia su proveedor de IA el enunciado, sus datos ficticios y su respuesta (sin nombre ni identificador), y antes del primer envío ve lo que sale. El fichero de entrega contiene nombre, identificador, grupo y respuestas: lo entrega el estudiante a su profesor por el canal habitual.

## Límites

- **La contraseña no es un sistema de seguridad.** En una web estática cierra el panel y cifra lo que guarda en el navegador, pero no puede impedir que un estudiante edite su JSON ni que otra persona haga sus prácticas. La cadena SHA-256 detecta ediciones hechas a mano, pero quien sepa programar puede recalcularla. Las alertas son **señales para revisar**, no pruebas. Úsala para evaluación continua, no como prueba única.
- La detección de copias solo compara con las entregas cargadas en el panel, y solo cuando alguien da la solución de los datos de otra persona.
- La «resolución rápida» usa un umbral fijo (de media, menos de 30 s por apartado).
- Datos ficticios; nombres de cadenas inventados.
- El banco de teoría lo ha redactado la app y **debe revisarlo el profesorado** antes de usarlo en clase. No sustituye al examen.
- La asistencia no la mide la app: la escribe el profesor.
- **No se ha probado con una clave de IA real** (sí con IA simulada en los tres proveedores) ni con estudiantes reales.

## Accesibilidad y rendimiento

- axe-core, criterios WCAG 2.0/2.1/2.2 A y AA: 0 infracciones en las 6 pantallas, en español y en inglés.
- Funciona sin conexión una vez cargada (solo la IA necesita red).
- Fichero de unos 320 KB. Primera pantalla útil en 0,3 s con la CPU ralentizada ×4 en perfil móvil.
- Sin desbordes a 390 px de ancho.

## Adaptarla a otra asignatura

El currículo es un fichero de datos, `src/curriculum.js`: resultados de aprendizaje literales de la guía, prácticas, temas, evaluación y banco de teoría. Los apartados con su solución y sus errores típicos están en `src/nucleo.js` (`ITEMS`). Para otra estadística básica (Periodismo, Publicidad…) basta cambiar los contextos y los textos. Para probar los cambios:

```bash
python3 build.py && node tests/nucleo_test.js && python3 tests/oraculo.py
AUD_PASS='…' AXE=ruta/axe.min.js python3 tests/smoke_test.py
```

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche), Juan Aparicio Baeza (Universidad Miguel Hernández de Elche) y Francisco Javier Amorós Cortés (Universidad Miguel Hernández de Elche).

Roles (CRediT): F. Borrás Rocher, conceptualización y software. J. Aparicio Baeza (responsable de la asignatura) y F. J. Amorós Cortés (teoría y prácticas), recursos y validación de contenidos (pendiente de su revisión).


ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Juan Aparicio Baeza [0000-0002-0867-0004](https://orcid.org/0000-0002-0867-0004)

## Cómo citar

Borrás Rocher, F., Aparicio Baeza, J. y Amorós Cortés, F. J. (2026). *AudiencIA* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25394680

## Licencia

MIT. Véase [LICENSE](LICENSE).
