# 数据库迁移

## Resources

* [Homebrew](https://github.com/Homebrew)
* [Homebrew Docs](https://docs.brew.sh)

生产连接（`jeecg-boot/jeecg-module-system/jeecg-system-start/src/main/resources/application-prod.yml`）：主机 `isdsepgdb-ops-isds-ops-sgsas-1-dev.pg.ds.is.apple.com:5301`，库 `sgsas_1_dev`，用户 `sgsas_1`。服务器是 PostgreSQL 15.19。本机已有 Postgres.app 15.8，`pg_dump` 在 `/Applications/Postgres.app/Contents/Versions/15/bin/pg_dump`。

只导出 schema `sgsas_1_prod_v2`（约 250 MB，179 张表），结构 + 数据。不导出 `insight`、`serin`、`public`。schema 名保持不变。表列都是内置类型，不依赖额外扩展。

输出（不进 git）：`/Users/admin/Downloads/sgsas_1_prod_v2_20261214.dump`

密码取自 `application-prod.yml` 里 `datasource.master.password`，用环境变量传入，不写进本文档。

## 本机导出命令

需要能访问 Apple 内网。在本机执行：

```bash
export PGPASSWORD='<application-prod.yml 里的 password>'
/Applications/Postgres.app/Contents/Versions/15/bin/pg_dump \
  --host=isdsepgdb-ops-isds-ops-sgsas-1-dev.pg.ds.is.apple.com \
  --port=5301 \
  --username=sgsas_1 \
  --dbname=sgsas_1_dev \
  --schema=sgsas_1_prod_v2 \
  --format=custom \
  --no-owner \
  --no-acl \
  --file=/Users/admin/Downloads/sgsas_1_prod_v2_20261214.dump
unset PGPASSWORD
```

- `--schema=sgsas_1_prod_v2`：只导出这一个 schema
- `--format=custom`：压缩的自定义格式，用 `pg_restore` 导入
- `--no-owner --no-acl`：不记录原库角色和权限，另一台电脑用本地用户即可导入

导出后先看文件大小，再列出 dump 里有什么：

```bash
ls -lh /Users/admin/Downloads/sgsas_1_prod_v2_20261214.dump
/Applications/Postgres.app/Contents/Versions/15/bin/pg_restore \
  -l /Users/admin/Downloads/sgsas_1_prod_v2_20261214.dump
```

`pg_restore -l` 只是打印这份备份的目录，不会写入数据库。目录里每一张表通常有两行：

- `TABLE`：建表语句，只有结构
- `TABLE DATA`：表里的数据行

两行都在，说明结构和数据都导出了。所有名字都应该带 `sgsas_1_prod_v2.`，不应出现 `insight`、`serin`、`public`。确认后把 dump 文件拷到另一台电脑。

## 另一台 Mac 安装 PostgreSQL 15

版本用 15 或更高。custom 格式由 15 导出，15 及以上的 `pg_restore` 都能导入。下面两种方式二选一。

### 方式一：命令行（Homebrew）

没有 Homebrew 时先安装：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安装结束后，Apple 芯片上 `brew` 在 `/opt/homebrew/bin`，默认不在 PATH 里，直接敲 `brew` 会提示找不到命令。把下面这行写进 `~/.zprofile`，macOS 新开的终端是登录 shell，会读这个文件。第一行只是补一个空行，避免粘到文件最后一行上。最后一行立刻在当前终端生效，不用等新开窗口：

```bash
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv zsh)"
```

`brew shellenv` 会输出 `PATH`、`HOMEBREW_PREFIX` 等变量，`eval` 把它们应用到当前 shell，`/opt/homebrew/bin` 进入 PATH。确认 `brew --version` 能打出版本后再安装 PostgreSQL：

```bash
brew install postgresql@15
brew services start postgresql@15
echo "export PATH=\"$(brew --prefix postgresql@15)/bin:\$PATH\"" >> ~/.zshrc
source ~/.zshrc
psql --version
```

`postgresql@15` 不会自动进入 PATH，所以上面把 `$(brew --prefix postgresql@15)/bin` 写进 `~/.zshrc`。Apple 芯片上这个目录一般是 `/opt/homebrew/opt/postgresql@15/bin`。`psql --version` 应显示 15.x，服务监听 `5432`。本机连接默认信任当前 macOS 用户，密码为空，数据库超级用户就是这个 macOS 用户名。

#### 为什么 PATH 写在 ~/.zshrc

macOS 新开的终端窗口会按顺序读两个文件：先 `~/.zprofile`，再 `~/.zshrc`。

`~/.zprofile` 里那行是 Homebrew 安装说明要求写的。`brew shellenv` 只把 `/opt/homebrew/bin` 放进 PATH，终端因此能找到 `brew`。

`postgresql@15` 是 keg-only，Homebrew 不把它放进默认 PATH，避免和别的 Postgres 版本抢 `psql`。所以要再单独把 `/opt/homebrew/opt/postgresql@15/bin` 加进去。这一行写在 `~/.zshrc`，因为 `psql`、`createdb`、`pg_restore` 是在交互式终端里敲的命令。新开窗口时先读到 `brew`，再读到这些客户端命令。`source ~/.zshrc` 让当前这个窗口马上生效，不用重开终端。

这条 PATH 只决定能不能直接敲到客户端命令。数据库进程由 launchd 用完整路径启动，不读这份 PATH。

#### 重启后会不会自动开服务

执行过 `brew services start postgresql@15` 之后会。这条命令现在就把服务拉起来，并登记到当前用户的登录项。以后这台 Mac 重启，该用户登录时 Postgres 会自动起来，监听 `5432`。停在登录界面、还没登录时不会启动。

只安装、还没执行 `brew services start` 时，重启不会自己开。安装结束时 Caveats 里那条 `postgres -D /opt/homebrew/var/postgresql@15` 是在当前终端前台运行，关掉终端就停，重启也不会回来。

查看状态：

```bash
brew services list
```

`postgresql@15` 显示 `started`，就是已经登记成登录后自动启动。要停掉，并且下次登录不再拉起：

```bash
brew services stop postgresql@15
```

### 方式二：图形界面（Postgres.app）

1. 打开 https://postgresapp.com/downloads.html ，下载 PostgreSQL 15 的 Postgres.app。
2. 拖到「应用程序」，打开一次，点 Initialize 初始化数据目录。
3. 菜单栏大象图标里确认服务器已启动，端口 `5432`。
4. 把命令行工具加进 PATH，新开一个终端后生效，这样后面的 `createdb`、`pg_restore`、`psql` 可以直接敲：

```bash
sudo mkdir -p /etc/paths.d
echo /Applications/Postgres.app/Contents/Versions/15/bin | sudo tee /etc/paths.d/postgresapp
```

然后 `psql --version` 应显示 15.x。本机连接默认信任当前 macOS 用户，密码为空。

## 另一台 Mac 导入

把 dump 拷到那台电脑后（路径按实际修改）：

```bash
createdb sgsas_1_dev
pg_restore \
  --dbname=sgsas_1_dev \
  --no-owner \
  --no-acl \
  /Users/admin/Downloads/sgsas_1_prod_v2_20261214.dump
```

确认导入：

```bash
psql -d sgsas_1_dev -c "\dt sgsas_1_prod_v2.*"
```

应看到约 179 张表。

应用数据源改为本机，schema 仍用 `sgsas_1_prod_v2`：

`jdbc:postgresql://localhost:5432/sgsas_1_dev?currentSchema=sgsas_1_prod_v2&stringtype=unspecified`

用户用当前 macOS 用户。两种安装方式都是本机信任、密码为空。导入命令在 PATH 配好之后相同。

2026-12-15
