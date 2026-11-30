<script>
    import { Canvas, useThrelte } from '@threlte/core'
    import InnerBoard from "$lib/ingame/board3d_inner.svelte"

    let { game } = $props()  


</script>

<div class="holder">
<Canvas>
    <InnerBoard game={game}/>
</Canvas>
</div>

<style>

.holder {
    height: 100%;
    background: var(--panel);
    border-radius: 0 0 5px 5px;
    border: solid var(--primary);
    border-width: 0 1px 1px;
}

</style>