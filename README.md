# DESAFIO MUNDO TORAJO

Quiz de fãs, instalável como PWA e preparado para GitHub Pages.

## Funcionalidades
- Offline depois da primeira visita online (service worker).
- Jogadores individuais com alcunhas.
- 10, 20 ou 30 perguntas por partida.
- Dificuldade misturada ou por nível.
- Pontuação individual e classificação em tempo real.
- Perguntas baralhadas sem repetição na partida.
- Interface responsiva para iPhone e Android.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub, por exemplo `desafio-mundo-torajo`.
2. Extraia o ZIP e carregue **o conteúdo desta pasta** para a raiz do repositório (index.html deve ficar na raiz).
3. Abra Settings → Pages.
4. Em Build and deployment, escolha Deploy from a branch.
5. Selecione `main` e `/ (root)` e carregue Save.
6. Aguarde a publicação e abra o URL indicado pelo GitHub Pages.
7. No iPhone: Safari → Partilhar → Adicionar ao ecrã principal.
8. No Android: Chrome → menu → Instalar aplicação / Adicionar ao ecrã principal.
9. Abra a aplicação uma vez com Internet; depois o service worker guarda os ficheiros para uso offline.

## Personalizar imagens
A versão inicial não incorpora imagens protegidas retiradas da Internet. Para usar imagens oficiais, coloque apenas ficheiros para os quais tenha autorização em `assets/characters/`. Ver `FONTES.md`. A base está pronta para acrescentar os retratos quando os ficheiros forem fornecidos.

## Atualizar perguntas
Edite `questions.js`. Cada pergunta tem `id`, `cat`, `level`, `q`, `a` (quatro opções), `correct` (índice 0-3) e `why`.
