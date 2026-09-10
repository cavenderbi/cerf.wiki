> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/vertex_fetch_address_mode.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Vertex fetch address mode

The apparent stride mismatch is a register mode, not a different shader opcode layout.

NXP linux-imx a1638da9 yamato_registers.h3918 defines TP0_CHICKEN bit1 as VFETCH_ADDRESS_MODE. The same driver's gsl_drawctxt.c sets TP0_CHICKEN=0 before its published GMEM save/restore vertex programs. Their float3/float2 fetch strides are3/2, while the actual packed quad arrays occupy12/8 bytes per vertex and descriptors bound them by48/32 bytes. This establishes DWORD addressing for mode0.

Mesa e97ad748 fd2_emit.c429 sets TP0_CHICKEN=2; fd2_program.c266/281 uses float3/float2 strides12/8. This establishes byte addressing for mode1.

Actual captured SYNC2 legacy C2D state has TP0_CHICKEN0 and float2 stride2. The navigation IB explicitly writes TP0_CHICKEN2 at0x9227E06C before its byte-stride4/12,20,24 vertex programs. Actual later color RECTLIST state also has TP0_CHICKEN2 and float2/float3 strides8/12.

Sources:
- https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h
- https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c
- https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_emit.c
- https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_program.c

Implementation ef4541e7 multiplies the shader's computed vertex fetch offset by4 in mode0 and1 in mode1. Source and destination buffers remain byte-addressed and length checked. The VM does not alter shader words or recognize hashes.

Production fixtures verify complete published NXP GMEM save/restore vertex programs in mode0 against their specified position/UV passthrough behavior, actual color21word VS in mode1 against captured corner/UV values, and actual navigation132word VS in mode1 against independently evaluated matrix transformations. All passed MSVC14.44 Win32 /W4 /WX. Tests and logs remain uncommitted.
