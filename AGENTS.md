# AGENTS.md

このリポジトリは、複数拠点に分散した自宅Kubernetesクラスタの構成を管理する。公開リポジトリなので、平文のSecret、実アドレスを含む設定、RA prefixをコミットしない。

## 基盤の要件
- **OS:** 全ノード Debian 13（`tyh` と `cts` は13.7.0、`tya` は13.8）。
- **ノード:** メモリは `tyh` と `cts` が各10GB、`tya` が8GB。エッジサーバーとして運用し、常駐コンポーネントとメモリ消費を最小限にする。全Podにrequests/limitsを設定する。
- **クラスタ:** kubeadmで構築する。手順は [install/install.md](install/install.md) に書き、Kubernetes公式の [install-kubeadm](https://kubernetes.io/ja/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) と [container-runtimes](https://kubernetes.io/ja/docs/setup/production-environment/container-runtimes/#containerd) に従う。
- **ランタイム:** containerd。[getting-started](https://github.com/containerd/containerd/blob/main/docs/getting-started.md) に従い、aptでDockerのリポジトリから `containerd.io` を導入する。CRI-Oは使わない。
- **CNI:** Ciliumの最新安定版。導入時に確認してその版に固定する。kube-proxyは置き換える。

## ネットワークの要件
- IPv4/IPv6デュアルスタック。
- **IPv4:** BGPでLB IPとPodCIDRを広報する。
- **IPv6:** L2（NDP）でLB IPとexternalIPを広報する。PodCIDRはL2で広報できないので、Podの外向き通信はマスカレードする。
- **RA prefix:** GUAはNTT西日本のRAで与えられる/64を使う。設備工事で変わる可能性がある。
  - クラスタ内部（kubeletの `node-ip`、Pod、Service、内部向けLB）は固定ULAを使い、RA prefixに依存させない。
  - RA prefixを使うのは、ノードのGUA（SLAAC）と外部公開用LBのみ。
  - forwardingを有効にするため、ノードのNICは `accept_ra=2` にする。

## 拠点の要件
- 豊橋を `tyh`、札幌を `cts`、洞爺湖を `tya` と呼ぶ。この文書の要件は、例外を書かない限り全拠点に適用する。
- 拠点ごとに独立したクラスタとし、1つのクラスタを拠点間にまたがせない。ある拠点やVPNの障害で、他の拠点を止めないため。
- `cts` と `tya` は単一ノードクラスタとし、PVはノードのローカルディスクに置く。
  - `cts` はWindowsのHyper-V上のDebian VMに建てる。設定は [install/cts/](install/cts/) と [manifest/cts/](manifest/cts/) に置く。
  - `tya` は物理機に建てる。設定は [install/tya/](install/tya/) に置く。
- PodCIDR、ServiceのCIDR、LBプール、AS番号は拠点間で重複させない。割り当ては [install/install.md](install/install.md) に書く。
- `cts` と `tya` はIPv4シングルスタックとする（`cts` はJ:COMがIPv4のみ、`tya` はノードにIPv6が届いていないため）。IPv6、RA prefix、L2広報の要件、`ra-prefix-controller` は適用しない。LB IPだけをBGPで拠点のルーターへ広報し、Podの外向き通信はマスカレードする。
- `tya` のBGPは、ノードと拠点のルーターを同じAS65002とするiBGPで接続する。システムコンポーネントは管理マシンからHelmとkubectlで適用する。
- `cts` のシステムコンポーネントは `tyh` のノードからHelmとkubectlで適用し、`manifest/cts/` のアプリは `tyh` のArgo CDで管理する。Argo CDの権限は、対象アプリの名前空間に絞る。
- BGPの経路は `cts` ノード（AS64513）- Si-R（AS65001）- VPN - NEC IX（AS65000）- FortiGate（AS65000）- `tyh` ノード（AS64512）。
- Web公開用のTunnelは拠点ごとに分け、`cts` は `k8s-ingress-cts`、`tya` は `k8s-ingress-tya` にする。API、SSHはポート開放せず、VPN経由で操作する。

## RA prefix自動追従の要件
- CronJobではなく、Kubernetesのプラグインとして導入できるコントローラにする。
- プラグインは別リポジトリで管理し、submoduleとして参照する（[dodolia907/ra-prefix-controller](https://github.com/dodolia907/ra-prefix-controller)、[plugins/ra-prefix-controller/](plugins/ra-prefix-controller/)）。変更は先にプラグイン側へ入れ、こちらでは参照先コミットを更新する。
- ポーリングせず、netlinkでprefixの変化を検知する。
- CiliumのLBプール（`CiliumLoadBalancerIPPool`）を、検出したprefixへ追従させる。
- メモリ消費を小さく抑え、このクラスタ固有の値は設定として外から渡せるようにする。
- prefixを検出できないときは、プールを変更しない。
- 権限は対象プールの更新に必要な範囲に絞る。

## namespaceの要件
- 基盤は役割ごと: `dns`（Pi-hole、external-dns）、`tunnel`（cloudflared、Tunnel Ingressコントローラ）、`storage`（NFSプロビジョナ）。
- アプリは1アプリ1namespaceで、`manifest/` のディレクトリ名と揃える。
- `kube-system`、`argocd`、`kubevirt`、`cdi` は上流の前提に合わせる。ra-prefix-controller、Sealed Secrets、Cilium、metrics-serverは `kube-system`。
- 共通の名前空間は [install/namespaces/](install/namespaces/) で作る（`cloud-console` は自身のマニフェストで作る）。

## Cloudflare Tunnelの要件
- Tunnelは役割で分ける。既存のTunnel（`tunnel-token`）はPrivate Network専用で、Public Hostnameを設定しない。
- Webの公開はすべて `k8s-ingress` のTunnelに流し、Ingressの `ingressClassName: cloudflare-tunnel` で指定する。

## ストレージの要件
- `10.1.88.101` のext4 + NFSを `nfs-subdir-external-provisioner` で動的プロビジョニングする。StorageClass名は `nfs-client`。
- iSCSIとZFSは検討のうえ不採用とした（メモリ消費と構成の複雑さのため）。提案し直さない。
- NFS上のSQLiteやPrometheusは1レプリカかつ `Recreate` で動かす。
- `cts` と `tya` にはNFSを置かず、ノードのディスクを `local-path-provisioner` で動的プロビジョニングする。StorageClass名は `local-path` で、`storage` 名前空間に置く。

## 運用の要件
- Argo CDは `manifest/` のアプリだけをApp of Appsで管理する。`install/` のシステムコンポーネント（Cilium、Argo CD自身、Sealed Secrets、NFS、DNS、Tunnel、KubeVirtなど）は、誤って落とさないようArgo CDで管理せず、HelmとkubectlでGitの内容を手動で適用する。
- 全コンポーネントのバージョンを固定する。`latest` などの可変タグは使わない。
- Secretは Sealed Secrets で暗号化してコミットする。復号鍵はオフラインに保管する。
- 再インストールを想定し、手作業の手順は `install/install.md` に残す。
