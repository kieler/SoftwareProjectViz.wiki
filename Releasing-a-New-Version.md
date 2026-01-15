To release a new version of SPViz, the bundle versions of the Java code for the language server and Eclipse plugins need to be updated.

_Some parts of this may be automatically done by GH Actions already, check that before the next release!_

- check out the version that should be the new release on a new local branch named `releases-YYYY-MM-x.y.z`.
- run `mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -DnewVersion="x.y.z.vyyyymmdd"` in `build/` and commit that change
- update the [update site](https://github.com/kieler/SoftwareProjectViz/blob/main/build/de.cau.cs.kieler.spviz.repository/siteTemplate/index.html) to reflect the release and commit the changes
- locally build the repository via Maven and test it.
- Adapt this following step to the future new way of uploading content on our servers or adapt this release process to upload the repository to GH Pages or similar. For now, ask the users to download the updatesite zip and install the content from that local update site. (Upload release update site to https://rtsys.informatik.uni-kiel.de/~kieler/updatesite/softwareprojectviz/x.y.z.vyyyymmdd/)
- afterwards, create a tag with `git tag x.y.z.vyyyymmdd`, and push the new commits and tag to the remote.
- draft a new release, attach all artifacts and create release notes.
- after the sucessfull release, on the master run `mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -DnewVersion="x.y.z+1.qualifier"` and push that to origin.