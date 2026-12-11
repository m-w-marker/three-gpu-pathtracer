> ### Why this fork exists
>
> I use this library in a desktop material editor and ran into a few issues in the WebGPU branch.
> This fork is where I stage patches before offering them upstream. It is **not** a maintained
> alternative and it will fall behind. Use
> [gkjohnson/three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer).
>
> Filed against upstream so far:
>
> - [#826](https://github.com/gkjohnson/three-gpu-pathtracer/issues/826): the texture atlas
>   repacks on nearly every `setTextures` call (materials sorted by `uuid`, positional hash
>   compare), costing 760 to 805 ms per repack with 9 textures. Fixed in
>   [#830](https://github.com/gkjohnson/three-gpu-pathtracer/pull/830) (merged), branch
>   [`atlas-stable-pack`](https://github.com/m-w-marker/three-gpu-pathtracer/tree/atlas-stable-pack).
> - [#829](https://github.com/gkjohnson/three-gpu-pathtracer/issues/829): eight findings from
>   wiring Intel Open Image Denoise into the WebGPU path tracer.
> - [#952](https://github.com/gkjohnson/three-gpu-pathtracer/pull/952): the WebGPU branch reads
>   the sheen roughness map from the red channel instead of alpha (merged), branch
>   [`webgpu-sheen-roughness-alpha`](https://github.com/m-w-marker/three-gpu-pathtracer/tree/webgpu-sheen-roughness-alpha).
> - [#954](https://github.com/gkjohnson/three-gpu-pathtracer/issues/954): the background and clear
>   color go through an 8-bit linear texture and are truncated, so `0x080808` renders black. Fix in
>   [#965](https://github.com/gkjohnson/three-gpu-pathtracer/pull/965) (merged), branch
>   [`webgpu-background-half-float`](https://github.com/m-w-marker/three-gpu-pathtracer/tree/webgpu-background-half-float).
> - [#955](https://github.com/gkjohnson/three-gpu-pathtracer/issues/955): depth of field in the
>   WebGL path focuses at `focusDistance + near`, on a sphere instead of a plane (closed, the
>   WebGL path tracer is deprecated, see [#779](https://github.com/gkjohnson/three-gpu-pathtracer/issues/779)).
> - [#1075](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1075): motion blur for moving
>   objects and the camera, each path traced at its own time over the shutter (open), branch
>   [`webgpu/motion-blur`](https://github.com/m-w-marker/three-gpu-pathtracer/tree/webgpu/motion-blur). The top level
>   bounds need a hook in three-mesh-bvh,
>   [three-mesh-bvh#1049](https://github.com/gkjohnson/three-mesh-bvh/pull/1049) (open).
>
> Every performance or rendering claim here is measured on a real GPU (headless Edge + CDP), not
> eyeballed.

---

# three-gpu-pathtracer

[![npm version](https://img.shields.io/npm/v/three-gpu-pathtracer.svg?style=flat-square)](https://www.npmjs.com/package/three-gpu-pathtracer)
[![build](https://img.shields.io/github/actions/workflow/status/gkjohnson/three-gpu-pathtracer/node.js.yml?style=flat-square&label=build&branch=main)](https://github.com/gkjohnson/three-gpu-pathtracer/actions)
[![docs](https://img.shields.io/badge/docs-API-blue?style=flat-square)](https://gkjohnson.github.io/tools/docs/three-gpu-pathtracer/)
[![github](https://flat.badgen.net/badge/icon/github?icon=github&label)](https://github.com/gkjohnson/three-gpu-pathtracer/)
[![twitter](https://flat.badgen.net/badge/twitter/@garrettkjohnson/?icon&label)](https://twitter.com/garrettkjohnson)
[![sponsors](https://img.shields.io/github/sponsors/gkjohnson?style=flat-square&color=1da1f2)](https://github.com/sponsors/gkjohnson/)

![](./docs/banner.webp)

Path tracing project using [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) and WebGPU compute shaders to accelerate high quality, physically based rendering on the GPU.

# Examples

**Setup**

[Basic glTF Setup Example](https://gkjohnson.github.io/three-gpu-pathtracer/basic.html)

[Basic Primitive Geometry Example](https://gkjohnson.github.io/three-gpu-pathtracer/primitives.html)

**Beauty Demos**

[Physically Based Materials](https://gkjohnson.github.io/three-gpu-pathtracer/index.html)

[Interior Scene w/ Equirect Rendering](https://gkjohnson.github.io/three-gpu-pathtracer/equirect.html)

[Depth of Field](https://gkjohnson.github.io/three-gpu-pathtracer/depthOfField.html)

[HDR Image](https://gkjohnson.github.io/three-gpu-pathtracer/hdr.html)

**Features**

[Area Light Support](https://gkjohnson.github.io/three-gpu-pathtracer/areaLight.html)

[Spot Light Support](https://gkjohnson.github.io/three-gpu-pathtracer/spotLights.html)

[Denoising and Upscaling](https://gkjohnson.github.io/three-gpu-pathtracer/denoise.html)

**Test Scenes**

[Material Test Orb](https://gkjohnson.github.io/three-gpu-pathtracer/materialOrb.html)

[Model Viewer Fidelity Scene Comparisons](https://gkjohnson.github.io/three-gpu-pathtracer/viewerTest.html)

**Tools**

[Animation Rendering](https://gkjohnson.github.io/three-gpu-pathtracer/renderVideo.html)

## Running examples locally

To run and modify the examples locally, make sure you have Node and NPM installed. Check the supported versions in [the test configuration](./.github/workflows/node.js.yml).

- To install dependencies, run `npm install`
- To start the demos run `npm start`
- Visit `http://localhost:5173/<demo-name.html>`

# Use

**Basic Renderer**

```js
import * as THREE from 'three/webgpu';
import { WebGPUPathTracer } from 'three-gpu-pathtracer/webgpu';

// init scene, camera, controls, etc

renderer = new THREE.WebGPURenderer();
renderer.toneMapping = THREE.ACESFilmicToneMapping;
await renderer.init();

pathTracer = new WebGPUPathTracer( renderer );
pathTracer.setScene( scene, camera );

animate();

function animate() {

	requestAnimationFrame( animate );
	pathTracer.renderSample();

}
```

**Blurred Environment Map**

Using a pre blurred environment map can help improve frame convergence time at the cost of sharp environment reflections. If performance is a concern then multiple importance sampling can be disabled and a blurred environment map used.

```js
import { BlurredEnvMapGenerator } from 'three-gpu-pathtracer/webgpu';

// ...

const envMap = await new HDRLoader().loadAsync( envMapUrl );
const generator = new BlurredEnvMapGenerator( renderer );
const blurredEnvMap = await generator.generate( envMap, 0.35 );
generator.dispose();

scene.environment = blurredEnvMap;

// render!

```

# API

See the [docs site](https://gkjohnson.github.io/tools/docs/three-gpu-pathtracer/) for the WebGPU API documentation.

The same documentation is also available as markdown in [API.md](./src/webgpu/API.md).

# Gotchas

- The project requires WebGPU.
- SpotLights, DirectionalLights, and PointLights are only supported with MIS.
- Only MeshStandardMaterial and MeshPhysicalMaterial are supported.
- Emissive materials are supported but do not take advantage of MIS.

# Screenshots

<p align="center">
<img src="./docs/rover.webp" />
</p>

<p align="center">
<img src="./docs/lit-stairway.webp" />
</p>

<p align="center">
<img src="./docs/kitchen.webp" />
</p>

<p align="center">
<img src="./docs/tropical-island.webp" />
</p>

<p align="center">
<img src="./docs/coffee-maker.webp" />
</p>

<p align="center">
<img src="./docs/porsche.webp" />
</p>

<p align="center">
<img src="./docs/insight.webp" />
</p>

<p align="center">
<img src="./docs/apollo-lego.webp" />
</p>

<p align="center">
<img src="./docs/stormtroopers.webp" />
</p>

<p align="center">
<img src="./docs/tea-set.webp" />
</p>

<p align="center">
<img src="./docs/octopus-tea.webp" />
</p>

<p align="center">
<img src="./docs/sasha-ring.webp" />
</p>

<p align="center">
<img src="./docs/monster.webp" />
</p>

### Resources

[Raytracing in One Weekend Book](https://raytracing.github.io/)

[PBR Book](https://pbr-book.org/)

[knightcrawler25/GLSL-PathTracer](https://github.com/knightcrawler25/GLSL-PathTracer/)

[blender/cycles](https://github.com/blender/cycles)

[AcademySoftwareFoundation/OpenPBR](https://github.com/AcademySoftwareFoundation/OpenPBR)


