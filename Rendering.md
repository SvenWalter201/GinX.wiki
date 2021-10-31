# Rendering

GinX currently supports only OpenGL. 

Other Render API's are planned for the future.

## Basics

For Rendering a Triangle a VertexBuffer and an IndexBuffer need to be provided. 
The VertexBuffer contains all *per-Vertex* Information, like position, Vertex-Color, Texture-Coordinates, Normals etc. 
The IndexBuffer provides a Integer Array, that is divisible by 3 and contains the indices of the vertices in the VertexBuffer.
Three Indizes specify one triangle.

In OpenGL a VertexArray has to be created, that holds references to the VertexBuffer (or multiple) and an IndexBuffer.

After that the desired shader has to be bound.
Then the VertexArray can be bound and a DrawCall can be issued, that uses the information provided earlier to render elements to the screen.


## VertexBuffer Elements and Layouts

When specifying a VertexBufferLayout, you can use the `initializer_list` to specify different elements in it. 

```cpp
BufferLayout layout = {
	{ShaderDataType::Float3, "a_Position"},
	{ShaderDataType::Float4, "a_Color"}
};

The sride and offsets are automatically calculated and can be passed to the specific RendererAPI
```





