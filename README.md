# Offline .NET environment for Heresy

The **Build offline .NET environment** workflow prepares three Linux x64
artifacts for a workspace without direct access to Microsoft's download servers
or NuGet:

| Actions artifact | Contents |
| --- | --- |
| `dotnet-sdk-11-linux-x64` | Unmodified official .NET 11 SDK tarball |
| `dotnet-runtime-10-linux-x64` | Unmodified official .NET 10 runtime tarball |
| `heresy-nuget-linux-x64` | Tarball of the complete restored global-packages tree, including original `.nupkg` files |

SDK/runtime versions default to the latest published versions in Microsoft's
11.0 and 10.0 release metadata, respectively. The workflow accepts exact
versions and a Heresy branch, tag or commit as manual dispatch inputs; the
default Heresy ref is `main`. Microsoft SHA-512 checksums are verified before
extraction. Each artifact includes a checksum and provenance information.

The NuGet cache includes all solution projects (Debug and Release), both CI helper
projects, and the Linux x64 self-contained publish dependency tree. It is restored
with the packaged SDK from an isolated cache, then validated by restoring against
the local package source into a second empty global-packages directory.

## Generate or refresh

Open [Actions](https://github.com/logiclrd/dotnet-environment/actions/workflows/environment.yml)
and select **Run workflow**. The workflow also runs on changes to its definition.
Artifacts expire after 30 days. Run it again when packages expire or the Heresy
dependency tree changes. For a reproducible rerun, use the exact versions and
Heresy commit recorded in the artifacts; floating NuGet versions may still
resolve differently on a later online restoration.

## Install without root

Download and unzip all three Actions artifacts, placing the contained tarballs
in one directory. Verify each tarball from its sidecar file before extracting
(for example, `sha512sum -c dotnet-sdk-*.sha512`).

```bash
export DOTNET_ROOT="$HOME/.dotnet"
export PATH="$DOTNET_ROOT:$PATH"
export NUGET_PACKAGES="$HOME/.nuget/packages"
mkdir -p "$DOTNET_ROOT" "$NUGET_PACKAGES"

# Install the SDK, then merge only versioned runtime/hostfxr directories.
runtime_stage="$(mktemp -d)"
tar -xzf dotnet-sdk-11.*-linux-x64.tar.gz -C "$DOTNET_ROOT"
tar -xzf dotnet-runtime-10.*-linux-x64.tar.gz -C "$runtime_stage"
cp -a "$runtime_stage/shared/." "$DOTNET_ROOT/shared/"
cp -a "$runtime_stage/host/fxr/." "$DOTNET_ROOT/host/fxr/"
rm -rf "$runtime_stage"
tar -xzf heresy-nuget-*-linux-x64.tar.gz -C "$NUGET_PACKAGES"

dotnet --info
dotnet --list-runtimes
```

From the Heresy source checkout, restore using the extracted package tree as the
sole package source (including for floating package versions):

```bash
dotnet restore Heresy.slnx --source "$NUGET_PACKAGES" -p:NuGetAudit=false -p:Configuration=Release
dotnet build Heresy.slnx -c Release --no-restore
dotnet test Heresy.slnx -c Release --no-restore
```

NuGet auditing is disabled only for offline restore; the package collection
workflow uses the normal online audit settings. The package archive does not
include Heresy source, native system dependencies, or every platform's
self-contained publishing packs. The SDK and runtime retain Microsoft's original
licensing notices; the NuGet cache retains the packages as restored.
