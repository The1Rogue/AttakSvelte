

<script lang="ts">
    import { acceptGame, get_rating, timeString } from "$lib/backends/connector.svelte"

    let { seek } = $props()
    let ratingPromise = $state(get_rating(seek.p1))
</script>



<button class="seek go_button" onclick={() => acceptGame(seek.id)}>
    <p>
        {#if seek.color == 1}
            <i class="material-symbols-outlined" style="color:#FFF">Circle</i>
        {:else if seek.color == 2}
            <i class="material-symbols-outlined" style="color:#000">Circle</i>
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
            <i class="material-symbols-outlined">Trophy</i>
        {:else if !seek.rated}
            <i class="material-symbols-outlined">Close</i>
        {/if}
    </p>
    <p>{timeString(seek)}</p>
</button>

<style>
    i {
        font-size: 1.2em;
    }
</style>