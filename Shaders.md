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

## Shader Basics

For the purpose of this documentation it is assume that you are loading your shaders through the resource manager. There are very few reasons to do other than this than machine generated shaders.

When you use the resource manager to load your shaders it takes the file you specify and loads it directly into the shader compiler.

The system looks for functions defined in your shader code with specific names to use for the various shader stages. The mapping is below:
* Vertex Shader: vs_main
* Pixel Shader: ps_main
* Geometry Shader: gs_main

A basic shader requires a vertex and pixel shader. Below you can see an example of one set of these:

### Example Shader

```
struct VS_INPUT
{
	float3 Position    : POSITION;
	float2 Texture     : TEXCOORD;
	uint4 boneWeights  : BLENDWEIGHT;
	uint4 boneIndices  : BLENDINDICES;
};

//Vertex shader output structure
struct VS_OUTPUT
{
	float4 Position      : SV_Position;//required
	float3 RealPosition  : TEXCOORD;
	float Bone           : TEXCOORD1;
};

VS_OUTPUT vs_main( in VS_INPUT In )
{
	VS_OUTPUT Out; 
	
	Out.Position = float4(float2(In.Texture.x*2-1, 1-In.Texture.y*2),0,1);
	Out.RealPosition = In.Position;
	Out.Bone = In.boneIndices.w;

	return Out;
}

float4 ps_main(in VS_OUTPUT In) : SV_Target
{
	return float4(In.RealPosition.xyz, In.Bone);
}
```

#### Vertex Shader

The input of the vertex shader should roughly match that of the format of the input vertices. The main exception is any colors stored as a 32 bit integer become a float4 if correctly mapped in your vertex layout.

The output of the vertex shader can be anything that you want/need to pass along to your pixel shader to produce the final color to display on screen. The only required output is the position element.

#### Pixel Shader

The input of ps_main is the same type as the output of your vertex shader. The values are largely the same but some are interpolated between the points of the triangle being rendered.

The output of ps_main needs to be the format of the render target you are writing to. This will almost always be a float4 for a RGBA8 render target. Occasionally you may use single element targets such as R32.


## ShaderBuilder Shaders

Todo

## Renderer Reserved Constant Buffers

These constant buffers are reserved in the case you are making shaders for the Renderer system. They will be autofilled out assuming they are of the forms given below. If you don't use the shader with the Renderer, feel free to use these in any form.

If you want to see how these are proper utilized, take a look at ubershader.txt. If you intend to make a shader builder shader, you are best off starting from this or the terrain one than starting from scratch.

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