# Changelog

Todas as mudanças notáveis deste projeto são registradas aqui.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o projeto segue [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [2.0.2] - 2026-12-07

### Alterado

- Faixa de números do "Sobre": as métricas de 15% e 20% deixam de aparecer
  com sinal de menos ("−15% no tempo de diagnóstico") e passam a ser
  mostradas como ganho ("+15% de agilidade no diagnóstico de falhas",
  "+20% de agilidade na manutenção preventiva"), para não passar a ideia de
  algo negativo. O texto do "Sobre", da Experiência e do FAQ continua
  dizendo "reduziu em 15%/20% o tempo", que já deixa claro o ganho.
- Faixas de Competências e Certificações: o movimento automático (marquee)
  agora obedece só ao botão "reduzir animações" do widget de acessibilidade
  do site, e reage na hora em que o visitante liga ou desliga esse botão. A
  opção de animações do sistema operacional deixou de parar as faixas,
  porque muita gente a deixa desligada sem saber (comum em PCs de empresa) e
  o recrutador via tudo parado. O movimento continua lento e pausa com o
  mouse ou o foco do teclado em cima.

### Corrigido

- Faixas quase paradas em monitores comuns (densidade de pixel 1): o
  navegador arredonda `scrollLeft` para inteiro, então somar 0,6px por passo
  quase nunca saía do lugar. A posição agora é guardada num contador com
  casas decimais, e a largura da faixa é medida a cada passo (antes era
  medida uma vez só ao montar, e podia ficar presa em 0).

## [2.0.1] - 2026-10-05

### Corrigido

- Faixa de Competências: a 2ª linha (que anda em sentido contrário) ficava
  travada e não fazia o auto-scroll. A linha começa com um salto grande até
  a metade da faixa para poder "andar" para trás, e a classe `scroll-smooth`
  fazia esse salto virar uma animação que o tick do auto-scroll (30ms
  depois) interrompia sem parar, travando a faixa.

## [2.0.0] - 2026-09-14

### Alterado

- Redesign visual completo do portfólio (Hero, seções e navegação), com uma
  nova identidade: títulos em gradiente, plano de fundo com brilho radial e
  grão sutil, formas decorativas e botão com hover magnético. Mantém os dois
  temas (claro/escuro), i18n PT/EN e nenhuma biblioteca nova.
- Hero: o nome de destaque passa a mostrar só "EDUARDO" (o restante do nome
  aparece pequeno acima).
- "Competências" vira um mosaico de tiles com a stack técnica (duas fileiras
  que deslizam ao rolar a página); em "reduzir animações" vira uma grade
  estática, sem repetição.
- Nova seção "O que eu faço", com as 4 frentes de atuação (front-end,
  back-end e APIs, dados, qualidade e entrega).
- "Experiência" ganha numeração grande por vaga, no mesmo estilo visual.
- "Projetos" passa de carrossel horizontal para lista vertical de cards, e
  ganha logo abaixo uma grade com as 11 certificações e cursos.
- "Contato" com botões em formato de pílula.
- O mini-game passa a ocupar a largura inteira da tela (mantendo o jogo em
  si numa largura legível) e muda de posição: fica por último, antes do
  rodapé.
- "Competências" e "Certificações" viram faixas horizontais de ponta a
  ponta, com setas de navegação e auto-scroll que pausa no hover/foco do
  teclado (sem duplicar conteúdo para leitor de tela). As duas fileiras de
  Competências dividem um único par de setas, e todas as caixas passam a
  ter o mesmo tamanho.
- Títulos de todas as seções (Competências, Sobre mim, Experiência etc.) e
  o conteúdo da seção Contato ficam centralizados, acompanhando o Hero.
- Projeto "Sistema de Cadastro de Clientes" (CakePHP) sai da seção
  Projetos; entra o site do Studio Adrielle Ferreira Pilates, um projeto
  freelance real.

### Corrigido

- Hero: em telas estreitas, o parágrafo de tagline (o mais longo) não
  quebrava linha corretamente e tinha o final cortado.
- A faixa de Competências/Certificações empurrava a seta "próxima" para
  fora da área visível em qualquer largura de tela (bug clássico de
  flexbox aninhado com `overflow-x-auto`).
- Seções de ponta a ponta (`.full-bleed`) ficavam alguns pixels maiores
  que a área visível quando a barra de rolagem aparecia.

## [1.10.1] - 2026-09-14

### Adicionado

- Certificações na seção de formação: "Cresça com o Google — Carreira de
  Desenvolvedor" (2019) e o curso de inglês "Immediate Conversation" (Wizard by
  Pearson, 2014).

## [1.10.0] - 2026-09-09

### Adicionado

- Movimento sóbrio no site, tudo em CSS + hooks próprios (sem biblioteca): as
  seções surgem com fade e leve deslize ao entrar na tela, o Hero tem uma entrada
  encadeada e os links ganham um sublinhado animado.
- Faixa de números na seção "Sobre" (99 no Lighthouse, mais de 5 anos em TI,
  redução de 15% no diagnóstico de falhas, redução de 20% na manutenção
  preventiva), com contagem animada quando entra na tela.
- Linha de valor no Hero e hierarquia de botões (uma ação principal "Ver
  projetos", "Currículo" e "Contato" secundários, LinkedIn e GitHub como ícones).
- Navegação com destaque da seção ativa (scroll-spy) no cabeçalho.
- Todo o movimento é desligado quando o usuário pede menos animação (preferência
  do sistema ou botão "Reduzir animações"): o conteúdo aparece direto, sem
  deslocamento de layout.

## [1.9.2] - 2026-08-07

### Corrigido

- Formação do Senac corrigida para "Técnico em Informática" (2018–2021, 1200h),
  de acordo com o diploma oficial. Estava listada incorretamente como "Técnico
  em Desenvolvimento Web" (2018–2019).

## [1.9.1] - 2026-07-13

### Alterado

- Performance: o motor do mini-game passa a ser carregado sob demanda
  (code-splitting), aliviando o JavaScript inicial da página.

## [1.9.0] - 2026-07-13

### Adicionado

- Botão fixo de acessibilidade (lateral): painel com ajuste de tamanho de fonte,
  alto contraste, destacar links, mais espaçamento e reduzir animações. As
  preferências ficam salvas no navegador. Solução própria, sem scripts externos
  (compatível com a CSP).

## [1.8.1] - 2026-07-13

### Alterado

- "Pergunte sobre mim": cada pergunta clicada substitui a resposta anterior (uma
  por vez) e os botões permanecem sempre visíveis, com destaque no ativo.

## [1.8.0] - 2026-07-13

### Adicionado

- Seção "Pergunte sobre mim": um chat guiado (click para perguntar) com respostas
  prontas, 100% estático e sem custo. O visitante clica numa pergunta e recebe a
  resposta em PT/EN.

## [1.7.0] - 2026-07-13

### Adicionado

- Segundo projeto no portfólio: "Sistema de Cadastro de Clientes" (CakePHP), com
  estudo de caso (problema, solução, resultado) e link do repositório.

## [1.6.0] - 2026-07-13

### Adicionado

- Estudo de caso expansível nos cards de projeto (Problema, Solução, Resultado),
  começando pelo próprio portfólio. A estrutura fica pronta para novos projetos.

## [1.5.1] - 2026-07-13

### Alterado

- Rótulo do botão em português passa de "Baixar CV" para "Currículo" (o inglês
  segue "Download CV").

## [1.5.0] - 2026-07-12

### Adicionado

- Botão "Baixar CV" no Hero e no Contato, abrindo uma página de currículo (PT/EN)
  gerada a partir dos dados do site e otimizada para "Salvar como PDF" (A4). Contato
  do CV limitado ao e-mail, por privacidade.

## [1.4.1] - 2026-07-12

### Alterado

- Marcris (Experiência e "Sobre mim"): removida a menção a liderança de equipe;
  incluída a responsabilidade pelo controle e manutenção de aparelhos eletrônicos.

## [1.4.0] - 2026-07-12

### Adicionado

- Seção "Experiência" com dois blocos: experiência profissional (YMCA/EUA, Marcris,
  Linkcell/Samsung) e formação acadêmica (Estácio, Senac RJ, ensino médio).

### Corrigido

- "Sobre mim": a formação na Estácio passa a constar como "Graduação em Sistemas de
  Informação" (antes constava, por engano, "pós-graduação em Information Technology").

## [1.3.0] - 2026-07-11

### Adicionado

- Duplas ocasionais de cactos no mini-game, sempre transponíveis num pulo,
  ficando mais frequentes conforme o jogo acelera.
- Regra de "uma leva por vez": uma nova leva de obstáculos só surge depois que a
  anterior sai da tela.

### Alterado

- Mini-game reequilibrado: obstáculos e pulo mais rápidos, com a dificuldade
  subindo gradualmente ao longo da partida.

## [1.2.2] - 2026-07-11

### Alterado

- Ajuste de norma culta no texto de contato: "Me encontre" passa a "Encontre-me"
  (evita iniciar a frase com pronome átono).

## [1.2.1] - 2026-07-11

### Alterado

- Tema padrão na primeira visita passa a ser sempre escuro (letras claras),
  independente da preferência do sistema operacional. A escolha do usuário
  continua sendo salva e respeitada.

## [1.2.0] - 2026-07-11

### Adicionado

- Botão "Ver mais / Ver menos" em cada card de competências, revelando as demais
  competências além das 5 principais.
- Seção "Sobre mim" reorganizada em card, com "Ver mais" para exibir o último
  parágrafo.

## [1.1.0] - 2026-07-09

### Adicionado

- Competências ampliadas: novas linguagens de front-end e back-end, bancos de
  dados e ferramentas de desenvolvimento.
- Seção "Competências" redesenhada em cards (um por categoria), cada um com um
  ícone à esquerda e as 5 competências principais em destaque.

### Alterado

- Seção "Sobre mim" reescrita com tom mais pessoal e humano (PT e EN).
- Padrão de escrita dos textos passa a usar pontuação comum (vírgula, parênteses,
  ponto) no lugar de travessões.

## [1.0.0] - 2026-06-22

Primeira versão publicada do portfólio no GitHub Pages.

### Adicionado

- Estrutura do portfólio: hero, sobre mim, competências, projetos e contato.
- Suporte a dois idiomas (PT/EN) e alternância de tema claro/escuro com i18n.
- Mini-game 2D em canvas, com recorde pessoal salvo no navegador.
- Carrossel de projetos com setas inteligentes e navegação por rolagem.
- Deploy automático no GitHub Pages via GitHub Actions.
- Cabeçalhos de segurança (CSP e referrer-policy) e favicon próprio com og:image.
- Cobertura de testes das seções e da lógica do mini-game.

[1.3.0]: https://github.com/Streche/Streche.github.io/releases/tag/v1.3.0
[1.2.2]: https://github.com/Streche/Streche.github.io/releases/tag/v1.2.2
[1.2.1]: https://github.com/Streche/Streche.github.io/releases/tag/v1.2.1
[1.2.0]: https://github.com/Streche/Streche.github.io/releases/tag/v1.2.0
[1.1.0]: https://github.com/Streche/Streche.github.io/releases/tag/v1.1.0
[1.0.0]: https://github.com/Streche/Streche.github.io/releases/tag/v1.0.0
