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

Ambient is one of the most important lights in the scene. It stops things from becoming completely dark and lights the underside of objects in sunlight.


It can be configured with the SetAmbient function on the renderer. The first argument is the color for the top hemisphere, and the the second is the color of the bottom hemisphere. (Assuming Y is up)

    r.SetAmbient(Vec3(1,1,1), Vec3(0.5,0.5,1));

### Directional Light and Shadows

Jet engine is based upon having one directional shadow casting light at all times. You can configure this using the SetSunLightColor(Vec3 color) and SetSunLightDirection(Vec3 direction) functions

## Point Lights

The Renderer has a std::vector of Light objects named lights. Lights are automatically removed from the list after their lifetime expires. If the lifetime is set to zero, they will not be removed. Type is currently unused and this is only for point lights at the moment.

# Renderables

TODO: go over the existing types and how to extend them