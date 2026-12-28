# agent.assistant 的 termux-packages

这是 [termux/termux-packages](https://github.com/termux/termux-packages) 的 fork，用来给「助手」安卓 App（包名 `agent.assistant`）
编它的本机命令行用的软件包。和上游的区别只有：

- `scripts/properties.sh` 里的 `TERMUX_APP__PACKAGE_NAME` 改成 `agent.assistant`（这是上游列为 fork 时可以改的变量），
  于是 `$PREFIX` 是 `/data/data/agent.assistant/files/usr`；
- 上游的 GitHub 工作流都删了：不用 GitHub Actions，编译在 agentconn/assistant 的流水线里，
  用上游的编译镜像（ghcr.io/termux/package-builder）；
- 上游的 recipe 在改了包名的 fork 里出问题、或者从源码编时拖进一大堆用不上的依赖的地方，各自一个提交（提交说明里写了原因），目前有：
  - `packages/termux-tools/build.sh`：configure 只从环境变量读包名与路径、默认 com.termux，在 pre_configure 里显式传进去；
  - `packages/git`：不出 git-svn、gitk、git-gui 三个子包（要 subversion 的 perl 绑定与 tk，从源码编会拖进 X11、cairo、glib、
    gobject-introspection 等三十几个包），configure 用 `--without-tcltk`。

这些包不是 Termux 官方发布的，也不能装进 Termux App。

## 许可证

照上游：每个包的编译脚本和补丁与那个包本身的许可证相同；`packages/` 等目录之外的构建框架是 Apache License 2.0。
包本身各有许可证（GPL、MIT、BSD、Apache……），随包装在 `share/doc/<包名>/` 下。GPL 等要求公开源码的包，
对应的源码就是这个仓库里的编译脚本、补丁，以及我们软件源 `src/` 下与每个版本一起发布的源码包。
