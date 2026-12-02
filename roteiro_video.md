# Roteiro do vídeo (versão curta, ~5 min e meio)

**Quem mexe no mouse:** só o **Daniel**. 🖱️ = o que fazer na tela · 🗣️ = o que falar (pode trocar palavras, **não troque os números**).

## Antes de gravar
1. [ ] Abrir **este** notebook: https://colab.research.google.com/drive/10ttTwEy8CTdgGCWZ4RpoVvTXFxjNh4RP (tem **"(FINAL)"** no nome). O sem "(FINAL)" é o antigo.
2. [ ] Abrir o **Índice** na barra da esquerda (ícone de listinha). Pular de parte em parte por ele.
3. [ ] **Não** clicar em "Executar tudo" nem em "Conectar": as saídas já estão salvas.
4. [ ] Zoom do navegador em 110–125% (`Ctrl` `+`). Notificações desligadas.
5. [ ] Assistir uma vez o vídeo do PPO longo (seção 5) para saber o que aparece nele.

---

## 1 · Abertura e ambiente (0:00 a 0:50)

🖱️ Topo do notebook. Apontar a tabela **Estado / Ação / Recompensa / Fim**.

🗣️ **DANIEL:** "Olá, professor. Eu sou o Daniel Kruger."
🗣️ **FRANCISCO:** "E eu sou o Francisco Faria."

🗣️ **DANIEL:** "Escolhemos o Bowling, do Atari. O agente vê só a imagem do jogo, tem seis ações, entre mexer o jogador e lançar a bola, e a recompensa é o número de pinos derrubados. A partida acaba depois de dez frames."

---

## 2 · Agente aleatório (0:50 a 1:20)

🖱️ Índice → **"Agente aleatório"**. Apontar as linhas **Aleatório** e **Fixo UPFIRE** da tabela.

🗣️ **FRANCISCO:** "Primeiro medimos duas referências em vinte partidas. Um agente aleatório faz 23,2 pontos em média. E um agente que aperta sempre o mesmo botão, UPFIRE, faz 30 pontos em todas as partidas. Um agente treinado precisa passar desses números."

---

## 3 · Os treinos (1:20 a 2:20)

🖱️ Índice → **"Treinamento"**. Rolar até a **tabela de hiperparâmetros**.

🗣️ **DANIEL:** "Usamos dois algoritmos: o PPO, que joga várias partidas em paralelo e ajusta a política aos poucos, e o DQN, que é o Q-Learning com uma rede neural no lugar da tabela. Primeiro fizemos quatro treinos curtos, de 400 mil a 1 milhão de passos, em CPU, com e sem limitar a recompensa."

🖱️ Apontar a **coluna "PPO longo"** da tabela.

🗣️ **DANIEL:** "Como os curtos não deram bom resultado, fizemos um quinto treino: um PPO longo, na GPU do Colab, com 6 milhões de passos, cerca de uma hora de treino."

🖱️ Índice → **"3.6. Dados do treinamento"**. Rolar até os **três gráficos**. Seguir a linha **roxa** do gráfico da direita.

🗣️ **DANIEL:** "Nas curvas de treino dá para ver a diferença. Os curtos, à esquerda e no meio, ficam em volta do aleatório. O PPO longo, em roxo, começa a subir perto de 1,5 milhão de passos e estabiliza em torno de 67 pontos."

---

## 4 · Resultados (2:20 a 3:30)

🖱️ Índice → **"Resultados"**. Rolar até o **gráfico de barras**. Apontar a barra **roxa**.

🗣️ **FRANCISCO:** "Na avaliação final, com vinte partidas por agente, o PPO longo fez 68,6 pontos em média. É três vezes o aleatório e mais que o dobro do UPFIRE. A pior partida dele fez 59."

🖱️ Apontar a barra **laranja** (DQN) e a **cinza-clara** (UPFIRE).

🗣️ **FRANCISCO:** "Já os curtos não aprenderam a jogar. O melhor deles, o DQN, fez 30, igual ao UPFIRE."

🖱️ Índice → **"4.2. O que cada agente..."**. Apontar a barra do **DQN** e depois a do **PPO longo**.

🗣️ **FRANCISCO:** "E esse gráfico mostra por quê: o DQN aperta UPFIRE em 98 por cento das jogadas. Ele achou um atalho. O PPO longo usa as seis ações. O que ele aprendeu foi quando usar cada uma."

---

## 5 · Animação (3:30 a 4:20)

🖱️ Índice → **"Animação dos episódios"**. Rolar até os **dois vídeos**. Dar play nos dois e tirar o mouse de cima. Deixar tocar uns 20 segundos.

🗣️ **DANIEL:** "Aqui duas partidas, em velocidade dobrada. À esquerda o aleatório, que fez 27. À direita o PPO longo, que fez 75."

> Se vocês notarem algo no vídeo da direita, comentem só o que virem de verdade. Se não, fiquem só no placar.

🖱️ Pausar os dois.

---

## 6 · Conclusões (4:20 a 5:30)

🖱️ Índice → **"Conclusões"**. Apontar a linha em negrito do **PPO longo** e depois **"Limitações"**.

🗣️ **FRANCISCO:** "Concluindo: com treino curto, nenhum agente aprendeu a jogar de verdade. O DQN só achou um atalho. O PPO longo foi o único que aprendeu, com 68,6 pontos."

🗣️ **DANIEL:** "Mas não dá para dizer o que fez a diferença. No treino longo mudamos várias coisas ao mesmo tempo: mais passos, recompensa sem limite, mais partidas em paralelo e outros parâmetros. Também usamos uma semente só, e um humano faz uns 160 pontos, então ainda há muito espaço para melhorar."

🗣️ **FRANCISCO:** "O que mais aprendemos foi que a média de pontos sozinha engana: é preciso olhar o que o agente realmente faz. Obrigado, professor."

🗣️ **DANIEL:** "Obrigado!"

---

## Depois de gravar
1. [ ] Conferir: entre 5 e 10 minutos, as duas vozes audíveis, tela legível.
2. [ ] Subir no YouTube como **"Não listado"** (ou Drive com "Qualquer pessoa com o link") e testar o link numa janela anônima.
3. [ ] No SIGAA: anexar `entrega/P3 - Daniel Kruger e Francisco Faria.ipynb` e colar o link do vídeo até **02/12, 23h59**.
