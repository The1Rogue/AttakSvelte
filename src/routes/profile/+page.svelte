<script>
    import { ACTIVE_BACKEND, disconnect, get_history, get_rating } from "$lib/backends/connector.svelte";
    import GameEntry from "$lib/ui/gameEntry.svelte";
    import Icon from "$lib/ui/icon.svelte";
    import Login from "$lib/ui/login.svelte";

    let ratingPromise = $derived(get_rating(ACTIVE_BACKEND.username))
    let gamesPromise = $derived(get_history({player_white: ACTIVE_BACKEND.username, mirror: true, page: 0, limit: 5}))


</script>


<div class="holder">
    {#if ACTIVE_BACKEND.connected} 
        <h2> 
            {ACTIVE_BACKEND.username}
            {#await ratingPromise}
                (???)
            {:then rating}
                ({Math.trunc(rating)})
            {:catch error}
                ( - )
            {/await}
            <button class="rounded_button" style="float:right;font-size:1em" onclick={disconnect}>
                <Icon name="logout"/>
            </button>
        </h2>
        <h3>Recent games:</h3>
        <div class="entries list ui_panel" style:--columns=5>
            {#await gamesPromise}
                loading...
            {:then games}
                {#each games as game, i}
                    <GameEntry game={game} odd={(i & 1) == 1}/>
                {/each}
            {:catch error}
                Failed to fetch recent games
            {/await}

        </div>
        
                
    {:else}
            <h2>To view your profile, log in or create an account</h2>
            <Login/>
    {/if}
</div>

<style>
    .holder {
        padding: 10em;
        max-height: calc(100% - 20em);
        h2, h3 {
            padding: 0 5vw;
        }
    }

    .entries {
        gap: .1em 0;
        background: var(--ui);
        overflow-y: scroll;
        height: calc(100% - 20px);
        min-width: 30vw;
    }

    .rounded_button {
        :global(svg) {
            font-size: 1.5em;
        }
    }

    @media(max-aspect-ratio: 1/1) {
        .holder {
            padding: 5em 0;
        }
    }
</style>