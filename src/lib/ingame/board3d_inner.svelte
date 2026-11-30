
<script>
    import { T, useThrelte } from '@threlte/core'
    import { interactivity, OrbitControls } from "@threlte/extras"
    import { colorString, settings, theme } from "$lib/theme.svelte";
    import { Shape } from "three" 

    import { RoundedBoxGeometry, Outlines, Text } from '@threlte/extras'
    import { Tween } from 'svelte/motion';
    import { cubicInOut } from 'svelte/easing';
    import { gapSize } from 'three/src/Three.TSL.js';
    import { tick } from 'svelte';

    interactivity()
    
    let { game } = $props()

    const pieceWidth = .5
    const pieceHeight = .125

    const opts = {
        duration: settings.animation_speed,
        easing: cubicInOut
    }

    const circle = squircle(pieceWidth/2, pieceWidth/2)
    // const flat = squircle(pieceHeight/6, pieceWidth/2)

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
        let opacity = ring <= theme.board.rings ? theme.board.ring_opacity/100 : 0

        let color = [0,0,0,0]
        for (let i=0; i<4; i++) {
            color[i] = (theme.board["ring"+ring][i] * opacity + base[i] * (1-opacity))
        }
        return colorString(color)
    }

    let tweens = game.pieces.map(piecePosition)

    function piecePosition(piece, i) {
        return [
            Tween.of(() => piece.position < 0 ? (game.data.size + 1) * ((i&1) -.5) : (game.data.size - 1)/2 - (piece.position & 0x7), opts),            
            Tween.of(() => (piece.position < 0 ? (piece.type == 2 ? pieceWidth - pieceHeight * 1.5 : (((i>>1) - game.data.caps & 0x7) - 1) * pieceHeight) : (piece.height * pieceHeight) + [0,(pieceWidth-pieceHeight)/2,pieceWidth-pieceHeight/2][piece.type]) + (piece.selected ? pieceWidth : 0), opts),
            Tween.of(() => piece.position < 0 ? ((i&1) - .5) * 2 * (game.data.size / 2 - game.data.caps + (piece.type == 2 ? (i >> 1) + .5 : -.5 - (((i>>1) - game.data.caps) >> 3))) : (piece.position >> 3) + .5 - game.data.size/2, opts),
        ]

    }

    let { size } = useThrelte()
</script>


<T.PerspectiveCamera
    makeDefault
    position={[1, game.data.size + 1, - game.data.size-1]}
>
    <OrbitControls
        maxPolarAngle={Math.PI/2 - .1}
        minDistance={2}
        maxDistance={20}
        enablePan={false}
    />
</T.PerspectiveCamera>

<T.DirectionalLight args={["#FFFFFF", 1.5]} position={[0, 10, -1]} />
<T.AmbientLight args={["#FFFFFF", 1.25]}/>


{#each {length: game.data.size}, c}
    {#each {length: game.data.size}, r}
        <T.Mesh 
            position={[game.data.size/2 - c - .5, -pieceHeight-.01, r - game.data.size/2 + .5]}
            onclick={() => game.clickPile(c, r)}
            oncontextmenu={() => game.rclickPile(c, r)}
        >
            <T.BoxGeometry args={[1, pieceHeight, 1]}/>
            <T.MeshStandardMaterial color={
                colorString(theme.board.checker && ((c^r) & 1) == 0 ? theme.board.light : theme.board.dark)
            } />
        </T.Mesh>


        <T.Mesh 
            position={[c - game.data.size/2 + .5, -pieceHeight/2, r - game.data.size/2 + .5]}
            rotation.x={-Math.PI/2}
        >
            <T.ShapeGeometry args={[squircle(
                theme.board.style > 0 ? (theme.board.style-1) / 25 : -1/6 * theme.board.style,
                theme.board.style > 0 ? .5 - theme.board.style / 50 : .5
                )]}/>
            <T.MeshStandardMaterial color={
                sqColor(c, r)
                // colorString(theme.board.checker && ((c^r) & 1) == 0 ? theme.board.dark : theme.board.light)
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
    <T.Mesh 
        position={[tweens[i][0].current, tweens[i][1].current, tweens[i][2].current]}
        rotation={[[0,0,0],[0, -Math.PI/2 * ((i&1)-.5), Math.PI/2],[Math.PI/2,0,0]][piece.type]}
        onclick={(evt) => {if (piece.position < 0) {evt.stopPropagation(); game.clickReserve(piece.type)}}}
        oncontextmenu={(evt) => {if (piece.position < 0) {evt.stopPropagation(); game.rclickReserve()}}}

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
            <RoundedBoxGeometry args={[pieceWidth, pieceHeight, pieceWidth]} radius={pieceHeight/6} />
        {/if}

        <T.MeshStandardMaterial color={[colorString(theme.pieces.white), colorString(theme.pieces.black)][i&1]}/>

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
{/each}
