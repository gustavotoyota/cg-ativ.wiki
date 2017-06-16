**# Computação Gráfica - Atividade 5**
 
Guilherme Yutaka Nishioka - 620246
Gustavo Takachi Toyota - 620416
 
## **Sobre a atividade**
 
Para a atividade 5 de Computação Gráfica, devemos utilizar dos conceitos apresentados em sala de aula para criar um projeto de jogo ou animação, respeitando os seguintes requerimentos:
* Conter pelo menos:
  * Dois objetos carregados de arquivos
  * Uma forma simples
  * Cinco objetos no total
  * Dois movimentos distintos
* Usar pelo menos:
  * Uma curva de bézier
  * Textura em algum modelo OBJ
  * Textura em algum objeto simples
  * Shader próprio com cálculo de iluminação
  * Duas posições distintas de câmera
  * Alguma iteração do usuário (teclado ou mouse)
  * Um objeto articulado (uso movimento relativo)
 
## **Nosso projeto**
 
Decidimos que o nosso projeto consistirá no desenvolvimento de um jogo de ação em terceira pessoa, baseado no jogo para mobile Minigore. O objetivo do jogador é sobreviver a um apocalipse zumbi matando todos os inimigos com suas armas.
 
O projeto consistirá de:
1. Interface gráfica simples (utilizando retângulos texturizados)
2. Física bidimensional simples (o componente de altitude é descartado)
3. Cinco objetos (todos texturizados):
  * Um objeto para representar o jogador (objeto articulado)
  * Três objetos para representar os inimigos (um criado com curvas bézier)
  * Um objeto para representar o cenário do jogo
4. Dois conjuntos de shaders (programs):
  * Um program para a interface gráfica do usuário (sem iluminação)
  * Um program para a renderização com iluminação (mapa e personagens)
 
 
Controles do jogo:
* Movimentar: Teclas de seta (←, ↑, →  e ↓)
* Atirar: Tecla Z
* Pausar: Tecla Esc