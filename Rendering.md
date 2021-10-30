# Rendering

GinX currently supports only OpenGL. 

Other Render API's are planned for the future.

## VertexBuffer Elements and Layouts

When specifying a VertexBufferLayout, you can use the `initializer_list` to specify different elements in it. 

```cpp
BufferLayout layout = {
	{ShaderDataType::Float3, "a_Position"},
	{ShaderDataType::Float4, "a_Color"}
};

The sride and offsets are automatically calculated.
```



