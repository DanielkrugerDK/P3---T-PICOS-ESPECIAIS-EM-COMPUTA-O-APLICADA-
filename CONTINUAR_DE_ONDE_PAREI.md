# Continuar de onde paramos

**Situação:** o notebook, o treino e o roteiro do vídeo estão prontos. O que falta é subir no Colab, gravar o vídeo e entregar. O Daniel vai **baixar o repositório no PC dele e continuar localmente** (a sessão na nuvem onde isso foi feito não consegue abrir o Chrome/Colab dele).

- **Repositório:** `DanielkrugerDK/P3---T-PICOS-ESPECIAIS-EM-COMPUTA-O-APLICADA-`
- **Branch com tudo:** `claude/dreamy-meitner-icakci`
- **Prazo da atividade:** entrega até **02/12/2026, 23h59** (notebook + link do vídeo).
- **Dupla:** Daniel Kruger e Francisco Faria. **Jogo:** Bowling (Atari), via ALE.

## O que já está feito
| Item da atividade | Onde está | Estado |
|---|---|---|
| 1. Carregar o ambiente | `Bowling_RL.ipynb`, seção 1 | pronto |
| 2. Agente aleatório | seção 2 | pronto (23,2 pontos em média) |
| 3. Treinamento (≥ 2, mostrando os dados) | seção 3 | pronto: 4 treinos (PPO e DQN, com recompensa limitada e sem clip), com tabela e curvas |
| 4. Resultados (aleatório e melhor) | seção 4 | pronto |
| 5. Animação (aleatório e melhor) | seção 5 e `videos/` | pronto |
| Conclusões | seção 6 | pronto |
| 6. Vídeo de 5 a 10 min | `roteiro_video.md` | **roteiro pronto, vídeo ainda não gravado** |

## Resultado em uma frase
O melhor agente (DQN, recompensa limitada) fez **30,0 pontos contra 23,2 do aleatório**, mas isso é igual a uma política fixa que só faz `UPFIRE` (30,0). O PPO ficou perto do aleatório. Os treinos foram curtos (400 mil passos, 1 milhão no PPO sem clip) e com uma semente só. Os números completos estão na seção 4 e na seção 6 do notebook.

## O que falta fazer
1. [ ] Baixar o repositório no PC e conferir que os arquivos abrem (abaixo).
2. [ ] Subir o `Bowling_RL.ipynb` no Colab (abaixo).
3. [ ] Gravar o vídeo de 5 a 10 min seguindo o `roteiro_video.md`, com os dois falando.
4. [ ] Entregar na atividade da Unidade 3: o arquivo do notebook e o link do vídeo.

## 1. Baixar o repositório no PC
```bash
git clone https://github.com/DanielkrugerDK/P3---T-PICOS-ESPECIAIS-EM-COMPUTA-O-APLICADA-.git
cd P3---T-PICOS-ESPECIAIS-EM-COMPUTA-O-APLICADA-
git checkout claude/dreamy-meitner-icakci
```

Sem Git, dá para baixar o ZIP da branch pelo site do GitHub (botão *Code → Download ZIP*, com a branch `claude/dreamy-meitner-icakci` selecionada).

Conteúdo:
- `Bowling_RL.ipynb`: o notebook já executado, com todas as saídas.
- `roteiro_video.md`: o roteiro do vídeo.
- `modelos/`: os agentes treinados (4 curtos + `ppo_longo`, ~113 MB no total).
- `logs/`: pontuação de cada partida de treino.
- `videos/`: `bowling_aleatorio.mp4` e `bowling_dqn.mp4`.

## 2. Subir no Colab
1. Abrir colab.research.google.com, logado na conta do Google.
2. *Arquivo → Fazer upload de notebook* e escolher `Bowling_RL.ipynb`.
3. Opcional: *Ambiente de execução → Alterar tipo de ambiente de execução → GPU (T4)*.
4. **Só mostrar o resultado no vídeo:** não precisa rodar nada, as saídas já estão no notebook.
5. **Rodar ao vivo:** suba também as pastas `modelos/` e `logs/` pelo painel de arquivos do Colab (ícone de pasta, à esquerda), mantendo esses nomes. Depois *Ambiente de execução → Executar tudo*. Com os modelos, ele só carrega e avalia (alguns minutos). **Sem eles, ele treina tudo do zero (~2 h em CPU).**
6. Se a primeira célula (`%pip install`) pedir para reiniciar o ambiente, reinicie e execute de novo desde o início.

> Só testei o notebook no container da nuvem (CPU, Python 3.13). No Colab ele ainda não foi executado, então pode aparecer algum detalhe de versão. As versões estão fixadas na primeira célula (`stable-baselines3==2.9.2`, `gymnasium==1.4.0`, `ale-py==0.12.1`). Numa GPU os números da avaliação podem variar um pouco; no vídeo, falem os que aparecerem na tela.

## 3. (Opcional) Rodar localmente no PC
Precisa de Python 3.10 ou mais novo.
```bash
python -m venv .venv
source .venv/bin/activate   # no Windows: .venv\Scripts\activate
pip install "stable-baselines3==2.9.2" "gymnasium==1.4.0" "ale-py==0.12.1" torch opencv-python-headless imageio imageio-ffmpeg pandas matplotlib jupyterlab
jupyter lab Bowling_RL.ipynb
```
Com `modelos/` ao lado do notebook, ele carrega os agentes salvos. Para treinar de novo, defina `RETREINAR=1` antes de abrir o Jupyter (ou troque o valor na célula de bibliotecas).

## 4. Pedir ao Claude Code local para subir no Colab
Se abrirem o **Claude Code no PC** dentro da pasta do repositório, com a extensão **Claude in Chrome** ativada e já logados no Colab, dá para colar isto:

```text
Leia CONTINUAR_DE_ONDE_PAREI.md. Abra o Colab no Chrome (já estou logado), faça o upload do Bowling_RL.ipynb, selecione GPU T4 e suba as pastas modelos/ e logs/. Não rode o treino do zero. Me avise quando o notebook estiver aberto e pare antes de executar tudo.
```

Esse trecho é só uma sugestão de pedido. Quem opera o Chrome é o Claude Code local, não a sessão da nuvem.

## 5. Se quiserem melhorar o agente antes do prazo
Hoje o melhor agente só empata com o atalho `UPFIRE`. Se sobrar tempo, o caminho mais simples é treinar por **muito mais passos** na GPU do Colab (aumentar `PASSOS` na célula de bibliotecas e `RETREINAR=True`). Não há garantia de passar de 30 pontos: se não passar, o resultado continua valendo e o notebook já explica o porquê.

## Como o notebook foi gerado (referência)
Foi construído por um script e executado de ponta a ponta com `jupyter nbconvert --execute`. Os 4 treinos levaram 14, 42, 34 e 44 minutos em CPU. Os modelos e logs foram salvos em `modelos/` e `logs/`, e as avaliações usam sementes fixas para o resultado ser reproduzível.
