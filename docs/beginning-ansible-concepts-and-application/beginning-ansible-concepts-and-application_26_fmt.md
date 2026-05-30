# 锁好你的秘密：Vault

在前一章中，我们将数据库用户名和密码等凭证以纯文本形式存储。这就像在家中床头柜里存放大量金条，并指望闯入你家的盗贼找不到它一样。将那些凭证推送到版本控制系统，就如同在你房子上挂一个巨大的牌子，宣布“金子在这里”。我们不要这样做。

如果你确实拥有大量金条，我相信你要么会投资一个保险箱，要么会与你的银行经理洽谈，在银行使用一个安全的 Vault。其理念是，你可以将所有贵重物品放入一个由只有你能访问的密码或钥匙保护的盒子中——安全地远离窥探的目光。要访问它，你需要提供密钥或密码。这同样适用于你的数字秘密。

Vault 的一个缺点是，每次需要访问里面的东西时，你都必须亲自去取。数字世界也是如此，只不过它要容易得多，因为加密内容可以与你的代码一起存储。没有必要进行物理分离。

将那些凭证集中存储在 Ansible 剧本可访问的地方，并能被我们的剧本和配置模板使用，这对自动化至关重要——它使得我们的剧本能在几乎无需人工干预的情况下执行。

幸运的是，Ansible 开箱即用地提供了这样一个特性——毫不意外地被称为 Vault。一个 `Ansible vault` 是你磁盘上的一个普通文件，你可以用你喜欢的文本编辑器编辑它，但有一个关键区别。当你点击保存时，该文件会自动被强大的 AES-256 加密锁定。纯文本版本仅在编辑期间存在于内存 (RAM) 中，文件在保存到磁盘之前会立即再次加密——免受窥探。

`Ansible Vaults` 保护的是*静态*数据，Vault 的明文内容会在剧本执行期间被解密，所有使用的 `Ansible` 模块或插件都可以直接访问它们。

在开始之前，让我们先了解一下存在的两种 Vault 类型及其用途：

1.  **内联（Inline）** – 存储在普通纯文本 YAML 配置文件中的一个加密字符串。变量名等元数据以纯文本形式存储并可读，而秘密内容则被加密。

2.  **文件（File）** – 已加密为单个二进制块的文件；未先解密整个文件，无法读取任何内容。

在你的 `Ansible` 之旅中，你几乎肯定会同时用到两者，因为它们各有优缺点。例如，内联 vault 的一个绝佳用例是配置文件，例如存储 API 密钥。这是因为：

- 你的加密变量可以与未加密变量存储在一起，减少了认知负担。例如，加密密码与未加密用户名位于同一个文件中。

- 你可以使用 `git grep` 等功能在剧本中搜索变量名，并快速找到它们的定义位置。这对于完全加密的文件是不可能的。

另一方面，当你加密的数据不是配置文件而是数据文件时，完全加密的二进制文件则更有意义。如果你要存储诸如 TLS 密钥之类的东西，经常是这种情况。它的一些优点包括：

- 所有可以用运行时提供的密钥解密的 vault 都会被 `Ansible` 自动解密，使得数据可用于你所有的剧本。

- 加密的 vault 可以存在于使用它的代码旁边，例如在角色内部，并且可以是*文件*、*模板*或任何其他有效的 `Ansible` 文件，这意味着你的剧本可以在任务中像使用普通文件一样使用它，但在磁盘上静态存储时是安全加密的。

了解了这些背景知识后，我们可以深入探讨用于管理 vault 的命令：`ansible-vault`。

## 深入探索 Vault

### 创建你的第一个加密库

运行 `ansible-vault` 命令，我们可以看到有以下几个可用操作：

```
create           创建新的加密库文件
decrypt          解密加密库文件
edit             编辑加密库文件
view             查看加密库文件
encrypt          加密 YAML 文件
encrypt_string   加密字符串
rekey            重新设置加密库文件的密钥
```

其中一些操作的功能一目了然，例如 `create`（创建新加密库）；`decrypt`（解密）、`edit`（编辑）、`rekey`（重新生成密钥）或 `view`（查看）现有加密库；以及 `encrypt`（加密）现有文件，该操作会将明文文件转换为加密库。

另一个操作是 `encrypt_string`。前者都涉及加密库文件的管理——创建、编辑和查看加密库的内容；后者是一个有趣的操作，没有对应的 `view` 或 `decrypt` 操作。它用于创建我们所说的*内联加密库*值。我们稍后将详细探讨这些内容。

目前，我们先使用基本功能，通过 `ansible-vault` 命令创建并查看一个加密库文件：

```
> ansible-vault create my_vault.yml
New Vault password: test [enter]
Confirm New Vault password: test [enter]
```

在两次输入新密码后，你配置的文本编辑器（对我来说是 `vim`）将打开一个空文件。现在，你可以在此文件中输入任何内容。尝试输入一句难忘的短语。我输入的是“Ansible Vaults are so cool!”。保存文件并退出文本编辑器。

**提示**

如果你不熟悉 `vim`，可能需要查阅 [`https://medium.com/swlh/getting-started-with-vim-3f11fc4f62c4`](https://medium.com/swlh/getting-started-with-vim-3f11fc4f62c4) 上的入门指南。

之前我们声称，保存后该文件将自动使用 AES-256 加密。让我们通过查看刚刚创建的文件来确认这一点。为此，我们将使用仅打印文件内容的 `cat` 工具：

```
> cat my_vault.yml
$ANSIBLE_VAULT;1.1;AES256

6438666435303339653261306336663464313539643062640a386666343739366266306635643462
```

在这里，您会看到文件有一个*标题行*——文件中的第一行，定义了有关文件是什么以及如何理解它的一些元数据或信息。这个标题行告诉我们这是一个 Ansible 加密库，版本为 1.1，并使用 AES-256 加密方案。接下来是一系列数字，它们是您文件的加密内容。您输入的文本在生成的文件中是无法直接看到的。

要查看加密库的明文内容，您还需要使用 `ansible-vault` 命令来解密文件。系统会提示您输入创建加密库文件时使用的密码：

```
> ansible-vault view my_vault.yml
Vault password: test [enter]
Ansible Vaults are so cool!
```

如果需要，您可以使用 `ansible-vault edit` 命令随心所欲地修改此文件。这将再次要求您输入原始加密库密码，然后才能解密内容进行编辑：

```
> ansible-vault view my_vault.yml
Vault password: test [enter]
```

这将再次将您带入配置的文本编辑器，保存后，文件内容将像之前的 `create` 操作一样自动加密。

本节的关键点是：Ansible 加密库可以包含*任何*数据。加密库文件没有特定的格式——它只是一个加密容器，用于容纳您想要包含的几乎所有数据。通常情况下，内容是 YAML 文件，但并不总是如此。这使得它极其灵活。

您可以加密 Web 服务器的配置文件、数据库模式、网站内容，甚至 SSL 私钥，以及服务器所需的敏感二进制文件。实际上，几乎任何东西都可以。

### 加密库 ID

回到我们之前物理保险箱的类比，假设您已将物品放在银行的保险箱中。您前往银行并要求查看您的保险箱。您认为银行可能会问什么？您的账号、姓名，或其他某种方式，以便他们识别您有权访问哪个保险箱。您看，银行有数百个这样的保险箱，分属不同的客户。您仍然需要您的钥匙。但了解您的身份可以让他们引导您找到正确的保险箱，即您的钥匙能够打开的那个。

您可能在银行拥有多个这样的保险箱，每个都有自己唯一的标识符，例如编号。这就是加密库 ID 背后的概念——一种在众多加密库中识别特定加密库并请求相关密钥或密码短语以进行访问的方法。

Ansible vault 支持加密库 ID。它们非常强大。它们允许您拥有多个不同的身份，每个身份都有自己的密码短语，从而能够在您的 Ansible playbook 中分离关注点。这出于多种原因很有用：

1.  **访问控制** – 系统的某些区域可能会使用共享密钥，例如测试环境或错误报告 API 服务。团队中的许多开发人员可能有权访问此类凭据，但同时不需要访问公司网站的 TLS 密钥（这些密钥仅由一小部分开发人员部署）。

2.  **环境分离** – 知道您不可能将生产环境的凭据部署到测试系统可能会让人放心，尤其是在两个系统的安全态势差异很大时（这是常见情况）。

考虑到这一点，我们建议始终为您的 Ansible 加密库使用 `vault-id`——即使您只有一个也是如此。它允许您稍后扩展您的 playbook 和环境，而无需重构您现有的加密库、配置文件、部署工具和开发人员说明。

指定加密库 ID 的方法很简单。您可以随意命名，让我们从“example”开始。您还需要指定如何将加密库 ID 传递给程序。可以是以下之一：

1.  **提示（Prompt）** – Ansible 将在运行时提示您输入密码。这将是我们最常用的方法，因为它不需要我们将加密库密码存储在磁盘上的任何位置。

2.  **文件名（Filename）** – Ansible 将打开提供的文件名，并使用其内容作为加密库 ID 密码。这在自动化运行 Ansible playbook 时很有用，但需要注意，出于安全原因，不应将此文件写入磁盘。

3.  **脚本名称（Script name）** – Ansible 可以执行脚本来定位加密库 ID 密码。这允许与密钥管理系统、远程 API 或您可以编写脚本的任何其他内容集成。这是一个高级用例，需要开发工作。

像我们之前那样创建一个使用加密库 ID 的 Ansible 加密库的方法很简单。它将前面的元素组合起来：

```
$ ansible-vault create --vault-id example@prompt my_vaultid.yml
New vault password (example): mypassword
Confirm new vault password (example): mypassword
```

传递给 `ansible-vault` 命令的参数顺序很重要。操作（`create`、`decrypt`、`rekey` 等）必须出现在 `--vault-id` 之前，最后是文件名。

您会注意到，这个过程与之前几乎相同，但有一个显著的例外。这次，当 `ansible-vault` 要求您输入密码时，会出现标签 `example`。这是加密库 ID 名称的提示。这就是您在银行的保险箱标识符，而密码就是您的钥匙。

像之前一样，使用 `cat` 命令查看加密库文件的内容：

```
$ cat my_vaultid.yml
$ANSIBLE_VAULT;1.2;AES256;example

6234336635316433366134333661336635363238643735360a373363326432343736343565326366

3339613162663136350a613539666132303162343832383638323431306437653439626339396132
```

请注意，头行现在多了一个字段。在 `AES-256` 之后，我们看到了 `example` 这个 `vault-id` 标签。`Ansible` 正是通过这个标签知道在查找相关 `vault-id` 密码时应使用哪个标签。

现在我们来看看这个保险库的内容，操作方法与之前相同，只是这次传入了新的 `Vault ID`：

```
$ ansible-vault view --vault-id example@prompt my_vaultid.yml
Vault password (example): mypassword [enter]
```

同样地，`vault-id` 会出现在提示符中。这一点很重要。一旦你使用多个 `vault-id`，`Ansible` 会逐个提示你输入密码。标签就是用来区分你应该提供哪个密码的。例如，在运行 `playbook` 时，很可能会遇到多个 `Vault ID` 的提示：

```
Vault password (shared): mypassword
Vault password (webserver): mypassword
Vault password (database): mypassword
```

## 加密机密

关于解密的一点提醒：我们不使用 `ansible-vault` 的 `decrypt` 功能。运行 `decrypt` 时，保险库中加密的内容会被解密并以纯文本形式存储在磁盘上，且文件名不变。这几乎是我们永远不希望发生的情况。

### 配置文件

我们稍后会回过头来使用 `ansible vault` 文件；但首先，让我们探索一下 `ansible-vault` 的另一个功能，这可能是我们最常用的功能之一：`encrypt_string`。

这个简单命令背后的威力是巨大的。例如，以下两个内容完全相同的配置文件。第一个使用了 `ansible vault` 文件，而第二个使用了 `encrypt_string`：

```
> cat credentials_vault.yml
$ANSIBLE_VAULT;1.1;AES256;example
306561666466303136313562356365383364333331383663636633663630376562306539636561353663383234366339623438386334336635356630343538320a633335363966616330613937643264636136613333633334623730393830653166393065393339323634386335653931636131633230663235353764393463650a383164636332626133386135333566636132363735333539656664313938313732366661626335613865663363386532386165623366316461333832663263383930316538653732313535346464633838616133353333663030376533323764
> cat credentials.yml
username: admin
password: !vault |
$ANSIBLE_VAULT;1.1;AES256;example
656332666535336262623135363562323062613862326137326535313130653963336538316465356430383735393464666163386333663432376532666361650a356462343538316663303065656134376136656465646430346131366563346539306665393435336563306336323562306233663364373762616631376331340a3163646337653462613432376562666436393462613264313864656534313030
```

信不信由你，这两个文件的内容完全相同。它们都包含一个虚构系统的管理员用户名和密码。需要特别注意的是，`encrypt_string` 版本让我们能够看到变量名和内容，只有敏感部分（即密码本身）被加密了。

这为什么重要呢？想象一下这个场景。你接手了一个代码库，它已经庞大到拥有数千个文件；其中有 10000 行 `Ansible` 代码、变量、配置文件和机密。你在 `Ansible` 代码中到处引用那些看起来不存在的魔法变量名。你看，它们被连同对应的值一起，加密并锁在 `ansible vault` 文件里了。

你正在调试一个生产问题。这个变量名哪里都找不到，因为之前的开发者没有留下任何线索，只是简单地将其命名为“password”。真人真事！从哪里开始找？

1.  `git grep` 没有用；变量名被加密了。

2.  手动查看保险库名称也没用；你没有上下文将它们联系起来。

3.  剩下的只有开始一个一个地翻找保险库，希望你能找到一个名为“password”的变量。

为了防止这种情况，主要有两种途径：

1.  **语义化变量命名**，例如，`VAULT_DB_PASSWORD` 用来表示密码包含在名为 `db` 的保险库中。如果保险库命名不慎，这种方法很快就会陷入混乱。重命名一个保险库可能需要对整个代码库进行大规模的修改。

2.  **`encrypt_string`**——将键（`key`）以纯文本形式保留，让 `git grep` 重新变得好用，只加密敏感的值。

隆重介绍 `encrypt_string`。

#### 加密你的凭据

让我们回顾一下我们的数据库凭据。我们犯了一个新手错误，将它们以纯文本形式存储——读完本章之后，我们永远不会再这样做了，对吧？

让我们检查一下 `inventory/group_vars/all` 文件：

```
http_port: 80
https_port: 443
database:
host: db-001.local
name: wordpress
username: wordpress_rw
password: SomeSuperStrongPassword
root_password: EvenStrongerPassword
```

很明显，这些密码本身并不算强，但暂且不提这一点，它们还是以纯文本形式存储的。让我们使用 `ansible-vault encrypt_string` 功能将它们转换成加密字符串，同时保留它们被使用时所处的至关重要的上下文。

我们启动`encrypt_string`功能时不传入任何字符串。这可以确保我们正在加密的机密不会出现在命令历史中（如果不熟悉，可以试试输入`history`命令看看）。以这种方式启动时，`ansible-vault`会请求输入要加密的字符串，这样安全得多。

按照下面粗体所示的细节输入。方括号中的命令表示要按下的组合键，例如回车键或`ctrl-d`：

```
> ansible-vault encrypt_string --vault-id example@prompt
New vault password (example): test [enter]
Confirm new vault password (example): test [enter]
Reading plaintext input from stdin. (ctrl-d to end input)
SomeSuperStrongPassword
[ctrl-d]
!vault |
$ANSIBLE_VAULT;1.1;AES256;example

Encryption successful
```

刚才发生了什么？`encrypt_string`接收了两个输入：用于加密字符串的密码以及需要被加密的纯文本字符串。然后它输出一个格式特殊的加密字符串，其中包含了`Ansible`将其作为`vault`解密所需的所有信息。这个字符串与`Vault`文件完全相同。

现在，你可以复制整个字符串，并替换配置文件中原有的数据库密码，使其看起来像这样：

```
http_port: 80
https_port: 443
database:
host: db-001.local
name: wordpress
username: wordpress_rw
password: !vault |
$ANSIBLE_VAULT;1.1;AES256
363961303734313338636534353636633735326130663764636439303235333233393665393233656161613462623761386339353232383734316435636333300a326435376539316263373635616531303838326630376231346564373930663665656235303665383861633664653838383961326632313564353838663735660a30343663626361663435303233613063353131653633613765336363373164376339383762653734363936623833613265353561613931393230313564663539
root_password: EvenStrongerPassword
```

在尝试再次运行我们的`Ansible playbook`之前，请重复上述命令，也替换掉`root_password`的值。

> **注意**
>
> 对于所有使用相同`vault-id`的保险库文件，务必使用相同的`vault`密码；否则，`Ansible`将无法成功解密它们。

### 重新运行剧本

在运行剧本之前，我们必须告知 Ansible 我们正在使用机密库，以及在哪里可以找到机密库 ID 密码。当 ansible 首次遇到包含加密字符串的变量时，它会自动尝试解密该值；但是，如果我们没有传递正确的密钥，该过程将失败。

为此，我们可以再次使用命令行选项 `--vault-id`，它会告诉 Ansible 在运行剧本前询问相关的机密库密码：

```
> ansible-playbook --vault-id example@prompt provision.yml --limit databases
Vault password (example): [ctrl-c]
```

> **注意**：特殊组合键 `ctrl-c` 可取消当前命令，让我们返回到命令提示符。我们暂时还不想执行 Ansible 剧本。

由于机密库文件是我们剧本的核心组成部分，因此每次运行时都需要此密码。我们可以在 `ansible.cfg` 文件中添加一行，以确保始终请求此密码：

`ansible.cfg`：

```
[defaults]
inventory = inventory
stdout_callback = yaml
host_key_checking = false
vault_identity_list = example@prompt
```

现在，我们无需 `--vault-id` 参数即可执行剧本。Ansible 会自动通过提示获取机密库 ID `example` 的密码：

```
ansible-playbook provision.yml --limit databases
Vault password (example): test [enter]
```

### 为负载均衡器添加 SSL

现在我们为 WordPress 网站添加 SSL 支持。这需要存储私钥，私钥是高度敏感的——一旦拥有此密钥，就可以让网站冒充你的服务。它是你向网站访问者证明身份的依据。因此，必须将其妥善保管。

首先，我们必须生成 SSL 密钥。为此，我们将使用一种称为自签名证书的方式。这意味着它并非由受信任的证书颁发机构签名，而是由你自己签名。网络浏览器会识别出这一点并发出警告，因为它不具备与由证书颁发机构签发的证书相同的保证。这对于我们的示例网站来说是可以的，但不适用于生产环境。

为此，在控制器虚拟机上执行：

```
> openssl req -x509 -nodes -subj=/CN=lb-001.local -keyout website.key -out website.crt
Generating a RSA private key
..........................................................+++++
..............+++++
writing new private key to 'website.key'
```

不必过多担心此命令的语法，这超出了本书的范围。本质上，我们正在使用通用名称 `lb-001.local` 生成一个自签名 SSL 证书，以匹配负载均衡器的主机名。

这将创建两个文件：

1.  `website.crt` – 网站的公共证书。此证书不敏感，可以广泛共享，因此无需使用机密库进行保护。

2.  `website.key` – 私钥。需要将其部署到负载均衡器上。它很敏感，需要保护，因为任何有权访问它的人都可以冒充我们受信任的 Web 服务器。

上述命令导致私钥以未加密的形式存储在磁盘上。我们通常不会这样做，但出于自签名测试系统的目的，这是一个合理的权衡。通常情况下，人们会从证书颁发机构接收此密钥，并以与其敏感性相称的方式进行处理。

我们用于负载均衡器的应用程序 HAProxy，要求这些文件位于一个名为 PEM 文件的单个文件中。为了实现这一点，我们只需将这两个文件拼接（合并）成一个文件：

```
> cat website.crt website.key > website.pem
```

我们将直接加密这个新的 PEM 文件，从而得到一个完整的文件机密库。然后，将其移动到相应的角色中，并通过 Ansible 剧本中的 `copy` 模块进行部署。为此我们将使用第二个机密库 ID，以演示多个机密库 ID 是如何工作的。

现在就开始：

```
$ ansible-vault encrypt --vault-id website@prompt --encrypt-vault-id website website.pem
New vault password (example): test [enter]
Confirm new vault password (example): test [enter]
New vault password (website): test [enter]
Confirm new vault password (website): test [enter]
Encryption successful
```

这里要求你输入示例机密库 ID 密码，是因为我们之前在 `ansible.cfg` 文件中将其配置为默认值。用于加密的机密库 ID 是提供给 `--encrypt-vault-id` 的那个。

恭喜，你的私钥现在已使用机密库 ID `website` 加密在 Ansible 机密库中。让我们将这个新的机密库 ID 添加到执行剧本时请求的列表中。

编辑 `ansible.cfg` 并添加如下内容：

```
[defaults]
inventory = inventory
stdout_callback = yaml
host_key_checking = false
vault_identity_list = example@prompt, website@prompt
```

现在，是时候使用 Ansible 剧本将证书和私钥部署到负载均衡器了。首先，将文件移动到角色中：

```
> mkdir roles/load_balancer/files/
> mv website.pem roles/load_balancer/files/
```

然后修改剧本角色 `load_balancer` 的任务：

`roles/load_balancer/tasks/main.yml`：

```
- name: Install HAProxy
  apt:
    name: haproxy
    state: present
- name: Ensure SSL certificate is installed
  copy:
    src: website.pem
    dest: /etc/ssl/
```

这将导致 SSL PEM 证书/私钥被复制到主机 `lb-001` 的 `/etc/ssl/` 目录中。我们现在需要将 HAProxy 配置文件指向此 SSL 证书，以供 WordPress 网站的新 HTTPS 端点使用。修改之前的 `templates/frontends.cfg.j2` 文件以添加 HTTPS 端点：

`roles/load_balancer/templates/frontends.cfg.j2`：

```
frontend awesome_ansible
  bind *:{{ http_port }}
  bind *:{{ https_port }} ssl crt /etc/ssl/website.pem
  stats enable
  default_backend web_servers
```

最后，让我们针对负载均衡器重新运行剧本。这一次，系统将提示我们输入两个机密库 ID 密码：

1.  `example` – 我们剧本的主要机密库密码
2.  `website` – 用于网站 SSL 证书的机密库 ID

```
> ansible-playbook provision.yml --limit lb-001.local
Vault password (example): test [enter]
Vault password (website): test [enter]
```

通过 Web 浏览器使用新的 SSL 证书访问前端。由于证书是自签名的，你应该会收到一个证书错误。你可以安全地继续访问该网站（在 Chrome 上，你需要先点击“高级”才能继续）。你应该会看到使用 SSL 保护的 WordPress 网站：

[`https://lb-001.local/wordpress/`](https://lb-001.local/wordpress/)

## 总结

在本章中，我们深入探索了保险库（Vaults）的精彩世界。就像家中的保险箱或银行保管箱一样，它们能锁住你最珍贵的资产（凭证、密钥），仅限授权访问。你需要提供正确的密钥才能解锁保险库并查看这些资产。我们创建了一个简单的保险库，学习了 `ansible-vault` 命令的各种操作，如加密、解密和查看。我们还了解了保险库 ID（Vault IDs）的概念，以及为不同访问级别设置多个保险库的方法。即便只使用单个保险库 ID，也值得从一开始就使用它们，因为未来开发工作可以轻松地在此基础上进行扩展。

在掌握了保险库 ID 后，我们为现有配置文件中的密钥（即数据库管理员和用户密码）创建了一些内联保险库。这展示了如何轻松加密你的各种 API 密钥、密码、磁盘解密密钥，或生产系统中任何可能被视为敏感的信息。你甚至可以将保险库安全地纳入版本控制，只需妥善保管好密码即可。

为数据库密码实现内联保险库后，我们接着为在前几章中完成的 WordPress 网站实施 SSL。这包括生成自签名 SSL 证书和密钥，然后使用 Ansible Vault 对其进行加密。我们使用了第二个保险库 ID 来演示如何在单个 Ansible 运行中使用多个保险库 ID。

尽管部署了 SSL，但出于两个原因，我们实际上并没有使用 Ansible 的 `openssl_certificate` 模块。第一，我们想展示环境中保险库文件（Vault files）的强大功能。第二，我们希望 SSL 密钥只生成一次，并在 Ansible 多次执行之间保持不变。

部署新的 Playbook 后，我们的 WordPress 网站即可通过负载均衡器使用 HTTPS 和自签名证书进行访问。这解锁了在配置文件中或角色内部内联使用 Ansible 保险库或将其作为加密文件的潜力。这使你能够创建生产级别的 Playbook，而无需担心密钥可能被意外泄露。