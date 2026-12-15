# Riesgo Perú daily update

This repository only runs the daily data update of the [Riesgo Perú](https://www.eslim.xyz/projects/riesgo-peru) map. The site code lives in [riesgo-peru-data/riesgo-peru](https://github.com/riesgo-peru-data/riesgo-peru).

Every day at 06:00, Lima time, the job:

1. Downloads new data from the official sources: IGP, INGEMMET, ANA, SENAMHI, CISMID-UNI and CENEPRED.
2. Rebuilds only the maps that changed.
3. Publishes them to Cloudflare R2, where the site reads them.

To run it by hand, open **Actions**, choose **Update data** and click **Run workflow**.
