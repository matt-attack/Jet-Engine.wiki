In the engine there are two different ways to load shaders:

1. Through the resource manager

    resources.get_unsafe<CShader>("Shader.txt");
    resources.get<CShader>("Shader.txt");
    resources.get_shader("Shader.txt");

2. By instantiating a CShader object (recommended only for shaders generated at runtime)

    auto shader = new CShader("vertex shader filepath", "vertex shader function name", "pixel shader filepath", "pixel shader function name", char** array_of_string_macro_names = 0, char** array_of_string_macro_definitions = 0, int num_macros = 0, "geometry shader filepath", "geometry shader function name");
    auto shader = new CShader("shader source code", "filename to put for shader internally", "vertex shader function name", "pixel shader function name", char** array_of_string_macro_names = 0, char** array_of_string_macro_definitions = 0, int num_macros = 0);