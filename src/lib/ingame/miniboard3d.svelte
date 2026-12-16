<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions, a11y_consider_explicit_label -->

<script lang="ts">
    import { colorString, settings, theme } from "$lib/theme.svelte";
    import { T, useThrelte } from '@threlte/core'
    import { Outlines, RoundedBoxGeometry } from "@threlte/extras";
    import { Shape } from "three" 

    const pieceHeight = .125
    const pieceWidth = .5

    let boardsq = $derived(squircle(
        theme.board.style > 0 ? (theme.board.style-1) / 25 : -1/6 * theme.board.style,
        theme.board.style > 0 ? .5 - theme.board.style / 50 : .5
    ))
    const circle = squircle(.25, .25)

    function squircle(r, w) {
        const shape = new Shape()

        shape.moveTo(w, 0)
        for (var i = 0; i < 64; i++) {
            var x = r * Math.cos(i/32 * Math.PI) 
            x += (w-r) * (i >= 16 && i < 48 ? -1 : 1)
            var y = r * Math.sin(i/32 * Math.PI)
            y += (w-r) * (i < 32 ? 1 : -1)
            shape.lineTo(x, y)
        }
        return shape
    }

    function sqColor(c, r) {
        let base = theme.board.checker && ((c^r) & 1) == 0 ? theme.board.dark : theme.board.light
        let ring = Math.max(c, r) + 1
        let overlay = theme.board["ring"+ring]
        let opacity = ring <= theme.board.rings ? (theme.board.ring_opacity/100) * (overlay[3]/255) : 0

        let color = [0,0,0,0]
        for (let i=0; i<3; i++) {
            color[i] = Math.round(overlay[i] * opacity + base[i] * (1-opacity))
        }
        color[3] = 255
        return colorString(color)
    }

    let { size } = useThrelte()


</script>




{#if settings.threed.fov == 0}
<T.OrthographicCamera
    makeDefault
    position={[1, 2, -3]}
    zoom={200 / 2**.5}
    oncreate={(ref) => ref.lookAt(0, 0, 0)}
/>
{:else}
<T.PerspectiveCamera
    makeDefault
    position={[45 / settings.threed.fov, 90 / settings.threed.fov, -135 / settings.threed.fov]}
    fov={settings.threed.fov}
    oncreate={(ref) => ref.lookAt(0, 0, 0)}
/>
{/if}

<T.DirectionalLight args={["#FFFFFF", 1.5]} castShadow position={[2, 10, 1]}/>
<T.AmbientLight args={["#FFFFFF", 1.25]}/>

<T.Mesh position={[-.5, -pieceHeight-.002, -.5]} receiveShadow>
    <T.BoxGeometry args={[1, pieceHeight, 1]}/>
    <T.MeshStandardMaterial color={colorString(theme.board.checker ? theme.board.light : theme.board.dark)} />
</T.Mesh>
<T.Mesh position={[-.5, -pieceHeight-.002, .5]} receiveShadow>
    <T.BoxGeometry args={[1, pieceHeight, 1]}/>
    <T.MeshStandardMaterial color={colorString(theme.board.dark)} />
</T.Mesh>
<T.Mesh position={[.5, -pieceHeight-.002, .5]} receiveShadow>
    <T.BoxGeometry args={[1, pieceHeight, 1]}/>
    <T.MeshStandardMaterial color={colorString(theme.board.checker ? theme.board.light : theme.board.dark)} />
</T.Mesh>
<T.Mesh position={[.5, -pieceHeight-.002, -.5]} receiveShadow>
    <T.BoxGeometry args={[1, pieceHeight, 1]}/>
    <T.MeshStandardMaterial color={colorString(theme.board.dark)} />
</T.Mesh>

<T.Mesh position={[-.5, -pieceHeight/2, -.5]} rotation.x={-Math.PI/2} receiveShadow>
    <T.ShapeGeometry args={[boardsq]}/>
    <T.MeshStandardMaterial color={sqColor(0, 0)}/>
</T.Mesh>
<T.Mesh position={[-.5, -pieceHeight/2, .5]} rotation.x={-Math.PI/2} receiveShadow>
    <T.ShapeGeometry args={[boardsq]}/>
    <T.MeshStandardMaterial color={sqColor(0, 1)}/>
</T.Mesh>
<T.Mesh position={[.5, -pieceHeight/2, .5]} rotation.x={-Math.PI/2} receiveShadow>
    <T.ShapeGeometry args={[boardsq]}/>
    <T.MeshStandardMaterial color={sqColor(1, 1)}/>
</T.Mesh>
<T.Mesh position={[.5, -pieceHeight/2, -.5]} rotation.x={-Math.PI/2} receiveShadow>
    <T.ShapeGeometry args={[boardsq]}/>
    <T.MeshStandardMaterial color={sqColor(1, 0)}/>
</T.Mesh>

<T.Mesh position={[.5, 0, .5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.white)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>
<T.Mesh position={[.5, pieceHeight, .5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.white)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>
<T.Mesh position={[.5, 2*pieceHeight, .5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.black)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>
<T.Mesh position={[.5, 2.5*pieceHeight+pieceWidth, .5]} rotation={[Math.PI/2,0,0]} castShadow receiveShadow>
    <T.ExtrudeGeometry args={[circle, {
        curveSegments: 0,
        steps: 1,
        depth: pieceWidth - pieceHeight/6,
        bevelThickness: pieceHeight/6,
        bevelSize: pieceHeight/6,
        bevelOffset: -pieceHeight/6,
        bevelSegments: 3,
    }]}/>
    <T.MeshStandardMaterial color={colorString(theme.pieces.black)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>

<T.Mesh position={[-.5, 0, .5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.black)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>
<T.Mesh position={[-.5, pieceHeight, .5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.black)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>
<T.Mesh position={[-.5, 1.5*pieceHeight + .5*pieceWidth, .5]} rotation={[0, -Math.PI/4, Math.PI/2]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.white)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>

<T.Mesh position={[.5, 0, -.5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.white)} metalness={0} roughness={.6} flatShading={true}/>
</T.Mesh>
<T.Mesh position={[.5, .5*(pieceHeight+pieceWidth), -.5]} rotation={[0, Math.PI/4, Math.PI/2]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.black)} metalness={0} roughness={.6} flatShading={true}/>
        {#key $size}
            <Outlines
                color={colorString(theme.ui.primary)}
                screenspace={true}
                thickness={3}
                polygonOffset={true}
                polygonOffsetFactor={-4}
            />
        {/key}
</T.Mesh>

<T.Mesh position={[-.5, 0, -.5]} rotation={[0, 0, 0]} castShadow receiveShadow>
    <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    <T.MeshStandardMaterial color={colorString(theme.pieces.white)} metalness={0} roughness={.6} flatShading={true}/>

        {#key $size}
            <Outlines
                color={colorString(theme.ui.primary)}
                screenspace={true}
                thickness={3}
                polygonOffset={true}
                polygonOffsetFactor={-4}
            />
        {/key}
</T.Mesh>

