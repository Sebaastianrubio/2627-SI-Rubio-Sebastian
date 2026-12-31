# 2627-SI-Rubio-Sebastian

Proyecto de la asignatura **Seguridad Informática (`UEA-L-UFPTI-015`)** — Universidad Estatal Amazónica (UEA), organizado bajo una metodología incremental de 4 entregas parciales.

## Estado Actual del Proyecto

- **Organización / caso de estudio:** *Pendiente de definir* (aún no se ha elegido la empresa real o ficticia con la que se trabajará).
- **Guía oficial PDF:** *Pendiente de agregar* en `guia/Guia_Practicas_01_Seguridad_Informatica.pdf` para completar el análisis detallado de las 9 secciones.
- **Memoria persistente (`Graphify`):** Configurada e inicializada en `graphify-out/` (con reglas en `.agents/rules/graphify.md`, workflow en `.agents/workflows/graphify.md` y hooks de Git instalados).

## Estructura del Repositorio

```text
2627-SI-Rubio-Sebastian/
├── .gitignore
├── README.md
├── guia/
│   └── .gitkeep                                    # Colocar aquí Guia_Practicas_01_Seguridad_Informatica.pdf
└── entregas/
    ├── README.md                                   # Metodología incremental de 4 entregas
    ├── entrega-01-fundamentos-y-riesgos/           # Secciones 1, 2 y 3
    ├── entrega-02-seguridad-web/                   # Acumulado + Sección 4 (OWASP / Web)
    ├── entrega-03-seguridad-bases-datos/           # Acumulado + Sección 5 (SGBD / SQLi)
    └── entrega-04-redes-y-propuesta-final/         # Acumulado + Secciones 6, 7, 8 y 9 (Cierre)
```

## Próximos Pasos

1. Descargar el PDF oficial desde el Aula Virtual (Moodle UEA) y guardarlo en `guia/Guia_Practicas_01_Seguridad_Informatica.pdf` para analizar las 9 secciones de la guía.
2. Instalar `Python 3.11+`, `uv` y `graphifyy`, y ejecutar `graphify antigravity install` y `graphify hook install` para habilitar la memoria persistente en `graphify-out/`.
3. Definir la organización real o ficticia del caso de estudio antes de iniciar la **Entrega 01**.
