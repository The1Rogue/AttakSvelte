<script>
    import { colorString, settings, theme } from "$lib/theme.svelte";
    import { T, useThrelte } from "@threlte/core";
    import { Outlines, RoundedBoxGeometry } from "@threlte/extras";
    import { cubicInOut } from "svelte/easing";
    import { Tween } from "svelte/motion";
    import { Shape } from "three" 

    const opts = {
        duration: settings.animation_speed,
        easing: cubicInOut
    }

    const pieceWidth = .5
    const pieceHeight = .125

    const circle = new Shape()
    circle.moveTo(pieceWidth/2, 0)
    for (let i = 0; i < 64; i++) {
        var x = pieceWidth/2 * Math.cos(i/32 * Math.PI) 
        var y = pieceWidth/2 * Math.sin(i/32 * Math.PI)
        circle.lineTo(x, y)
    }


    let { piece, i, game } = $props()

    let tween = Tween.of(() => [
        piece.position < 0 ? (game.data.size + 1) * ((i&1) -.5) : (game.data.size - 1)/2 - (piece.position & 0x7),
        (piece.position < 0 ? (piece.type == 2 ? pieceWidth - pieceHeight * 1.5 : (((i>>1) - game.data.caps & 0x7) - 1) * pieceHeight) : (piece.height * pieceHeight) + [0,(pieceWidth-pieceHeight)/2,pieceWidth-pieceHeight/2][piece.type]) + (piece.selected ? pieceWidth : 0),
        piece.position < 0 ? ((i&1) - .5) * 2 * (game.data.size / 2 - game.data.caps + (piece.type == 2 ? (i >> 1) + .5 : -.5 - (((i>>1) - game.data.caps) >> 3))) : (piece.position >> 3) + .5 - game.data.size/2
    ], opts)

    let { size } = useThrelte()

</script>

<T.Mesh 
    position={tween.current}
    rotation={[[0,0,0],[0, -Math.PI/2 * ((i&1)-.5), Math.PI/2],[Math.PI/2,0,0]][piece.type]}
    onclick={(evt) => {if (piece.position < 0) {evt.stopPropagation(); game.clickReserve(piece.type)}}}
    oncontextmenu={(evt) => {if (piece.position < 0) {evt.stopPropagation(); game.rclickReserve()}}}
    castShadow
    receiveShadow
>
    {#if piece.type == 2}
        <T.ExtrudeGeometry args={[circle, {
            curveSegments: 0,
            steps: 1,
            depth: pieceWidth - pieceHeight/6,
            bevelThickness: pieceHeight/6,
            bevelSize: pieceHeight/6,
            bevelOffset: -pieceHeight/6,
            bevelSegments: 3,
        }]}/>
    {:else}
        <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6}  />
    {/if}

    <T.MeshStandardMaterial
        color={[colorString(theme.pieces.white), colorString(theme.pieces.black)][i&1]}
        metalness={0}
        roughness={.6}
        flatShading={true}
        />

    {#if game.highlight.includes(i)}
        {#key $size}
            <Outlines 
                color={colorString(theme.ui.primary)}
                screenspace={true}
                thickness={3}
                polygonOffset={true}
                polygonOffsetFactor={-4}
            />
        {/key}
    {/if}
</T.Mesh>