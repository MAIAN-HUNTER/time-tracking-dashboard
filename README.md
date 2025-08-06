## Resumo JS
I Dados
com o que vou trabalhar/ usar no codigo

II Declaração de Variaveis
oq elas fazem, oq selecionam ou oq ajustam/configuram

III Function
oq a funçâo fará, geralmente será definida assim q a variavel é criada, muitas vezes será necessario chama-lá ao lado da variavel com ()


## Grid : problemas no cursor: pointer
estava tendo problema de indicação do cursor do mouse nas 2 primeiras colunas e nas options em media queries, n indicava q estas eram clicaveis. RESOLUÇÃO: removendo o minmax do grid-templete-columns e grid-template-rows de
```css
body{
    display: grid;
    grid-template-columns: repeat(4, minmax(100px, 250px));
    grid-template-rows: repeat(2, minmax(100px, 250px));
}
```
 para
```css
body{
    display: grid;
    grid-template-columns: repeat(4, minmax(250px));
    grid-template-rows: repeat(2, minmax(250px));
}
```
## Notas: transpassar imagens ou deixa-las transparentes
```css

.activity-bg{
    position: relative;
    margin-left: 0px;
    overflow: hidden;     
}
```
