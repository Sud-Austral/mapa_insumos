# PROJECT EVIDENCE CONTEXT
PROJECT=target
FILES=39410
GENERATED=2026-08-31T02:58:18.566942

## EVIDENCE_POLICY

This context contains repository evidence.
Signals are not guaranteed business features.
Do not infer unsupported functionality.
Prefer explicit files, dependencies and source evidence.
If evidence is insufficient, omit the claim.

## STACK
LANG=JSON,JavaScript,YAML
TECH=Express[high]

## STRUCTURE
ROOTS=euclidean(12691),comunas_capas(12464),ciudades(8801),OSM(2409),uso_suelo(1058),indigena(355),puntos_calor(347),humedales(323),cambio_uso(314),ap(225),glaciar(164),glaciar_comparativo(164),san_ignacio(30),incendios(25),regiones(16),encabezados_mapas(6),test_capas(5),mapa_timaukel(4),vigilancia(2),act(2),casem(1),imagenes(1),.github(1),mapas_leaflet(1),mop_comunal(1)

## KEY_FILES
.github/workflows/readme.yml

## CAPABILITY_SIGNALS
Autenticación [confidence=medium]
  login [comunas_capas/shapes_por_comuna/Contaminantes_SSC_COM_CGS/13128.json:1]
  login [comunas_capas/shapes_por_comuna/Contaminantes_SSC_COM_CGS/13125.json:1]
  auth [OSM/OSM_puntos_6_capas/5103.json:1]
Mapas / cartografía [confidence=medium]
  mapa [euclidean/3_RANGE/15202.json:1]
  mapa [euclidean/8_MEAN/15202.json:1]
  mapa [euclidean/5_MIN/15202.json:1]
  mapa [euclidean/8_RANGE/15202.json:1]
  mapa [euclidean/2_MIN/15202.json:1]
  mapa [euclidean/8_MAX/15202.json:1]
  mapa [euclidean/7_MAX/15202.json:1]
  mapa [euclidean/4_MAX/15202.json:1]
Exportación [confidence=medium]
  export [san_ignacio/Industria_Forestal_San_Ignacio.json:28]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/10103.json:1]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/06116.json:1]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/13404.json:1]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/07401.json:1]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/05302.json:1]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/05701.json:1]
  export [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/07305.json:1]
Carga de archivos [confidence=medium]
  archivo [san_ignacio/Atractivos_turisticos_San_Ignacio.json:25]
  file [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/08201.json:1]
  file [comunas_capas/shapes_por_comuna/Atractivos_Turisticos_SSC_COM_CGS/10109.json:1]
  document [comunas_capas/shapes_por_comuna/Atractivos_Turisticos_SSC_COM_CGS/10109.json:1]
  file [comunas_capas/shapes_por_comuna/Atractivos_Turisticos_SSC_COM_CGS/11402.json:1]
  document [comunas_capas/shapes_por_comuna/Atractivos_Turisticos_SSC_COM_CGS/15102.json:1]
  document [comunas_capas/shapes_por_comuna/Atractivos_Turisticos_SSC_COM_CGS/06305.json:1]
  archivo [comunas_capas/shapes_por_comuna/Atractivos_Turisticos_SSC_COM_CGS/10301.json:1]
Reportes / analítica [confidence=medium]
  estadistica [ciudades/ciudades_comuna_puntos/ES/5105.json:1]
  estadistica [ciudades/ciudades_comuna_puntos/ES/5109.json:1]
  estadistica [ciudades/ciudades_comuna_puntos/ES/5103.json:1]
  estadistica [ciudades/ciudades_comuna_puntos/ES/5102.json:1]
  estadistica [ciudades/ciudades_comuna_puntos/ES/5107.json:1]
  estadistica [ciudades/ciudades_comuna_puntos/ES/5101.json:1]
  estadistica [ciudades/ES/477.js:439]
  estadistica [ciudades/ES/451.js:439]
Procesamiento de datos [confidence=medium]
  etl [comunas_capas/shapes_por_comuna/Embalses_SSC_COM_CGS/05801.json:1]
  etl [comunas_capas/shapes_por_comuna/Establecimiento_Parvularia_SSC_COM_CGS/02101.json:1]
  etl [comunas_capas/shapes_por_comuna/Establecimiento_Escolar_SSC_COM_CGS/02101.json:1]
  etl [OSM/OSM_poligonos_8_capas/3304.json:1]
  etl [OSM/OSM_poligonos_8_capas/10106.json:1]
  etl [OSM/OSM_poligonos_8_capas/16201.json:1]
  etl [OSM/OSM_poligonos_8_capas/5706.json:1]
  etl [OSM/OSM_poligonos_8_capas/7302.json:1]
IA / Machine Learning [confidence=medium]
  torch [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/12104.json:1]
  torch [comunas_capas/shapes_por_comuna/SEIA_proyectos_aprobados_SSC_COM_CGS/10203.json:1]
  torch [comunas_capas/shapes_por_comuna/Establecimiento_Parvularia_SSC_COM_CGS/06303.json:1]

## DEPLOYMENT_FILES
.github/workflows/readme.yml

## README_RULES

Generate README.md only from repository evidence.
Do not invent features.
Do not invent technologies.
Do not invent endpoints.
Do not invent database tables.
Do not invent environment variables.
Do not invent commands.
Do not infer production architecture from filenames alone.
Treat capability signals as signals, not confirmed features.
Prefer explicit source evidence.
Omit unsupported sections.