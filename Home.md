As of 2024-10-02 the changes in this repo have been upstreamed (https://isabelle.sketis.net/repos/isabelle/rev/9c2628a73a3a, https://isabelle.sketis.net/repos/isabelle/rev/aa77be3e8329), marking this repo and the steps described here unnecessary.

# Isabelle Language Server

I have spent the last 3 months or so trying to improve the Isabelle/VSCode experience for my bachelor's thesis. In the process, many changes were made to both the underlying language server, as well as the accompanying VSCode extension.

The plan is to eventually merge these changes into upstream Isabelle, but I cannot say when that will happen. For now, this repository hosts my changes, which are based on the `Isabelle2024` release.

## Setup

```sh
git clone https://gitlab.lrz.de/ls21/isabelle-language-server.git
cd isabelle-language-server
# (optional but recommended) to keep this fork separate from other Isabelle instances on your system
echo "isabelle-language-server" >> ./etc/ISABELLE_IDENTIFIER
./Admin/init
```
Lastly, you will need to add the `isabelle-language-server/bin` directory to your PATH, or fully qualify the path every time.

Also note that the first time you open a HOL theory, it will first have to build HOL, which will take a bit. To do so manually beforehand, you can run:
```
./bin/isabelle build -b HOL
```

## VSCode

The VSCode extension is an Isabelle component which typically just gets downloaded from the Isabelle servers. Since my version of the extension is not on the servers yet, you will have to manually build it and insert the component. Isabelle components live within `~/.isabelle/contrib`, and the information on the components' version lives in `isabelle-language-server/Admin/components/main`.

To build the extension, use the `isabelle component_vscode_extension` subcommand. Thus, to set up this fork's VSCode:

1. run `isabelle component_vscode_extension -D ~/.isabelle/contrib/`\
    This command should create a `vscode_extension-**DATE**` where `**DATE**` is the current date.
2. edit `Admin/components/main`\
    Line 41: change `vscode_extension-20230206` to whatever directory name was created with the last command.

Alternatively you may also use this automatic script, **but note that it might destroy Isabelle/VSCode for other instances of Isabelle**:
```sh
isabelle component_vscode_extension -D ~/.isabelle/contrib/
rm -rf ~/.isabelle/isabelle-language-server/vscode/extensions/
rm -rf ~/.isabelle/contrib/vscode_extension-20230206/
rm -rf ~/.isabelle/contrib/vscode_extension-20230206.tar.gz
mv ~/.isabelle/contrib/vscode_extension-* ~/.isabelle/contrib/vscode_extension-20230206
```

## Neovim

Accompanying the changes from this repository, there is also a Neovim plugin implementing a language client. For the setup, refer to <https://github.com/Treeniks/isabelle-lsp.nvim/tree/isabelle-language-server>.