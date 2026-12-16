
<script lang="ts">
    import { T } from '@threlte/core'
    import { interactivity, OrbitControls } from "@threlte/extras"
    import { colorString, settings, theme } from "$lib/theme.svelte";
    import { Shape } from "three" 
    import { Text } from '@threlte/extras'

    import Piece3d from './piece3d.svelte';

    interactivity()
    
    let { game } = $props()

    const pieceWidth = .5
    const pieceHeight = .125

    const boardsq = squircle(
        theme.board.style > 0 ? (theme.board.style-1) / 25 : -1/6 * theme.board.style,
        theme.board.style > 0 ? .5 - theme.board.style / 50 : .5
    )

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
        let ring = (Math.max(Math.trunc(Math.abs(game.data.size/2 - .5 - c)), Math.trunc(Math.abs(game.data.size/2 - .5 - r))) + 1)
        let overlay = theme.board["ring"+ring]
        let opacity = ring <= theme.board.rings ? (theme.board.ring_opacity/100) * (overlay[3]/255) : 0

        let color = [0,0,0,0]
        for (let i=0; i<3; i++) {
            color[i] = Math.round(overlay[i] * opacity + base[i] * (1-opacity))
        }
        color[3] = 255
        return colorString(color)
    }

</script>

{#if settings.threed.fov == 0}
<T.OrthographicCamera
    makeDefault
    position={[1, game.data.size + 1, - game.data.size-1]}
    zoom={200 / game.data.size**.5}
>
    <OrbitControls
        maxPolarAngle={Math.PI/2 - .1}
        minZoom={50}
        maxZoom={500}
        enablePan={false}
    />
</T.OrthographicCamera>
{:else}
<T.PerspectiveCamera
    makeDefault
    position={[1, game.data.size + 1, - game.data.size-1]}
    fov={settings.threed.fov}
>
    <OrbitControls
        maxPolarAngle={Math.PI/2 - .1}
        minDistance={100/settings.threed.fov}
        maxDistance={1000/settings.threed.fov}
        enablePan={false}
    />
</T.PerspectiveCamera>
{/if}

<T.DirectionalLight args={["#FFFFFF", 1.5]} castShadow position={[2, 10, 1]}/>
<T.AmbientLight args={["#FFFFFF", 1.25]}/>


{#each {length: game.data.size}, c}
    {#each {length: game.data.size}, r}
        <T.Mesh 
            position={[c - game.data.size/2 + .5, -pieceHeight-.002, r - game.data.size/2 + .5]}
            onclick={() => game.clickPile(game.data.size - c - 1, r)}
            oncontextmenu={() => game.rclickPile(game.data.size - c - 1, r)}
            receiveShadow
        >
            <T.BoxGeometry args={[1, pieceHeight, 1]}/>
            <T.MeshStandardMaterial color={
                colorString(theme.board.checker && ((c^r) & 1) == 0 ? theme.board.light : theme.board.dark)
            } />
        </T.Mesh>


        <T.Mesh 
            position={[c - game.data.size/2 + .5, -pieceHeight/2, r - game.data.size/2 + .5]}
            rotation.x={-Math.PI/2}
            receiveShadow
        >
            <T.ShapeGeometry args={[boardsq]}/>
            <T.MeshStandardMaterial color={
                sqColor(c, r)
            }/>
        </T.Mesh>

        {#if c == game.data.size - 1}
            <Text
                position={[game.data.size/2-r-.85, -pieceHeight/2+.01, -game.data.size / 2+.25]}
                rotation={[Math.PI/2,Math.PI,0]}
                fontSize={.15}
                text={String.fromCharCode(r + 0x61)}
                color={colorString(theme.ui.text_light)}/>
        {/if}
        {#if r == 0}
            <Text
                position={[game.data.size/2-.08, -pieceHeight/2+.01, game.data.size/2-c-.04]}
                rotation={[Math.PI/2,Math.PI,0]}
                fontSize={.15}
                text={(game.data.size - c).toString()}
                color={colorString(theme.ui.text_light)}/>
        {/if}
    {/each}
{/each}


{#each game.pieces as piece, i (piece.id)}
    <Piece3d piece={piece} i={i} game={game} />
{/each}
