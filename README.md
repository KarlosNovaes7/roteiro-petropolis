# Petrópolis · Sábado 12/12

Site estático de uma página com o roteiro de um bate-volta em Petrópolis (11h às 20h): paradas, horários, endereços, links e os restaurantes de almoço e jantar.

## Como ver

Abra o `index.html` no navegador. Não precisa de build nem de servidor.

## Site no ar

Publicado com GitHub Pages a partir da branch `main`, pasta raiz:
https://karlosnovaes7.github.io/roteiro-petropolis/

Qualquer mudança enviada para a `main` atualiza o site em um ou dois minutos.

## Fotos dos restaurantes

- **Restaurante do Ton**: foto do salão publicada no site do próprio restaurante.
- **Casa D'Angelo**: post do próprio @casa.dangelo de 9 nov 2026, incorporado com o embed oficial do Instagram.
- **Cantina Giulietta**: post da própria @cantinagiulietta de 2 dez 2026, incorporado do mesmo jeito.

Cada foto tem o crédito e o link do post logo abaixo. Se o Instagram não carregar o post, aparece um cartão com link para ele.

Para trocar por outro post, troque o conteúdo da `<div class="photo">` do restaurante por:

```html
<blockquote class="instagram-media" data-instgrm-permalink="LINK_DO_POST" data-instgrm-version="14"></blockquote>
```

O script oficial do Instagram é carregado automaticamente quando existe algum post incorporado.
