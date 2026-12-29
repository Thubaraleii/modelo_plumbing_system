# Modelo Plumbing System — Taió Plumbing System

Bloco 3D interativo do sistema intrusivo de Taió (SC), com dois grupos de magma (Alto-Ti e Baixo-Ti). Versão 1.0.

**Acesso:** https://tplumbingsystem.github.io/TPS_MOD3D/modelo_plumbing_system.html

## Funcionalidades

- Três passos: mapa; sistema Baixo-Ti; sistema Alto-Ti cortando o Baixo-Ti.
- Grupos (Alto-Ti, Baixo-Ti) e níveis (mapeado, inferido, hipótese, relevo, rochas) ligados separadamente.
- Topo com a cobertura geológica ou com imagem de satélite.
- Vistas oblíqua, lado oposto, perfil e planta; rotação opcional.
- Português e inglês, retorno ao hub, referências e termos de uso.
- Botão "Modelo de colocação ↗" (em "Outras páginas"): abre `modelo_colocacao.html`, um bloco 3D com cinco estágios (antes do magmatismo, Baixo-Ti, Alto-Ti, abertura do Atlântico Sul, erosão e hoje), animação, tempo relativo, vistas e PNG. Esquemático, sem escala; a ordem de corte é hipótese. A figura em quatro quadros (PNG, SVG e PDF, PT e EN) está em `figuras/`.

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

Abrir `modelo_plumbing_system.html` em um navegador com WebGL. A biblioteca three.js 0.169.0 (MIT) vem junto da página, na pasta `vendor/three/` (arquivos baixados de cdn.jsdelivr.net e conferidos pelo hash que o CDN publica; mantenha a pasta ao lado do HTML). A página não faz requisição externa para funcionar. O arquivo tem cerca de 41 MB.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `modelo_plumbing_system.html` | Produto autocontido (geometria e texturas embutidas) |
| `index.html` | Redireciona para o produto |
| `LICENSE` | Licença |

A geometria é gerada no Blender e a página é montada por scripts Python do projeto de modelagem.

## Referências

1. Müller, C. (2018). *Caracterização petrográfica e geoquímica de rochas intrusivas do Grupo Serra Geral no município de Taió, Santa Catarina, Brasil*. Trabalho de Conclusão de Curso (Geologia), Universidade Federal de Santa Catarina, Florianópolis. Orientador: B. L. Waichel; coorientador: L. Del Mouro.
2. Milani, E. J.; Melo, J. H. G.; Souza, P. A.; Fernandes, L. A.; França, A. B. (2007). Bacia do Paraná. *Boletim de Geociências da Petrobras*, 15(2), 265–287.
3. Schneider, R. L.; Mühlmann, H.; Tommasi, E.; Medeiros, R. A.; Daemon, R. F.; Nogueira, A. A. (1974). Revisão estratigráfica da Bacia do Paraná. In: *Anais do 28º Congresso Brasileiro de Geologia*, Porto Alegre, SBG, 1, 41–65.
4. Frank, H. T.; Gomes, M. E. B.; Formoso, M. L. L. (2009). Review of the areal extent and the volume of the Serra Geral Formation, Paraná Basin, South America. *Pesquisas em Geociências*, 36(1), 49–57.
5. Peate, D. W. (1997). The Paraná–Etendeka Province. In: Mahoney, J. J.; Coffin, M. F. (eds.), *Large Igneous Provinces*. AGU Geophysical Monograph 100, 217–245.
6. CPRM/SGB — Serviço Geológico do Brasil. **Geologia e Recursos Minerais do Estado de Santa Catarina — Mapa Geológico 1:500.000 (SIG SC)**. <https://geosgb.sgb.gov.br>

## Licença e uso

Código: MIT. Produtos gerados (página e figuras): CC BY 4.0, com atribuição ao autor. Dados de terceiros mantêm as licenças e os termos das fontes originais. O material é interpretativo, fornecido “como está”, e não substitui estudo geológico de detalhe.

Bibliotecas e ferramentas de terceiros, com suas licenças: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Créditos e fontes de dados

| Fonte | Uso | Termos |
|---|---|---|
| Levantamento de campo do autor | Pontos, estruturas, lineamentos e MDE de drone | CC BY 4.0 (autor) |
| Geoquímica de rocha total — LABLAM/UFSC, com participação do autor e de Caroline Müller | Amostras e classificação Alto/Baixo-Ti; 17 amostras publicadas em Müller (2018), analisadas no Acme Analytical Laboratories (Vancouver) | Citar Müller (2018) junto com este projeto |
| CPRM/SGB — Mapa Geológico de Santa Catarina 1:500.000 (SIG SC) | Geologia, falhas, fraturas e diques | Dados abertos CPRM/SGB — citar a fonte |
| Esri World Imagery | Imagem de satélite | Termos da Esri. Tiles © Esri — Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community |
| Texturas de rocha geradas por inteligência artificial | Aparência das rochas no modelo 3D | Ilustrativas; não são fotografias das rochas da área |

## Agradecimentos

A **Caroline Müller**, pelos dados de laboratório do LABLAM/UFSC, produzidos com a participação dela e do autor. Segundo Müller (2018), as saídas de campo, as análises químicas e as lâminas daquele trabalho tiveram apoio financeiro da Repsol.

## Como citar

JESUS, A. H. de. Modelo Plumbing System — Taió, versão 1.0. 2026. Taió Plumbing System, UFSC. Disponível em: https://tplumbingsystem.github.io/TPS_MOD3D/modelo_plumbing_system.html.

## Autoria

Afonso Henrique de Jesus — Mestrado em Geologia, UFSC.
