# 运行 `librarian-puppet show`

```
$ librarian-puppet show
puppetlabs/apache (0.8.1)
puppetlabs/stdlib (4.1.0)
ripienaar/concat (0.2.0)
```

如您所见，`librarian-puppet` 消除了将 Forge 中的模块添加到版本控制中的需要，只要您将 `Puppetfile` 和 `Puppetfile.lock` 保持在版本控制中即可。这将帮助您跟踪所使用的模块版本，并让您轻松地在开发中试验更新的版本。接下来，我们将介绍一个类似的工具，名为 `r10k`。

## R10K

`r10k`（`https://github.com/adrienthebo/r10k`）由 Puppetlabs 员工 Adrien Thebo 编写，旨在作为 `librarian-puppet` 的替代品。与 `librarian-puppet` 一样，它支持相同的 `Puppetfile` 语法。`R10K` 旨在支持动态环境，其功能类似于 `librarian-puppet`。Adrien 的博客详细介绍了构建 `r10k` 的原因（`http://somethingsinistral.net/blog/rethinking-puppet-deployment/`），并且是学习它的好起点。

`r10k` 可以通过 RubyGems 安装：

```
$ gem install r10k
```

接下来，您需要将 Git 仓库修改为略微不同的布局。与 `librarian-puppet` 一样，`r10k` 希望管理模块目录，因此您需要从模块目录中删除所有模块，并将 `/modules` 添加到您的 `.gitignore` 中。接下来，将您的自定义模块放在一个不同的目录中，我们将其称为 `site`。最后，将一个 `Puppetfile` 放在仓库的根目录中。`Puppetfile` 应包含您从 Puppet Forge、GitHub 或内部 Git 仓库使用的公共模块列表。您的仓库布局应类似于 清单 8-11。

**清单 8-11**  r10k 布局

```
$ tree -L 1 .
|-- manifests
|-- modules
|-- Puppetfile
|-- README.md
`-- site
```

接下来，我们需要配置 `r10k` 以使用我们的仓库，这可以通过更新 清单 8-12 中的 `myrepo` 远程仓库来完成。

**清单 8-12**  配置 r10k

```
$ cat /etc/r10k.yaml
# The location to use for storing cached Git repos
:cachedir: '/var/cache/r10k'
 
# A list of git repositories to create
:sources:
  # This will clone the git repository and instantiate an environment per
  # branch in /etc/puppet/environments
  :myorg:
    remote: 'git@github.com:my-org/puppet-repo'
    basedir: '/etc/puppet/environments'
# This directory will be purged of any directory that doesn't map to a
# git branch
:purgedirs:
  - '/etc/puppet/environments'
```

假设我们已经按照第 3 章中所述配置了 Puppet 的动态环境，现在我们可以运行 `r10k` 的 `deploy` 命令（清单 8-13）。

**清单 8-13**  运行 r10k 的 `deploy` 命令

```
$ r10k deploy environment
 
$ ls -l /etc/puppet/environments/
total 8
drwxr-xr-x 6 root root 4096 Aug 24 21:18 master
drwxr-xr-x 6 root root 4096 Aug 24 21:19 refactor_for_r10k
```

如您从 清单 8-13 中所见，`/etc/puppet/environments/` 现在包含了 Git 仓库中的每个分支，并且每个环境中的 `modules` 目录包含了该分支的 `Puppetfile` 中指定的模块。既然我们已经探讨了简化 Puppet 部署的选项，下面我们来研究一些有助于我们编写更好 Puppet 模块的工具。首先是 `puppet-lint`。

## Puppet-lint

`Puppet-lint`（`http://puppet-lint.com/`）是 Tim Sharpe 编写的另一个工具，旨在帮助开发人员使 Puppet 代码与 Puppet 风格指南（`http://docs.puppetlabs.com/guides/style_guide.html`）保持一致。它可以很方便地通过 RubyGems 安装：

```
$ gem install puppet-lint
```

安装完成后，您只需运行 `puppet-lint` 即可。在清单 8-14 中，我们克隆了 `puppetlabs/rsync` 模块并运行了 `puppet-lint`。您可以看到它有很多风格指南违规项，我们现在可以轻松修复它们。

**清单 8-14**  运行 `puppet-lint`

```
$ puppet-lint --with-filename manifests
manifests/server.pp - WARNING: line has more than 80 characters on line 55
manifests/server/module.pp - WARNING: line has more than 80 characters on line 15
manifests/server/module.pp - WARNING: line has more than 80 characters on line 16
manifests/server/module.pp - WARNING: line has more than 80 characters on line 18
manifests/server/module.pp - WARNING: line has more than 80 characters on line 19
manifests/server/module.pp - WARNING: line has more than 80 characters on line 20
manifests/server/module.pp - WARNING: line has more than 80 characters on line 21
manifests/get.pp - WARNING: line has more than 80 characters on line 11
manifests/get.pp - WARNING: line has more than 80 characters on line 69
manifests/get.pp - WARNING: line has more than 80 characters on line 72
manifests/get.pp - WARNING: line has more than 80 characters on line 74
manifests/get.pp - WARNING: indentation of => is not properly aligned on line 67
```

有关检查项的完整列表，请参阅 `http://puppet-lint.com/checks/`。要禁用某些检查，您可以将其添加到 `~/.puppet-lint.rc`。最常见的添加到 `.rc` 文件中的检查是 `--no-80chars-check`。

![image](img/sq.jpg) **注意** 将 `puppet-lint` 检查添加到您的部署流程中是个好主意。如果您使用 Git，可以将其添加为预提交钩子；或者，如果您将 Puppet 代码放在持续集成中，可以添加一个 lint 检查。

## 测试模块

现在我们的代码遵循了 Puppet 风格指南，我们希望确保它按预期工作。随着模块变得越来越复杂并支持大量配置选项，您将需要进行测试以确保代码更改不会引入回归。在本节中，我们将探讨的测试工具包括 `rspec-puppet`、`TravisCI` 和 `rspec-system`。

### rspec-puppet

`rspec-puppet`（`http://rspec-puppet.com/`）是 Tim Sharpe 的另一个工具，旨在帮助测试 Puppet 清单。`rspec-puppet` 可以通过 RubyGems 安装。

```
$ gem install rspec-puppet
```

作为示例，我们将为 `pdxcat/collectd` 模块添加测试（清单 8-15）。

**清单 8-15**  克隆 `collectd` 模块

```
$ git clone git://github.com/pdxcat/puppet-module-collectd.git
$ cd puppet-module-collectd
```

我们需要做的第一件事是进行一些设置。为了引导我们的开发环境，我们将从已有测试的模块中复制一个 `Gemfile` 进行管理（清单 8-16）。

**清单 8-16**  添加 Gemfile

```
$ wget https://raw.github.com/puppetlabs/puppetlabs-mysql/master/Gemfile
$ gem install bundler
$ bundle install
```

Bundler 将安装 `Gemfile` 中定义的所有测试工具（清单 8-17）。

**清单 8-17**  Gemfile 的内容

```
$ cat Gemfile
source 'https://rubygems.org'
 
group :development, :test do
  gem 'rake',                    :require => false
  gem 'rspec-puppet',            :require => false
  gem 'puppetlabs_spec_helper',  :require => false
  gem 'rspec-system',            :require => false
  gem 'rspec-system-puppet',     :require => false
  gem 'rspec-system-serverspec', :require => false
  gem 'serverspec',              :require => false
  gem 'puppet-lint',             :require => false
end
 
if puppetversion = ENV['PUPPET_GEM_VERSION']
  gem 'puppet', puppetversion, :require => false
else
  gem 'puppet', :require => false
end
 
# vim:ft=ruby
```

我们还需要一个 `Rakefile`（清单 8-18）。

```

```markdown
