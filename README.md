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


## Restricted scratch-space transport and build

The GitHub connector successfully transferred the 202 MiB SDK ZIP, but rejected
the approximately 900 MiB NuGet ZIP. The **Prepare scratch-space transport**
[workflow](https://github.com/logiclrd/dotnet-environment/actions/workflows/transport.yml)
takes a successful environment workflow run ID and creates individually
downloadable 128 MiB parts of its original NuGet tarball. It also packages the
exact matching Heresy source revision, including submodule contents.

Download and extract every `heresy-nuget-part-*` artifact into one directory,
then run:

```bash
sha256sum -c parts.sha256
archive="$(basename "$(find . -maxdepth 1 -name '*.tar.gz.sha512' -print -quit)" .sha512)"
cat part-[0-9][0-9] > "$archive"
sha512sum -c "$archive.sha512"
mkdir -p "$NUGET_PACKAGES"
tar -xzf "$archive" -C "$NUGET_PACKAGES"
```

Use the `heresy-source` artifact if Git access is unavailable; check its
SHA-512 sidecar before extracting.

The following commands were qualified in a Debian 13 x64 scratch environment
with no preinstalled .NET. Single-node MSBuild avoids blocked build-server IPC;
the explicit trailing slash on NuGetPackageRoot accommodates Heresy's native
codec staging target. Disable Avalonia's documented optional build telemetry
and .NET CLI telemetry rather than allowing outbound build metadata.

```bash
export DOTNET_CLI_TELEMETRY_OPTOUT=1
export AVALONIA_TELEMETRY_OPTOUT=1
export DOTNET_CLI_USE_MSBUILD_SERVER=0
export MSBUILDDISABLENODEREUSE=1

dotnet msbuild Heresy.slnx -t:Restore -m:1 -nr:false \
  -p:RestoreSources="$NUGET_PACKAGES" -p:NuGetAudit=false \
  -p:Configuration=Release -p:RestoreDisableParallel=true -p:BuildInParallel=false

dotnet msbuild Heresy.slnx -t:Build -m:1 -nr:false \
  -p:Configuration=Release -p:BuildInParallel=false \
  -p:UseSharedCompilation=false -p:NuGetPackageRoot="$NUGET_PACKAGES/"
```

The complete Release solution built successfully on SDK 11.0.101 with runtime
10.0.16 and the dependency archive for commit
`ac7ddefa221b6f75116a7cf04db379eca8f102f9`. This establishes local compilation; the automated test suite was subsequently
qualified as described below. Physical audio/UI acceptance remains separate.


## Execute the compiled NUnit suites

All six Release test assemblies were subsequently executed successfully in the
same Debian 13 x64 scratch environment, using the SDK's VSTest runner and the
provisioned .NET 10 runtime. No additional package restoration, test harness,
display server, or source changes were required.

From the Heresy source root, after the build described above:

```bash
export TESTINGPLATFORM_TELEMETRY_OPTOUT=1
export VSTEST_TELEMETRY_OPTEDIN=0
for name in Core Playback Render.File Render Scripting UserInterface; do
  dotnet vstest "Heresy.Tests.$name/bin/Release/net10.0/Heresy.Tests.$name.dll" \
    '--Logger:console;Verbosity=normal' || exit $?
done
```

Run assemblies sequentially. Allow adequate time; on the scratch environment
the entire suite took approximately 9m 40s of test execution time (excluding
an initial UI run stopped by a too-short external timeout). The UI suite
alone took 3m 43s, so a three-minute timeout is insufficient.

| Suite | Passed | Failed | Skipped |
| --- | ---: | ---: | ---: |
| Core | 1667 | 0 | 18 |
| Playback | 763 | 0 | 0 |
| Render.File | 29 | 0 | 0 |
| Render | 1423 | 0 | 0 |
| Scripting | 559 | 0 | 0 |
| UserInterface | 2470 | 0 | 5 |
| Total | 6911 | 0 | 23 |

The skips were expected platform-specific exclusions. One explicitly opt-in
renderer profiling test was excluded from NUnit's totals. The newer VSTest
runner emits a harmless VSTEST_ARTIFACTS_DIRECTORY fallback warning with the
pinned Microsoft.NET.Test.Sdk package. This is not a test failure.

These results establish the complete applicable automated test suite in the
scratch environment for the source revision described above, including
headless Avalonia, native codec, audio rendering and Roslyn scripting tests.
They are not a substitute for physical audio/UI acceptance or platform-specific
Windows and macOS testing.
