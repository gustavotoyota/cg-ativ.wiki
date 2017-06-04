## Objetivos
Este projeto tem como objetivo a aplicação de conceitos passados na matéria de Computação Gráfica.

## Como utilizar
Execute o _make_ na pasta principal para gerar o executável.

## Dependências
Para a implementação da aplicação, utilizamos as seguintes bibliotecas:
* SDL - Utilizado para a manipulação da janela da aplicação.
* glew - Utilizado para o carregamento das funções do OpenGL.
* stb - Utilizado para o carregamento de texturas.

## Implementação
### Classes de matemática
Desenvolvemos diversas classes para auxiliar nos cálculos do projeto. Estas são baseadas nos tipos existentes no GLSL.
São elas:
* **vec2** - A classe vec2 representa um vetor de duas dimensões. Ela pode realizar operações com outros vec2, possui algumas funções simples e pode realizar um produto vetorial com outro vec2, em que retorna somente o valor de z do resultado.
* **vec3** - A classe vec3 representa um vetor de três dimensões. Retorna um vec3 em seu produto vetorial.
* **vec4** - A classe vec4 representa um vetor de quatro dimensões. Poderá ser usada posteriormente para multiplicar uma matriz 4x4.
* **mat4** - A classe mat4 representa uma matrix 4x4. Nela, implementamos funções auxiliares de transformação de modelos (translação, rotação e escala), de visão (lookAt) e de projeção (perspectiva e ortográfica).
### Classes de gráficos
As classes de gráficos encapsulam funcionalidades para auxiliar no desenvolvimento:
* **Window** - A classe Window foi criada para auxiliar na manipulação da janela. Ela realiza a inicialização e a finalização do objeto SDL, cuidando de toda a configuração dos requisitos da janela.
* **Program** - Classe criada para cuidar da criação, destruição e vinculação (link) dos shaders.
* **Shader** - Classe que cuida do carregamento dos códigos dos shaders.
* **Texture** - Classe de manipulação de texturas.
* **Mesh** - Classe que cuida somente do carregamento de arquivos .obj para a memória.
* **Model** - Classe que realiza a criação e manutenção do VAO e do(s) VBO(s) a partir dos dados objetos por um Mesh.