# toon/cel shading

## O que é?

Uma mistura de renderização gráfica que imita o estilo artístico dos desenhos animados ou quadrinhos é o toon shading, também conhecido como cel shading. Assim como a renderização tradicional em 3D, que visa para criar um efeito mais estilizado e plano através de sombras suaves e gradações de cores, o toon shading simplifica as cores e as sombras.

## Funcionamento da técnica de toon shading

**Simplificação de cores:**

A técnica consiste na quantização das cores, que reduz a tonalidade a um número restrito de níveis. Isso cria áreas de cores sólidas, semelhante ao que se vê em desenhos animados.

**Design of Contortions:**

Contornos escuros são desenhados ao redor dos objetos para definir melhor as bordas. Esse contorno é geralmente gerado através da inversão de normais ou pela renderização de uma versão do objeto ligeiramente ampliada e com uma cor uniforme.

**Iluminação e Sombras:**

A iluminação em toon shading não é gradual. Em vez disso, as sombras são aplicadas de forma abrupta, criando um contraste claro entre as áreas iluminadas e sombreadas. Isso é conseguido através de técnicas de shading que usam limites definidos, como a função de passo (step function) para determinar a sombra.

![](https://imgur.com/QdG6s2U.png)

![](https://i.imgur.com/oxfiYGm.jpg)

## Processo Geral de Implementação

**Cálculo das Normais:**

As normais da superfície são calculadas para determinar a orientação de cada ponto no objeto em relação à fonte de luz.
Detecção de Bordas:

As bordas do objeto são detectadas utilizando técnicas como a detecção de contornos por diferenciação das normais ou análise de ângulos entre faces adjacentes.

**Aplicação de Shaders:**

Shaders personalizados são utilizados para aplicar o efeito de quantização de cores e para desenhar os contornos. Isso é feito geralmente em GPUs através de linguagens de shading como GLSL ou HLSL.
Renderização Final:

O objeto é renderizado com as cores simplificadas e contornos destacados, resultando na aparência estilizada característica do toon shading.


## Semelhanças entre Cel Shading, Gouraud Shading e Phong Shading

**Objetivo Comum:**

Todos os métodos de shading têm como objetivo determinar a cor de cada pixel em uma superfície, com base na iluminação e na geometria da cena.
Uso de Normais:

Todas as técnicas utilizam normais de superfície para calcular como a luz interage com os objetos.

**Processamento em GPUs:**

Os três métodos são implementados e executados em GPUs (Unidades de Processamento Gráfico) utilizando shaders, que são pequenos programas que determinam a aparência dos objetos renderizados.

## Diferenças entre Cel Shading, Gouraud Shading e Phong Shading

**Aparência Visual:**

**Cel Shading:** Produz uma aparência estilizada e cartunesca, com áreas de cor sólida e bordas nítidas, imitando o estilo dos desenhos animados e quadrinhos.

**Gouraud Shading:** Gera superfícies suaves ao interpolar a iluminação entre vértices. Resulta em gradientes suaves de luz e sombra, mas pode apresentar artefatos em superfícies curvas.

**Phong Shading:** Oferece um efeito mais realista, calculando a iluminação em cada pixel. Isso resulta em reflexos especulares mais precisos e superfícies mais suaves sem os artefatos visíveis no Gouraud Shading.

**Cálculo da Iluminação:**

**Cel Shading:** A iluminação é quantizada em poucas cores, criando uma aparência de sombra abrupta e destacada. A detecção de bordas é um componente crucial.

**Gouraud Shading:** A iluminação é calculada nos vértices, e os valores de iluminação são interpolados ao longo das faces do polígono.

**Phong Shading:** A iluminação é calculada para cada pixel, interpolando as normais dos vértices para cada pixel, o que resulta em uma representação mais precisa da interação luz-superfície.

**Complexidade Computacional:**

**Cel Shading:** É menos intensivo computacionalmente em termos de iluminação, pois usa um número limitado de cores e sombras. A detecção de bordas pode adicionar alguma complexidade.

**Gouraud Shading:** Menos computacionalmente intensivo que Phong Shading, pois a iluminação é calculada apenas nos vértices.

**Phong Shading:** Mais intensivo computacionalmente, pois a iluminação é calculada em cada pixel, exigindo mais processamento, mas resultando em melhor qualidade visual.

![](https://i.imgur.com/6d3KyCV.jpg)

**Conclusão:**
Cel shading, Gouraud shading e Phong shading são técnicas distintas de renderização que atendem a diferentes necessidades visuais e computacionais. Enquanto cel shading é utilizado para um estilo artístico estilizado, Gouraud e Phong shading buscam realismo com diferentes níveis de detalhamento e suavidade na iluminação. A escolha entre essas técnicas depende dos requisitos específicos de visualização e desempenho do projeto em questão.

**Referências:**
[Wikipedia - Cel Shading](https://en.wikipedia.org/wiki/Cel_shading)
[Wikipedia - Gouraud Shading](https://en.wikipedia.org/wiki/Gouraud_shading)
[Wikipedia - Phong Shading](https://en.wikipedia.org/wiki/Phong_shading)



