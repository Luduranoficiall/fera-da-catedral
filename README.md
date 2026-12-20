# A FERA DA CATEDRAL

Jogo de navegador da Luduranoficiall: uma luta de chefe completa e original, do começo ao fim. O caçador Aldric Venn enfrenta sozinho, na praça arruinada de uma catedral gótica sob lua cheia, a fera colossal Gorehorn, o Sino de Ossos.

Projeto autoral inspirado apenas no tema "caçador contra fera gigante em cidade gótica" (POST-13 da fila de vídeos). Nenhum nome, personagem, fera, cenário ou elemento de qualquer franquia foi copiado.

## Como jogar

Abra o `index.html` em um servidor local ou hospedagem estática e clique em ENTRAR NA PRAÇA. Tudo roda no navegador, sem instalação e sem rede depois da carga inicial (Three.js e modelos são locais).

### Controles

| Ação | Computador | Celular |
| --- | --- | --- |
| Andar | WASD | Joystick (canto inferior esquerdo) |
| Correr | Shift | Joystick até o fim |
| Girar a câmera | Mouse (clique no jogo trava o ponteiro) ou arrastar | Arrastar o lado direito da tela |
| Ataque leve | Clique esquerdo ou J | Botão LEVE |
| Ataque pesado | Clique direito ou K | Botão PESADO |
| Esquiva com rolamento | Espaço | Botão ESQUIVA |

### Regras da luta

- Vida do caçador: 100. Vida da fera: 900.
- Ataques e esquiva gastam vigor (barra verde). Ataque leve custa 16, pesado 30, esquiva 25, correr drena aos poucos. Sem vigor, o golpe não sai: recue e recupere o fôlego.
- A esquiva tem invencibilidade breve no começo do rolamento. É a principal defesa.
- A fera tem leitura de padrões: garra (com aviso visual e dica na tela), investida telegrafada (raspa a pata e baixa a cabeça; se errar e bater na cerca ou numa coluna, fica tonta e recebe 50% a mais de dano), salto com impacto em área, e rugido que atordoa quem estiver colado nela.
- Abaixo de 50% da vida, Gorehorn enfurece: ruge, ganha luz vermelha nos olhos, fica cerca de 30% mais rápida, investe emendando melhor e aprende a garra dupla.
- Golpes acumulados quebram a postura da fera: ela cambaleia por 1,4 segundo e recebe 25% a mais de dano.
- A luta se ensina na abertura: dicas curtas aparecem na tela no momento em que cada mecânica surge pela primeira vez.
- Telas de vitória e derrota com botão de jogar de novo.

## Arquitetura

Tudo em um único `index.html`, com Three.js local em `vendor/` (sem CDN):

- **Cena**: praça circular de pedra molhada (texturas fotográficas CC0 de placas de pedra, com mapas de normais e rugosidade), catedral construída com geometria simples texturizada (fachada, duas torres, rosácea acesa, janelas), colunas quebradas e escombros como obstáculos com colisão, cerca de ferro, braseiros com chama em sprite e luz pontual tremulante, lua cheia com halo, estrelas, névoa rasteira em sprites que derivam pela praça e garoa fina em partículas.
- **Caçador**: modelo humano licenciado Microsoft Rocketbox (MIT, ver `assets/LICENSE-Microsoft-Rocketbox-MIT.md`) com o atlas repintado por script (`trabalho/pintar.py`) para o sobretudo de couro quase negro de Aldric Venn. Animações do próprio modelo (parado, andar, correr); golpes e defesa são poses aplicadas sobre os ossos do braço, padrão já provado na casa. Acessórios: espada de aço montada com geometria simples na mão direita, chapéu de caçador (aba, copa e faixa) preso ao osso da cabeça e capa presa ao osso da coluna, com balanço conforme o movimento. Os eixos locais dos ossos do Rocketbox foram medidos com sondas antes de posicionar os acessórios.
- **Fera**: modelo animal licenciado Microsoft Rocketbox (pastor alemão) com o atlas repintado por script para um couro noturno escuro, dessaturado, manchado e com cicatrizes claras. Escala 4,2 vezes o tamanho natural: cerca de 5,9 metros de comprimento e 3 metros de altura na cabeça. Como o modelo animal não traz animações prontas, toda a movimentação é procedural sobre o esqueleto real dele: ciclo de passada das quatro patas, respiração, cauda, cabeça e mandíbula, poses de garra, agachamento de salto e tonteira, tudo calculado a cada quadro a partir das rotações de repouso dos ossos.
- **Identidade da fera**: chifres curvos de osso (tubo afunilado sobre curva, com anéis e ponta) presos ao osso da cabeça, presas superiores e inferiores, olhos acesos em vermelho (mais fortes na segunda fase), espinhas de osso ao longo do dorso e o sino de ossos: uma coleira de ferro com um sino de osso pendurado que acompanha o pescoço a cada quadro e balança com o movimento, com badalada sintetizada via WebAudio nos rugidos e na morte.
- **IA da fera**: máquina de estados (dormir, despertar, rugido, perseguição, garra, garra dupla, telegrafada da investida, investida, atordoada, recuperação, cambaleio, agachamento do salto, salto, morte), com tempos de recarga por ataque, leitura de distância e de alinhamento para escolher o ataque, e segunda fase com parâmetros próprios.
- **Câmera**: perseguição em terceira pessoa atrás do caçador, com inclinação suave em direção à fera quando ela está perto e tremida de tela nos impactos grandes.
- **Som**: apenas o sino e os impactos, sintetizados com WebAudio na hora. Nenhum arquivo de áudio.
- **Testes**: `trabalho/teste.js` (Puppeteer) percorre tela inicial, abertura, combate com acerto confirmado na fera, esquiva, segunda fase com a garra dupla em uso, vitória, derrota e celular em 390x844 com toque no botão de ataque. Como o Chromium de teste renderiza por software, o jogo roda com escala de tempo multiplicada quando a URL traz o parâmetro `teste`, apenas para o teste acompanhar; no uso normal o tempo é 1 para 1. Ganchos de teste ficam em `window.__game`.

## Estrutura da pasta

- `index.html`: o jogo inteiro.
- `assets/cacador.glb`: caçador repintado. `assets/fera.glb`: fera repintada. `assets/LICENSE-Microsoft-Rocketbox-MIT.md`: licença dos modelos.
- `texturas/`: texturas fotográficas CC0 do cenário (pedra da praça, concreto, fachada).
- `vendor/`: Three.js e GLTFLoader locais.
- `capturas/`: telas do teste (inicial, abertura, combate, esquiva, segunda fase, vitória, derrota e celular).
- `trabalho/`: script de repintura dos modelos, sondas de medição dos ossos e o teste automatizado.

## Limites honestos

- A base da fera é um modelo de pastor alemão licenciado, porque é o modelo animal realista disponível localmente com esqueleto completo. Repintura, escala, chifres, presas, espinhas, olhos e o sino mudam a leitura do personagem, mas a anatomia continua canina: focinho longo e orelhas de pastor. É o teto do material disponível na casa hoje, registrado sem disfarce.
- O modelo animal não tem animações prontas: a locomoção e os ataques são poses procedurais sobre os ossos. O resultado é convincente em movimento, mas não equivale a animação capturada de um estúdio.
- A mandíbula do modelo tem movimento discreto; o rugido se apoia mais na cabeça erguida, no anel de choque, na tremida de tela e na badalada do sino.
- Os golpes do caçador são poses sobre os ossos por cima das animações de andar e correr do Rocketbox, sem animação de ataque dedicada. O rolamento da esquiva gira o modelo inteiro, o que lê bem em jogo, mas é um truque simples.
- A catedral é um cenário de fundo montado com caixas e cilindros texturizados, sem interior e sem arquitetura gótica detalhada peça a peça.
- Teste feito em Chromium headless com renderização por software (cerca de 1 a 2 quadros por segundo nesse ambiente), desktop e celular emulado em 390x844. Celular físico e Safari não foram provados. Em hardware com GPU o jogo roda na velocidade normal.
- Nada foi publicado: o jogo está pronto e guardado localmente, aguardando a decisão de subir para a vitrine.
