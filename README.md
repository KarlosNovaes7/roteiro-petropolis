# Petrópolis · Sábado 12/12

Site estático de uma página com o roteiro de um bate-volta em Petrópolis (11h às 20h): paradas, horários, endereços, links e os restaurantes de almoço e jantar.

## Como ver

Abra o `index.html` no navegador. Não precisa de build nem de servidor.

## Site no ar

Publicado com GitHub Pages a partir da branch `main`, pasta raiz:
https://karlosnovaes7.github.io/roteiro-petropolis/

Qualquer mudança enviada para a `main` atualiza o site em um ou dois minutos.

## Fotos dos restaurantes

- **Imperatriz Leopoldina**: foto do salão publicada no site do Hotel Solar do Império, guardada em `fotos/imperatriz-salao.jpg` (o site do hotel não deixa usar a imagem direto de lá).
- **Casa D'Angelo**: post do próprio @casa.dangelo de 9 nov 2026, incorporado com o embed oficial do Instagram.
- **Cantina Giulietta**: post da própria @cantinagiulietta de 2 dez 2026, incorporado do mesmo jeito.

Cada foto tem o crédito e o link do post logo abaixo. Se o Instagram não carregar o post, aparece um cartão com link para ele.

Para trocar por outro post, troque o conteúdo da `<div class="photo">` do restaurante por:

```html
<blockquote class="instagram-media" data-instgrm-permalink="LINK_DO_POST" data-instgrm-version="14"></blockquote>
```

O script oficial do Instagram é carregado automaticamente quando existe algum post incorporado.

## Trajetos entre as paradas

Entre cada parada do roteiro há um bloco com a distância e o tempo a pé e de carro, a sugestão de como ir e um botão "Ver no mapa", que abre o trajeto a pé no Google Maps (no Android, abre direto no app).

Os números vieram do Google Maps, consultado em 11/12/2026. Todos os trechos são planos e curtos, então quase tudo é melhor a pé.

## Cardápios

Cada restaurante tem um espaço "Cardápio". Para colocar fotos, envie as imagens (`.jpg`, `.jpeg`, `.png` ou `.webp`) para `cardapios/imperatriz/`, `cardapios/dangelo/` ou `cardapios/giulietta/` pelo **Add file › Upload files** do GitHub. Elas aparecem sozinhas no site em cerca de 1 minuto, em ordem alfabética do nome (use `01.jpg`, `02.jpg`... para escolher a ordem). Não apague o `.gitkeep` de cada pasta.

No celular, tocar numa foto abre ela em tela cheia, com zoom. O Imperatriz Leopoldina também tem um link para a página de gastronomia do hotel.

## Onde comer (segunda aba)

A aba **Onde comer** lista 16 restaurantes do centro em três faixas de preço:

- **$ Barato** (até uns R$ 40 por pessoa): self-services por quilo e de preço fixo com duas carnes, quase todos na Rua do Imperador.
- **$$ Intermediário** (R$ 40 a R$ 100): Tradição Imperial, Soberano Grill, Casa Pellegrini, Casa D'Angelo e Massas Luigi.
- **$$$ Caro** (a partir de R$ 100): Restaurante do Ton, Churrascaria Majórica, Imperatriz Leopoldina e Cantina Giulietta.

Cada cartão mostra preço, nota no Google, horário de sábado, Instagram (quando confirmado), cardápio, tempo a pé e de carro saindo da Catedral São Pedro de Alcântara e se vale ir a pé. Os botões no topo filtram por faixa.

Preços e horários vêm do Google e de avaliações, conferidos em 11/12/2026. Os que vêm de avaliações são aproximados. Para mudar a lista, edite `comer.py` no gerador.

## Check das paradas (modo jogo)

- Cada parada do roteiro tem um botão **Estive aqui**. Ao tocar, aparece a tela **Atração confirmada!** com confete, **+100 XP** e a barra de progresso.
- O cartão verde do topo mostra o nível (de *Turista* até *Lenda de Petrópolis*), o XP e as conquistas: 👑 Manhã imperial, 🍝 Bom de garfo, 🎄 Espírito natalino e 🏆 Passeio completo.
- Ao confirmar as 11 paradas, aparece a comemoração de **Passeio completo**.
- Para desfazer um check, toque nele de novo. O botão **Recomeçar** apaga tudo.
- Os checks ficam salvos **no próprio celular** (funcionam sem internet e continuam lá ao abrir o site de novo). Cada celular tem os seus.

## Distâncias a partir da Catedral

Cada parada do roteiro tem uma linha "Da Catedral" com o tempo a pé e de carro saindo da Catedral São Pedro de Alcântara (Google Maps, 12/12/2026). Os trajetos entre uma parada e a seguinte continuam mostrando o caminho do passeio. Na aba Onde comer, os tempos também saem da Catedral.

## Modo claro e escuro

No topo há um botão que alterna entre **Auto** (segue o tema do celular), **Claro** e **Escuro**. A escolha fica salva no aparelho.

## Visual e celular

O visual segue o estilo dos apps do iPhone e é pensado primeiro para o celular (funciona igual no Android):

- título grande, barra de cima com efeito de vidro fosco e barra de atalhos embaixo (Roteiro, Agora, Restaurantes);
- cartões arredondados, modo escuro automático e botões grandes para o dedo;
- no dia do passeio (12/12, horário de Brasília), a parada do momento ganha o selo "Agora" e a próxima, "A seguir". O atalho "Agora" leva direto até ela.

Para mudar textos, basta editar o `index.html`.
