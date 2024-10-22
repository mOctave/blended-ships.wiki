I am a major proponent of ship splicing as a way to learn Blender skills and the Endless Sky artstyle. So, I've put together a brief guide.

## Requirements

In order to start ship splicing, you will need the following:
- A laptop or desktop computer
- Ship models
- Blender and GIMP installed

### Computer

While you can do some splicing on a phone, a computer is much more powerful and practically necessary for any Blender splicing work. For the purpose of this tutorial, you'll want a relatively modern computer. Ideally your computer should have at least 10-15GB of free space, 16GB of RAM, and a dedicated GPU. If you don't have that, you can still do splices, but more resources are better. At bare minimum, you need 2GB of free space and a lot of patience.

### Ship Models

The best place to get ship models is the [Endless Sky Asset Repo](https://github.com/endless-sky/endless-sky-assets/). If you know how, clone the repo. Otherwise, you can download a zip file and expand it. The full repo is about 6.3GB in size. If you don't have that space, you can download the individual files. For each ship you want to use, you'll want the `.blend` and `.xcf` from the `ships` directory, and the `.xcf` file from `thumbs`. Note: Some ships may not have `.xcf` files associated with them. If that's the case, don't worry (okay, maybe worry a little bit).

### Blender and GIMP

Blender is the 3D modelling software that all ES models use. You can download it from [Blender's website](https://www.blender.org/download/). It's about 900MB. A lot of the original ship models were made in version 2.79, but I'd still recommend using the latest long-term support version. It's a bit more work for some models, but more forward-compatible.

Similarly, GIMP is used for post-processing images. It's not strictly necessary, but sprites processed in GIMP tend to look a lot better. You can download it from (surprise, surprise), [GIMP's website](https://www.gimp.org/downloads/). Like Blender, it's about 900MB. Unlike Blender, there's absolutely no reason not to get and use the latest version.

## Making Changes

Now that you have models to splice and things to splice them in, the next step is to start combining your models. Duplicate one of your two (or more) Blender files that you're splicing. Then, open the other one, copy (cmd/ctrl-C) everything in it except for the cameras and the lighting setup. Open up your duplicate file, create a new collection, and paste (cmd/ctrl-V) your objects into it. If you have more than two models, repeat as needed.

You should now be able to edit the models. I won't go over how to use Blender, since it has both pretty good documentation and lots of great video tutorials available online. If you want to delete an object, I suggest hiding it instead (the eye and camera icons on the right panel), since other things might rely on it and you might change your mind later.

Once you've finished your model, you can start worrying about camera and lighting setup. Often, ship models only contain the lighting setup for the top-down view, and the lights on older models can be misconfigured. For this reason, I'd recommend doing your first splice using at least one of Saugia's newer ships (for example, the Gegno models), which are usually set up well. Gefüllte and Daeridanii also have good models, but they can be slightly harder to configure properly. Anything by Becca (or, god forbid, MZ), is pretty much guaranteed to use old Blender, which makes things a lot harder.

In case your model doesn't have the proper lighting and cameras, I'd recommend copying them from a template. The official templates are weird, so one of Saugia's ships is probably the way to go.

## You Fool
(Skip this section if you followed my advice and used Saugia's ships)

So, you went ahead and used models made in an old version of Blender? When you render, they look nothing like they're supposed to? Well, you've just doomed yourself to the very (un)fun activity of rerendering the same ship at least a dozen times until the materials look right. That's because, when Blender updated to version 2.8, they removed their old rendering engine entirely. The Cycles engine is better, but it requires some conversion work.

First, make sure that you're not rendering using EEVEE. EEVEE sucks. Use Cycles, and set the max cycle count to about 100-300 for the render (and lower for the viewport). Make sure you turn denoising on. Also make sure the world material is set to pure black (instead of the default grey).

Now, you can go through every individual material and tweak it until it looks right. I usually find that a principled BSDF with metallic and roughness set to ~0.5 is a close approximation, though you may need to make other changes as well.

Once you've got all the materials converted, you may still notice some colourful haze on parts of the model that didn't have it originally. If you want to remove these, select the offending objects, and go to Object->Visibility. Untick the boxes for Diffuse and Glossy.

Hopefully, your renders now look right. If not, bang your head against the wall for a while, make sure your sun angles are set right, and then repeat these steps until you find what went wrong.

## Post-Processing

Okay, so now I'm going to presume you have perfect renders. Your next step is to open one of your rendered files with GIMP. Also open the corresponding `.xcf` files for the two component ships. Now, copy layers over from the component ships to your ship. This is an art, not a science. Erase bits you don't like (make sure there's an alpha channel enabled). Usually, you'll want to use a soft light blending mode, but it's your art and you can do what you want. Afterwards, it's time to add shadows. Add whatever shadows you feel like, using the component ships as a guide.

Export the ship image as a png. Make sure it's big enough to make an @2x image. Repeat the post-processing with the other ship. Put the ship images in a plugin, and you're done!

If you're not done, and still have issues at any step in the process, feel free to ping me on Discord (or start a discussion here on GitHub), and I'll try to help.