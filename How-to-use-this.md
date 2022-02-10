# Let Eclipse generate the visualization Plug-Ins
Once the Plug Ins are installed in your Eclipse, you can start developing your model and visualization with our DSLs to define your project. You can find examples on how such configurations can look like in the [Examples Folder of this Repository](https://github.com/kieler/SoftwareProjectViz/tree/main/examples). When you open the `.spvizmodel` and `.spviz` files in Eclipse, confirm to convert the project to an XText project and it will automatically start generating some Plug-Ins which will generate model files following your defined SPViz model. For the plug-ins to build correctly you have to also load the target platform from [here](https://github.com/kieler/SoftwareProjectViz/blob/main/build/de.cau.cs.kieler.spviz.targetplatform/de.cau.cs.kieler.spviz.targetplatform.target) into your Eclipse and let it build.

## Run the visualization from your Eclipse
Start a runtime Eclipse from your Eclipse with the new Plug Ins enabled and you are good to visualize your project model files! In the runtime Eclipse, open your generated model file (see below) via Open with->other...->Sample Ecore Model Editor and open the KLighD Diagram View via Window->Show View->Other...->KIELER Lightweight Diagrams->Diagram.

# Generate the model file for your project
To generate a model file, you currently have to write a model generator yourself (see the example generator bundles for guidance) or use one of the examples directly. The OSGiViz example can be used by importing that into your Eclipse and executing its `ConfigAndExecuteCli` file as a Java Application with these arguments (fill in the specifics for what you want to generate): `-N <project Name>=<project Name> -P <project Name>=<path to your git repo> -S <path to where the generated model file should be placed>`
We plan to ease writing an own model generator in the future, for now please orient yourself on one of the examples.

# Distribute and use your visualization anywhere!

## Build artifacts
While generating the Plug-Ins for your project you may have noticed one of the generated Plug-Ins having your visualization name with a `.build` suffix. This contains the starting point of a Maven build, capable of producing artifacts for two use cases:

- a standalone jar file containing a [*language server*](https://microsoft.github.io/language-server-protocol/) with an extension to serve diagrams using [KLighD](https://github.com/kieler/klighd) and [KLighD-VSCode](https://github.com/kieler/klighd-vscode) in VS Code Extensions or in standalone websites
- a P2 *repository* to provide the diagrams for your projects directly in Eclipse using [KLighD](https://github.com/kieler/klighd)

You can build these by calling `mvn clean package -P ls` for the language server jar or `mvn clean package -P repo` for the P2 repository. The artifacts can be found in the subfolders `[your visualizaition ID].language.server.cli/target/exe/` or `[your visualization ID].repository/target/repository/` respectively.

## Usage of the build artifacts
You can start the *language server* jar via `java -jar -Dport=5007 [your visualization name].[your OS].jar` and directly use it. The easier way to use it though is in combination with the [klighd-cli](https://github.com/kieler/klighd-vscode) for local documentation. Have a look into the [local documentation example](https://github.com/kieler/klighd-vscode/tree/main/examples/local-documentation) for klighd-cli to see how to utilize that.

The *repository* may be hosted locally and used as a P2 update site to install the visualization Plug-Ins directly into Eclipse. Don't forget to also install the KLighD Diagram view via [its P2 update site](https://github.com/kieler/KLighD/releases) in Eclipse to be able to use the Plug-Ins.