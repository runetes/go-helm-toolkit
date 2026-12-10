# go-helm-toolkit

A Go wrapper around the Helm 3 command line. It downloads a Helm binary for you, renders and releases charts, finds charts in a directory tree, and applies a rendered chart to a Kubernetes client in tests. It does not import Helm's own Go packages.

Maturity: Experimental ([what that means](https://runetes.dev/#maturity)).

## Install

You need Go 1.22 or later, macOS or Linux, and network access to `get.helm.sh`. You do not need Helm installed. Releases and `Install`/`Update` need a reachable cluster.

```sh
go get github.com/runetes/go-helm-toolkit@latest
```

There is no tagged release, so this records a pseudo-version of `main`.

## Render a chart

```go
package main

import (
	"io"
	"log"
	"os"

	helm "github.com/runetes/go-helm-toolkit"
)

func main() {
	h, err := helm.Default() // downloads Helm into ./.helm/bin/
	if err != nil {
		log.Fatal(err)
	}
	// namespace, release name, chart (directory, archive or repo/name)
	manifests, err := h.Template("demo", "web", "./my-chart")
	if err != nil {
		log.Fatal(err)
	}
	if _, err := io.Copy(os.Stdout, manifests); err != nil {
		log.Fatal(err)
	}

	for dir := range helm.DiscoverChartDirs(".") {
		meta, err := helm.LoadMetadata(dir)
		if err != nil {
			log.Fatal(err)
		}
		log.Println(meta.Name, meta.Version, dir)
	}
}
```

`Default()` downloads Helm v3.18.4 on every call. Call it once, keep the value, and add `.helm/` to your `.gitignore`.

To release instead of render, use the same arguments with `h.Install`, or `h.Update("demo", "web", "./my-chart", helm.UpgradeInstall())`, and `h.Delete("demo", "web")`. They act on the cluster of your current kubeconfig.

## Test a chart

`InstallFilteredHelmChart` renders the chart with `--include-crds`, applies your filters and creates or updates the objects with a controller-runtime client. This test passes for a chart whose Deployment is named `{{ .Release.Name }}`:

```go
package chart_test

import (
	"context"
	"testing"

	helmtestutils "github.com/runetes/go-helm-toolkit/testutils"
	k8stestutils "github.com/runetes/go-k8s-toolkit/testutils"
	"github.com/stretchr/testify/assert"
	"sigs.k8s.io/controller-runtime/pkg/client/fake"
)

func TestChartObjects(t *testing.T) {
	c := fake.NewClientBuilder().Build()
	name := ""
	helmtestutils.InstallFilteredHelmChart(t, context.Background(), c,
		"demo", "web", "./my-chart",
		k8stestutils.ExtractObjectName(k8stestutils.WithKind("Deployment"), &name),
		k8stestutils.ExcludeObject(k8stestutils.WithKind("Secret")),
	)
	assert.Equal(t, "web", name)
}
```

It is not a Helm install: no release is recorded, hooks and test pods are applied like other objects, and the namespace is not added to templates that omit it.

## Main functions

| Function | What it does |
| --- | --- |
| `Default`, `Supported` | A `Helm` for v3.18.4, or a channel with one per version in `HELM3_VERSIONS`. |
| `Helm` methods | `Template`, `Install`, `Update`, `Delete`, `Test`, `Package`, `UpdateDeps`, `RepoAdd`, `RepoUpdate`, `Version`, `Init` (does nothing). |
| `Helm3{Path, APIVersions, GlobalFlags}` | Use an installed Helm, or pass flags to every command. |
| `Values`, `Version`, `UpgradeInstall`, `RepoUsername`, `RepoPassword`, `Debug` | Flags. A `Flag` is a `func() []string`, so you can write your own. |
| `DiscoverChartDirs`, `DiscoverChartTests` | Directories with a `Chart.yaml`; `.yaml` files under a chart's `tests/`. |
| `LoadMetadata` | Decode `Chart.yaml`. |
| `Download` | Write the Helm binary of a given version to a path. |

`HELM3_API_VERSIONS` (default `1.18.0`) is passed to `Template` as `--api-versions`. It does not set the Kubernetes version.

## Known limitations

- **`LoadMetadata` returns empty `APIVersion`, `AppVersion`, `KubeVersion`** and dependency `ImportValues`, even when `Chart.yaml` sets them.
- `Download` verifies no checksum or signature and does not cache. A version that does not exist produces a gzip error.
- Downloading does not work on Windows. `Supported()` silently skips versions that fail to download.
- No method takes a `context.Context`. Helm's error message goes to your stderr; the returned error has only the exit status.
- `RepoPassword` puts the password on the command line, visible in the process list.
- Both discovery functions return an unbuffered channel. Read it to the end or the goroutine leaks.
- `InstallFilteredHelmChart` always calls `Default()`, so every call downloads Helm.

## Documentation

- <https://go-helm-toolkit.runetes.dev/> (source: [`site/index.html`](site/index.html))
- <https://pkg.go.dev/github.com/runetes/go-helm-toolkit> and [`/testutils`](https://pkg.go.dev/github.com/runetes/go-helm-toolkit/testutils)

## Develop

```sh
go test ./...
```

The tests need network access: they download Helm, add a chart repository and look up each dependency's licence on pkg.go.dev. A dependency under a licence that `license_test.go` does not allow fails the build. On Apple Silicon `TestDownload` fails, because it fetches Helm v3.3.4, which has no darwin/arm64 build. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). A community fork of [adevinta/go-helm-toolkit](https://github.com/adevinta/go-helm-toolkit), maintained by Runetes.
