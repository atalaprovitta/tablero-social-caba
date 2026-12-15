# Tablero de política social · CABA y total nacional

Tablero de indicadores sociales y laborales de la Ciudad de Buenos Aires, con el total nacional como referencia:
pobreza e indigencia, mercado de trabajo, salarios reales, inflación y prestaciones de la seguridad social.

**Ver online:** https://atalaprovitta.github.io/tablero-social-caba/

Es un único archivo HTML (`index.html`) con los datos incrustados: también se puede descargar y abrir sin internet.

## Fuentes

- INDEC: Encuesta Permanente de Hogares (microdatos y cuadros de pobreza), IPC, Índice de salarios.
- IDECBA: IPCBA y Encuesta Trimestral de Ocupación e Ingresos (ETOI).
- ANSES: AUH, haber mínimo; SSS: RIPTE; CNEPSMVM: salario mínimo.
- API de Series de Tiempo (datos.gob.ar).

Las tasas de mercado de trabajo de CABA (aglomerado 32) se calculan con los microdatos de la EPH y replican
las publicadas por INDEC. IDECBA (ETOI) e INDEC (EPH) miden distinto: se muestran por separado.
El detalle de fuentes, períodos y controles de calidad está en la pestaña *Fuentes y metodología*.

Generado con un pipeline ETL local en Python.
