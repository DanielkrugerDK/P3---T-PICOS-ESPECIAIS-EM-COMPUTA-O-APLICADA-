# P3 – Aprendizado por Reforço no Atari Bowling

Atividade da Unidade 3. Dupla: Daniel Kruger e Francisco Faria.

- `Bowling_RL.ipynb`: notebook completo (já executado, com as saídas). Seções: ambiente, agente aleatório, treinamento (PPO e DQN, com recompensa limitada e sem clip, mais um PPO longo de 6 M de passos em GPU), resultados, animação e conclusões.
- `treino_longo.ipynb`: notebook auxiliar que treinou o PPO longo no Colab (GPU T4).
- `roteiro_video.md`: roteiro do vídeo de 5 a 10 minutos.
- `modelos/`: os 5 agentes treinados, incluindo o `ppo_longo` (carregados automaticamente pelo notebook se existirem).
- `logs/`: pontuação real de cada partida de treino (usada nas curvas).
- `videos/`: animações do agente aleatório e do melhor agente (PPO longo).

## Rodar no Colab
1. Suba `Bowling_RL.ipynb` em colab.research.google.com. Opcional: *Ambiente de execução → Alterar tipo → GPU (T4)*.
2. Para carregar os agentes já treinados em vez de treinar de novo (~2 h em CPU), crie as pastas `modelos/` e `logs/` no Colab e suba o conteúdo delas. Sem elas, o notebook treina tudo do zero.
3. `Ambiente de execução → Executar tudo`. Se a instalação pedir para reiniciar, reinicie e execute de novo.

Parâmetros ajustáveis na célula de bibliotecas do notebook: `PASSOS`, `PASSOS_PPO_LONGO` (passos do PPO sem clip, 1 M por padrão), `EP_AVALIACAO` e `RETREINAR` (valores padrão dentro de `os.environ.get(...)`; no Colab basta trocar o número).
