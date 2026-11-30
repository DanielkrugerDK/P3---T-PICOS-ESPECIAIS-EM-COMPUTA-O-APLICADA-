# Roteiro do vídeo: Bowling (Atari) com PPO e DQN
**Duração alvo:** 8 a 9 minutos (o professor pede 5 a 10).
**Quem fala:** Daniel (D) e Francisco (F), alternando por blocos.
**Na tela:** o notebook `Bowling_RL.ipynb` aberto no Colab, rolando seção por seção. Os vídeos do jogo estão em `videos/`.

> Antes de gravar: suba o `Bowling_RL.ipynb` no Colab. Ele já vem com todas as saídas, então dá para mostrar tudo sem rodar. Se quiserem mostrar o código rodando ao vivo, mude para GPU (*Ambiente de execução → Alterar tipo → GPU T4*) e suba também a pasta `modelos/` (assim ele carrega os agentes salvos em vez de treinar por ~2 horas). Se subirem só o `.ipynb`, ele treina tudo do zero.

---

## 0:00 – 0:45 · Abertura (D)
- "Somos Daniel Kruger e Francisco Faria. Escolhemos o **Bowling do Atari 2600**."
- O objetivo do agente: jogar uma partida de 10 frames e derrubar o máximo de pinos. Ele só vê a tela e a pontuação; ninguém ensina como jogar.
- Plano do vídeo: ambiente, agente aleatório, dois algoritmos treinados (PPO e DQN), resultados, e o que aprendemos.

## 0:45 – 2:00 · 1. O ambiente (F) — *seção 1 do notebook*
- Estado: a imagem do jogo, reduzida para 84×84 em cinza, com 4 quadros empilhados (para o agente perceber movimento).
- 6 ações: NOOP, FIRE, UP, DOWN, UPFIRE, DOWNFIRE. Mover a bola para cima/baixo e lançar.
- Recompensa: pinos derrubados. Uma partida perfeita dá 300.
- Mostrar a figura com a tela original e os 4 quadros 84×84.
- Detalhe técnico: *sticky actions* (25% de chance de repetir a ação anterior) deixam o jogo menos previsível.

## 2:00 – 3:00 · 2. Agente aleatório (D) — *seção 2*
- Agente aleatório: **23,2 pontos** em média (20 partidas; vai de 14 a 33).
- Por que 20 partidas: uma partida sozinha é muito ruidosa.
- Referência extra que criamos: uma **política fixa que só faz `UPFIRE`**: **30 pontos, sempre**. Guardem esse número, ele volta no final.

## 3:00 – 5:00 · 3. Treinamento (F e D) — *seção 3*
- (F) Dois algoritmos, mesma rede neural convolucional:
  - **PPO**: aprende com 8 jogos em paralelo, mudando a política aos poucos.
  - **DQN**: é o Q-Learning que vimos no FrozenLake, mas com uma rede neural no lugar da tabela e a imagem como estado.
- (D) Treinamos **quatro agentes**: PPO e DQN, cada um de dois jeitos:
  - **recompensa limitada a ±1** (padrão do Atari: 1 pino e um strike valem o mesmo);
  - **recompensa real ÷ 10** (o algoritmo enxerga quantos pinos caíram).
  - Passos: 400 mil para PPO e DQN; 1 milhão para o PPO sem clip. Tempos em CPU: 14, 42, 34 e 44 minutos.
- Mostrar a **tabela de hiperparâmetros** e o **gráfico das curvas de aprendizado** (seção 3.5): dois painéis, limitado e real.
  - As curvas ficam o tempo todo entre ~20 e ~34 (média móvel), quase coladas na linha do aleatório e do `UPFIRE`. Dá para ver que o aprendizado é fraco.
  - O PPO sem clip (verde) sobe até ~30 perto de 750 mil passos e depois cai.

## 5:00 – 6:45 · 4. Resultados (F) — *seção 4*
- Mostrar a tabela e o gráfico de barras (pontuação real, 20 partidas, mesma semente):

| Agente | Pontos |
|---|---|
| Aleatório | 23,2 |
| Fixo `UPFIRE` | 30,0 |
| PPO | 27,2 ± 5,4 |
| **DQN** | **30,0 ± 0,0** |
| PPO sem clip | 25,9 ± 5,3 |
| DQN sem clip | 0,8 ± 1,6 |

- **Melhor agente: o DQN com recompensa limitada, 30 pontos.** É bem melhor que o aleatório.
- Mas: **seção 4.2**, o gráfico de ações. O DQN usa `UPFIRE` em ~98% das jogadas. Ele **redescobriu a política constante**: o resultado é igual ao da política fixa, não melhor.
- PPO: ficou perto do aleatório; entre duas avaliações idênticas (só mudando a sorte) deu 24,8 e 27,2. Não dá para dizer que aprendeu.
- DQN sem clip: colapsou em `DOWN` (~98%), quase não pontua.

## 6:45 – 7:45 · 5. Animação (D) — *seção 5*
- Tocar os dois vídeos lado a lado (ou `videos/bowling_aleatorio.mp4` e `videos/bowling_dqn.mp4`).
- Aleatório (uma partida típica, 27 pontos): a bola vai para qualquer lado. DQN (30 pontos): repete sempre o mesmo lançamento.
- Dizer que o aleatório foi escolhido perto da mediana de propósito, para a comparação ser justa (uma partida isolada varia de 14 a 33).

## 7:45 – 9:00 · 6. Conclusões (F e D) — *seção 6*
- (F) Nossa hipótese era que limitar a recompensa prendia o agente em `UPFIRE`. **Não se confirmou**: sem o clip nenhum agente passou de 30.
- (D) Por que o resultado ficou fraco: 400 mil passos é pouco para Atari (os benchmarks usam milhões), cada treino usou uma única semente, e as diferenças do PPO para o aleatório estão dentro do ruído.
- (F) O que faríamos com mais tempo: muito mais passos na GPU do Colab, várias sementes, mais exploração no DQN e outros algoritmos.
- (D) Fechamento: "o melhor agente superou o aleatório, mas só igualou um atalho trivial. Aprendemos que a média de pontos sozinha engana, e que olhar o que o agente realmente faz é essencial."

---

### Dicas de gravação
- Deixe a seção 4.2 (gráfico das ações) na tela por alguns segundos: é o resultado mais interessante.
- Falem os números exatamente como estão no notebook (a avaliação usa sementes fixas, então eles são reproduzíveis com os mesmos modelos).
- Se rodarem de novo no Colab com GPU, os números podem mudar um pouco, e as falas devem seguir a tabela que aparecer.
