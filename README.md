<div align="center">

# asdf-zrok [![Build](https://github.com/openziti/zrok/actions/workflows/build.yml/badge.svg)](https://github.com/openziti/zrok/actions/workflows/build.yml) [![Lint](https://github.com/openziti/zrok/actions/workflows/lint.yml/badge.svg)](https://github.com/openziti/zrok/actions/workflows/lint.yml)

[zrok](https://github.com/openziti/zrok) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [asdf-zrok  ](#asdf-zrok--)
- [Contents](#contents)
- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

**TODO: adapt this section**

- `bash`, `curl`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add zrok
# or
asdf plugin add zrok https://github.com/carnei-ro/asdf-zrok.git
```

zrok:

```shell
# Show all installable versions
asdf list-all zrok

# Install specific version
asdf install zrok latest

# Set a version globally (on your ~/.tool-versions file)
asdf global zrok latest

# Now zrok commands are available
zrok
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/carnei-ro/asdf-zrok/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [Leandro Carneiro](https://github.com/carnei-ro/)
