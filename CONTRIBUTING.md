# Publishing a package

1. Create `packages/<name>/<version>/main.nxs`.
2. Use only NXS commands accepted by the current Nexus interpreter.
3. Add a line to `index.nexrepo` using the exact field format:
   `name|version|description|https://raw.githubusercontent.com/OWNER/nexus-packages/main/packages/NAME/VERSION/main.nxs`
4. Keep package names to ASCII letters, digits, `-`, and `_`.
5. Use a new version directory for every release.
6. Test installation and launch in Nexus before publishing.
