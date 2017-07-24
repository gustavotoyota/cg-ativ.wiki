# *Computação Gráfica - Atividade Final*
Guilherme Yutaka Nishioka - 620246  
Gustavo Takachi Toyota - 620416
 
## **Sobre a atividade**
Para a atividade 5 de Computação Gráfica, devemos utilizar dos conceitos apresentados em sala de aula para criar um projeto de jogo ou animação, respeitando os seguintes requerimentos:

## **Requisitos**
Na atividade 5, foram definidos os seguintes requisitos:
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

Destes requisitos, não foram cumpridos a utilização de curvas bézier, formas simples, objeto articulado, duas posições distintas de câmera e dois movimentos distintos. Houveram dificuldades para encontrar uma maneira apropriada de dispor destes requisitos no nosso projeto em específico.
 
## **Dificuldades**
Como o projeto só pôde ser testado em múltiplas plataformas por máquina virtual, sofremos algumas restrições nas versões do GLSL e OpenGL que poderiamos usar. Isso trouxe dificuldades, por exemplo, no desenvolvimento do shader de iluminação, devido à versão do GLSL escolhida não permitir a conversão de mat4 para mat3. Este problema foi resolvido com o envio de ambas as matrizes mat3 e mat4 para o shader através de uniforms.

Houveram também dificuldades na adaptação do código ao Windows. Como queriamos desvincular o nosso projeto totalmente do Visual Studio (IDE com o qual o projeto foi desenvolvido), resolvemos utilizar para a compilação o g++ do MinGW. Este, porém, possui algumas diferenças em relação ao g++ do Ubuntu, como por exemplo: o g++ do MinGW requer configurações da hash para a utilização do unordered_map em alguns casos. Utilizamos um map nesse para resolver isso.

## **Implementação**
O projeto desta atividade foi construído emcima dos códigos da atividade 4. As únicas modificações realizadas foram:
* Adição da classe mat3, para manipulação de matrizes tridimensionais.
* Adição das classes de física bidimensional (phys2).
* Modificação da main do projeto, para a construção da lógica do jogo.

## **Funcionalidades extras**
Os cálculos da física do jogo são mais precisos quando se tem um passo de tempo fixo (fixed time step). Para manter uma boa precisão dos cálculos de física, foi desenvolvido um controle de tempo que mantém as taxas dos cálculos e das renderizações em 30 frames por segundo.

## **Compilação**
Execute o make na pasta principal para gerar o executável.

## **Sobre o jogo**
### **Objetivo**
O objetivo do jogo é sobreviver ao ataque de um apocalipse zumbi, matando todos os inimigos com sua arma de fogo enquanto você se desvia deles para não ser morto.

### **Controles**
* Iniciar o jogo: Barra de espaço  
* Movimentar: Teclas W, A, S e D  
* Movimento do mouse: Mirar  
* Botão esquerdo do mouse: Atirar

## **Continuações futuras**
Planejamos realizar um sistema de dinheiro, em que cada monstro matado irá te dar uma certa quantia. Com isso, pensamos em adicionar novas armas para ser compradas, porém mudando a jogabilidade adicionando um limite de munição para cada tipo de arma. Sendo assim, os jogadores teriam que ser mais cautelosos para não gastarem muita munição e perder a arma. Além disso, planejamos realizar outras fases com obstáculos e monstros diferentes, visando o entretenimento dos jogadores.