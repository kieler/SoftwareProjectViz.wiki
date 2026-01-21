To release a new version of SPViz, the bundle versions of the Java code for the language server and Eclipse plugins need to be updated.

- check out the version that should be the new release on a new local branch named `releases-YYYY-MM-x.y.z`.
- run `mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -DnewVersion="x.y.z.vyyyymmdd"` in `build/` and commit that change
- update the [update site](https://github.com/kieler/SoftwareProjectViz/blob/main/build/de.cau.cs.kieler.spviz.repository/siteTemplate/index.html) to reflect the release and commit the changes
- locally build the repository via Maven and test it.
- Adapt this following step to the future new way of uploading content on our servers or adapt this release process to upload the repository to GH Pages or similar. For now, ask the users to download the updatesite zip and install the content from that local update site. (Upload release update site to https://rtsys.informatik.uni-kiel.de/~kieler/updatesite/softwareprojectviz/x.y.z.vyyyymmdd/)
- afterwards, push the new commits to the remote.
- draft a new release, let GitHub generate a new tag vx.y.z, attach all artifacts, and create release notes. (TODO for next time: the repository zip name is incorrect in the release workflow and therefore does not correctly upload the artifact to the release. It also in turn skips automatic upload of the CLI.
- after the successful release, on the master run `mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -DnewVersion="x.y.z+1.qualifier"` and push that to origin.