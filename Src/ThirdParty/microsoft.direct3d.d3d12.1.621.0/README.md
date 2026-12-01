# DirectX 12 Agility SDK Redistributable NuGet Package

This package contains a copy of the DirectX 12 Agility SDK redistributable runtime and its associated development headers.

For help getting started and other information for the Agility SDK, please see:

https://aka.ms/directx12agility

For downstream language projections, including C# and Rust, see [Win32 metadata](Win32Metadata.md).

The included licenses apply to the following files:

- **LICENSE.txt** : applies to all files under `build/native/bin/`
- **LICENSE-CODE.txt** : applies to all files under `build/native/include/` and `metadata/`

## Changelog

### Version 1.621.0

- Shader Model 6.10 promoted to retail.
- UAVs of depth/stencil textures promoted to retail.
- Advanced Shader Delivery: Device-wide default explicit PSDBs.

### Version 1.620.2

- Adds [Win32 metadata](Win32Metadata.md) for downstream language projections.
- Publishes the missing `D3D12_FEATURE_HARDWARE_SCHEDULING_QUEUE_GROUPINGS` in retail headers.
- Fixes the debug layer rejecting MLIR state objects on NPUs.
- GPU-based validation fixes for raytracing and state objects.
- DX Dump Files: prevents duplicate dumps for a device error and adds a debug-layer diagnostic when driver dump configuration is unavailable.
- Advanced Shader Delivery: fixes explicit PSDB lookups on drivers that request cached shader data during shader creation rather than PSO creation.

### Version 1.620.1
  - DX Dump Files fixes
  - Batched Async Commands fallback layer (`ID3D12AsyncCommandsFallback`)

### Version 1.620.0
- Batched Async Commands promoted to retail and moved to ID3D12GraphicsCommandList12
- Fence Barriers Tier 1
  - `SignalBarrier`/`WaitBarrier` on graphics and video command lists
- GPU diagnostics:
  - DX Dump Files (`ID3D12DeviceDumpFile`)
  - Driver reported messages
  - Extended PIX markers (user-defined annotations, `ID3D12DeviceTools2`)
- Advanced Shader Delivery:
  - Partial graphics programs
  - Explicit PSDBs: attach a shader cache session to a PSO or state object with the new PSDB subobject
  - Shader cache sessions (`ID3D12ShaderCacheSession1`): new FILE and REGISTERED modes, plus trimming and cache deletion
  - State Object Database (`ID3D12StateObjectDatabase1`): enumeration, transactions, and checkpointing
  - Serialized root signatures are now supported at runtime, and the `ID3D12PipelineState1`/`ID3D12StateObjectProperties2` root signature getters are implemented
- DXCGC: MLIR programs
- GUID texture layouts
- `CheckFeatureSupport1`: clamps reported capability tiers to the Agility SDK version the application targets
- RayQuery opt-in flags for Opacity Micromaps in pre-Shader Model 6.9 shaders
- Video:
  - VPBlit 3DLUT
  - Video encode CPU metadata resolution

### Version 1.619.6:
- D3D12StateObjectCompiler.exe `--processes` option for multi-process compile/replay rather than multi-threaded.
- State Object DataBase (SODB) writing uses deterministic hash keys for PSOs/SOs, regardless of subobject ordering and/or default PSO subobject presence.
- D3D12StateObjectCompiler.exe `merge-sodb` and SODB writer do not treat identical insertion as an error, unless an existing group key is being replaced to point to a different PSO/SO.

### Version 1.619.5:
- Adds telemetry/ETW logging in the case D3D12 Video Encode support is not available due to exclusive engine access taken by another actor
- Debug layer fixes:
  - UpdateTileMappings/CopyTileMappings report simultaneous-write errors correctly with GPU synchronization applied.
  - Fixed a race condition that could cause subresource states/layouts for subresources > 0 to incorrectly validate with subresource 0's state/layout instead.
  - Fixed Opacity Micromap Array input alignment validation incorrectly rejecting some valid 128-byte-aligned InputBuffer GPU virtual addresses. Also added validation for the required 4-byte alignment of PerOmmDescs.StartAddress and StrideInBytes.
- `D3D12Events.h` header is now published in the AgilitySDK NuGet package (and in github.com/microsoft/DirectX-Headers).
- d3dconfig.exe `precompiled-db-path`: overrides D3D Shader Cache Registration with the `APPLICATION_DESC` embedded in the specified PSDB.

### Version 1.619.4:

- Tight alignment (USE_TIGHT_ALIGNMENT) fixes:
  - Lift the Alignment==0 requirement; callers can now specify a minimum alignment within [specMin, specMax].
  - Extend the tight-alignment floor to textures.
- Revised View Creation fixes:
  - Fixed the runtime rejecting implicit size (size = 0) when creating SRVs and UAVs
  - Fixed CreateUnorderedAccessView returning CREATE_UNORDEREDACCESS_VIEW_INVALID_COUNTER_USAGE for byte-offset UAVs with valid, 4096-aligned BufferByteOffset.CounterOffsetInBytes

### Version 1.619.3:

- Fix ID3D12StateObjectDatabase store with ID3D12RootSignature1::GetSerializedData. It previously returned the root signature chunk instead of the container.
- ShaderCacheControl CLEAR operations are now allowed outside of developer mode
- Fix ID3DShaderCacheInstaller::GetPrecompileTargets can throw across API boundary

### Version 1.619.2:

- D3D12StateObjectCompiler.exe: Add `--priority` and `--max-threads` parameters.
  - Can be used to limit resource usage of compiler.
  - Defaults for these parameters are unchanged from past releases.
- SDKLayers fixes for enhanced barriers.
  - Fix NO_ACCESS state leaks to Queue State Causing false validation errors
  - Update debug validation for LayoutAfter with `TEXTURE_BARRIER_FLAG_DISCARD`
- Improve SODB capture performance
  - SODB capture now defaults to using write ahead logging mode and transactions.  `d3dconfig device pso-db-journal-mode=default` restores previous behavior.
  - D3D12StateObjectCompiler.exe now supports the `checkpoint-db` subcommand.  If a game exits without releasing the d3d device, this command can be used to commit the remaining wal entries (.wal and .shm) files.
- Fix a cache hit rate stats issue on some ASD driver implementations

### Version 1.619.1:

- Handle root signature objects in ID3D12StateObjectDatabase setters
- Opacity Micromap Array addresses alignment was validated too strictly to 256B.
  Fixed to `D3D12_RAYTRACING_OPACITY_MICROMAP_ARRAY_BYTE_ALIGNMENT`: 128B.
  No effect on runtime behavior, just a debug layer message fix.

### Version 1.619:

- Shader Model 6.9 support:
  - Shader Execution Reordering (DXR 1.2)
  - Opacity Micromaps (DXR 1.2)
  - Long vectors
  - 16 bit float specials
  - A few previously optional features are now required
- Revised resource view creation APIS
- Periodic trim notifications
- Increased dispatch grid limit
- CPU timeline query
- Advanced Shader Delivery:
  - Supplemental APIs to for developer workflow usability and statistics

### Version 1.618.5:

- Reverted a change to pipeline library synchronization which caused unnecessary serialization during loads.
- Correctly allow RTAS resources in reserved buffers
- Fixed the output from D3D12StateObjectCompiler.exe when compiling an SODB with no state objects, only PSOs

### Version 1.618.4:
- Runtime regression fix: Fix an issue where AddToStateObject can fail in the runtime when the driver supports DDI version 119 and later. Issue was introduced with version 1.618.1.

- Debug layer validation fix: Simultaneous access texture with common layout supports render target access; Skip layout validation when undefined layout is used as both before and after layouts.

### Version 1.618.3:
- Runtime regression fix:  Creating resources in state D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE with custom heap properties validated L0 and L1 in backwards order. Apps hitting this incorrect stricter validation even if they didn't use new AgilitySDK just by using PIX which uses latest SDK, hence it looks like PIX regressed.  At least one developer also hit this bug directly.

- Debug layer validation regression fix (no runtime impact): New compute and work graph dispatch grid size validation incorrectly validated against the mesh shader's 2^22 limit everywhere.  Compute dispatch has no spec limit, and the limit for work graphs is 2^24-1 groups.

- Fixes an issue where, only with the debug layer enabled, recording ProcessFrames command in ID3D12VideoCommandList fails in the Close() method with E_INVALIDARG

### Version 1.618.2:
- Correctly enable SODB capture for advanced shader delivery
- Add ID3D12StateObjectDatabase for programmatic SODB generation
- Add D3D12StateObjectCompiler 'merge' command

### Version 1.618.1:
- StateObjectCompiler binaries added to the AgilitySDK NuGet

### Version 1.618.0:
_Golden Ratio edition_

- Advanced Shader Delivery
- Application Specific Driver States
- Video features
  - D3D12_Video_Encoding_HEVC_ReferenceListExtension
  - D3D12_Video_Encoding_LowerResolution_2Pass
  - PSNR stats added to: D3D12_Video_Encoding_Stats_Metadata
  - D3D12 Video encode subregion
  - D3D12 Video encode output stats (per block QP, per block SATD, per block bit allocation)
  - D3D12 Video encode GPU texture input QP map
  - D3D12 Video encode GPU texture/CPU buffer Dirty maps/rects
  - D3D12 Video encode GPU texture/CPU buffer motion vector hints
  - D3D12 Video Encode Spatial Adaptive Rate Control Quantization
- Recreate at GPUVA
- Tight Alignment

### Version 1.616.1:

- Runtime fix: D3D12EnableExperimentalFeatures() was allowing D3D12ExperimentalShaderModels
  - This made it look like Shader Model 6.9 could work even though it's only supported in the 1.717.x preview
  - Now asking for D3D12ExperimentalShaderModels returns E_NOINTERFACE.
- Debug Layer fixes:
  - Enhanced Barrier placed resource validation fix for false errors
  - For D3D12_BARRIER_SUBRESOURCE_RANGE, the Debug Layer was not handling the NumMipLevels=0 special case (treat IndexOrFirstMipLevel as a subresource index)
  - Debug Layer updated to notice that RD/DS initialization can be accomplished by RenderPass Clear/Discard
- GPU based validation (GBV):
  - Fix for incorrect texture state/layout validation in cases where GBV needed to insert LOD calculation

### Version 1.616.0
- Release Opacity Micromap support
  - Just missing RayQuery+OMM suport that needs Shader Model 6.9 which is in the above preview
- Tier 4 Tiled Resources

### Version 1.614.0
- Enabled R9G9B9E5_SHAREDEXP format for Render Target and Unordered Access Views

### Version 1.613.3

- Same as 1.613.2, with minor updates shown at the end of this list:
- Work Graphs
- Generic Programs in State objects
- Shader Model 6.8
  - Work Graphs support
  - Start Vertex/Instance Location
  - Wave Size Range
  - Expanded Comparison Sampling
- GPU Upload Heaps (requires preview or future OS, or current OS in developer mode)
- Incrementing Constants in ExecuteIndirect
- Minor updates for .3:
   - Honor root signature associations added to export in collections when the export is imported into generic program in an executable state object.
   - Propagate root signatures to exports that have bindings and no root signatures within the scope of a generic program, like what happens with PSOs.
   - Other generic programs related bug fixes, additional validation and optimizations.
   - For state objects, minor fixes to subobject association logic in edge cases involving collections to more precisely match spec wording.
   - GPU Upload Heaps can now be used with a current OS in developer mode, in addition to preview and future OS that don't require developer mode.

### Version 1.613.2

- Same as 1.613.1, with minor updates shown at the end of this list:
- Work Graphs
- Generic Programs in State objects
- Shader Model 6.8
  - Work Graphs support
  - Start Vertex/Instance Location
  - Wave Size Range
  - Expanded Comparison Sampling
- GPU Upload Heaps (requires preview or future OS)
- Incrementing Constants in ExecuteIndirect
- Minor updates for .2:
   - Close validation hole: Prevent use of features in incompatible state object types, such as defining generic program components (like rast state) in a raytracing pipeline.
   - Debug layer fixes around lifetime management of program identifiers (e.g. the handles for the new generic programs)
   - ExecuteIndirect validation was too strict: buffer size only needs to be big enough for the number of commands * stride, _minus the unused space at end of last command_

### Version 1.613.1

- Same as 1.613.0, with minor updates shown at the end of this list:
- Work Graphs
- Generic Programs in State objects
- Shader Model 6.8
  - Work Graphs support
  - Start Vertex/Instance Location
  - Wave Size Range
  - Expanded Comparison Sampling
- GPU Upload Heaps (requires preview or future OS)
- Incrementing Constants in ExecuteIndirect
- Minor updates for .1:
   - In d3d12.h: missing const on input pointer members: D3D12_NODE_CPU_INPUT.pRecords and D3D12_MULTI_NODE_CPU_INPUT.pNodeInputs
   - Debug layer validation fixes for D3D12_DISPATCH_MODE_MULTI_NODE_CPU_INPUT
   - Some missing validation for generic programs (to line up with existing PSO path)
   - Allow generic programs or work graphs only in executable state objects, not collections

### Version 1.613.0

- Work Graphs
- Generic Programs in State objects
- Shader Model 6.8
  - Work Graphs support
  - Start Vertex/Instance Location
  - Wave Size Range
  - Expanded Comparison Sampling
- GPU Upload Heaps (requires preview or future OS)
- Incrementing Constants in ExecuteIndirect

### Version 1.611.1

* Make pContext mutable in ID3D12InfoQueue1::RegisterMessageCallback.
* Fix Linux build issue.
* Legacy transitions into/out-of UAV state includes D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE,
  D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO and
  D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE. This only applies to buffer barriers.
* Fix enhanced barrier SYNC_DRAW being incompatible with ACCESS_RENDER_TARGET
* Improve enhanced barrier validation for raytracing acceleration data structures

### Version 1.611.0

* Video AV1 Encode release

### Version 1.610.3

- Fix regression introduced in 1.608.0 as part of independent front/back stencil support.
  If an app used the stencil mask in a way that only affected back facing geometry (even
  using the old depth stencil desc that had just a single mask for front/back),
  the D3D runtime would incorrectly set the stencil mask to 0 on certain drivers. Specifically
  drivers older than the timeframe of the 1.608.0 release (Nov 2022).

### Version 1.610.2

- Minor fix for Non-Normalized Sampling: The 610 release had some stale logic
  that left Non-Normalized Sampling in "prerelease" mode, so it appeared as not available.

### Version 1.610.1

- Minor fix for RenderPasses: The 610 release had some stale logic
  that left RenderPasses in "prerelease" mode, so it appeared as not available.

### Version 1.610.0

- Updated RenderPass support for tile based rendering GPUs
- Several minor features for improved compatibility with Vulkan
  - Non-normalized sampling
  - Mismatched render target dimensions
  - Sample-frequency pixel shaders with no RTV/DSV
  - And a handful of even more minor features.
  - Fixes a regression introduced in 1.608.0 where the stencil mask could get cleared
    when specifying it in a way that only affected the back-facing geometry

### Version 1.608.3

- Fixed state corruption causing incorrect programmable sample positions validation during ExecuteCommandList
- Address incorrect Enhanced Barriers simultaneous-access validation
- Fix incorrect Enhanced Barriers sync/access validation
- Add missing string conversion for D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW

### Version 1.608.0

* Enhanced Barriers release
* Independent front/back stencil refs and masks
* Triangle fans
* Dynamic depth bias and IB strip cut

### Version 1.606.4

- Fixes a device creation failure on WARP (Microsoft Basic Render) in Windows Server 2022.

### Version 1.606.3

New features:

- Shader Model 6.7.
- d3dconfig: settings import/export.
- d3dconfig: option to allow application control over storage filters
- DRED: 'markers only breadcrumbs' stores breadcrumbs only for PIX markers and events.

Bug fixes:

- Various debug layer stability fixes.

### Version 1.602.0

New features:

- Relaxed buffer/texture copy alignment
- Support for copying between different dimensions of textures
- Delayed input layout and vertex buffer alignment validation
- Negative height viewports flip y-axis intepretation
- Alpha/InvAlpha blend factors

Bugfixes

- Fixes a crash using GBV with shader patch mode TRACKING_ONLY.
- Fixes false debug validation output resulting from depth slice state being confused with stencil slice state.
- Fixes a bug causing promoted COPY_DEST to not decay back to COMMON.
- Report live objects when encountering device removed from a kernel memory failure.

### Version 1.600.10

Fixes threading bug (intermittent crash) in runtime for apps doing multithreaded creation of raytracing state objects.

Ideally this fix would have been made in isolation on top of the previous SDK release.   Unfortunately this was not possible due to build infrastructure changes - hopefully a one-time issue.  What this means is that this SDK's runtime reflects the current state of the D3D12 codebase including code churn unrelated to the bug fix, such as support for preview features that are disabled here and exposed in a separate preview SDK branch.  Even though preview features are disabled, the codebase is still different.  So there is some risk of bugs/regressions that have not been noticed yet in internal testing.  In particular there is a reasonable chance that the churn in the debug layer codebase might yield some debug validation issues, but there could be issues lurking in the runtime as well.  If you report any issues you observe to us, we will try to address them with a follow-up SDK release.

Whether you choose to use this bugfix release, with its extra code churn of no value to you, really boils down to how important the specific fix is to you (if at all), and perhaps how much capacity you have to do test this combination of runtime and your app.

### Version 1.4.10

Fixes a debug layer issue where some ResourceBarrier calls transitioning DEPTH_READ to DEPTH_WRITE were dropped

### Version 1.4.9

Contains support for DirectX 12 Ultimate and Shader Model 6.6