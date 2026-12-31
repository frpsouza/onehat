# Arte do modo VEC

O jogo tem dois modos de gráficos, trocados pela chave PIX/VEC na tela de abertura:

- **PIX**: a pixel art escrita no `index.html`.
- **VEC**: os arquivos SVG desta pasta.

O jogo carrega cada SVG pelo nome. Basta gravar o arquivo aqui, sem mexer no `index.html`. O que ainda não existir aparece em pixels.

## Regras

- Um SVG por desenho, com o nome e o `viewBox` exatos da tabela, e `width` e `height` iguais aos do `viewBox`.
- Fundo transparente, até 15 KB, sem texto em fonte, imagens embutidas, scripts, filtros ou links externos.
- Personagens centralizados, com os pés na borda de baixo.
- Os bonecos vêm sem chapéu. A borda de baixo do chapéu fica na altura "chapéu y".
- Desenhos originais, sem personagens ou marcas existentes.
- Envie por um branch com pull request. O `main` publica o site.

## Arquivos

| Arquivo | viewBox | Observação |
|---|---|---|
| `boneco-00-neve.svg` | 0 0 160 160 | chapéu y = 10 |
| `boneco-01-presente.svg` | 0 0 160 140 | chapéu y = 10 |
| `boneco-02-coelho.svg` | 0 0 160 170 | chapéu y = 0 |
| `boneco-03-monstro.svg` | 0 0 160 160 | chapéu y = 10 |
| `boneco-04-estrela.svg` | 0 0 160 160 | chapéu y = 30 |
| `boneco-05-arvore.svg` | 0 0 160 160 | chapéu y = 30 |
| `boneco-06-pinguim.svg` | 0 0 160 160 | chapéu y = 10 |
| `boneco-07-gnomo.svg` | 0 0 160 170 | chapéu y = 10 |
| `boneco-08-rena.svg` | 0 0 160 180 | chapéu y = 50 |
| `boneco-09-biscoito.svg` | 0 0 160 160 | chapéu y = 10 |
| `boneco-10-gato.svg` | 0 0 160 160 | chapéu y = 30 |
| `chapeu-vermelho.svg` | 0 0 100 80 | |
| `chapeu-azul.svg` | 0 0 100 80 | |
| `chapeu-verde.svg` | 0 0 100 80 | |
| `chapeu-rosa.svg` | 0 0 100 80 | |
| `elfo.svg` | 0 0 160 200 | sem braços: o jogo desenha |
| `noel-bravo.svg` | 0 0 280 320 | da cintura para cima, sem braços |
| `noel-feliz.svg` | 0 0 280 320 | mesma pose do bravo, sem braços |
| `noel-andando-1.svg` | 0 0 120 180 | de lado, virado para a direita |
| `noel-andando-2.svg` | 0 0 120 180 | segundo passo |
| `saco-fundo.svg` | 0 0 220 40 | parte de trás da boca aberta |
| `saco-frente.svg` | 0 0 220 150 | frente do saco aberto |
| `saco-fechado.svg` | 0 0 220 190 | sem laço: o jogo desenha |
| `saco-mini.svg` | 0 0 110 110 | fechado e amarrado |
| `treno.svg` | 0 0 340 140 | vazio, virado para a direita |
| `rena-voando-1.svg` | 0 0 200 180 | de perfil, virada para a direita |
| `rena-voando-2.svg` | 0 0 200 180 | outra posição das pernas |
| `lata-oleo.svg` | 0 0 130 240 | rótulo "WB 40" em path, sem imitar marca real |
| `floco-gelo.svg` | 0 0 110 110 | |
| `mao.svg` | 0 0 100 110 | ponta do dedo no alto, à esquerda |
| `enfeite-estrela.svg` | 0 0 70 70 | |
| `enfeite-bengala.svg` | 0 0 70 70 | |
| `enfeite-floco.svg` | 0 0 70 70 | |
| `enfeite-sino.svg` | 0 0 70 70 | |
| `enfeite-bola.svg` | 0 0 70 70 | |
| `enfeite-presente.svg` | 0 0 70 70 | |
| `enfeite-azevinho.svg` | 0 0 70 70 | |
