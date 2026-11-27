# Prompts para o ChatGPT: camadas do hambúrguer (Cachinhos Dourados)

Imagens provisórias para os 9 quadros do hero de `Cachinhos Dourados.dc.html`.
Mais pra frente elas podem ser trocadas por uma animação de verdade.

## Como fazer no ChatGPT

1. Abra **uma conversa nova** e faça **tudo nela, até o fim**. Ela lembra das imagens
   anteriores e é isso que deixa as camadas iguais entre si.
2. Anexe o quadro `uploads/referencia/1-aberto.jpg` e mande a **Mensagem 1**.
3. Se o burger ficar bom, mande as mensagens 2 a 10, **uma por vez**, esperando cada
   imagem ficar pronta.
4. Baixe cada imagem e salve com o nome indicado na mensagem.
5. Se uma camada sair diferente (outro ângulo, outro tamanho, com fundo), responda:
   *"Refaça igual à camada do burger da primeira imagem, mesmo ângulo e tamanho, fundo transparente."*

> O ChatGPT só gera em formato quadrado, horizontal (3:2) ou vertical (2:3). As camadas
> vão sair em 3:2 com sobra em volta, e eu recorto antes de colocar no site.

---

## Mensagem 1: o burger inteiro aberto (base de tudo)

```
Anexei um quadro de um vídeo de referência. Quero uma imagem nesse mesmo estilo, mas de um hambúrguer original (sem nenhum texto, logo ou interface do site da referência).

Crie a foto de um hambúrguer gourmet duplo "explodido": 9 camadas flutuando separadas, uma em cima da outra, com o mesmo espaço entre elas, todas retas, niveladas e alinhadas no mesmo eixo vertical, como se o hambúrguer tivesse sido fatiado na horizontal e separado.

De cima para baixo:
1. pão brioche de cima, cúpula lisa, dourado e tostado com brilho
2. camada fina de molho cremoso rosado-alaranjado
3. rodelas de picles
4. anéis finos de cebola branca
5. tiras de bacon crocante ondulado
6. carne smash com bordas crocantes e uma fatia de cheddar derretendo
7. outra carne smash idêntica, com cheddar derretendo
8. folha de alface crespa verde
9. pão brioche de baixo, lado cortado e tostado virado para cima

Todas as camadas com o mesmo diâmetro do pão. Câmera de frente, quase na altura dos olhos, só uns 10° acima: dá para ver a lateral de cada ingrediente e só uma faixa fina da parte de cima. Nada inclinado, nada visto de cima.

Estilo: foto publicitária de fast-food premium, ultra-realista, luz quente e suave vindo de cima, contorno dourado sutil, brilho apetitoso, cores saturadas, tudo em foco.

Fundo preto liso, sem sombra, sem prato, sem mesa, sem texto. Formato vertical 2:3.
```

---

## Mensagens 2 a 10: uma camada por vez

Antes da Mensagem 2 aparece uma explicação que só precisa ir **uma vez**. Depois,
mande cada mensagem como está.

### Mensagem 2: pão de cima → salvar como `bun-top.png`

```
Agora vou precisar de cada camada desse hambúrguer em uma imagem separada, para montar uma animação num site: as camadas começam separadas e, conforme a pessoa rola a página, vão se juntando até formar o hambúrguer fechado. Por isso cada camada precisa ser exatamente igual à da imagem anterior: mesmo ângulo de câmera, mesma luz, mesmo diâmetro, reta e centralizada, para encaixar perfeitamente nas outras.

Regras para todas as camadas daqui pra frente:
- só o ingrediente pedido, nenhum outro
- fundo transparente (PNG), sem sombra
- centralizado, ocupando a maior parte da largura, sem cortar as bordas
- formato horizontal 3:2

Camada 1 de 9: o pão brioche de cima, cúpula lisa, dourado e tostado com brilho.
```

### Mensagem 3: molho → `sauce.png`

```
Camada 2 de 9: a camada fina de molho cremoso rosado-alaranjado, vista de lado como um disco fino, com algumas gotas escorrendo. Mesmas regras.
```

### Mensagem 4: picles → `pickles.png`

```
Camada 3 de 9: as rodelas de picles, arrumadas numa camada redonda e plana. Mesmas regras.
```

### Mensagem 5: cebola → `onion.png`

```
Camada 4 de 9: os anéis finos de cebola branca, arrumados numa camada redonda e plana. Mesmas regras.
```

### Mensagem 6: bacon → `bacon.png`

```
Camada 5 de 9: as tiras de bacon crocante ondulado, arrumadas numa camada redonda e plana. Mesmas regras.
```

### Mensagem 7: carne + cheddar → `patty-1.png`

```
Camada 6 de 9: a carne smash com bordas crocantes e a fatia de cheddar derretendo e escorrendo pelas bordas. Mesmas regras.
```

### Mensagem 8: carne + cheddar (2) → `patty-2.png`

```
Camada 7 de 9: a segunda carne smash com cheddar, igual à anterior, só com o queijo escorrendo de um jeito um pouco diferente. Mesmas regras.
```

> Se quiser economizar uma geração, pule esta e use a mesma imagem da camada 6.

### Mensagem 9: alface → `lettuce.png`

```
Camada 8 de 9: a folha de alface crespa verde, reta e redonda, com as bordas onduladas. Mesmas regras.
```

### Mensagem 10: pão de baixo → `bun-bottom.png`

```
Camada 9 de 9: o pão brioche de baixo, com o lado cortado e tostado virado para cima. Mesmas regras.
```

---

## Checklist antes de me mandar

- [ ] Todas no mesmo ângulo (de frente, quase na altura dos olhos) e com a mesma luz
- [ ] Mesmo diâmetro: compare o pão de cima com a carne
- [ ] Fundo transparente (se vier com fundo, me manda assim mesmo que eu removo)
- [ ] Nada cortado nas bordas

## Depois

Salve os 9 PNGs em `assets/camadas/` com os nomes acima e me avise.
Eu recorto, ajusto o tamanho e coloco cada um no seu quadro do site.
