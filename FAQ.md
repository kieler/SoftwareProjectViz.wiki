# The diagram view does not show the correct type of diagram
The KLighD diagram probably uses the default _EObjectDiagramSynthesis_ instead of your project-specific synthesis. To correct that, go into the 3-dots-menu of the diagram view, on _Syntheses_, and select the _[your project architecture name]DiagramSynthesis_ instead.

# The generated bundles do not compile/work when launched from Eclipse
This can have multiple reasons, these solutions may solve that:
## Set the correct target platform
The generated bundles have some dependencies that need to be resolvable when building them. A working target platform is automatically generated along with the project-specific bundles in the `spviz.build/de.cau.cs.kieler.spviz.targetplatform/de.cau.cs.kieler.spviz.targetplatform.target` file, activate that and see if that fixed the problem.
After restarting Eclipse you may also need to reload this target platform.
## Install bundles required to build the generated project
The bundles will build in an Eclipse set up for Java Development with the Maven Integration for Eclipse (m2e).
## There may be some old artifacts/configurations in the bundle
From older versions of SPViz or your `.spviz` and `.spvizmodel` files there may be some artifacts in the generated bundles which are out of date or do not work anymore. For this it may help if you back up manual configuration of the build files and the `src/` folder of the generated bundles and let SPViz regenerate them from scratch and them reapply your manual configuration.
