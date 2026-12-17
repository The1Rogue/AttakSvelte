

<script lang="ts">
    import { acceptGame, get_rating, timeString } from "$lib/backends/connector.svelte"
    import Icon from "./icon.svelte";

    let { seek } = $props()
    let ratingPromise = $state(get_rating(seek.p1))
</script>



<button class="seek go_button" onclick={() => acceptGame(seek.id)}>
    <p>
        {#if seek.color == 1}
            <Icon color="#FFF" name="circle"/>
        {:else if seek.color == 2}
            <Icon color="#000" name="circle"/>
        {/if}
        {seek.p1}
    
    {#await ratingPromise}
        (???)
    {:then rating}
        ({Math.trunc(rating)})
    {:catch error}
        ( - )
    {/await}
    </p>
    <p>
        {seek.size}s +{seek.halfkomi/2}k
        {#if seek.tourney}
            <Icon name="trophy"/>
        {:else if !seek.rated}
            <Icon name="close"/>
        {/if}
        {#if seek.opening == 2}
            <Icon name="dbs"/>
        {/if}
    </p>
    <p>{timeString(seek)}</p>
</button>

<style>
    p :global(svg) {
        font-size: 1.2em;
        display: inline-block;
        vertical-align: bottom;
    }
</style>