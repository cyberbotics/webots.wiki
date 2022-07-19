# What are EXTERNPROTO

PROTO nodes are a powerful way of describing complex objects or robots. PROTO files however evolve, bugs are fixed, and given that there is no inherent way of defining a specific version of a PROTO to be used when loading a world, older simulations no longer behave the same way due to these changes.
Moreover, with the addition of JavaScript as a template language for procedural PROTO nodes, having PROTO files as external assets that can be downloaded on the fly opens up, for example, the possibility of rendering a PROTO directly from the web.

For these reasons, from R2022b, all PROTO files used by a world need to be declared using the `EXTERNPROTO` keyword. Similarly, every PROTO inserted during the execution of the simulation by a supervisor needs to be declared an `IMPORTABLE EXTERNPROTO` prior to import it.

# Offline assets

PROTO, texture, mesh and sound assets are downloaded on-the-fly when needed during the loading of a world. Subsequent loads of the same world, or other worlds that rely in the same assets, does not require them to be downloaded again and they are instead loaded from the cache.

With R2022b, the entirety of these assets is also provided as a zip (`assets-R2022b.zip`) file, which can be downloaded and extracted following the procedure described [here](https://www.cyberbotics.com/doc/guide/installation-procedure?version=develop#asset-cache-download).

# Preparing your world for R2022b

If your world was created before R2022a, generally speaking it should be sufficient for you to load it with Webots R2022b. When saving the world, the missing declarations will be added to the world file. However, if the world uses locally defined PROTO, then you will need to do the necessary adaptations yourself. For this purpose, a script is provided. To convert your world, follow this procedure:

1. Download the script: [declare_externproto.py](https://raw.githubusercontent.com/cyberbotics/webots/master/scripts/converter/declare_externproto.py)
2. Place it at the root level of your project (the same directory that contains the `protos`, `worlds` and `controllers` folders)
3. Run the script by providing the location of your webots installation as argument. For example, on Linux this is: `python3 declare_externprtoo.py /usr/local/webots`
4. If all goes well, when loading the world, no warnings or errors should be present.

Note that the script only declares PROTO that are used when the world is loaded. If your controller spawns additional PROTO nodes using a supervisor, you need to declare them as `IMPORTABLE EXTERNPROTO` using the similarly named panel available in the interface.

If you wish to know more about what the script does, or if you wish to do the process manually, you can read the following sections.

# How are EXTERNPROTO (and IMPORTABLE EXTERNPROTO) declared

When opening a world file using a text editor, declared PROTO will look like:

```
#VRML_SIM R2022b utf8

EXTERNPROTO "https://raw.githubusercontent.com/cyberbotics/webots/R2022b/projects/objects/backgrounds/protos/TexturedBackground.proto"
IMPORTABLE EXTERNPROTO "https://raw.githubusercontent.com/cyberbotics/webots/R2022b/projects/objects/floors/protos/RectangleArena.proto"

WorldInfo {
  basicTimeStep 16
}
Viewpoint {
}
TexturedBackground {
}
```

In this case, the PROTO **TexturedBackground** will be retrieved from the corresponding url, whereas although **RectangleArena** is not present in the world when loading it, it may appear during the execution. Similarly, a PROTO may reference another PROTO, in this case a declaration is also necessary:

```
#VRML_SIM R2022b utf8

EXTERNPROTO "https://raw.githubusercontent.com/cyberbotics/webots/R2022b/projects/appearances/protos/Plastic.proto"

PROTO MyProto [
  field SFVec3f  size    0.1 0.1 0.1  # Defines the size of the box.
]
{
  Shape {
    appearance Plastic {
    }
    geometry Box {
      size IS size
    }
  }
}

```

In general, the url can be defined multiple ways:

```
# remote PROTO
EXTERNPROTO "https://raw.githubusercontent.com/cyberbotics/webots/R2022b/projects/objects/backgrounds/protos/TexturedBackground.proto"

# local PROTO (absolute path)
EXTERNPROTO "/home/user/Documents/my_project/protos/TexturedBackground.proto"

# local PROTO (relative path)
EXTERNPROTO "../protos/TexturedBackground.proto"
```
The location (url) for official PROTO can be found in the file: `WEBOTS_HOME/resources/proto-list.xml`
When inserting PROTO nodes using the **add-node** button, a declaration is added automatically.

### IMPORTABLE EXTERNPROTO declaration

PROTO nodes that are spawned by a supervisor and therefore may appear later in the execution need to be declared in the world file in the same manner, using however the key word `IMPORTABLE EXTERNPROTO` rather than just `EXTERNPROTO`.
Note that declaring a node as `IMPORTABLE EXTERNPROTO` automatically implies that the node is also a simple `EXTERNPROTO`. In other words, only one declaration suffices.

The list of PROTO nodes that can be spawned using a Supervisor is shown in the `IMPORTABLE EXTERNPROTO` panel, which can be opened by clicking the similarly named button:

<p align="center">
  <img src="https://user-images.githubusercontent.com/44834743/179792050-999986e9-25ef-4318-9da1-bd5739e245b8.png">
</p>

Doing so will open the panel:
<p align="center">
  <img src="https://user-images.githubusercontent.com/44834743/179791656-9e2bf259-cd15-4fa3-922d-949f9db420b1.png">
</p>

Which will allow you to add or remove entries.
