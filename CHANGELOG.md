# Histórico de versões

As etapas seguem o [roadmap.txt](roadmap.txt).

## 0.8.0 · Nível d'água no muro de contenção (14/12/2026)
- O card **Nível d'água** vale também no modo muro: NA no aterro (a partir do topo) e NA à frente (abaixo do terreno frontal).
- Empuxo ativo com água; componente vertical de Coulomb só do empuxo de terra.
- Subpressão linear na base, da ponta ao fim do talão: entra no tombamento, no deslizamento (N = ΣV − U), nas tensões efetivas da base e nos esforços do pé e do talão.
- Capacidade de carga com q₀ efetivo e γ submerso (ou interpolado) no termo de Nγ.
- NA desenhado no esquema do muro; memória Word com seção de subpressão.
- Testes do muro com água contra soluções independentes.

## 0.7.4 · Memória na tela com fórmulas (14/12/2026)
- O **passo a passo** das abas Empuxos, Ficha e Estabilidade (muro) agora mostra as contas como fórmulas, no estilo LaTeX: frações, raízes, índices (σ′ᵥ, Kₐ), fórmula geral seguida da substituição numérica e do resultado em azul.
- Cada camada/ponto vira uma linha com rótulo (ex.: "A2 topo, z = 1,50 m"); valores zerados mostram "⇒ Pa = 0" com o motivo (tração ou Pp1 = 0).
- As fórmulas são desenhadas pelo próprio navegador (MathML), a partir do mesmo leitor de LaTeX usado na memória Word: continua em um único arquivo, sem internet e sem bibliotecas externas.

## 0.7.4 · Barra de botões do topo (14/12/2026)
- Botões do topo agrupados à direita, em uma linha: arquivo (Novo projeto, Abrir exemplo, Abrir projeto, Salvar projeto) e saída (Exportar Word, Ver resultados), com um divisor entre os grupos.
- A etiqueta de descrição do modo some em telas mais estreitas para não quebrar a linha; em telas pequenas os botões passam inteiros para a linha de baixo.

## 0.7.3 · Botão Abrir exemplo (14/12/2026)
- Botão **Abrir exemplo** (pede confirmação): volta ao exemplo manual da cortina a qualquer momento, por exemplo depois de um **Novo projeto**.

## 0.7.2 · Novo projeto e exemplo padrão (14/12/2026)
- O app sempre abre com o **exemplo manual** da cortina (Z = 2,42 m; ficha de projeto 2,91 m).
- Botão **Novo projeto** (pede confirmação): deixa em branco o nome, a geometria da cortina e do muro, as sobrecargas, δ e β, o nível d'água e as camadas (uma camada vazia de cada lado). Ficam os critérios: fator da ficha, fator de segurança (FS) do passivo, γw, γ do concreto, fatores de segurança e majoração do muro e as opções de cálculo.
- Com campos vazios, o esquema e os resultados mostram a lista do que falta preencher, em vez de calcular com valores escondidos. A memória Word só é gerada com os dados completos.
- Salvar projeto grava campos vazios como vazios (`null`) e os reabre em branco.

## 0.7.1 · Nome do projeto e nomes padrão de arquivo (14/12/2026)
- Card **Projeto** com o nome do projeto (fica salvo no navegador e no `.json`, e preenche o campo Projeto da memória Word).
- **Salvar projeto** gera `<nome> - projeto.json`; **Exportar Word** gera `<nome> - memória de cálculo - cortina.docx` (ou `muro`). Sem nome: `Projeto de contenção`.
- **Usar ficha de projeto em D**: a ficha D passa a aparecer como "(de projeto)" no esquema, no resumo, na aba Ficha e na memória Word. Volta a "(informada)" se D for digitado à mão ou se a ficha de projeto mudar.

## 0.7.0 · Nível d'água na cortina e cores por tipo de solo (14/12/2026)
- Card **Nível d'água** no modo cortina: NA do lado ativo (a partir do topo), NA do lado passivo (abaixo do fundo da escavação) e γw.
- Empuxo com tensão efetiva (γ′ = γ − γw abaixo do NA) mais a pressão da água u em cada lado; ficha, diagramas, tabelas e memória Word incluem a água.
- O FS do passivo reduz só o empuxo de terra, não a água.
- NA desenhado no esquema e linhas de água no gráfico de empuxos.
- Camadas com os mesmos φ, c e γ têm a mesma cor no esquema (cortina e muro) e um quadrinho de cor na tabela de camadas.
- Testes do nível d'água contra solução fechada e solução independente da ficha.

## 0.6.1 · Ícone do app (06/11/2026)
- Ícone próprio da aba e do histórico do navegador (SVG embutido no `index.html`).

## 0.6.0 · Diagramas interativos (03/11/2026)
- Leitura de valores ao passar o mouse (z e valor de cada curva; nos saltos, valor acima / abaixo).
- Janela ampliada com zoom: roda do mouse, seleção de área, botões + / −, Shift + arrastar para mover, duplo clique para a vista completa.
- Clique fixa a leitura no ponto.
- Exportar cada gráfico em PNG, inclusive a vista com zoom.

## 0.5.5 · Memória de cálculo em Word (03/11/2026)
- Botão **Exportar Word**: gera o `.docx` no próprio navegador, sem internet.
- Equações nativas do Word (editáveis), com fórmula, substituição numérica e resultado.
- Capa, cabeçalho e rodapé com página, tabelas e figuras numeradas, esquema e diagramas como imagem.

## 0.5.0 · Muro de contenção (15/10/2026)
- Modo **Muro**: gravidade e flexão (fuste, sapata, ponta e talão).
- Tombamento, deslizamento, tensões na base e capacidade de carga (Meyerhof / Vesic).
- Esforços no fuste, na ponta e no talão, com valores de cálculo.

## 0.4.0 · Ficha de cortina em balanço (14/10/2026)
- Método da folha manuscrita: ponto de giro x′, ΣMc = 0, Z = x + x′, ficha de projeto = 1,2·Z.
- Diagramas de empuxo, empuxo líquido, cortante e momento fletor.
- Conferido com o exemplo manual (Z = 2,42 m; ficha 2,91 m).

## 0.2.0 · Motor de empuxos (13/10/2026)
- Ka e Kp por Rankine e Coulomb; tensões ativas e passivas por camada.

## 0.1.0 · Interface (12/10/2026)
- Layout, camadas ativas e passivas, desenho esquemático e salvar/abrir projeto.
