
##How to update this repository

To update this repository with the latest LoopBack generated files, simply run
`make` from the project root.

```
cd loopback-sandbox
make
# when asked for the application name, press <enter>
```

##The selfupdate target

The [`selfupdate`][selfupdate-target] target in [`Makefile`][makefile] performs
the following:

- Stores `Makefile` and `README.md` in a temporary directory
- Scaffolds a new LoopBack project (**make sure you have the latest LoopBack
  installed - `slc update`**)
- Restores the stored `Makefile`` and `README.md` files
- Cleans up the temporary directory

[makefile]: https://github.com/strongloop/loopback-sandbox/blob/feature/selfupdate-script/Makefile
[selfupdate-target]: https://github.com/strongloop/loopback-sandbox/blob/feature/selfupdate-script/Makefile#L6
[wiki-issues]: https://github.com/strongloop/loopback/wiki/Issues
