# Práctica telc B2 · Mündlicher Ausdruck

App estática (un solo `index.html`) para practicar Teil 2 Diskussion y Teil 3 Gemeinsam etwas planen en 40 días, con 5 minutos por parte.

## Uso

1. Abre `index.html` en el navegador (iPhone o Mac).
2. En **Práctica**, abre el día, practica cada parte y guarda la evaluación.
3. En **Notas**, anota observaciones con día y parte.
4. En **Registro**, exporta CSV. Guárdalo en la carpeta del Mac para tener trazabilidad.
5. Para continuar en otro dispositivo, importa el CSV en **Registro**.

Los datos se guardan en el navegador (localStorage). Exporta el CSV con regularidad, porque borrar los datos del navegador borra el registro.

## Despliegue

Sin servidor ni build. Sube la carpeta a GitHub Pages (Settings → Pages → rama `main`, carpeta `/`) o abre `index.html` localmente.

## Archivos

- `index.html`: la app.
- `informe-replanteo-telc-b2.md`: estado, decisiones y pendientes.
