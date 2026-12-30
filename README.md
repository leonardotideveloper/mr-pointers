# mr-pointers

`pointers.json` baixado pelo macro MR a cada login.

URL usada pelo app:
https://raw.githubusercontent.com/leonardotideveloper/mr-pointers/main/pointers.json

- Valores sao RVAs relativos a `mumad.exe` (hex em string).
- `constants`: offsets fixos (player, ficha, hook de macro).
- `chains`: cadeias da pagina Ponteiros (`[mumad.exe+offset] + offsets`).
- Ao atualizar o jogo: edite, aumente `game_build`/`updated_at` e faca push.
  O app valida o arquivo; se o download falhar usa o ultimo cache valido.
