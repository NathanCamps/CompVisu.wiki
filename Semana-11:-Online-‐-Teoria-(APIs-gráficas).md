# DirectX

## O que é?

O nome DirectX foi cunhado como uma abreviatura para todas essas APIs (o X representando os nomes específicos da API) e logo se tornou o nome da coleção. Mais tarde, quando a Microsoft começou a desenvolver um console de jogos, o X foi usado como base do nome Xbox para indicar que o console era baseado na tecnologia DirectX. A inicial X foi transportada na nomenclatura de APIs projetadas para o Xbox, como XInput e Cross-platform Audio Creation Tool (XACT), enquanto o padrão DirectX foi continuado para APIs do Windows, como Direct2D e DirectWrite.

O sistema DirectX se trata de uma grande biblioteca de APIs gráficas (Application Programming Interface ou Interface de Programação de Aplicação) e tem como principal função estabelecer padrões de comunicação entre software e hardware, especificamente envolvendo as placas gráficas (GPUs) em sistemas operacionais Windows.

Softwares que usufruem desta funcionalidade podem utilizar a biblioteca de APIs para otimizar e melhorar seus recursos gráficos internos.

## Entendendo como fuciona o pipeline DirectX

Considere a descrição geométrica de uma cena 3D com uma câmera virtual posicionada e orientada que chama o pipeline de renderização. Este pipeline inclui toda a sequência de etapas necessárias para gerar imagens 2D com base no que a câmera virtual vê:

* Ilusão 3D 
* Representação de cores que ocorre matematicamente

A figura mencionada abaixo inclui etapas que compõem o pipeline de renderização. A direção mencionada do espaço de memória para o estágio pode acessar os recursos como uma entrada específica.

A melhor ilustração é o estágio pixel shader para ler dados de um recurso de textura armazenado na memória.

A figura inclui uma seta que vai de um estágio até a memória, ou seja, o estágio que grava nos recursos GPU mencionados. O melhor exemplo é o estágio de fusão de saída, considerado bidirecional. O outro exemplo é o estágio Vertex shader, que recebe entrada de dados do estágio Input Assembler e gera a saída para o estágio Geometry Shader.


As seções subsequentes fornecem uma visão geral de cada estágio do pipeline de renderização. As seções são nomeadas de:

* Buffers
* Texturas

![](https://i.imgur.com/H6MC5y6.png)

Os buffers são compostos pelos estágios Input Assembler, Vertex Shader e Hull Shader. As demais etapas estão incluídas na seção de texturas. Ele também inclui o estágio de saída de fluxo, representado no instantâneo acima. Este estágio fornece a respectiva saída ao usuário.

## Linguagens de shading suportadas pela API

A linguagem de shading mais utilizada no DirectX é o HLSL. Ela é a linguagem de shader de alto nível semelhante ao C que você usa com shaders programáveis ​​em DirectX. Por exemplo, você pode usar HLSL para escrever um sombreador de vértice ou um sombreador de pixel.

## Exemplo de código que demonstra o uso da API

### Criando um triângulo amarelo em C++:

Criar um arquivo .h com as declarações das classes privadas:

```
using VertexType = DirectX::VertexPositionColor;

std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::BasicEffect> m_effect;
std::unique_ptr<DirectX::PrimitiveBatch<VertexType>> m_batch;
Microsoft::WRL::ComPtr<ID3D11InputLayout> m_inputLayout;
```

No arquivo principal .cpp:

```
m_states = std::make_unique<CommonStates>(device);

m_effect = std::make_unique<BasicEffect>(device);
m_effect->SetVertexColorEnabled(true);

DX::ThrowIfFailed(
    CreateInputLayoutFromEffect<VertexType>(device, m_effect.get(),
        m_inputLayout.ReleaseAndGetAddressOf())
    );

m_states.reset();
m_effect.reset();
m_batch.reset();
m_inputLayout.Reset();

auto context = m_deviceResources->GetD3DDeviceContext();
m_batch = std::make_unique<PrimitiveBatch<VertexType>>(context);

context->OMSetBlendState(m_states->Opaque(), nullptr, 0xFFFFFFFF);
context->OMSetDepthStencilState(m_states->DepthNone(), 0);
context->RSSetState(m_states->CullNone());

m_effect->Apply(context);

context->IASetInputLayout(m_inputLayout.Get());

m_batch->Begin();

VertexPositionColor v1(Vector3(0.f, 0.5f, 0.5f), Colors::Yellow);
VertexPositionColor v2(Vector3(0.5f, -0.5f, 0.5f), Colors::Yellow);
VertexPositionColor v3(Vector3(-0.5f, -0.5f, 0.5f), Colors::Yellow);

m_batch->DrawTriangle(v1, v2, v3);

m_batch->End();
```

## Rxemplo de código de shader suportado pela API (Pixel Shader):

```struct PixelShaderInput{
   float4 position : SV_POSITION;
   float3 outVec : POSITION0;
   float3 normal : NORMAL0;
   float3 light : POSITION1;
};
float4 main(PixelShaderInput input) : SV_TARGET{
   float3 L = normalize(input.light);
   float3 V = normalize(input.outVec);
   float3 R = normalize(reflect(L, input.normal));
   float4 diffuse = Ka + (lightColor * Kd * max(dot(input.normal, L), 0.0f));
   diffuse = saturate(diffuse);
   float4 specular = Ks * pow(max(dot(R, V), 0.0f), shininess.x - 50.0f);
   specular = saturate(specular);
   float4 finalColor = diffuse + specular;
   return finalColor;
}
```

## Exemplo de aplicação que usa a API:

O DirectX é muito utilizado no desenvolvimento de jogos para melhorar a otimização e desempenho. Além disso a implementação do ray tracing para melhorar a replicação dos raios de luz e deixá-los mais realistas porém consumindo menos recursos dos computadores.

Por exemplo, temos dois jogos mais atuais, Resident Evil Village e Resident Evil 4, que foram desenvolvidos em DirectX 12 e chegaram com suporte a ray tracing desde o lançamento.

