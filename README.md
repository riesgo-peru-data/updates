# Actualización diaria de Riesgo Perú

Este repositorio solo corre la actualización diaria de los datos del mapa [Riesgo Perú](https://www.eslim.xyz/projects/riesgo-peru). El código del sitio está en [riesgo-peru-data/riesgo-peru](https://github.com/riesgo-peru-data/riesgo-peru).

Todos los días a las 6:00, hora de Lima, el trabajo:

1. Descarga los datos nuevos de las fuentes oficiales: IGP, INGEMMET, ANA, SENAMHI, CISMID-UNI y CENEPRED.
2. Arma los mapas solo de lo que cambió.
3. Los publica en Cloudflare R2, de donde los lee el sitio.

Para correrlo a mano, entra a **Actions**, elige **Update data** y pulsa **Run workflow**.
