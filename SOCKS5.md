# SOCKS5 上游代理支持

本分支为 AdGuard Home 的上游 DNS 服务器增加了按条配置的 SOCKS5 代理支持，对应上游议题
[AdGuardHome#3796](https://github.com/AdguardTeam/AdGuardHome/issues/3796)。

## 版本命名

本分支基于上游 `v1.0.3`（commit `7c3f460`）。作为上游补丁，发布时使用类似
`v1.0.3-socks5` 的 tag；同一上游版本需要重新发布时可以用 `v1.0.3-socks5.1`。
如果以后上游发布 `v1.0.4`，把本分支 rebase 到 `v1.0.4` 后使用 `v1.0.4-socks5`。

非 Release 的分支构建版本为 `v1.0.3-socks5-dev+<commit>`。

## 用法

在任意一个上游地址末尾追加 `<socks5://代理地址:端口>` 即可。没有后缀的上游仍然直连。

```yaml
dns:
  upstream_dns:
    # 需要代理
    - https://1.1.1.1/dns-query<socks5://127.0.0.1:1080>
    - tls://8.8.8.8<socks5://127.0.0.1:1080>
    - tcp://8.8.4.4<socks5://127.0.0.1:1080>

    # 不需要代理，保持原样
    - https://1.1.1.1/dns-query
    - tls://8.8.8.8
    - tcp://8.8.4.4
```

代理地址的格式：

- `socks5://host:port`，省略端口时默认为 `1080`；
- `socks5h://host:port` 是 `socks5://` 的别名，两者都会把上游主机名交给代理解析；
- 支持用户名密码认证：`socks5://user:password@127.0.0.1:1080`；
- 支持 IPv6 代理地址：`socks5://[::1]:1080`。

`[/domain/]` 域名专属上游的写法同样适用：

```yaml
dns:
  upstream_dns:
    - '[/example.com/]tls://8.8.8.8<socks5://127.0.0.1:1080>'
    - 'https://1.1.1.1/dns-query'
```

## 支持的协议与限制

SOCKS5 代理只使用 TCP CONNECT，因此：

| 上游写法 | 是否支持 | 说明 |
| --- | --- | --- |
| `https://...` | 支持 | DoH，使用 HTTP/1.1 或 HTTP/2（TCP） |
| `tls://...` | 支持 | DoT（TCP） |
| `tcp://...` | 支持 | 纯 DNS over TCP |
| `udp://...` | 不支持 | 解析配置时报错，请改用 `tcp://` |
| 裸 IP（默认 UDP） | 不支持 | 同上，请写 `tcp://` |
| `quic://...` | 不支持 | DoQ 需要 UDP |
| `h3://...` | 不支持 | HTTP/3 需要 UDP |
| `sdns://...` | 部分支持 | 仅 DoH / DoT 类型的 DNS stamp |

即使开启了 `use_http3_upstreams`，带 SOCKS5 后缀的 DoH 上游也会自动只用 HTTP/2/1.1，不会尝试
UDP 上的 HTTP/3。

带 SOCKS5 后缀时，上游地址中的主机名不会在本地解析，而是以域名的形式发送给 SOCKS5 代理，
由代理端解析（等价于 `socks5h`）。这样既避免本地 DNS 泄漏，也保证 `https://dns.google/...`
这类域名上游可以正常工作。代理服务器自身的主机名仍由本机解析。

## 实现方式

- dnsproxy 的改动提交在 `tomac4t/dnsproxy` 的 `socks5-upstream` 分支：新增
  `upstream/socks5.go`，并在 `upstream/upstream.go` 中解析 `<socks5://...>` 后缀、
  为每个上游单独设置拨号器。
- 根目录的 `go.mod` 使用
  `replace github.com/AdguardTeam/dnsproxy => github.com/tomac4t/dnsproxy <version>`
  指向这份 fork。
- 拨号使用 `golang.org/x/net/proxy` 的 SOCKS5 实现；未改变任何其它上游行为。

## 构建与测试

需要 Go 1.27.5（与仓库 `go.mod` 一致）。

```bash
# 构建
go build -o AdGuardHome .

# dnsproxy 的 SOCKS5 测试（解析、TCP/DoT/DoH 端到端、用户名密码认证）
git clone --branch socks5-upstream https://github.com/tomac4t/dnsproxy.git
cd dnsproxy
go test ./upstream -run 'TestSplitSOCKS5Addr|TestAddressToUpstream_SOCKS5Unsupported|TestSOCKS5_'
```

## GitHub Actions 多架构构建

`.github/workflows/socks5-build.yaml` 会在推送 `socks5-upstream` 分支、在 GitHub 上发布
Release（`release: published`）或手动触发时运行：

- 先构建一次前端，产物上传为 `frontend-build`；
- 再用矩阵交叉编译多个目标：Linux（amd64、arm64、armv6、armv7、386、riscv64、ppc64le、
mipsle、mips64le）、Windows（amd64、arm64、386）、macOS（amd64、arm64）、
FreeBSD（amd64、arm64）、OpenBSD（amd64、arm64）；
- 每个目标打包成 `AdGuardHome_<os>_<arch>.zip`（Windows/macOS）或
  `.tar.gz`（其它系统），作为 Actions artifact 上传；
- 如果是由发布 Release 触发的，构建完成后会自动把这些压缩包上传到该 Release 的
  Assets，直接从 Release 页面下载即可。

在 Actions 页面打开对应运行记录即可下载各架构压缩包。

## 备注

- 本实现针对只支持 TCP 的 SOCKS5 代理，不支持 UDP ASSOCIATE。
- 查询日志 / 统计中的上游地址仍显示原始上游地址，不包含代理后缀。
