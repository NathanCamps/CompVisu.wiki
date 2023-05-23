# Semana 14: Online - Teoria

## Diferença entre as operações tex1 * tex2 e mul(tex1, tex2)

Ambas as operações multiplicam as matrizes no geral, porém a operação tex1 * tex2 multiplica sempre um componente, dos 4, por vez, adicionando nos componentes na nova variável. Essa operação não multiplica vetores e funções de tamanhos diferentes, eles precisam ter o mesmo tamanho.

```
float4 v = a*b;

v.x = a.x*b.x;
v.y = a.y*b.y;
v.z = a.z*b.z;
v.w = a.w*b.w;
```

No caso da função mul(tex1, tex2) ela multiplica matrizes e vetores com overflow de até 16 componentes, podendo também multiplicar as matrizes e vetores de tamanhos diferentes, podendo assim gerar uma nova matriz com um novo tamanho.

```
float4x3 World;

float4 main(float4 pos : SV_POSITION) : SV_POSITION
{
    float4 val;
    val.xyz = mul(pos,World);
    val.w = 0;

    return val;
}  
```

