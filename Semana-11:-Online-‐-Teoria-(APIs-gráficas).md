# DirectX

## O que é?

O nome DirectX foi cunhado como uma abreviatura para todas essas APIs (o X representando os nomes específicos da API) e logo se tornou o nome da coleção. Mais tarde, quando a Microsoft começou a desenvolver um console de jogos, o X foi usado como base do nome Xbox para indicar que o console era baseado na tecnologia DirectX. A inicial X foi transportada na nomenclatura de APIs projetadas para o Xbox, como XInput e Cross-platform Audio Creation Tool (XACT), enquanto o padrão DirectX foi continuado para APIs do Windows, como Direct2D e DirectWrite.

O sistema DirectX se trata de uma grande biblioteca de APIs gráficas (Application Programming Interface ou Interface de Programação de Aplicação) e tem como principal função estabelecer padrões de comunicação entre software e hardware, especificamente envolvendo as placas gráficas (GPUs) em sistemas operacionais Windows.

Softwares que usufruem desta funcionalidade podem utilizar a biblioteca de APIs para otimizar e melhorar seus recursos gráficos internos.

## Entendendo como fuciona o pipeline DirectX

Considere a descrição geométrica de uma cena 3D com uma câmera virtual posicionada e orientada que chama o pipeline de renderização. Este pipeline inclui toda a sequência de etapas necessárias para gerar imagens 2D com base no que a câmera virtual vê:

* 3D Illusion
* Representation of colors which works mathematically

A figura mencionada abaixo inclui etapas que compõem o pipeline de renderização. A direção mencionada do espaço de memória para o estágio pode acessar os recursos como uma entrada específica.

A melhor ilustração é o estágio pixel shader para ler dados de um recurso de textura armazenado na memória.

A figura inclui uma seta que vai de um estágio até a memória, ou seja, o estágio que grava nos recursos GPU mencionados. O melhor exemplo é o estágio de fusão de saída, considerado bidirecional. O outro exemplo é o estágio Vertex shader, que recebe entrada de dados do estágio Input Assembler e gera a saída para o estágio Geometry Shader.


As seções subsequentes fornecem uma visão geral de cada estágio do pipeline de renderização. As seções são nomeadas de:

* Buffers
* Textures

![](https://i.imgur.com/H6MC5y6.png)

Buffers comprise of Input Assembler, Vertex Shader and Hull Shader stages. The other stages are included within the section of textures. It also includes stream output stage which is depicted in the snapshot above. This stage gives respective output to the user.

## Linguagens de shading suportadas pela API

A linguagem de shading mais utilizada no DirectX é o HLSL. Ela é a linguagem de shader de alto nível semelhante ao C que você usa com shaders programáveis ​​em DirectX. Por exemplo, você pode usar HLSL para escrever um sombreador de vértice ou um sombreador de pixel.
