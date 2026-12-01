# Modelo Plumbing System — Taió Plumbing System

Bloco 3D interativo do sistema intrusivo de Taió (SC), com dois grupos de magma (Alto-Ti e Baixo-Ti). Versão 1.0.

**Acesso:** https://tplumbingsystem.github.io/TPS_PLUMB/modelo_plumbing_system.html

## Funcionalidades

- Três passos: mapa; sistema Baixo-Ti; sistema Alto-Ti cortando o Baixo-Ti.
- Grupos (Alto-Ti, Baixo-Ti) e níveis (mapeado, inferido, hipótese, relevo, rochas) ligados separadamente.
- Topo com a cobertura geológica ou com imagem de satélite.
- Vistas oblíqua, lado oposto, perfil e planta; rotação opcional.
- Português e inglês, retorno ao hub, referências e termos de uso.

## O que é dado e o que é esquema

| Elemento | Natureza |
|---|---|
| Posição em planta, contornos e relevo | Base cartográfica do projeto |
| Classe Ti em polígonos com amostra (contorno branco) | Geoquímica |
| Classe Ti nos demais polígonos | Atribuída por associação |
| Fontes diferentes para Alto-Ti e Baixo-Ti | Interpretação do autor |
| Diques em profundidade | Inferidos |
| Reservatórios, condutos, soleiras profundas, formas e profundidades | Esquemáticos |
| Ordem de corte (Alto-Ti corta Baixo-Ti) | **Hipótese de trabalho, sem observação que a confirme** |
| Anéis magenta | Contatos de mapa entre as classes, a verificar em campo |
| Texturas de rocha | Geradas por inteligência artificial, ilustrativas |

A figura não serve para medir espessuras nem profundidades. Os cortes em profundidade ocorrem entre formas esquemáticas e não indicam locais observados.

## Uso

Abrir `modelo_plumbing_system.html` em um navegador com WebGL. A biblioteca three.js é carregada de CDN, por isso é preciso ter internet. O arquivo tem cerca de 41 MB.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `modelo_plumbing_system.html` | Produto autocontido (geometria e texturas embutidas) |
| `index.html` | Redireciona para o produto |
| `LICENSE` | Licença |

A geometria é gerada no Blender e a página é montada por scripts Python do projeto de modelagem.

## Referências

1. Milani, E. J.; Melo, J. H. G.; Souza, P. A.; Fernandes, L. A.; França, A. B. (2007). Bacia do Paraná. *Boletim de Geociências da Petrobras*, 15(2), 265–287.
2. Schneider, R. L.; Mühlmann, H.; Tommasi, E.; Medeiros, R. A.; Daemon, R. F.; Nogueira, A. A. (1974). Revisão estratigráfica da Bacia do Paraná. In: *Anais do 28º Congresso Brasileiro de Geologia*, Porto Alegre, SBG, 1, 41–65.
3. Frank, H. T.; Gomes, M. E. B.; Formoso, M. L. L. (2009). Review of the areal extent and the volume of the Serra Geral Formation, Paraná Basin, South America. *Pesquisas em Geociências*, 36(1), 49–57.
4. Peate, D. W. (1997). The Paraná–Etendeka Province. In: Mahoney, J. J.; Coffin, M. F. (eds.), *Large Igneous Provinces*. AGU Geophysical Monograph 100, 217–245.
5. Agafonkin, V. **Leaflet** — an open-source JavaScript library for interactive maps. <https://leafletjs.com>
6. Plotly Technologies Inc. (2015). **Collaborative data science** (Plotly.js). Montréal. <https://plot.ly>
7. Mapzen / Amazon Web Services. **Terrain Tiles** (formato Terrarium). <https://registry.opendata.aws/terrain-tiles/>
8. OpenStreetMap contributors. **OpenStreetMap**. <https://www.openstreetmap.org/copyright>
9. CPRM/SGB — Serviço Geológico do Brasil. **Geologia e Recursos Minerais do Estado de Santa Catarina — Mapa Geológico 1:500.000 (SIG SC)**. <https://geosgb.sgb.gov.br>
10. ANP — Agência Nacional do Petróleo, Gás Natural e Biocombustíveis. **Dados abertos — poços**. <https://www.gov.br/anp>
11. Harris, C. R. et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.
12. Virtanen, P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific computing in Python. *Nature Methods*, 17, 261–272.
13. Jordahl, K. et al. **GeoPandas**. Zenodo. <https://geopandas.org>; Gillies, S. et al. **Shapely** e **Rasterio**. <https://github.com/shapely/shapely>, <https://github.com/rasterio/rasterio>.

## Licença e uso

Código: MIT. Produtos gerados (página e figuras): CC BY 4.0, com atribuição ao autor. Dados de terceiros mantêm as licenças e os termos das fontes originais. O material é interpretativo, fornecido “como está”, e não substitui estudo geológico de detalhe.

## Créditos e fontes de dados

- Levantamento de campo e geoquímica do autor.
- CPRM/SGB — Mapa Geológico de Santa Catarina 1:500.000.
- Esri World Imagery (termos da Esri).
- three.js (MIT).

## Como citar

JESUS, A. H. de. Modelo Plumbing System — Taió, versão 1.0. 2026. Taió Plumbing System, UFSC. Disponível em: https://tplumbingsystem.github.io/TPS_PLUMB/modelo_plumbing_system.html.

## Autoria

Afonso Henrique de Jesus — Mestrado em Geologia, UFSC.
