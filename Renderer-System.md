The Renderer is a powerful system that can take a list of Renderable objects and renders a given view of them to a render target. It can apply directional shadows, fill out constant buffers, cull and light objects, and select the right shaders to do it. It should be used for the majority of the objects in your world because it greatly simplifies things, but is not required whatsoever.

# Displaying Your World

## Rendering
Before you can draw anything, you need to tell the Renderer all of the objects each frame by calling AddRenderable for each:

    r.AddRenderable(renderable_ptr);

To render a view of your world that you just presented to the system it requires only two things: the view camera and a CRenderer. You can pass these in when you call render:

    r.Render(&camera, renderer);

When you finish rendering all of the views you need for the frame, call finish:

   r.Finish();

The creation of Renderables and the existing types will be covered in a later section.

## Lighting

Renderer has a few important lighting settings that you need to configure before you can expect to see the objects rendered in a way that you would expect. It currently supports a two color hemispheric ambient color, one directional shadow casting light, and any number of point lights.

### Ambient

todo

### Directional Light and Shadows

todo

## Point Lights

TODO HANDLE SetAmbient SetLightDirection and point lights

# Renderables

TODO: go over the existing types and how to extend them