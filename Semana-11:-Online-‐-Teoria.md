# Semana 11: Online - Teoria

## DirectX

Microsoft DirectX graphics incluem um conjunto de APIs que ajudam o usuário a criar jogos e aplicativos multimídia de alto desempenho. Os gráficos do DirectX incluem suporte para gráficos 2D e 3D de alto desempenho. Possui compatibilidade com a linguagem HSLS.

### Pipeline

![](https://i.imgur.com/H6MC5y6.png)

### Exemplo de código simples do Direct3D (Biblioteca do DirectX)

// include the basic windows header files and the Direct3D header file
```
#include <windows.h>
#include <windowsx.h>
#include <d3d9.h>

// include the Direct3D Library file
#pragma comment (lib, "d3d9.lib")

// global declarations
LPDIRECT3D9 d3d;    // the pointer to our Direct3D interface
LPDIRECT3DDEVICE9 d3ddev;    // the pointer to the device class

// function prototypes
void initD3D(HWND hWnd);    // sets up and initializes Direct3D
void render_frame(void);    // renders a single frame
void cleanD3D(void);    // closes Direct3D and releases memory

// the WindowProc function prototype
LRESULT CALLBACK WindowProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam);
```

### Exemplo de código com shaders

```
struct PixelShaderInput{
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
### Exemplos de aplicações

O DirectX é bastante utilizado em jogos para criar efeitos de iluminação bem realistas. Um exemplo atual é a utilização dele para o ray tracing, tecnologia essa que vem forte no mercado para a melhora da iluminação em jogos e animações.

## Vulkan

Vulkan é uma API de computação e gráficos 3D multiplataforma e de baixo overhead anunciada inicialmente na GDC 2015 pela Khronos Group. A Vulkan API foi inicialmente referida como a "iniciativa OpenGL da nova geração" pela Khronos, mas o uso desses nomes foi descontinuado quando o nome Vulkan foi anunciado.

### Pipeline

![](https://i.imgur.com/niPD6gy.png)

### Exemplo de código simples

```
#include <vulkan/vulkan.h>

#include <iostream>
#include <stdexcept>
#include <cstdlib>

class HelloTriangleApplication {
public:
    void run() {
        initVulkan();
        mainLoop();
        cleanup();
    }

private:
    void initVulkan() {

    }

    void mainLoop() {

    }

    void cleanup() {

    }
};

int main() {
    HelloTriangleApplication app;

    try {
        app.run();
    } catch (const std::exception& e) {
        std::cerr << e.what() << std::endl;
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```
### Exemplo de código com shaders
```
VkShaderModule createShaderModule(const std::vector<char>& code) {
  
}

VkShaderModuleCreateInfo createInfo{};
createInfo.sType = VK_STRUCTURE_TYPE_SHADER_MODULE_CREATE_INFO;
createInfo.codeSize = code.size();
createInfo.pCode = reinterpret_cast<const uint32_t*>(code.data());

VkShaderModule shaderModule;
if (vkCreateShaderModule(device, &createInfo, nullptr, &shaderModule) != VK_SUCCESS) {
    throw std::runtime_error("failed to create shader module!");
}

return shaderModule;

void createGraphicsPipeline() {
    auto vertShaderCode = readFile("shaders/vert.spv");
    auto fragShaderCode = readFile("shaders/frag.spv");

    VkShaderModule vertShaderModule = createShaderModule(vertShaderCode);
    VkShaderModule fragShaderModule = createShaderModule(fragShaderCode);
  ...
    vkDestroyShaderModule(device, fragShaderModule, nullptr);
    vkDestroyShaderModule(device, vertShaderModule, nullptr);
}
```


### Exemplos de aplicações

Da mesma forma que o DirectX é utilizado para jogos e animações, o Vulkan foi criado com o mesmo conceito, para melhor as fontes de luz nos ambientes em jogos.

Referências:
https://learn.microsoft.com/pt-br/windows/win32/getting-started-with-directx-graphics
https://pt.wikipedia.org/wiki/Vulkan
https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Shader_modules