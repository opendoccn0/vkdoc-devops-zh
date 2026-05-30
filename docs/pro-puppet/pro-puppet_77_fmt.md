# 排版后的文本

`defaultprovider.ancestors.include?` (`Puppet::Provider::ParsedFile`) `@resource.class.defaultprovider.default_target` `nil` `end` `end`

在我们的类型中，我们创建了一个代码块 `Puppet::Type.newtype(:shells)`，用于创建一个新类型，我们将其命名为 `shells`。在代码块内部，我们定义了一个 `@doc` 字符串。正如我们之前所见，这应包含该类型的文档；在本例中，我们包含了一个正在运行的 `shells` 资源的示例。

我们还使用了 `ensurable` 语句来创建我们在之前类型中见过的基本创建、删除和确保存在结构。

接着，我们定义了一个名为 `shell` 的新参数，该参数将包含我们要管理的 shell 的名称：

```ruby
newparam(:shell) do
  desc "要管理的 shell"
  isnamevar
end
```

我们还使用了之前见过的另一个 Puppet 自动魔法 `isnamevar`，使该参数成为此类型的名称变量。

最后，在我们的类型中，我们指定了一个可选参数 `target`，它允许我们覆盖 `shells` 文件的默认位置（通常是 `/etc/shells`）。

`target` 参数是可选的，仅在 `shells` 文件不位于 `/etc/` 目录下时才需要指定。它使用 `defaultto` 结构来指定该参数的默认值为 `default_target` 变量的值，我们将在 provider 中设置该变量。

#### Shells Provider

现在让我们来看 清单 10-9 中的 `shells` provider。

***清单 10-9***. `shells` provider

```ruby
require 'puppet/provider/parsedfile'
shells = "/etc/shells"
Puppet::Type.type(:shells).provide(:parsed, :parent => Puppet::Provider::ParsedFile, :default_target => shells, :filetype => :flat) do
  desc "使用 ParsedFile 类的 shells provider"
  text_line :comment, :match => /^#/;
  text_line :blank, :match => /^\s*$/;
  record_line :parsed, :fields => %w{name}
end
```

与其他 provider 不同，`ParsedFile` provider 存储在一个名为 `parsed.rb` 的文件中，该文件位于 provider 的目录下，这里位于：

```
custom/lib/puppet/provider/shells/parsed.rb
```

该文件需要命名为 `parsed.rb`，以便 Puppet 能加载相应的 `ParsedFile` 支持（而其他 provider 则需要以 provider 本身命名）。

在我们的 provider 中，首先需要在 provider 顶部使用 Ruby `require` 语句引入 `ParsedFile` provider 的代码：

```ruby
require 'puppet/provider/parsedfile'
```

然后，我们将一个名为 `shells` 的变量设置为 `/etc/shells` 文件的路径。稍后我们将用到这个变量。

接着，我们告诉 Puppet 这是一个名为 `shells` 的 provider。我们指定的 `:parent` 值告诉 Puppet，该 provider 应继承 `ParsedFile` provider 并使其功能可用。然后，我们将 `:default_target` 变量指定为我们刚刚创建的 `shells` 变量。这告诉 provider，除非被资源中的 `target` 属性覆盖，否则其操作的文件是 `/etc/shells`。

接下来，我们使用 `desc` 方法为我们的 provider 添加一些文档。

provider 中的后续几行是 `ParsedFile` provider 的核心。它们告诉 Puppet 如何操作目标文件以添加或删除所需的 shell。前两行都称为 `text_line`，分别告诉 Puppet 如何匹配配置文件中的注释和空行。对于可能包含空行或注释的任何文件，你都应该指定这些：

```ruby
text_line :comment, :match => /^#/;
text_line :blank, :match => /^\s*$/;
```

我们指定这些是为了告诉 Puppet 忽略这些不重要的行。`text_line` 行的构造方式是：指定要匹配的行类型（注释或空白），后跟一个指定要匹配内容的正则表达式。

下一行执行对 `/etc/shells` 文件中相关配置行的解析：

```ruby
record_line :parsed, :fields => %w{name}
```

`record_line` 解析每一行并将其划分为字段。在我们的案例中，我们只有一个字段 `name`。这里的 name 就是我们要管理的 shell。因此，如果我们指定以下内容：

```puppet
shells { '/bin/anothershell':
     ensure => present,
}
```

Puppet 就会使用该 provider，通过解析 `/etc/shells` 文件的每一行并检查 `/bin/anothershell` 是否已存在，来添加 `/bin/anothershell`。如果已存在，Puppet 将不做任何操作。如果不存在，Puppet 会将 `anothershell` 添加到文件中。

如果我们将 `ensure` 属性改为 `absent`，Puppet 将遍历文件，并在存在时移除 `anothershell`。

这是 `ParsedFile` provider 一个非常简单的示例。Puppet 附带的某些其他 provider，例如 `cron` 类型，展示了你可以借助 `ParsedFile` provider 辅助程序完成的高级操作。

### 一个更复杂的类型和 Provider

本节将演示一个稍微复杂一些的类型和 provider，用于管理 HTTP 身份验证密码文件。它也是一个类似的 ensurable 类型和 provider，但包含了更复杂的组件。

#### `httpauth` 类型

我们先来看 清单 10-10 中展示的 `httpauth` 类型。

***清单 10-10***. `httpauth` 类型

```
Puppet::Type.newtype(:httpauth) do
    @doc = "管理 HTTP Basic 或 Digest 密码文件。" +
           "    httpauth { 'user':                     " +
           "      ensure         => present,                   " +
           "      file               => '/path/to/password/file',    " +
           "      password    => 'password',              " +
           "      mechanism => basic,                  " +
           "    }                                      "

    ensurable do
       newvalue(:present) do
          provider.create
       end

       newvalue(:absent) do
          provider.destroy
       end

       defaultto :present
    end

    newparam(:name) do
       desc "要管理的用户名。"

       isnamevar
    end

    newparam(:file) do
       desc "要管理的 HTTP 密码文件。如果不存在，则创建它。"
    end

    newparam(:password) do
       desc "明文密码。"

    end

    newparam(:realm) do
       desc "域 - 默认为 nil，主要用于 Digest 身份验证。"

       defaultto "nil"
    end

    newparam(:mechanism) do
       desc "要使用的身份验证机制 - basic 或 digest。默认为 basic。"

       newvalues(:basic, :digest)

       defaultto :basic
    end

    # 确保始终指定密码
    validate do
       raise Puppet::Error, "您必须为用户指定密码。" unless @parameters.include?(:password)
    end
 end
```

在 `httpauth` 类型中，我们管理了多个属性，主要是用户、密码和密码文件。我们还提供了一些相关信息，例如域（HTTP Digest 身份验证值）和我们将要使用的机制（Basic 或 Digest 身份验证）。

首先，注意我们在 `ensurable` 方法中添加了一些代码。在本例中，我们告诉 Puppet 有关 `ensure` 属性操作的一些细节。我们为每个状态 `present` 和 `absent` 指定了 provider 中应被调用的具体方法；在本例中，它们分别是 `create` 和 `destroy`。我们还指定了 `ensure` 属性的默认行为。这意味着，如果使用此方法时我们省略了 `ensure` 属性，`httpauth` 资源将假定其值为 `present`。然后资源会检查我们要管理的用户是否存在，如果用户不存在，资源将创建它。

清单 10-10 还演示了其他一些有用的方法。第一个是 `defaultto` 方法，它为参数或属性指定默认值。如果资源未指定此属性，`Puppet` 将使用此默认值进行填充。另一个方法是 `newvalues`，它允许你指定该参数或属性可接受的值。在清单 10-10 中，你可以看到 `newvalues` 方法指定的 `mechanism` 参数接受 `basic` 或 `digest` 两个值。最后，我们可以看到，如果在未指定 `password` 属性的情况下定义了 `httpauth` 资源，我们会使用 `validate` 方法返回错误。

### `httpauth` 提供者

现在我们来查看 `httpauth` 类型的提供者，如清单 10-11 所示。

**清单 10-11**。`httpauth` 提供者

```ruby
begin
    require 'webrick'
rescue
    Puppet.warning "你需要安装 WEBrick 库来管理 HTTP 认证文件。"
end

Puppet::Type.type(:httpauth).provide(:httpauth) do
    desc "管理 HTTP 基本和摘要认证文件"

    def create
        # 在 mech 方法打开的文件中创建用户
        @htauth.set_passwd(resource[:realm], resource[:name], resource[:password])
        @htauth.flush
    end

    def destroy
        # 在 mech 方法打开的文件中删除用户
        @htauth.delete_passwd(resource[:realm], resource[:name])
        @htauth.flush
    end

    def exists?
        # 检查文件是否存在
        if File.exists?(resource[:file])
            # 如果文件存在则打开
            mech(resource[:file])

            # 检查用户是否存在于文件中
            cp = @htauth.get_passwd(resource[:realm], resource[:name], false)

            # 检查当前密码是否与预期密码匹配
            return check_passwd(resource[:realm], resource[:name], resource[:password], cp)
        else
            # 如果文件不存在则创建
            File.new(resource[:file], "w")
            mech(resource[:file])
            return false
        end
    end

    # 打开密码文件
    def mech(file)
        if resource[:mechanism] == :digest
            @htauth = WEBrick::HTTPAuth::Htdigest.new(file)
        elsif resource[:mechanism] == :basic
            @htauth = WEBrick::HTTPAuth::Htpasswd.new(file)
        end
    end

    # 检查密码是否匹配
    def check_passwd(realm, user, password, cp)
        if resource[:mechanism] == :digest
            WEBrick::HTTPAuth::DigestAuth.make_passwd(realm, user, password) == cp
        elsif resource[:mechanism] == :basic
            # 无法询问 webbrick，因为它使用随机种子
            password.crypt(cp[0,2]) == cp
        end
    end
end
```

这个提供者比我们之前见过的都要复杂。我们仍然有处理 Puppet 可管理能力的方法：`create`、`destroy` 和 `exists?`，但我们还增加了操作密码文件的方法。

我们的提供者首先检查 Webrick 库是否存在，因为操作 HTTP 密码文件需要用到它。如果该库不存在，提供者将无法运行。幸运的是，Webrick 通常存在于大多数 Ruby 发行版中。

![image](img/sq.jpg) **提示**：除了依赖 Webrick 库，我们还可以使用 Puppet 的特性功能。你可以在 `https://github.com/puppetlabs/puppet/blob/master/lib/puppet/feature/base.rb` 中看到一些相关示例。该功能允许你根据某些能力是否存在来启用或禁用特性。明显的限制是，这种方法需要向 Puppet 核心添加新特性，而不仅仅是添加新的类型或提供者。

我们的提供者接下来拥有三个可管理方法。`create`和`destroy`方法相对简单。

它们使用 Webrick 库中的方法来设置或删除由资源管理的 HTTP 密码文件中指定的密码。这里通过`resource[:file]`值来引用该文件，该值通过在`httpauth`资源中设置`file`属性来控制，示例如下：

```puppet
httpauth { 'bob':
  file      => '/etc/apache2/htpasswd.basic',
  password  => 'password',
  mechanism => basic,
}
```

最后，你还会在`create`和`destroy`方法中看到我们调用了`flush`方法。它可以刷新缓冲区并写入我们的更改。

`exists?`方法更为复杂，它调用了几个辅助方法来检查用户和密码是否已存在，以及如果存在，当前密码与预期密码是否匹配。

### 测试类型和提供者

与事实（facts）一样，你的类型和提供者也可以进行测试。最佳做法是将它们添加到开发或测试环境中的模块中，并启用`pluginsync`，在生产环境使用之前先在此处测试。例如，我们将`HTTPAuth`类型添加到一个名为`httpauth`的模块中，首先添加所需目录：

```bash
$ mkdir –p /etc/puppet/modules/httpauth/{manifests,files,templates,lib}
$ mkdir –p /etc/puppet/modules/httpauth/lib/{type,provider}
$ mkdir –p /etc/puppet/modules/httpauth/lib/provider/httpauth
```

然后将类型和提供者复制到相应目录：

```bash
# cp type/httpauth.rb /etc/puppet/modules/lib/type/httpauth.rb
# cp provider/httpauth.rb /etc/puppet/modules/lib/provider/httpauth/httpauth.rb
```

当 Puppet 运行时（并启用了`pluginsync`），它会在这些目录中找到你的类型和提供者，部署它们，并使它们可用于你的 Puppet 清单中。关于自动化测试，请参考核心 Puppet 中的 Rspec 示例（`https://github.com/puppetlabs/puppet/tree/master/spec`）。

## 编写自定义函数

我们要探讨的最后一种自定义 Puppet 代码是函数。你在本书中已经见过许多函数；例如，我们使用过的`include`、`notice`和`template`都是函数。在 Puppetlabs 的`stdlib`模块（`http://forge.puppetlabs.com/puppetlabs/stdlib`）中可以找到更多函数，这是编写自己的函数之前应该首先查阅的地方，也是学习如何编写函数的好起点。使用`stdlib`中的函数（例如`validate_bool`、`validate_hash`和`validate_array`）是使模块更易于使用的简单方法。

函数有两种类型：语句（statements）和右值（rvalues）。语句（例如`fail`函数，它会因解析错误而停止 Puppet 运行）执行某些操作；而右值函数则是传递一个值，由函数处理并返回一个值。`split`函数（解析字符串并返回数组元素）就是右值函数的一个示例。

![image](img/sq.jpg) **注意**：请记住，函数在 Puppet 主服务器上执行。它们只能访问主服务器上包含的资源和数据。

作为示例，我们将编写一个简单的函数并将其分发到代理节点。与插件类似，我们可以使用`pluginsync`将函数分发到代理节点；它们存储在

```
custom/lib/puppet/parser/functions
```

包含函数的文件必须以其包含的函数命名；例如，`template`函数应包含在`template.rb`文件中。

让我们在清单 10-12 中看一个简单的函数。

***清单 10-12***。SHA512 函数

```ruby
Puppet::Parser::Functions::newfunction(:sha512, :type => :rvalue, :doc => "从提供的字符串返回 SHA1 哈希值。") do |args|

    require 'sha1'
    Digest::SHA512.hexdigest(args[0])
  end
```

Puppet 包含一个名为`sha1`的现有函数，它可以从提供的字符串生成 SHA1 哈希值。

在清单 10-12 中，我们更新了该函数以支持 SHA512。让我们来分析这个函数。要创建该函数，我们调用`Puppet::Parser::Functions::newfunction`方法并向其传递一些值。首先，我们将函数命名为`sha512`。然后我们指定函数类型，这里使用了`rvalue`，表示这是一个会返回值的函数。如果我们完全不指定类型，Puppet 会假定该函数是一个语句。最后，我们指定一个`:doc`字符串来为函数提供文档说明。

`newfunction`代码块接收传入的参数并进行处理，首先通过引入`sha1`库来添加对 SHA 哈希的支持，然后将参数传递给`hexdigest`方法。由于这是一个`rvalue`函数，它会将生成的哈希值作为函数结果返回。

![image](img/sq.jpg) **注意** `newfunction`代码块返回的最后一个值将作为`rvalue`返回给 Puppet。

我们之前提到过，函数在 Puppet 主服务器上运行。这意味着你只能访问主服务器上可用的资源和数据；但这其中包含了一些非常有用的信息，特别是事实数据。你可以在函数中使用`lookupvar`函数来查找并使用事实的值，如下所示：

```lookupvar('fqdn')
```

将`fqdn`替换为你想要查找值的那个事实的名称。

你可以看到，仅需几行代码就能创建功能非常强大的函数，这有多简单。我们建议查看现有的函数（其中大多数都非常简洁），以此作为创建第一个函数的起点。一些常见的函数包括操作路径、正则表达式和替换的工具函数，以及从外部源检索数据的函数。有许多示例（很多在 GitHub 上，或可通过谷歌搜索）可供你复制或根据自身环境进行调整。

创建函数后，你应该测试它是否能正确工作。有几种方法可以做到这一点。首先，你可以通过使用 Ruby 执行函数文件来进行一些基本测试，如下所示：

```$ ruby –rpuppet sha512.rb
```

该命令会加载 Puppet 库（主机上必须已安装 Puppet），然后运行包含我们在清单 10-12 中创建的函数的文件。运行结果能让我们确定文件是否能无错误地解析。但它不能告诉我们函数是否执行正确。

![image](img/sq.jpg) **提示** 你可以在函数中使用 `raise Puppet::ParseError, "raise this error"` 来引发错误。将 `"raise this error"` 替换为你想要抛出的错误文本。

我们还可以使用 Ruby IRB（交互式 Ruby Shell）来确认我们的函数是否正确定义：

```$ irb
irb> require 'puppet'
=> true
irb> require '/tmp/sha512.rb'
=> true
irb> Puppet::Parser::Functions.function(:sha512)
=> "function_sha512"
```

这里我们启动了`irb`，然后引入了 Puppet 和我们的新函数。接着我们确认 Puppet 能找到该新函数，并且它被解析为一个正确的函数。

测试函数的最佳方法是将其用在清单（manifest）中，而最简单的方法是将你的函数添加到 Puppet 的`libdir`中，然后运行一个独立的清单。假设 Puppet 已安装，首先找到你的`libdir`：

```$ sudo puppet –configprint | grep 'libdir'
/var/lib/puppet/lib
```

然后创建一个目录来存放我们的函数：

```$ sudo mkdir -p /var/lib/puppet/lib/puppet/parser/functions
```

复制我们的函数：

```$ sudo cp sha512.rb /var/lib/puppet/lib/puppet/parser/functions
```

创建一个清单来执行我们的新函数：

```$ cat /tmp/sha.pp
$hash = sha512("test")
notify { $hash: }
```

最后运行该函数：

```markdown
```$ puppet /tmp/sha.pp
notice: ee26b0dd4af7e749aa1a8ee3c10ae9923f618980772e473f8819a5d4940e0db27ac185f8a0e1d5f84f88bc887fd67b143732c304cc5fa9ad8e6f57f50028a8ff
notice: /Stage[main]//Notify[ee26b0dd4af7e749aa1a8ee3c10ae9923f618980772e473f8819a5d4940e0db27ac185f8a0e1d5f84f88bc887fd67b143732c304cc5fa9ad8e6f57f50028a8ff]/message: defined 'message' as 'ee26b0dd4af7e749aa1a8ee3c10ae9923f618980772e473f8819a5d4940e0db27ac185f8a0e1d5f84f88bc887fd67b143732c304cc5fa9ad8e6f57f50028a8ff'
```

你可以看到，我们的`notify`资源返回了由`sha512`函数生成的一个 512 位哈希值。

![image](img/sq.jpg) **注意** 你可以通过在被调用的函数名前加上`function_`来从另一个函数中调用它；例如，`function_notice`。

## 总结

在本章中，你学习了如何使用自己的自定义类型、提供程序、函数和事实来扩展 Puppet 和 Facter。我们演示了如何：

*   配置 Puppet 在你的模块中分发自定义事实

*   编写你自己的自定义事实

*   测试新的自定义事实

*   使用外部事实

*   使用两种`ensure`风格的类型和提供程序

*   使用`ParsedFile`类型和提供程序编辑简单的配置文件

*   编写 Puppet 函数

*   测试 Puppet 函数

此外，还有许多 Puppet 的扩展和附加示例可供添加到你的 Puppet 安装中，或者作为如何开发特定扩展的示例。一个寻找这些示例的好起点是 GitHub (`http://www.github.com`)。

## 资源

*   添加自定义事实：`http://docs.puppetlabs.com/guides/custom_facts.html`

*   Try Ruby 在线教程：`http://tryruby.org/`

*   Learn to Program 在线教程：`http://pine.fm/LearnToProgram/`

*   *Programming Ruby*：`http://ruby-doc.org/docs/ProgrammingRuby/`

*   *Beginning Ruby*：`http://beginningruby.org/`

*   创建自定义类型：`http://docs.puppetlabs.com/guides/custom_types.html`

*   资源类型创建的完整示例：`http://docs.puppetlabs.com/guides/complete_resource_example.html`

*   详细的提供程序开发文档：`http://docs.puppetlabs.com/guides/provider_development.html`

*   *Puppet Types and Providers*，作者 Dan Bode 和 Nan Liu：`http://www.amazon.com/Puppet-Types-Providers-Dan-Bode/dp/1449339328`

*   编写你自己的函数：`http://docs.puppetlabs.com/guides/custom_functions.html`

*   为 Puppet 编写测试：`http://projects.puppetlabs.com/projects/puppet/wiki/Development_Writing_Tests`
```