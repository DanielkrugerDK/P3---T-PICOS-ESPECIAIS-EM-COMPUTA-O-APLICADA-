# Roteiro do vídeo: Bowling (Atari) com PPO e DQN

**Duração:** uns 8 a 9 minutos (o professor pede de 5 a 10).
**Quem mexe no mouse:** só o **Daniel**, o vídeo inteiro. Quando o Francisco fala, o Daniel aponta.

**Como ler:**
- 🖱️ = o que fazer na tela (não é para falar).
- 🗣️ = o que falar. Pode trocar palavras para soar natural, mas **não troque os números**.

---

## Antes de apertar "gravar"

1. [ ] Abrir o notebook no Colab, na parte de cima.
2. [ ] Deixar o **Índice** aberto na esquerda (ícone de listinha, o primeiro da barra lateral). É por ele que se pula de parte em parte.
3. [ ] **NÃO clicar em "Executar tudo" nem em "Conectar".** As saídas já estão salvas.
4. [ ] Aumentar o zoom do navegador (`Ctrl` e `+`) até uns 110% ou 125%.
5. [ ] Desligar notificações (WhatsApp, Discord, e-mail) e fechar as outras abas.
6. [ ] Escolher como gravar:
   - Os dois no mesmo computador: OBS Studio, ou a Ferramenta de Captura do Windows (`Win+Shift+R`, com o microfone ligado).
   - Cada um na sua casa: chamada no Zoom, Daniel compartilha a tela e grava.
7. [ ] Gravar 20 segundos de teste e ouvir se as **duas vozes** saem e se dá para ler a tela.
8. [ ] Treinar a pronúncia: **PPO** = "pê-pê-ó" · **DQN** = "dê-quê-ene" · **UPFIRE** = "áp-fáier" · **DOWN** = "dáun" · **clip** = "clípi".

---

## Bloco 1 · Abertura (0:00 a 0:40)

🖱️ Tela no topo do notebook. Mouse parado embaixo do título.

🗣️ **DANIEL:** "Olá, professor. Eu sou o Daniel Kruger."

🗣️ **FRANCISCO:** "E eu sou o Francisco Faria."

🖱️ Apontar para **"Jogo: Bowling"**.

🗣️ **DANIEL:** "A gente escolheu o Bowling, o boliche do Atari 2600. O objetivo do agente é jogar uma partida de dez frames e derrubar o máximo de pinos. Ninguém ensina como jogar: ele só vê a tela e a pontuação."

🖱️ Passar o mouse devagar pela linha **"Roteiro (atividade da Unidade 3)"**.

🗣️ **DANIEL:** "Vamos mostrar o ambiente, um agente aleatório, o treinamento com dois algoritmos, o PPO e o DQN, os resultados, as animações e as conclusões."

---

## Bloco 2 · O ambiente (0:40 a 1:50)

🖱️ Voltar o mouse para a tabela do topo (**Estado, Ação, Recompensa, Fim do episódio**). Apontar uma linha de cada vez, junto com a fala.

🗣️ **FRANCISCO:** "O estado é a imagem do jogo. As ações são seis: não fazer nada, lançar, subir, descer, subir lançando e descer lançando. A recompensa é o número de pinos derrubados, e uma partida perfeita vale trezentos pontos. O episódio acaba no fim dos dez frames."

🖱️ No Índice, clicar em **"O ambiente"**. Apontar o texto que fala em *sticky actions*.

🗣️ **FRANCISCO:** "Usamos o ALE Bowling versão 5, com sticky actions: em vinte e cinco por cento das vezes o jogo repete a ação anterior. Isso deixa o jogo menos previsível."

🖱️ Rolar para baixo até as **cinco figuras**. Apontar a **"Tela original"**.

🗣️ **FRANCISCO:** "Esta é a tela original, colorida, de 210 por 160."

🖱️ Passar o mouse pelos **três quadros pretos** e parar no **quadro 4**.

🗣️ **FRANCISCO:** "Antes de entrar na rede, a imagem vira cinza, 84 por 84, e empilhamos os quatro últimos quadros, para o agente perceber movimento. Os três primeiros aparecem pretos porque esta figura é do primeiro instante do jogo: ainda não existe histórico, só o quadro atual."

---

## Bloco 3 · Agente aleatório (1:50 a 2:40)

🖱️ No Índice, clicar em **"Agente aleatório (referência)"**. Rolar até a frase impressa e a tabela pequena.

🗣️ **DANIEL:** "Antes de treinar, medimos um agente que escolhe as ações no sorteio. É a nossa linha de base."

🖱️ Apontar a linha **"Aleatório"**: primeiro a **Média**, depois **Mín** e **Máx**.

🗣️ **DANIEL:** "Em vinte partidas ele fez em média 23,2 pontos, variando de 14 até 33. Como varia muito, uma partida só não diz nada, por isso usamos vinte."

🖱️ Apontar a linha **"Fixo UPFIRE"**.

🗣️ **DANIEL:** "Criamos também uma segunda referência: um agente que aperta sempre a mesma ação, UPFIRE. Ele faz exatamente 30 pontos, todas as vezes. Guardem esse número, porque ele volta no final."

---

## Bloco 4 · Os algoritmos e os treinos (2:40 a 4:00)

🖱️ No Índice, clicar em **"Treinamento"**. Apontar os dois itens sobre recompensa e depois **PPO** e **DQN**.

🗣️ **FRANCISCO:** "Treinamos dois algoritmos com o mesmo tipo de rede neural convolucional. O PPO joga oito partidas em paralelo e vai ajustando a política aos poucos. O DQN é o Q-Learning que vimos no FrozenLake, só que no lugar da tabela entra uma rede neural, e o estado é a imagem. Ele guarda as experiências numa memória e aprende com elas."

🖱️ Rolar até a **tabela de hiperparâmetros**. Passar o mouse pelas linhas.

🗣️ **FRANCISCO:** "Aqui estão os hiperparâmetros: passos de treino, ambientes em paralelo, taxa de aprendizado e fator de desconto de 0,99."

🖱️ Voltar um pouco e apontar os itens **"Recompensa limitada"** e **"Recompensa real ÷ 10"**.

🗣️ **DANIEL:** "Cada algoritmo foi treinado de dois jeitos, então são quatro agentes. No primeiro, a recompensa é limitada, o padrão do Atari: derrubar um pino ou fazer um strike vale a mesma coisa. No segundo, sem o clip, o agente vê quantos pinos caíram, dividido por dez."

🖱️ No Índice, clicar em **"3.1. Treino 1"**. Rolar devagar até o 3.4, apontando em cada um a frase **"modelo salvo carregado"** com os passos e o tempo.

🗣️ **DANIEL:** "Os treinos foram feitos antes e os modelos salvos, por isso aqui o notebook só carrega. Foram 400 mil passos no PPO, com 14 minutos, e no DQN, com 42 minutos. O PPO sem clip teve 1 milhão de passos, em 34 minutos, e o DQN sem clip 400 mil, em 44 minutos. Tudo em CPU."

---

## Bloco 5 · Dados do treinamento (4:00 a 5:10)

🖱️ No Índice, clicar em **"3.5. Dados do treinamento"**. Rolar até a tabelinha das primeiras linhas do log. Apontar as colunas **r**, **l** e **t**.

🗣️ **DANIEL:** "Cada partida do treino fica registrada: r é a pontuação, l é o tamanho em quadros e t é o tempo."

🖱️ Rolar até os **dois gráficos**. No da esquerda, apontar as linhas **tracejada** e **pontilhada**, depois a **azul** e a **laranja**.

🗣️ **DANIEL:** "Nos gráficos, a linha tracejada é a média do aleatório e a pontilhada é o UPFIRE fixo. À esquerda, o PPO em azul e o DQN em laranja sobem e descem em volta dessas linhas, sem uma melhora que se mantenha."

🖱️ No gráfico da direita, seguir a linha **verde** com o mouse: subir no meio e descer no final. Depois apontar a **vermelha**.

🗣️ **DANIEL:** "À direita, sem o clip, o PPO em verde sobe até uns 34 pontos, perto de 550 mil passos, e depois cai. O DQN em vermelho fica na mesma faixa dos outros. Esses gráficos mostram o treino, com a rede ainda mudando. O modelo final pode se comportar diferente, como vamos ver."

🖱️ Rolar até a **tabela de baixo**. Apontar as colunas **"Média 20% iniciais"** e **"Média 20% finais"**.

🗣️ **DANIEL:** "Esta tabela resume bem: comparando o começo e o fim do treino, o PPO foi de 24 para 25,6, e o DQN de 26 para 25,4. Ou seja, o aprendizado foi fraco."

---

## Bloco 6 · Resultados (5:10 a 6:10)

🖱️ No Índice, clicar em **"Resultados"**. Na tabela, apontar linha por linha, junto com a fala.

🗣️ **FRANCISCO:** "Agora a avaliação final, com vinte partidas por agente e a pontuação real do jogo. O aleatório fez 23,2. O UPFIRE fixo, 30. O PPO, 27,2. O DQN, 30. O PPO sem clip, 25,9. E o DQN sem clip, só 0,8."

🖱️ Rolar até o **gráfico de barras**. Apontar a barra **laranja**.

🗣️ **FRANCISCO:** "O melhor agente treinado foi o DQN com recompensa limitada, com 30 pontos, acima do aleatório."

🖱️ Apontar a barra **cinza-clara** do UPFIRE e depois os **pontinhos** da barra azul.

🗣️ **FRANCISCO:** "Mas ele empata com o UPFIRE fixo. E o PPO tem os pontos muito espalhados, com desvio de 5,4, então a diferença dele para o aleatório não é conclusiva."

---

## Bloco 7 · O que cada agente aprendeu (6:10 a 6:50)

🖱️ No Índice, clicar em **"4.2. O que cada agente..."**. Rolar até o **gráfico colorido empilhado**. Apontar a barra do **DQN** e a legenda **UPFIRE**.

🗣️ **FRANCISCO:** "Este é o resultado mais interessante. O DQN usa UPFIRE em 98 por cento das jogadas. Ele redescobriu o atalho de apertar sempre o mesmo botão."

🖱️ Apontar a barra do **DQN sem clip** (rosa) e a legenda **DOWN**.

🗣️ **FRANCISCO:** "O DQN sem clip ficou preso em DOWN, também em 98 por cento. Como DOWN não lança a bola, ele quase não pontua."

🖱️ Apontar as duas barras do **PPO**, que têm várias cores. Deixar parado uns 3 segundos.

🗣️ **FRANCISCO:** "E os dois PPO continuam usando as seis ações quase por igual, parecido com um sorteio."

---

## Bloco 8 · Animação (6:50 a 7:40)

🖱️ No Índice, clicar em **"Animação dos episódios"**. Rolar para baixo, passando pelo código, até aparecerem os **dois vídeos**. Apontar a frase impressa logo acima deles.

🗣️ **DANIEL:** "Aqui estão duas partidas. A do agente aleatório fez 27 pontos. É mais que a média de 23,2 porque escolhemos uma partida típica, perto da mediana, que é 25, para a comparação ser justa."

🖱️ Clicar no **play do vídeo da esquerda** e logo em seguida no **play do da direita**. Tirar o mouse de cima dos vídeos. Deixar tocar uns **25 segundos** enquanto fala.

🗣️ **DANIEL:** "À esquerda, o aleatório: ele se mexe e lança sem critério. À direita, o DQN, que faz 30 pontos: ele repete sempre o mesmo tipo de lançamento. Os vídeos estão em velocidade dobrada."

🖱️ Pausar os dois.

---

## Bloco 9 · Conclusões (7:40 a 8:50)

🖱️ No Índice, clicar em **"Conclusões"**. Apontar na tabela a linha do **DQN**.

> Não leiam o item 3 do texto da tela em voz alta. Falem como está abaixo.

🗣️ **FRANCISCO:** "Concluindo: o DQN com recompensa limitada foi o melhor e superou o aleatório, 30 contra 23,2. Mas só igualou a política fixa. Ele aprendeu um bom atalho, não a jogar boliche."

🖱️ Rolar até **"O que podemos afirmar"** e apontar o item sobre a recompensa limitada.

🗣️ **FRANCISCO:** "A nossa hipótese era que limitar a recompensa prendia os agentes no UPFIRE. Ela não se confirmou: sem o clip, nenhum agente passou de 30 na avaliação final."

🖱️ Apontar a parte **"Limitações"**, item por item.

🗣️ **DANIEL:** "Temos limitações. Quatrocentos mil passos é pouco para Atari, que costuma precisar de milhões. A referência humana é de uns 160 pontos, bem longe do nosso resultado. E cada treino usou uma única semente."

🖱️ Apontar **"Próximos passos possíveis"**.

🗣️ **FRANCISCO:** "Com mais tempo, treinaríamos por muito mais passos na GPU, com várias sementes, mais exploração no DQN e outros algoritmos."

🗣️ **DANIEL:** "O que a gente mais aprendeu: a média de pontos sozinha engana. É preciso olhar o que o agente realmente faz. Obrigado, professor."

🗣️ **FRANCISCO:** "Obrigado!"

🖱️ Parar a gravação.

---

## Depois de gravar

1. [ ] Assistir uma vez: duração entre **5 e 10 minutos**, as duas vozes audíveis, tela legível.
2. [ ] Subir no YouTube como **"Não listado"**, ou no Drive com **"Qualquer pessoa com o link"**.
3. [ ] Abrir o link numa **janela anônima** para conferir que funciona sem o login de vocês.
4. [ ] Entregar o **arquivo do notebook** e o **link do vídeo** até **02/12, 23h59**.

**Se passar de 10 minutos:** cortem a fala dos hiperparâmetros (Bloco 4) e a das primeiras linhas do log (Bloco 5).
