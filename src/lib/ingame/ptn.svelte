<script lang="ts">
    let { game, small } = $props()
    import { moveString } from "$lib/ingame/game.svelte"
    import { Canvas } from '@threlte/core'

    import Board3D from "$lib/ingame/board3d.svelte";
    import Board from "./board.svelte";
    import GameInfo from "./gameInfo.svelte";

    import moveSound from "$lib/assets/move.mp3"
    import timeSound from "$lib/assets/time.mp3"
    import endSound from "$lib/assets/end.mp3"
    import { settings } from "$lib/theme.svelte";
    import Icon from "$lib/ui/icon.svelte";
    import { onMount } from "svelte";

    const moveAudio = new Audio(moveSound)
    const endAudio = new Audio(endSound)
    const timeAudio = new Audio(timeSound)

    let now = $state(Date.now())
    onMount(() => {
		const interval = setInterval(() => {
			now = Date.now();
		}, 1000);

		return () => {
			clearInterval(interval);
		};
	});

    let startply = $derived(game.startPos == undefined ? 0 : game.startPos.ply)

    let showMenu = $derived(game.gameState > 0)

    let ongoing = $derived(game.history.length > 0 && game.gameState == 0)
    let diff = $derived(Math.max(0, now-game.timerupdate))

    let timew = $derived((game.currentPly() & 1) == 0 && ongoing ? game.timew - diff : game.timew)
    let timeb = $derived((game.currentPly() & 1) == 1 && ongoing ? game.timeb - diff : game.timeb)

    let timew_string = $derived((timew / 60000 | 0) + ":" + ("" + ((timew / 1000 | 0) % 60)).padStart(2, "0"))
    let timeb_string = $derived((timeb / 60000 | 0) + ":" + ("" + ((timeb / 1000 | 0) % 60)).padStart(2, "0"))

    let timew_low = $derived(timew < 10_000 && timew > 0)
    let timeb_low = $derived(timeb < 10_000 && timeb > 0)
    $effect(() => {
        if (timew_low || timeb_low) {
            timeAudio.play()
        }
    })


    function undoButton() {
        if (game.history.length <= 0) {return}
        game.undoReq ^= 2
        game.backend.requestUndo(game, (game.undoReq & 2) == 0)
    }

    function drawButton() {
        game.drawReq ^= 2
        game.backend.requestDraw(game, (game.drawReq & 2) == 0)
    }

    function onKeyDown(e: KeyboardEvent) {
        switch(e.keyCode) {
            case 8:
                game.reset()
                break;
            case 37:
                game.undo()
                break;
            case 39:
                game.do()
                break;
        }
    }

    let load_move = false //prevents the sound from playing just because this came into view
    let load_end = false
    $effect(() => {
        game.currentView
        if (!load_move) {load_move = true; return}
        if (!moveAudio.ended) {
            moveAudio.fastSeek(0)
        }
        moveAudio.play()
    })

    $effect(() => {
        game.gameState
        if (!load_end) {load_end = true; return}
        if (game.gameState != 0) {
            endAudio.play()
        };
    })

</script>

<div class="holder" style:--size={game.data.size} style:flex-direction={small ? "column": "row-reverse"} tabindex=0 onkeydown={onKeyDown}>
    <div class="left">
        <div class="slot" style={settings.threed.enabled ? "width: auto" : ""}>
            <div class="head">
                {#if game.timew > 0 || game.timeb > 0}
                    <p class={["pwhite", (game.currentPly() & 1) == 0 ? "active" : ""]}>{game.data.p1} - {timew_string}</p>
                    <p class={["pblack", (game.currentPly() & 1) == 1 ? "active" : ""]}>{timeb_string} - {game.data.p2}</p>
                {:else}
                    <p class={["pwhite", (game.currentPly() & 1) == 0 ? "active" : ""]}>{game.data.p1}</p>
                    <p class={["pblack", (game.currentPly() & 1) == 1 ? "active" : ""]}>{game.data.p2}</p>
                {/if}
                <i onclick={() => showMenu = !showMenu}><Icon name="menu"/></i>
            </div>

            <div class="board" style={settings.threed.enabled ? "height: calc(100% - var(--head))" : ""}>
                {#if showMenu}
                    <GameInfo game={game} hide={() => {showMenu = false}}/>
                {/if}
                {#if settings.threed.enabled}
                <div class="panel3D">
                    <Canvas>
                        <Board3D game={game}/>
                    </Canvas>
                </div>
                {:else}
                    <Board game={game}/>
                {/if}
            </div>
        </div>
    </div>
    <div class="right">
        <div>
            {#if game.data.color != 0}
            <div class="metabuttons">
                <button class="rounded_button" style:background={["", "#5397f4", "#9F7F00", ""][game.undoReq]} onclick={() => undoButton()}><Icon name="undo"/></button>
                <button class="rounded_button" onclick={() => game.backend.resign(game)}><Icon name="flag"/></button>
                <button class="rounded_button" style:background={["", "#5397f4", "#9F7F00", ""][game.drawReq]} onclick={() => drawButton()}><Icon name="handshake"/></button>
                <button class="rounded_button" onclick={() => game.backend.give_time(game)}><Icon name="more_time"/></button>
            </div>
            {/if}
        </div>

        <div class={["ptn", small ? "small" : "large"]}>
            {#if small}
                <button class="rounded_button" onclick={() => game.reset()}><Icon name="double_left"/></button>
                <button class="rounded_button" onclick={() => game.undo()}><Icon name="left"/></button>
                {#if game.currentView > 0}
                    <p class={["ply", "past", (((game.currentView + startply & 1) == 0) == game.currentView + startply <= 2) ? "white" : "black"]}>
                        &nbsp{(game.currentView + startply + 1 >> 1)}. {moveString(game.history[game.currentView - 1])}&nbsp
                    </p>
                {:else}
                    <p class={["ply", "past", (game.currentView + startply & 1) == 1 ? "white" : "black"]}> &nbsp{(startply + 1) >> 1}. -&nbsp </p>
                {/if}
                <button class="rounded_button" onclick={() => game.do()}><Icon name="right"/></button>
                <button class="rounded_button" onclick={() => game.goto(game.history.length)}><Icon name="double_right"/></button>
            {:else}
                {#each game.history as ply, i}
                    {#if (i + startply & 1) == 0}
                    <p> {(i + startply >> 1) + 1}. </p>
                    {/if}
                    <button onclick={() => game.goto(i+1)} class={[
                        "ply",
                        (i + startply < 2 && game.data.opening != 0) == (((i + startply) & 1) == 0) ? "black" : "white",
                        i >= game.currentView ? 'future' : 'past'
                    ]}
                    style:grid-column="{((i + startply) & 1) + 2} / span 1">
                        {moveString(ply)}
                    </button>
                {/each}
            {/if}
        </div> 
    </div>
</div>


<style>
    .holder {
        display:flex;
        width: 100%;
        gap: 1rem;
    }

    .left {
        flex-grow: 1;
        container-type: size;
    }

    .right {
        display: flex;
        flex-direction: column;
        gap: 3px;
    }

    .slot {
        margin: 0 auto;
        --head: calc(2rem + 7px);
        width: min(100cqw, calc((100cqh - var(--head)) * (var(--size) / (var(--size) + .75))));
        height: min(100cqh, calc(100cqw * (1 + .75 / var(--size))));
    }

    .board {
        position: relative;
        /* aspect-ratio: calc(var(--size) / (var(--size) + .75)); */
        width: 100%;
    }
    
    .panel3D {
        height: 100%;
        background: var(--panel);
        border-radius: 0 0 5px 5px;
        border: solid var(--primary);
        border-width: 0 1px 1px;
    }

    .head {
        display: flex;
        border-radius: 5px 5px 0 0;
        background: var(--primary);
    }

    .pwhite, .pblack {
        flex-grow: 1;
        font-size: 1.5rem;
        line-height: 2rem;
        margin: 0;
        padding: 1px 5px;
        overflow: hidden;
        border: solid;
        border-width: 1px 1px 4px 1px;
    }

    .pwhite {
        border-color: var(--white);
        background-color: var(--white);
        color: var(--black);
        border-radius: 5px 0px 0px 0px;
    }
    
    .pblack {
        border-color: var(--black);
        background-color: var(--black);
        color: var(--white);
        text-align: end;
    }

    .active {
        border-color: var(--primary);
    }

    i {
        font-size: 2em;
        padding: 3px;
    }

    .metabuttons {
        background: var(--panel);
        border-radius: .7em;
        margin: 0 3px;
        display: flex;
        padding: 1px;

        button {
            margin: 2px;
            flex-grow: 1;
            border-radius: .35em;
            font-size: 2em;
            padding: 0 .2em;
        }
    }

    .ptn {
        flex-grow: 1;
        background: var(--panel);
        border-radius: .7em;
        margin: 0 3px;
    }

    .small {
        display: flex;
        justify-content: space-around;
        padding: 1px;
        > * {
            flex-grow: 1;
            margin: 2px;
            border-radius: .35em;
        }
        > .rounded_button {
            font-size: 1.5em;
        }
    }

    .large {
        min-width: 10vw;
        display: grid;
        grid-template-columns: auto 1fr 1fr;
        align-content: start;
        overflow-y: scroll;  
        padding: .1em;
    }

    p {
        color: var(--text_light);
        margin: auto 5px;
        line-height: 1;
    }

    .ply {
        min-width: 20%;
        text-align: center;
        margin: 2px;
        padding: 4px 3px;
        border-radius: .5em;
        border-width: 1px;
        border-style: solid;
    }

    .white {
        border-color: var(--white_border);

        &.past {
            background: var(--white);
            color: var(--black);
        }
        &.future {
            background: 0;
            color: var(--text_light);
        }
    }

    .black {
        border-color: var(--black_border);

        &.past {
            background: var(--black);
            color: var(--white);
        }
        &.future {
            background: 0;
            color: var(--text_light);
        }
    }

    .future:hover {
        background: var(--accent);
    }
</style>