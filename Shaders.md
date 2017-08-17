Shaders are the main way of taking an array of data (generally vertices or points) and turning that into something you can see on screen.

# Loading Shaders

In the engine there are two different ways to load shaders:

1. Through the resource manager

```    
CShader* shader = resources.get_unsafe<CShader>("Shader.txt");//manually refcounted (incremented on get)
ResHandle<CShader> shader = resources.get<CShader>("Shader.txt");//auto refcounted
CShader* shader = resources.get_shader("Shader.txt");//manually refcounted (incremented on get)
```

2. By instantiating a CShader object (recommended only for shaders generated at runtime)

```
auto shader = new CShader("vertex shader filepath", "vertex shader function name", "pixel shader filepath", "pixel shader function name", char** array_of_string_macro_names = 0, char** array_of_string_macro_definitions = 0, int num_macros = 0, "geometry shader filepath", "geometry shader function name");
auto shader = new CShader("shader source code", "filename to put for shader internally", "vertex shader function name", "pixel shader function name", char** array_of_string_macro_names = 0, char** array_of_string_macro_definitions = 0, int num_macros = 0);
```

But before you can load a shader, you will need to either have one or create one.

# Using Shaders

Once a shader is loaded it is ready to be used for rendering. 

## Constant Buffers
One feature commonly used of shaders is the ability to set per draw variables stored inside of buffers called ConstantBuffers. 

Shaders automatically recognize a few of these by name and these can be accessed in the shader.buffers struct. These are used and set automatically by the Renderer system and are as follows:

* Matrices
* WVP
* Shadow
* Lighting
* Skinning

Other buffers are placed inside the shader.cbuffers std::map. You can access these by their names like so:
```
CShader* shader;//pretend that it is loaded
CBuffer& buf = shader->cbuffers["name"];
```
Once you have the buffers you can set the values inside of them before you draw something with them.

An example of this is as follows:

```
/* This is the format of the constant buffer inside the shader code
cbuffer cData
{	
	float4 origin;
	float radius;
};
*/
struct constants
{
	Vec4 origin;
	float radius;
} cons;
cons.radius = 5;
cons.origin = Vec4(0, 0, 0, 0);
shader->cbuffers["cData"].UploadAndSet(&cons, sizeof(cons));
```

When you set them be sure the struct that you load the variables into matches that inside the shader.

## Vertex Declarations

Todo

## Rendering

To actually render with the shader you must first set it as active:

    renderer->SetShader(shader);

Be sure to set any constant buffers you would like to use then set the shader's input layout:
NOTE THIS IS NOT NECESSARY IF YOU BIND A VERTEX BUFFER AND USE THE renderer's DrawPrimitive FUNCTIONS

    shader->BindIL(vertex_declaration);

Bind any buffers, vertex or otherwise, then call the draw function of your choosing:

```
//for without an index buffer
renderer->DrawPrimitive(PT_TRIANGLEFAN/*desired primitive type*/, start_vertex, number_vertices);

//or for with an index buffer
renderer->DrawIndexedPrimitive(PT_TRIANGLEFAN/*desired primitive type*/, first_vertexbuffer_index, first_indexbuffer_index, number_vertices, number_indicies);
```
You can also use lower level DirectX rendering functions provided you call renderer->SetPrimitiveType and bind an IL beforehand.


# Writing Shaders

Jet shaders use HLSL version 4.0.

## Renderer Reserved Constant Buffers

These constant buffers are reserved in the case you are making shaders for the Renderer system. If you don't use the Renderer, feel free to use these in any form.

```
struct PointLight
{
	float4 position;
	float3 color;
};
cbuffer Lighting
{
	float3 LightDirection;
	float3 LightColor;
	float3 AmbientDown;
	float3 AmbientRange;
#ifdef NUM_POINT
	PointLight lights[NUM_POINT];
#endif
};
```
```
cbuffer Shadow
{
	float4 ShadowSplits;
	float4x4 ShadowMats[3];
};
```
```
cbuffer Matrices
{
	float4x4 world;
	float4x4 view;
	float4x4 proj;
	float4x4 WorldViewProjection;
};
```
```
cbuffer Skinning
{
	float4x3 SkinMats[70];
};
```
```
cbuffer WVP
{
	float4x4 WorldViewProjection;
};
```